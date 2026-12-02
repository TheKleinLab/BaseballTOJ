# BaseballTOJ

BaseballTOJ is an experiment program for a study ([Redden, d'Entremont, & Klein, 2017a](http://dx.doi.org/10.1037/cep0000118)) that explored whether endogenous (i.e. self-directed) spatial attention to either the base or glove in baseball can affect people's jugdements of whether a runner is "safe" or "out". 

![baseball_probetrial](baseball_toj.jpg)

On most trials of this experiment, participants are asked to judge whether the runner in the video clip was "safe" or "out" (using the 's' and 'o' keys on the keyboard, respectively). On the rest of the trials, a colour dot will appear at either the glove or base location, and participants are asked to indicate what colour they saw on a colour wheel. For half the blocks, participants are informed that the colour dot will appear more often at the glove than the base, and are told the opposite on the other half of blocks.

**NOTE**: This experiment program has been modified from the version used in [Redden et al., 2017a](http://dx.doi.org/10.1037/cep0000118)). It has been updated to run properly with modern versions of KLibs, take up significantly less disk space, and ask participants for their gender instead of their sex during demographics collection. If you intend to replicate this experiment, we highly recommend you use this branch to do so. However, you can still examine the original code in the [master](https://github.com/TheKleinLab/BaseballTOJ/tree/master) branch. Additionally, if you want to experience the experiment as close to as it was originally, with the minimum amount of changes required to run in modern KLibs, you can check out the [updated](https://github.com/TheKleinLab/BaseballTOJ/tree/updated) branch here.

## Requirements

BaseballTOJ is programmed in Python 2.7 (3.x compatible) using the [KLibs framework](https://github.com/a-hurst/klibs). It has been developed and tested on macOS, but should also work on modern Windows and Linux systems.

## Getting Started

### Installation

To install the task, simply download or clone a copy of the code to your computer. The easiest way is to [download the code as a zip file](https://github.com/TheKleinLab/BaseballTOJ/archive/refs/heads/rewrite.zip) and then extract it to a memorable location.

### Running the Experiment

The best way to run the task is using the [uv](https://docs.astral.sh/uv/) tool, which will automatically create a self-contained Python environment for the task and install all its dependencies. If you do not have uv installed already, you can do so by running the following in a terminal:

```
python -m pip install uv
```

Once installed, simply navigate to the BaseballTOJ folder (the one you downloaded) in a terminal window and run the following line, replacing `[screensize]` with the diagonal size of your computer screen in inches (e.g. `24` for a 24-inch iMac):

```
uv run klibs run [screensize]
```

This should create a new environment for the task, install all its dependencies, and launch it. The first time you run the task, you will be prompted to create a database and some folders. Simply respond with 'c' and hit Enter both times and the task should open! Once you see the 'klibs' splash screen, press any key to begin the task.

By default, the task collects demographics information immediately after launch. If you just want to test the program out for yourself and skip demographics, you can add the `-d` flag to the end of the command to launch the experiment in development mode (e.g. `uv run klibs run 21.5 -d`)

#### Optional Settings

The experiment program allows you to specify which probe location (glove or base) attention should be biased towards first.

To choose which bias to use first for a given participant, launch the experiment with the `--condition` or `-c` flag, followed by either `glove-first` or `base-first`. For example, if you wanted to run the task with attention biased to the base first on a computer with a 19-inch monitor, you would run 

```
uv run klibs run 19 --condition base-first
```

If no condition is manually specified, the experiment program defaults to biasing attention to the glove first.


### Exporting Data

To export data from BaseballTOJ, simply run 

```
uv run klibs export -join surveys
```

while in the BaseballTOJ directory. This will export the trial data for each participant into individual tab-separated text files in the project's `ExpAssets/Data` subfolder.
