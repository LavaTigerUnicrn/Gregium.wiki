# gregium.ai.llm

Ways to interact with multiple different LLM models with ease

# Table of Contents
- [Quick Start](#quick-start)
  - [Ollama](#ollama)
  - [HuggingFace](#huggingface)
  - [Additional AI Tools](#additional-ai-tools)
- [Documentation](#documentation)
  - Functions
    - [chat_ollama](#llmchat_ollama)
    - [chat_ollama_stream](#llmchat_ollama_stream)
    - [chat_hf](#llmchat_hf)
  - Classes
    - [ChatBot](#llmchatbot)
    - [OllamaResponseGenerator](#llmollamaresponsegenerator)
    - [Ollama_ChatBot](#llmollama_chatbot)
    - [HF_ChatBot](#llmhf_chatbot)
  - Additional Modules
    - [tool_loader](#llmtool_loader)
    - [ai_tools](#llmai_tools)

# Quick Start

## Ollama

> Make sure [Ollama](https://ollama.com) is installed before using this.
> Note that Ollama is locally hosted and may have large resource usage on lower-end devices.

```python
from gregium.ai.llm import Ollama_ChatBot

# Set the model (otherwise will use Gregium default)
MODEL_NAME = "gregium3.3:latest"

# Generate the bot
bot = Ollama_ChatBot(MODEL_NAME)

# Setup query (tell returns no response)
bot.tell("Say the meaning of a sentence given by the user",role="system")

# Chat with bot (chat returns response from bot)
output = bot.chat("To be or not to be, that is the question.")

print(output)
```

## HuggingFace

> Make sure the environment variable `HF_TOKEN` is set and loaded before using.
> Get a HuggingFace token at [HuggingFace token](https://huggingface.co/settings/tokens).
> Note that not all HuggingFace models will work and using online HuggingFace models have a limit of free prompts.

```python
from gregium.ai.llm import HF_ChatBot

# Set the model (find under deploy tab on a HuggingFace model)
MODEL_NAME = "Qwen/Qwen3-Coder-30B-A3B-Instruct:scaleway"

# Generate the bot
bot = HF_ChatBot(MODEL_NAME)

# Setup query (tell returns no response)
bot.tell("Say the meaning of a sentence given by the user",role="system")

# Chat with bot (chat returns response from bot)
output = bot.chat("To be or not to be, that is the question.")

print(output)
```

## Additional AI Tools

Many AI models support "tools" (basically just calling a function through the AI), Gregium allows for automatic parsing of most tools and automatically calls them as well

> Note that some models may have issues if sending content and tool calls at the same time

Gregium has a list of already pre-made tools for various actions, such as search queries or time getting (these can be buggy and should be used more a proof of concept)

```python
from gregium.ai.llm import ChatBot
from gregium.ai.ai_tools import add_all_tools

# Set the model (otherwise will use Gregium default)
MODEL_NAME = "gregium3.3:latest"

# Generate the bot
bot = ChatBot(MODEL_NAME)

# Add tools to bot
add_all_tools(bot)

# Ask the bot to use time tool
output = bot.chat("What is the current time?")

print(output)
```

If you wish to use a different AI provider not found on HuggingFace or Ollama, you can use `gregium.ai.llm.tool_loader` `func_from_annotation` function in order to easily parse a function to be run by most AI models

# Documentation

# Functions

## llm.chat_ollama

*Make a manual Ollama request*

``` chat_ollama(model, messages, **kwargs) -> dict ```

Makes an Ollama request to running Ollama instance found at `OLLAMA_URL`. In the case that the function does not run, it is most likely that Ollama is not running. For streaming option, try [`chat_ollama_stream`](#llmchat_ollama_stream)

Returns JSON output from Ollama

## llm.chat_ollama_stream

*Make a manual streamed Ollama request*

``` chat_ollama_stream(model, messages, **kwargs) -> Generator ```

Makes an Ollama request to running Ollama instance found at `OLLAMA_URL`. In the case that the function does not run, it is most likely that Ollama is not running. For non-streaming option, try [`chat_ollama_stream`](#llmchat_ollama)

Instead of returning JSON output from Ollama, will instead return a generator that must be iterated through (``` for chunk in chat_ollama_stream(...) ```), each chunk will be a dictionary. Only the final chunk (where the 'done' key is true) will have information such as the time taken, tools, etc.

## llm.chat_hf

*Makes a manual HuggingFace request*

``` chat_hf(model,messages,tools) ```

Makes a request to HuggingFace servers. The model is found under the 'deploy' tab on a HuggingFace model under **Inference Providers** (If this isn't here in deploy, it likely doesn't have it)

# Classes

## llm.ChatBot

*The root ChatBot*

This has no initialization or function by itself, instead serving as a point to create more ChatBots

---
### llm.ChatBot.clear_history

*Clear all memory of the bot*

``` clear_history() -> None ```

This will instantly clear all the message history of a bot. **This will not clear tools**

---
### llm.ChatBot.add_tool

*Add a tool to the bot*

``` add_tool(tool) -> None ```

This will add a tool as a function to the bot, for custom bots it may prove useful to use [`tool_loader`](#llm.tool_loader) for parsing tools into dictionaries for the bot

---
### llm.ChatBot.run_tool

*Runs a tool on the bot*

``` run_tool(tool_name,arguments,id) -> None ```

This will run a tool on the bot; the tool must be present in the bot's tools and arguments musts be supplied as keyword-arguments (most bots will already do this). The ID is only present on some bots but generally is encouraged to use if the bot supplies it. The function will be run and automatically added to the message history under the role of 'tool'.

---
### llm.ChatBot.chat

*Chats with the bot*

``` chat(prompt,role,output_raw,skip_send) -> str|dict ```

This is the main function of the bot but must be made manually in all subclasses of the bot (it doesn't do anything in the base). The 'prompt' argument is the text supplied, the 'role' is the role of the role messaging (usually should be 'user'). 'output_raw' will cause the function to output the dictionary response from the AI, not just the message content. 'skip_content' will make the bot send back a message using the current message_history (doesn't add any new messages).

---
### llm.ChatBot.tell

*Tells the bot something with expecting a response*

``` tell(prompt,role) -> None ```

This will tell the bot something without expecting any response. The 'prompt' argument is the text supplied, the 'role' is the role of the role messaging (usually should be 'user').

## llm.OllamaResponseGenerator

*Used for streaming responses*

``` (ChatBot,response,raw) -> OllamaResponseGenerator ```

This is a class used for traversing streamed responses from Ollama. It should not be instantiated in normal use (it will be done automatically). It will be generated any time when using the **stream** tag on [Ollama_ChatBot](#llmollama_chatbot)

``` for chunk in OllamaResponseGenerator:... ```

## llm.Ollama_ChatBot

*A ChatBot to interface with Ollama*

``` (model) -> Ollama_ChatBot ```

Generates a new ChatBot that connects to Ollama (Make sure [Ollama](https://ollama.com) is open to use it)

Most functions come from the [ChatBot](#llmchatbot) as a base.

---
### llm.Ollama_ChatBot.chat

*Chats with the bot*

``` chat(prompt,role,output_raw,skip_send,stream) -> str|dict ```

This is the main function of the bot but must be made manually in all subclasses of the bot (it doesn't do anything in the base). The 'prompt' argument is the text supplied, the 'role' is the role of the role messaging (usually should be 'user'). 'output_raw' will cause the function to output the dictionary response from the AI, not just the message content. 'skip_content' will make the bot send back a message using the current message_history (doesn't add any new messages). 'stream' will cause the bot to stream the response, returning a [OllamaResponseGenerator](#llmollamaresponsegenerator) instead.

**This is different from the base as it has the `stream` attribute**

## llm.HF_ChatBot

*Generates a new HuggingFace bot*

``` (model) -> HF_ChatBot ```

**Ensure that HF_TOKEN is found in the .env file [HuggingFace token](https://huggingface.co/settings/tokens)**

This will make a new HuggingFace bot. It should be called the same as normal ChatBot. The 'model' should be the API link of the HuggingFace model (such as `Qwen/Qwen3-Coder-30B-A3B-Instruct:scaleway`). The model is found under the 'deploy' tab on a HuggingFace model under **Inference Providers** (If this isn't here in deploy, it likely doesn't have it)

Most functions come from the [ChatBot](#llmchatbot) as a base.

# Additional Modules

*Sub-Modules of llm that have additional functions*

## llm.tool_loader

### tool_loader.func_from_annotation

*Generates a func dict from a function*

``` func_from_annotation(function) -> dict ```

Takes in a function and returns a dictionary containing the inputs and outputs for a function to be taken by the AI 'tools'. The function may not have any *args or **kwargs.

### tool_loader.add_numbers

*Adds two numbers*

``` add_numbers(a,b) -> int ```

This is an example of a function that works well for turning into a tool

## llm.ai_tools

*An array of tools for AI to easily use to gain additional information*

### ai_tools.google_search

*Searches for information using google search*

``` google_search(search) -> str ```

**Ensure the GOOGLE_API_TOKEN and GOOGLE_SEARCH_ENGINE_TOKEN are set (check settings for help)**

Go to [Google API Console](https://console.cloud.google.com/apis/api/customsearch.googleapis.com) and [Custom Search Documentation](https://developers.google.com/custom-search/v1/overview) for a description of how to set up

### ai_tools.search_link

*Searches for content on a hyperlink*

``` search_link(link) -> str ```

Reads and returns the data on a website. Some websites may not work.

### ai_tools.search_wikipedia

*Searches for content on wikipedia*

``` search_wikipedia(article) -> str ```

Search Wikipedia for the closest article it can find and return the content

### ai_tools.get_time

*Gets the current 24-hour time of the system*

``` get_time() -> str ```

This will get and return the exact time of the system in 24-hour format

### ai_tools.add_all_tools

*Adds all tools to a given ChatBot*

``` add_all_tools(bot) -> None ```

Adds all tools in ai_tools to the supplied bot