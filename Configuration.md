# Introduction

There are two files that ESBMC-AI uses to store configuration data. The `.env` file and the `config.json` file.

# Environment Configuration

<!--
ESBMC-AI can use a .env file with environment variables inside to specify API keys, and also the location of the JSON config file. There is a template `.env.example` file provided that can be used as a starting point for creating the `.env` file. The template can be found [here](https://github.com/Yiannis128/esbmc-ai/blob/master/.env.example). Alternatively, ESBMC-AI can be invoked with the following environment files directly, and will not need to look into the `.env` file.

ESBMC-AI be configured with the following environment variables:
-->

The `.env` file is necessary as it's used for storing API keys and specifying the location of ESBMC-AI's JSON config file. There is a template `.env.example` file provided that can be used as a starting point for creating the `.env` file. The template can be found [here](https://github.com/Yiannis128/esbmc-ai/blob/master/.env.example).

The following variables are accepted:

* `OPENAI_API_KEY`: API key for interacting with OpenAI services.
* `HUGGINGFACE_API_KEY`: API key for interacting with Hugging Face services.
* `ESBMC_AI_CFG_PATH`: Location of ESBMC AI configuration file. This can be a relative or absolute path to ESBMC-AI JSON config.

# JSON Configuration

The `config.json` file contains various different config entries for customizing the behavior of ESBMC-AI. Generally, these options are not secret, as compared to the ENV configuration. So, the JSON configuration is shareable. The default configuration state can be found [here](https://github.com/Yiannis128/esbmc-ai/blob/master/config.json).

## Config Fields

The following section will describe the JSON configuration's acceptable fields and values. The layout of the following subsections will follow a format of levels, where the root object is the topmost level in the configuration.

### Root Object

The root object can contain the following entries:

#### Object
* `ai_model`: What is the default AI model to use? Valid AI models are built-in AI models and models defined in `ai_custom`.
* `ai_custom`: See [AI Custom](#ai-custom)
* `chat_modes`: See [Chat Modes](#chat-modes)

#### Array
* `esbmc_params`: An array of parameters that will be used by ESBMC in most scenarios (User Chat Mode, Fix Code Mode).

#### Boolean
* `allow_successful`: If set to true, ESBMC-AI will not produce an error and exit if the source code does not compile.
* `temp_auto_clean`: Should the temp directory be deleted after ESBMC-AI ends?
* `loading_hints`: Display nice loading animations while waiting.

#### Integer
* `consecutive_prompt_delay`: Sleep between API calls, this is useful to rate limit calls to servers to prevent overloading them.

#### String
* `temp_file_dir`: Which directory should ESBMC-AI put temporary files inside? 

### AI Custom

#### Object

#### Array

#### Boolean

#### Integer

#### String

### Chat Modes

Chat modes config describes the system messages, and initial prompts that are going to be used in different modes and scenarios during ESBMC-AI execution. The following describes the Chat Modes JSON structure in the config:

#### Object

#### Array

#### Boolean

#### Integer

#### String

## Template Values

Template values are used in the config to specify locations where data should be placed. The following values are accepted:

**TBD**

## Dynamic Prompts

Cite paper

### Available Scenarios

**TBD**