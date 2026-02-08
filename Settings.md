# gregium.settings / gregium.settings_helper

This contains all settings for default values in gregium

# Table of Contents

- [Quick Start](#quick-start)


# Quick start

To change settings easily, run:

> python -m gregium --settings

# Documentation

# Valid Settings

## JSON Settings
*Settings stored in gregium/settings/settings.json*

### STT
LANGUAGE - The langauge code used for STT (should be of en, es, ...)

### TTS
TTS_VOICE - The voice used for TTS (voices can be found under gregium/settings/voices.txt

### AI
DEFAULT_MODEL - The default Ollama model
LOUD_TOOLS - Announces when function tools are using by LLM

### Terminal
DEFAULT_TERMINAL_CHOICE_HELP - Will enable the help text by default on terminal
TERMINAL_CAROUSEL - The count of items that the terminal will display before going into carousel

## ENV Settings

### AI Tools
CUSTOM_SEARCH_API_KEY - The API key used for Google searches (GOOGLE_API_TOKEN in .env)
CUSTOM_SEARCH_ENGINE_ID - The search engine ID used for Google searches (GOOGLE_SEARCH_ENGINE_TOKEN in .env)

*Go to [Google API Console](https://console.cloud.google.com/apis/api/customsearch.googleapis.com) and [Custom Search Documentation](https://developers.google.com/custom-search/v1/overview) for a description of how to set up*

### HuggingFace AI
HUGGINGFACE_API_KEY - The API key for HuggingFace (HF_TOKEN in .env)

*[HuggingFace token](https://huggingface.co/settings/tokens)*