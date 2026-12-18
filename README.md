# Cambridge Dictionary CLI

Look up English words and phrases in the [Cambridge English Dictionary](https://dictionary.cambridge.org/dictionary/english/) from your terminal. The script fetches each lookup on demand and displays definitions, pronunciations, and examples. It does not save dictionary entries locally.

## Setup on macOS or Linux

From this repository, run the following with Python 3 installed.

```sh
python3 -m venv ~/.venvs/cambridge
~/.venvs/cambridge/bin/python -m pip install beautifulsoup4
~/.venvs/cambridge/bin/python ./cambridge "take off"
```

In an interactive terminal with `less` installed, use the arrow keys or Space to scroll, `/` to search, and `q` to quit. Add `--examples 0` to show definitions without example sentences.
