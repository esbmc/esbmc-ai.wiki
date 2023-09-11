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

ESBMC-AI can be invoked from the command-line, it only requires providing a `filename` to a source code file. Arguments provided are position dependent to the `filename` argument. Arguments before the `filename` will be handled by ESBMC-AI, while arguments after will be used by the backend ESBMC. The diagram below visualizes the layout:

![Visualization of the layout](<assets/images/Command line guide.png>)

## Basic Execution

ESBMC-AI can be used to scan a file with default parameters like this:

```bash
./esbmc_ai.py /path/to/source_code.c
```

The execution of the program can be configured from the `config.json`.

## ESBMC-AI Parameters

As mentioned above, any parameters before the filename will be processed and consumed by ESBMC-AI. So in this case `-v` will be consumed by ESBMC-AI, and ESBMC will not get any
arguments.

```bash
./esbmc_ai.py -v /path/to/source_code.c
```

## ESBMC Parameters

Any parameters after the filename will be invoked by the backend ESBMC, they will have no effect on ESBMC-AI.

```bash
./esbmc_ai.py /path/to/source_code.c --nan-check
```

## View Help

Basic help menu can be accessed with the `-h` or `--help` parameter.

```bash
./esbmc_ai.py -h
```

### In-Chat Commands Help

Type the following command when inside the chat to view the in-chat commands:

```
/help
```

Alternatively, they can be viewed by executing the following command from the command-line:

```bash
./esbmc-ai.py -c help
```

## ESBMC Useful Arguments

Below are some very useful arguments that can be passed to ESBMC, they have been taken from ESBMC's help command:

```
Property checking:
  --compact-trace                  add trace information to output
  --no-assertions                  ignore assertions
  --no-bounds-check                do not do array bounds check
  --no-div-by-zero-check           do not do division by zero check
  --no-pointer-check               do not do pointer check
  --no-align-check                 do not check pointer alignment
  --no-pointer-relation-check      do not check pointer relations
  --no-unlimited-scanf-check       do not do overflow check for scanf/fscanf
                                   with unlimited character width.
  --nan-check                      check floating-point for NaN
  --memory-leak-check              enable memory leak check
  --overflow-check                 enable arithmetic over- and underflow check
  --ub-shift-check                 enable undefined behaviour check on shift
                                   operations
  --struct-fields-check            enable over-sized read checks for struct
                                   fields
  --deadlock-check                 enable global and local deadlock check with
                                   mutex
  --data-races-check               enable data races check
  --lock-order-check               enable for lock acquisition ordering check
  --atomicity-check                enable atomicity check at visible
                                   assignments
  --stack-limit bits (=-1)         check if stack limit is respected
  --error-label label              check if label is unreachable
  --force-malloc-success           do not check for malloc/new failure
```
