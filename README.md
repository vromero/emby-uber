# emby-uber

Uber repository for the **emby-utils** project family. This repo aggregates the following packages as git submodules for convenient co-development:

| Submodule | Package | Description |
|-----------|---------|-------------|
| `emby-utils-client` | `@emby-utils/client` | Typed HTTP client for the Emby REST API (447 operations) |
| `emby-utils-cli` | `@emby-utils/cli` | Semantic CLI for the Emby REST API (built on the client) |
| `emby-utils-mcp` | `@emby-utils/server` | MCP server exposing Emby operations to LLM tooling |

## Getting started

Clone with submodules:

```sh
git clone --recurse-submodules https://github.com/vromero/emby-uber.git
```

If you already cloned without `--recurse-submodules`:

```sh
git submodule update --init --recursive
```

## Working with submodules

Each submodule tracks the `main` branch of its respective repository. To pull the latest changes across all submodules:

```sh
git submodule update --remote --merge
```

To work inside a submodule, `cd` into it and use git normally — commits there belong to that submodule's repo.

## Dependency graph

```
emby-utils-cli ──depends-on──> emby-utils-client
emby-utils-mcp ──depends-on──> emby-utils-client
```

## License

Each submodule carries its own license (MIT).
