# LogLens - find all your log problems fast

LogLens is a really simple program that tells you what's happening in your logs. It is intended for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens before. For step-by-step help, see [docs/INSTALL.md](docs/INSTALL.md). It finds problems in your files, so you can use it to make decisions about your system. Your data is always 100% secure.

## Prerequisites

You need Python 3.10 or newer. Most computers already have it. To check which version you have, run `python --version` (or `python3 --version`) in a terminal. It works on Windows, Mac, and Linux. Other than that, there is not much to know.

## Get started

First, get the project files from GitHub. You do not need to install anything with `pip`. From the repository root, run the script with `python loglens.py`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software reads your log without modifying it, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened. LogLens requires a header row with columns named exactly `timestamp`, `level`, and `message`, and the accepted `level` values are `INFO`, `WARN`, and `ERROR` (uppercase). A small example is included at [`data/sample_logs.csv`](data/sample_logs.csv).

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
