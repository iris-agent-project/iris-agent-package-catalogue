# My Agent's package catalogue

This repository holds The My Agent Project's catalogue: the list of extension packages that every instance of My Agent offers. My Agent is a self-hosted platform for a personal AI agent, and an instance is one installed copy of it.

The list is [`list.json`](list.json). It holds no package. Each entry names where a package is kept, a GitHub repository and a folder in it, and pegs it to one commit and the package's digest. An instance installs that folder at that commit, and only when its digest is the line's.

The My Agent Project writes this repository. A trust agent may later move entries too. Whoever moves an entry can't change a package, because packages are kept in other repositories. The project's own packages are kept in [iris-agent-official-packages](https://github.com/iris-agent-project/iris-agent-official-packages).

## What's here

| Path | What it is |
|---|---|
| [`list.json`](list.json) | The list |
| [`listings/`](listings) | The project's copy of each entry's listing, so that an instance can show the catalogue without contacting a package's repository |
| [`FORMAT.md`](FORMAT.md) | The list's format, the listings' format and the rules the check holds |
| [`check.py`](check.py) | The list's check |
| [`tools/retired-names/`](tools/retired-names/README.md) | A synced copy of the rebrand's guard: see [below](#the-retired-names-guard) |

To move an entry, change `list.json` and its listing's copy, and run the check before you commit, as [`FORMAT.md`](FORMAT.md#run-the-check) says. An entry moves only to a higher version.

## The retired-names guard

[`tools/retired-names/`](tools/retired-names/README.md) is a synced copy of the rebrand's guard, which keeps retired names from coming back. Its one source is the organization's `.github` repository. That repository is private until the repositories open, and a public repository can't use a private repository's action, so this one runs the copy instead, in [its workflow](.github/workflows/checks.yml). The copy's `FROM` file names the `.github` commit it came from. Don't edit the copy: change `.github`, then sync. Once `.github` is public, the workflow uses its action and the copy goes.

## Licence

This repository is licensed under the [Apache License 2.0](LICENSE).
