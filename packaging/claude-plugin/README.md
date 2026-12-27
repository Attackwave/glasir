# Glasir

A queryable graph of the code in the current repository, served to the
assistant over MCP: definitions, calls, imports, HTTP routes, tests and git
history, answered by fifteen tools such as `query_graph`, `impact`,
`find_callers` and `affected_tests`.

## Requirements

The plugin holds no program of its own. It starts the `glasir` binary, which
must be installed and on your `PATH` first:

```sh
brew install attackwave/glasir/glasir                      # macOS, Linux
scoop bucket add glasir https://github.com/Attackwave/scoop-glasir
scoop install glasir                                       # Windows
```

Archives for every platform, with checksums and build provenance, are on the
[releases page](https://github.com/Attackwave/glasir/releases).

Then add the plugin:

```text
/plugin install glasir --marketplace Attackwave/glasir
```

## What it runs

- An MCP server, `glasir serve <project directory> --watch --plugin`, over
  stdio. It indexes the git repository a session starts in and keeps the graph
  current while files change. Outside a git repository it starts nothing.
- A `SessionStart` hook, `glasir hook --plugin`, which tells the assistant that
  the graph is available. It prints text and changes nothing.

## What it reads and writes

It reads the files of the repository, within the scope `.gitignore` and
`.glasirignore` leave, and the repository's git history. It writes the stored
graph into the repository and adds the names of its generated files to
`.git/info/exclude`, so no tracked file changes. On Unix it keeps the socket,
log and status file of the running server under `~/.local/state/glasir/`.

It makes no network connections: no telemetry, no model API, no update check.
Nothing it reads leaves the machine. See the
[privacy statement](https://github.com/Attackwave/glasir/blob/main/PRIVACY.md)
and [SECURITY.md](https://github.com/Attackwave/glasir/blob/main/SECURITY.md).

Use the plugin or `glasir install` in a tree, not both: each brings its own
copy of the server.

## Documentation and support

- [Documentation](https://github.com/Attackwave/glasir#readme)
- [Issues](https://github.com/Attackwave/glasir/issues)

Licensed under Apache-2.0.
