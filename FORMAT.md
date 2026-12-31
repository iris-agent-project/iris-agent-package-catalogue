# The list's format

This page describes the format of `list.json`, the project's copy of each listing, and the rules the list's check holds. It's written for whoever moves an entry, and for whoever writes a reader of the list.

A developer publishes by pushing to the repository a package is kept in. The push reaches the catalogue only when the project moves the package's entry to the pushed commit.

## An entry's fields

`list.json` is strict JSON in this form: `{"format": 1, "packages": [...]}`. Each item of `packages` is an entry. An entry has the following four fields, each a string, and no other:

| Field | Value |
|---|---|
| `repository` | The address of the repository the package is kept in: an `https` address in lowercase, without `.git` at its end. The check also takes a repository's full path on your own computer, so that you can check a list against a copy. |
| `folder` | The package's folder in that repository, or the empty string when the package is the repository's top. |
| `commit` | The commit the entry is pegged to: 40 lowercase hex digits. |
| `digest` | The package's digest at that commit: `sha256:` and 64 lowercase hex digits. The SDK's validator gives it. |

## The project's copy of each listing

Beside the list, the folder `listings/` holds the project's copy of each entry's listing, so that an instance can show the catalogue without contacting any package's repository. A copy is two files, each named by the 64 hex digits of the entry's digest:

| File | Content |
|---|---|
| `<digest>.json` | The package's manifest, `manifest.json`, byte for byte as it is at the entry's commit. |
| `<digest>.manifest` | The package's digest manifest: the line `manifest-digest 1`, then one line for each file of the package, its SHA-256, two spaces and its path, sorted by path. |

An instance holds a copy to its entry before it shows it: the SHA-256 of the digest manifest must be the entry's digest, and the digest manifest's line for `manifest.json` must be the SHA-256 of `manifest.json`. A copy that isn't its entry's isn't shown. The check doesn't hold the copies.

## The rules the check holds

`check.py` is the list's check. Run it on every change to the list. The check stops at the first rule a list breaks, in the order of the following table. It prints one line, which starts with the rule's code and names the entry of the list, counted from 1.

| Code | What the check refuses |
|---|---|
| `bad-list` | A list that isn't strict JSON in the form this page gives. A name given twice is one way to break it. |
| `bad-entry` | An entry whose repository, folder, commit or digest isn't in its form. |
| `address-twice` | Two entries with one address. An address is the repository and the folder together. |
| `holds-a-package` | A file named `manifest.json` anywhere in the list's own repository. |
| `not-found` | An entry whose repository doesn't hold its commit, or whose commit doesn't hold its folder. |
| `refused` | An entry whose package the SDK's validator refuses. The printed line gives the validator's code. |
| `digest-differs` | An entry whose digest isn't the digest of its package at its commit. |
| `id-twice` | Two entries whose packages have one id. |
| `another-package` | An entry moved to a commit where the package's id or type isn't the one the old list has at that address. |
| `not-higher` | An entry moved to a commit where the package's version isn't higher than the old list's. An equal version is refused, and so is a lower one. The check compares a version's three numbers as numbers. |

The last two rules compare the list with the list as it was, so the check holds them only when you give it the old list.

The check reads a package as its folder at the entry's commit: every file the commit holds, by path and content. It checks nothing out, and it reads none of your git settings.

Only the project's own packages may carry a compiled library. The check takes a package as the project's when its entry names the project's packages repository by its `https` address, as an instance does. From any other address, or from a copy on your own computer, a package with a library is `refused`.

## Run the check

The check needs Python 3.14, git and the My Agent SDK, from which it imports the validator and the digest. It reads each entry's repository over HTTPS with no credential, so an entry whose repository is private is refused `not-found`.

To check the list, run this command from the repository's top:

```sh
python3.14 check.py list.json --holds .
```

The output is `ok` when the list breaks no rule, and the command ends with 0. On a refusal it ends with 1.

To check a change to the list before you commit it, also give the check the committed list:

```sh
git show HEAD:list.json > /tmp/list-as-it-was.json
python3.14 check.py list.json --old /tmp/list-as-it-was.json --holds .
```
