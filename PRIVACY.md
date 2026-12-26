# Privacy

Glasir runs on your machine and keeps what it reads there.

- **No data is collected.** Glasir has no telemetry, no analytics, no account
  and no update check. Its maintainers receive nothing from an installation.
- **No network connections of its own.** It opens no outbound connection. The
  only network sockets are the ones you ask it to listen on with `--http`.
- **What it reads.** The files of the repository you point it at, within the
  scope `.gitignore` and `.glasirignore` leave, and that repository's git
  history: commit hashes, dates and messages.
- **What it stores.** The graph built from those files, in `.glasir-graph`
  inside the repository, and on Unix a socket and a log under
  `~/.local/state/glasir/`. Deleting these files removes everything Glasir
  keeps. Nothing is retained elsewhere.
- **Who sees the answers.** A tool answer goes to the client that asked: the
  coding assistant you connected. What that assistant does with it, including
  sending it to a model provider, is governed by that assistant's own terms.

Glasir is not directed at children and processes no data about its users.

Questions: open an issue at <https://github.com/Attackwave/glasir/issues>.
Security reports: see [SECURITY.md](SECURITY.md).
