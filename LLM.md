Ways to interact with multiple different LLM models with ease

# Table of Contents
- [Quick Start](#quick-start)
  - [Ollama](#ollama)
  - [HuggingFace](#huggingface)
  - [Additional AI Tools](#additional-ai-tools)
- [Documentation](#documentation)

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

## llm.chat_ollama()

*Make a manual Ollama request*

``` chat_ollama(model, messages, **kwargs) -> dict ```

Makes an Ollama request to running Ollama instance found at `OLLAMA_URL`. In the case that the function does not run, it is most likely that Ollama is not running. For streaming option, try [`chat_ollama_stream`](#llmchat_ollama_stream)

Returns JSON output from Ollama

## llm.chat_ollama_stream()

*Make a manual streamed Ollama request*

``` chat_ollama_stream(model, messages, **kwargs) -> Generator ```

Makes an Ollama request to running Ollama instance found at `OLLAMA_URL`. In the case that the function does not run, it is most likely that Ollama is not running. For non-streaming option, try [`chat_ollama_stream`](#llmchat_ollama)

Instead of returning JSON output from Ollama, will instead return a generator that must be iterated through (``` for chunk in chat_ollama_stream(...) ```), each chunk will be a dictionary. Only the final chunk (where the 'done' key is true) will have information such as the time taken, tools, etc.

## llm.ChatBot

*The root ChatBot*

This has no initialization or function by itself, instead serving as a point to create more ChatBots

---
### llm.ChatBot.clear_history()

*Clear all memory of the bot*

``` clear_history() -> None ```

This will instantly clear all the message history of a bot. **This will not clear tools**

---
### llm.ChatBot.add_tool()

*Add a tool to the bot*

``` add_tool(tool) -> None ```

This will add a tool as a function to the bot, for custom bots it may prove useful to use [`tool_loader`](#llm.tool_loader) for parsing tools into dictionaries for the bot

---
### llm.ChatBot.run_tool()

*Runs a tool on the bot*

``` run_tool(tool_name,arguments,id) -> None ```

This will run a tool on the bot; the tool must be present in the bot's tools and arguments musts be supplied as keyword-arguments (most bots will already do this). The ID is only present on some bots but generally is encouraged to use if the bot supplies it. The function will be run and automatically added to the message history under the role of 'tool'.

---
### llm.ChatBot.chat()

*Chats with the bot*

``` chat(prompt,role,output_raw,skip_send) -> str|dict ```

This is the main function of the bot, but must be made manually in all subclasses of the bot (it doesn't do anything in the base). The 'prompt' argument is the text supplied, the 'role' is the role of the role messaging (usually should be 'user'). 'output_raw' will cause the function to output the dictionary response from the AI, not just the message content. `skip_content` will make the bot send back a message using the current message_history (doesn't add any new messages).

---