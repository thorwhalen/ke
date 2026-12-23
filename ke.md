> built 2026-12-23 19:24 UTC from b461c2f (main) · ke 0.1.1. Details: build_info.json

# index.html.md

# ke

**Reserved for a future *knowledge-extraction* package.** Not yet implemented.

## Looking for knowledge *evaluation*?

That’s [`ek`](https://github.com/thorwhalen/ek) — a framework for evaluating
the outputs of information-extraction systems (OCR, agents, and more). This
repo used to hold a first draft of that work; it continued under the name
`ek` (read as “evaluation of knowledge”) and has grown well past what lived
here. See [issue #12](https://github.com/thorwhalen/ke/issues/12) for the
full history.

```bash
pip install ek
```

## What’s here now

Nothing installable yet. `ke` (*knowledge extraction* — the inverse problem:
producing structured knowledge from raw sources) is the name this repo is
reserved for. When that work starts, see
[AGENTS.md]() for the intended shape.

`pip install ke` currently installs an older, unrelated package by the same
author under a different account (a small file-access utility, last released
2025-06-17, no longer in use). That release is not superseded by anything in
this repo yet — publishing from here is disabled
(`[tool.wads.ci.publish] enabled = false`) until there is knowledge-extraction
code worth shipping.


# api.html.md

# API reference

| [`ke`](_autosummary/ke.html.md#module-ke)   | `ke` -- reserved for a future knowledge-*extraction* package.   |
|-----------------------------------------------------------------|-----------------------------------------------------------------|


# _autosummary/ke.html.md

# ke

`ke` – reserved for a future knowledge-*extraction* package.

This repository used to hold a first draft of knowledge-*evaluation* tooling.
That work continued under the name [ek](https://github.com/thorwhalen/ek)
(read as “evaluation of knowledge”) and has since grown well past what lived
here – see `ek`’s own documentation for evaluating information-extraction
outputs (OCR, agents, and more).

`ke` itself is kept empty and reserved for knowledge *extraction* (the
inverse problem: producing structured knowledge from raw sources), which is
not yet implemented. See
[issue #12](https://github.com/thorwhalen/ke/issues/12) for the history of
this reset and [AGENTS.md](../AGENTS.md) for what a future build here
should look like.


# ai-agents.html.md

# For AI agents

`ke` ships artifacts for coding agents alongside its code. This page lists
them, says where each lives in the repository, and points at the
machine-readable copies of this documentation.

## Instruction files

Files agents read before working in this repository.

- [`.claude/CLAUDE.md`](https://github.com/thorwhalen/ke/tree/HEAD/.claude/CLAUDE.md): read by Claude Code
- [`AGENTS.md`](https://github.com/thorwhalen/ke/tree/HEAD/AGENTS.md): read by Codex, Copilot, Cursor and other agents

## Machine-readable documentation

This site publishes the same documentation in forms that fit an agent’s context window:

- [`llms.txt`](https://thorwhalen.github.io/ke/llms.txt): an index of every page with a one-line description ([llms.txt](https://llmstxt.org) format)
- [`ke.md`](https://thorwhalen.github.io/ke/ke.md): the whole documentation as one Markdown file
- `<page>.html.md`: a rendered Markdown twin of every page, advertised from each page’s `<head>` with `<link rel="alternate" type="text/markdown">`
- [`objects.inv`](https://thorwhalen.github.io/ke/objects.inv): the Sphinx inventory: a symbol-to-URL index (`sphobjinv convert plain objects.inv -`)


# about-this-build.html.md

# About this build

This documentation was built on **2026-12-23 19:24 UTC** from commit b461c2f on branch main, for **ke 0.1.1** (from pyproject.toml).

#### NOTE
Nothing suggests a mismatch: the tree was clean at the commit above, and the documented version is the one on PyPI.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | b461c2fef5594cfa0287312393c624514289ad35 |
| Branch              | main                                     |
| Tags at this commit | none                                     |
| Working tree        | clean                                    |
| Remote              | https://github.com/thorwhalen/ke         |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | thorwhalen/ke                                                                 |
| Run          | 51418064910                                                                   |
| Ref          | refs/heads/main                                                               |
| Event commit | b461c2fef5594cfa0287312393c624514289ad35 (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                           |
|---------------|---------------------------|
| theme         | auto (Sphinx theme furo)  |
| accent        | #3b51a0                   |
| api_generator | autosummary               |
| ignore        | tests/, scrap/, examples/ |
| agent_outputs | true                      |
| aggregates    | md                        |
| ai_artifacts  | true                      |

## Package on PyPI

Latest release: 0.1.1, the same as the documented version.

## Reproduce

```bash
git clone https://github.com/thorwhalen/ke && cd ke
git checkout b461c2fef5594cfa0287312393c624514289ad35
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).


