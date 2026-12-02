# Security

## Reporting a vulnerability

Please report it privately through
[GitHub's security advisories](https://github.com/localixai/agent-plugins-extended/security/advisories/new),
never in a public issue. Say what an attacker can do and how to reproduce it: for a specification,
which passage a conforming client would follow into an unsafe behaviour, or which plugin a schema
accepts that it should refuse. You will get an answer within a week; a fix goes out with credit to
you, unless you prefer otherwise.

Only the latest version is supported.

## What it can reach

Agent Plugins Extended is a specification: Markdown text and JSON Schemas. Nothing in it runs on a
person's machine, and it ships no library.

- The tools in `extend/tools` run only in a checkout, by hand. They read this repository, and
  the ones that mine a Claude Code release (`docs:pull`, `types:pull`, `corpus:fetch`) download
  that release's documentation, types and public plugins into `extend/.cache/`.
- A client that implements the text takes on its security considerations, trust and permission
  chapters (`extend/spec/1.1.0/13-trust.md`, `13-permissions.md`); a flaw in them is in scope for
  a report.
