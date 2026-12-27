# Contributing to this site

Click the pencil icon at the top of any page, change the text on GitHub and open a pull request. That is all for a small fix.

## Run the site locally

You need Python 3.9 or newer:

```bash
git clone https://github.com/logchange/logchange.github.io.git
cd logchange.github.io
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>. Changes show up after saving a file.

Before you open a pull request run the same check as CI. It fails on broken links between pages:

```bash
mkdocs build --strict
```

## Where to put things

- **Overview** of a tool: what problem it solves, with an example
- **Getting Started**: the shortest way to the first result
- **Usage**: solutions for specific needs
- **Reference**: all options, without explanations
- **FAQ**: questions people really asked, and errors with solutions

Run the commands and examples you add. After merging to `main` the site is published at [logchange.dev](https://logchange.dev/).

Do you want to change a tool, not its documentation? Go to [its repository](about.md).
