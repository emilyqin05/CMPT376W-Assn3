# How to install LogLens and use it

These instructions are for everyone. They should work the same way on every machine, so read through them and do what they say.

> **Note:** Commands in this guide use `python`. On some computers, the Python launcher is `python3` or `py` instead.

## Things you need

* Python 3.10 or newer.
* A file containing logs from your computer or a work system.

LogLens runs without a network connection and does not upload your data.

## Getting the program

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. Make sure you are in the right place in the terminal, because you will need that later. You do not need to install anything with `pip`. From the repository root, run the script with `python loglens.py`.

Then move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs columns named exactly `timestamp`, `level`, and `message`. If any of these columns is missing, the tool will fail. Running it is easy:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

For your own files, type:

```bash
python loglens.py --file path/to/your-log.csv --level ERROR
```

Replace `path/to/your-log.csv` with the path to your CSV file, and replace `ERROR` with the level you want to count: `INFO`, `WARN`, or `ERROR` (uppercase). This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see `loglens.py: error: File not found: ...`, the path after `--file` is wrong. Check the spelling of the path and run the command again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. **Note that GitHub issues are public, so anyone can see what you post or attach.** Please do not waste the maintainers' time with problems caused by skipped steps.
