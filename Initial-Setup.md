# Introduction

It is recommended reading the [README.md](https://github.com/Yiannis128/esbmc-ai/blob/master/README.md) which contains _quick_ instructions to easily get started.

ESBMC-AI can be used by downloading the source code and setting the configuration files as shown [below](https://github.com/Yiannis128/esbmc-ai/wiki/Initial-Setup#setup-source-code). In the future, there will be a PyPi package available. There is a more detailed configuration guide available in the [Configuration](https://github.com/Yiannis128/esbmc-ai/wiki/Configuration) and [AI-Models](https://github.com/Yiannis128/esbmc-ai/wiki/AI-Models) wiki pages.

# Setup Source Code

The following steps detail how to set up ESBMC-AI from the source code. After going into the project root folder, the following steps should be followed:

1. Install required Python modules: `pip3 install -dr requirements.txt`. Alternatively, use `pipenv shell` to go into a virtual environment and run `pipenv lock -d` to install dependencies from the Pipfile.
2. ESBMC-AI does not come with the original ESBMC software. In order to use ESBMC-AI you must download ESBMC. Download the [ESBMC](http://esbmc.org/) executable or build from [source](https://github.com/esbmc/esbmc).
3. Once the ESBMC software is downloaded, open the `config.json` file, and edit the `esbmc_path` field to specify the location of ESBMC, it's recommended for development purposes to either install it globally or have it in the project root folder.
4. Create a `.env` file using the provided `.env.example` as a template. **Make sure to insert your OpenAI API and Hugging Face key inside the `.env` file you just created!**
5. Further, adjust `.env` settings as required.
6. Further, adjust the `config.json` file as required. Be careful when editing AI model messages, as incorrect messages can break the flow of the program, or introduce incorrect results. In general, it's recommended to leave those options alone.
7. You can now run ESBMC-AI. See usage instructions below.

# Setup PyPi

Coming soon!

# Usage