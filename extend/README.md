<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <img src="assets/logo-light.svg" width="72" height="72" alt="Agent Plugins Extended">
  </picture>
</p>

<h1 align="center">Agent Plugins Extended</h1>

<p align="center">
  <strong>The Agent Plugins specification, grown to the whole Claude Code plugin contract</strong>
</p>

<p align="center">
  A specification for Claude Code 2.1.330 with JSON Schemas for the plugin files, a conformance
  ledger and the tools that check them.
</p>

<p align="center">
  <a href="../LICENSE.md"><img src="https://img.shields.io/badge/license-CC%20BY%204.0%20%C2%B7%20Apache%202.0-black" alt="CC BY 4.0 and Apache 2.0 licenses"></a>
  <a href="https://buymeacoffee.com/localix"><img src="https://img.shields.io/badge/Buy%20us%20a%20coffee-black?logo=buymeacoffee&logoColor=white" alt="Buy us a coffee"></a>
</p>

<p align="center">
  <a href="spec/1.1.0/README.md">Specification</a> ·
  <a href="schemas/1.1.0/claude-code/README.md">Schemas</a> ·
  <a href="conformance/README.md">Conformance</a> ·
  <a href="tools/README.md">Tools</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

Everything of Agent Plugins Extended lives in this folder: the [Agent Plugins Specification](../README.md)
grown to the whole Claude Code 2.1.330 plugin contract. What it is, who it is for and how
compatibility is measured is on the [front page](../.github/README.md); this file is the map of the
folder.

| Path | What it is |
| --- | --- |
| [`spec/1.1.0/`](spec/1.1.0/README.md) | The specification, `1.1.0+claude-code.2.1.330`, working draft: 18 chapters, and how to read them |
| [`spec/judgments.md`](spec/judgments.md) | Where the Claude Code documentation is silent and the specification decides: 470 judgments, indexed by chapter (generated) |
| [`schemas/1.1.0/claude-code/`](schemas/1.1.0/claude-code/README.md) | JSON Schema 2020-12 for the twelve kinds of Claude Code plugin file |
| [`conformance/`](conformance/README.md) | The requirements snapshot, the verification ledgers and the generated reports |
| [`tools/`](tools/README.md) | The checks and generators, and `sync` for merging upstream |
| [`AGENTS.md`](AGENTS.md) | The rules every change follows (U, E, C, W) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How a change is made |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed, release by release |

## Where things stand

From the generated reports, not from reading:

| Report | Result |
| --- | --- |
| [`REPORT.md`](conformance/REPORT.md) | 2,797 of 2,803 requirements stated (99.8%), 6 deviations (E4a), none missing |
| [`VERIFIED.md`](conformance/VERIFIED.md) | 2,689 of 2,803 requirements read against their documentation section, all by passes of the 2.1.321 documentation; no pass has read 2.1.330's yet |
| [`CORPUS.md`](conformance/CORPUS.md) | 2,489 real plugins, 25,347 files, 0 false rejects against Claude Code 2.1.330's verdicts |

## How it relates to the core

The core (`spec/`, `schemas/`) is upstream's and is never edited here (U1): everything of ours is
in `extend/`, plus the root `CLAUDE.md` and `.github/README.md`, so merging upstream never
conflicts. The core is the portable floor; this specification adds the Claude Code form of a plugin
beside it (`.claude-plugin/plugin.json`, its components and the host contract around them), says how
a client tells the two forms apart (§1.3 of the specification), and maps one onto the other (§18).

## Working on it

```sh
cd extend/tools
bun install
bun run check      # what must pass before a change is done
bun run corpus     # after a schema change: conformance/CORPUS.md
./sync --dry-run   # what merging upstream would bring
```

Every script is in [`tools/README.md`](tools/README.md).

## Support

Agent Plugins Extended is free and made by a small lab without investors. If it saves you time, you can [buy us a coffee](https://buymeacoffee.com/localix).

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md): the rules every change follows.

## License

As the core: the specification text is CC BY 4.0, schemas and tools Apache 2.0
([LICENSE.md](../LICENSE.md)). It is derived from the Agent Plugins Specification and extends it.
Claude and Claude Code are trademarks of Anthropic, PBC; this project is independent of Anthropic.
