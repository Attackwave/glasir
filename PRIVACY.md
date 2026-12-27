# Privacy

Glasir runs on your machine and keeps what it reads there.

- **No data is collected.** Glasir has no telemetry, no analytics, no account
  and no update check. Its maintainers receive nothing from an installation.
- **No network connections of its own.** It opens no outbound connection. It
  listens only where you ask it to: `serve --http` and `view`, both on the
  loopback address unless you name another.
- **What it reads.** The files of the repository you point it at, within the
  scope `.gitignore` and `.glasirignore` leave, and that repository's git
  history: commit hashes, dates and messages.
- **What it stores, and where.** Everything stays on the machine:
  - in the repository: the graph built from its files (`.glasir-graph`), and
    the positions of the map once `view` ran (`.glasir-layout-*`);
  - in the repository of a server that issues access tokens: the SHA-256
    hashes of those tokens (`.glasir-tokens`) and the access log
    (`.glasir-audit.jsonl`), which records who called which tool, when, and how
    much came back;
  - on Unix under `~/.local/state/glasir/`: the sockets, logs and status files
    of running servers;
  - in the temporary directory: `glasir-refresh.log`, written by the git hooks
    `install` adds;
  - `install` also writes its registration into the configuration files of the
    coding assistants it finds; `uninstall` removes the registration and the
    hooks.

  Deleting these files removes what Glasir keeps.
- **Who sees the answers.** A tool answer goes to the client that asked: the
  coding assistant you connected. What that assistant does with it, including
  sending it to a model provider, is governed by that assistant's own terms.

Glasir is not directed at children and processes no data about its users.

Questions: open an issue at <https://github.com/Attackwave/glasir/issues>.
Security reports: see [SECURITY.md](SECURITY.md).
