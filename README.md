# Radar Europa plugin

A Claude Code plugin for EU and Portuguese public procurement: an MCP server of procurement data plus seven workflow skills for finding, assessing and bidding on opportunities.

## Install

This repository is a plugin marketplace named `radar-europa`, holding one plugin, also named `radar-europa`. In Claude Code:

```
/plugin marketplace add <this repository: its GitHub owner/name, or a local path to it>
/plugin install radar-europa@radar-europa
```

## Try it without installing

From the repository root, start Claude Code with the plugin loaded for that session only:

```
claude --plugin-dir ./plugins/radar-europa
```

## MCP server

`https://connect.radareuropa.com/plugin/mcp` (streamable HTTP). Every call needs a sign-in: the first time the plugin's tools are used, Claude opens the Radar Europa sign-in page. Tool calls are charged to the signed-in account's credits.

## Skills

The seven skills are JD's B5 skill set (`experiments/mcp-translation/persona-evaluation/B5/frozen/skills/`), copied unchanged, with the shared rules every skill reads first copied into each skill's folder as `contract.md` (claude.ai lets a skill read only its own folder, so the seven copies must stay identical). See `plugins/radar-europa/README.md` for what each skill does.

## Checking a change

```
claude plugin validate --strict .
claude plugin validate --strict ./plugins/radar-europa
claude --plugin-dir ./plugins/radar-europa plugin details radar-europa
```

The first two check the marketplace and the plugin manifests. The third lists the skills and the MCP server the plugin loads, with their token cost.
