# Glasir

[![ci](https://github.com/Attackwave/glasir/actions/workflows/ci.yml/badge.svg)](https://github.com/Attackwave/glasir/actions/workflows/ci.yml)
[![codeql](https://github.com/Attackwave/glasir/actions/workflows/codeql.yml/badge.svg)](https://github.com/Attackwave/glasir/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Attackwave/glasir/badge)](https://scorecard.dev/viewer/?uri=github.com/Attackwave/glasir)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16445/badge)](https://www.bestpractices.dev/projects/16445)

**Deterministic code intelligence for repositories.** Glasir builds a local,
queryable graph of definitions, references, dependencies, and change impact,
then serves bounded evidence over [MCP](https://modelcontextprotocol.io).
It gives engineering tools structural answers instead of an unfiltered file
dump: what calls this, what breaks if it changes, and how two symbols connect.

*Glasir is the tree with golden leaves that stands before Valhalla, "the fairest
among gods and men" — a tree whose every branch is visible from the ground.*

One Rust binary. No Python, no Node, no database, no GPU, and **no model
anywhere in the index or query path** — the same tree and the same question
always produce the same answer.

> Production deployments pair the Core with Glasir Control for tenant policy,
> mTLS boundaries, audited administration, cross-repository review, and
> provider pull-request checks.

## Quickstart

Install with the package manager you already use:

```sh
brew install attackwave/glasir/glasir                      # macOS, Linux
scoop bucket add glasir https://github.com/Attackwave/scoop-glasir
scoop install glasir                                       # Windows
```

Or download the archive for your platform from
[Releases](https://github.com/Attackwave/glasir/releases), check it against
the `.sha256` beside it or its build provenance (`gh attestation verify
<archive> --repo Attackwave/glasir`, or offline with `--bundle` and the
release's `.intoto.jsonl`), and put `glasir` on your `PATH`:

| Platform | Archive |
|---|---|
| Linux x86_64 | `glasir-<version>-linux-x86_64.tar.gz` |
| Linux ARM64 | `glasir-<version>-linux-arm64.tar.gz` |
| macOS Apple Silicon | `glasir-<version>-macos-arm64.tar.gz` |
| macOS Intel | `glasir-<version>-macos-x86_64.tar.gz` |
| Windows x86_64 | `glasir-<version>-windows-x86_64.zip` |

The Linux binaries are statically linked and run on any distribution,
including Alpine and older enterprise releases. A binary downloaded by hand on
macOS is not yet notarized, so macOS refuses its first start; clear the flag
once, after checking the checksum: `xattr -d com.apple.quarantine glasir`.
Homebrew installs are not affected.

Clients that read the [MCP registry](https://registry.modelcontextprotocol.io)
list Glasir as `io.github.Attackwave/glasir`; that entry runs the container
image with the repository mounted read-only.

Then, in the repository you want to ask about:

```sh
glasir install .
```

That finds the coding assistants installed on your machine — by their program
on `PATH`, their settings in your home directory, or their files in the
project — and registers Glasir with each, in the project's own configuration:

| Assistant | File |
|---|---|
| Claude Code | `.mcp.json` |
| Codex | `.codex/config.toml` |
| Gemini CLI | `.gemini/settings.json` |
| Qwen Code | `.qwen/settings.json` |
| Antigravity | `.agents/mcp_config.json` |
| Cursor | `.cursor/mcp.json` |
| VS Code (Copilot) | `.vscode/mcp.json` |
| OpenCode | `opencode.json` |

The server it registers runs with `--watch`, so the graph follows your edits
while the assistant runs. It also installs git hooks that keep the graph
current after a pull, checkout or rebase. For Claude Code it adds a
`SessionStart` hook to `.claude/settings.local.json`: in an analysed tree, the
session starts with a note to load the graph tools, because Claude Code defers
MCP tools and an assistant that has not loaded them searches text instead.
`--no-hook` skips both kinds. A registration file it creates holds absolute paths to your machine,
so it is added to `.gitignore`; one your team already tracks is merged into,
never replaced, and nothing in your home directory is touched. With no
assistant detected it writes a neutral `glasir-mcp.json` for any MCP client.
`--platform <name>` picks one explicitly.

Several assistants on one tree share one server. What a client starts is a
small relay to that tree's backend, which it starts when none runs: one graph,
one watcher, whatever number of assistants are open. The backend ends a minute
after the last client closes, and is started again when one returns. After ten
minutes without a request it lets the graph go and stops watching, and the next
request loads it again (`--sleep-after <minutes>`, `0` keeps it). A relay a
client forgets to close costs a few megabytes and no CPU. `glasir servers`
lists what runs; `--stop-replaced` ends a server a client replaced without
closing it. On Windows each client keeps its own server.

Most assistants ask before they start a new server: Claude Code and Qwen Code
want the server approved, Codex and Gemini CLI read project settings only in a
folder you have trusted, and Antigravity asks before its first use of an MCP
tool. `install` prints the step for each one it wrote.

In Claude Code the plugin does the same without a step per repository, once
`glasir` is on your `PATH`:

```text
/plugin marketplace add Attackwave/glasir
/plugin install glasir@glasir
```

It serves whichever git repository a session starts in, and starts nothing
elsewhere. Its generated files go into `.git/info/exclude`, so nothing tracked
changes. Use the plugin or `glasir install` in a tree, not both: each brings
its own copy of the server.

Restart the assistant and ask it something about the code: *"what breaks if I
change `parse_config`?"*, *"how does a request reach the database?"*. The
answers come from `impact`, `query_graph`, `shortest_path` and twelve more tools
listed under [What it serves](#what-it-serves).

```sh
glasir status .             # what is registered, what the graph holds
glasir why "your question"  # what the search saw, when an answer surprises you
glasir view .               # the graph as a map in the browser, one region per subsystem
glasir review               # the uncommitted change as a Markdown review: risk, dependents, tests
glasir export . > graph.json  # the graph as node-link JSON, for another tool
glasir servers              # running servers; --stop-replaced ends those a client replaced
glasir uninstall .          # remove the registration and the hooks
```

### What gets indexed

Everything your `.gitignore` files leave in, at every level of the tree, minus
build output and dependencies (`target`, `node_modules`, dot-directories).
A `.glasirignore` beside them uses the same syntax and wins over them, so it
can both exclude more and bring back what git ignores:

```gitignore
# .glasirignore
!plan.md              # untracked, but worth asking about
!/reference/          # git ignores the whole directory ...
/reference/scans/     # ... of which only this part stays out
```

A tree holding a copy of itself, such as an amalgamated header or a vendored
snapshot, defines each name twice, and calls to an ambiguous name stay unlinked.
`overview` names such directories; exclude the copy here.

As in git, a file inside an ignored directory comes back only once the
directory does (`!/reference/` above). Only ignore files inside the tree
count — not your global excludes file and not `.git/info/exclude` — so the
same commit gives the same graph on every machine, whatever each developer
ignores locally.

Instruction files for coding assistants (`AGENTS.md`, `CLAUDE.md`,
`GEMINI.md` and their `.local.md` variants, `COPILOT.md`, `OPENAI.md`,
`CHATGPT.md`) and `CONTRIBUTING.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md` are
left out by default: they describe how to work on the code in the words a
question is asked in, and outrank the code they describe. A project that wants
one indexed names it in `.glasirignore`, e.g. `!AGENTS.md`. A change to either file
takes effect on the next analysis, and immediately under `--watch`.

Of `.github`, the workflows, local actions and `scripts/` are indexed although
it is a dot-directory: a workflow's jobs are symbols, `needs` connects them,
and `uses: ./…` and the scripts a step runs connect the job to those files,
so `impact` on a script and `review` of a workflow see each other.

## Why a graph

Search finds text. A graph preserves the relationships that make a repository
behave as a system.

For example, answering "what is affected if `authorize` changes?" with search
requires finding candidate files, interpreting each call site, and repeatedly
reconstructing transitive dependencies. `impact` follows stored,
provenance-labelled edges and returns affected symbols grouped by distance.
Likewise, `shortest_path` shows the evidence-backed route between two symbols
instead of asking a caller to infer one from unrelated file excerpts.

| Need | Search and file reading | Glasir |
|---|---|---|
| Find text mentioning a name | Useful | Useful |
| Find direct callers | Manual interpretation required | Direct graph query |
| Assess transitive impact | Reconstruct dependencies repeatedly | Bounded traversal with edge provenance |
| Explain how A reaches B | Infer a path from excerpts | Return a concrete path |

The graph does not claim to translate arbitrary natural language. Search uses
deterministic identifier and text matching; unresolved or ambiguous symbols
remain visible as such rather than being guessed.

## Benchmarking

Glasir ships regression benchmarks, not vendor-comparison claims. They compare
the checked-in corpus with a documented grep-and-read baseline and fail when a
configured recall floor regresses. Results change as the corpus, questions and
implementation change, so this README intentionally does not publish static
percentages or token counts.

```sh
glasir benchmark .
glasir benchmark . --check
python3 bench/scale.py target/release/glasir --check   # 100k vs 1M lines
```

[Benchmark methodology](docs/benchmarking.md) defines the corpus, baseline,
token estimate, limits, and interpretation. It also explains why results from
this repository are not a substitute for an evaluation on a customer's code.

## Performance

Indexing and query latency depend on source shape, parser tier, storage,
hardware, and the requested graph traversal. The `analyse` command reports the
measured cold-index time and graph size for a repository; running it a second
time measures snapshot reuse. Evaluate performance with the exact release,
repository shape, and deployment limits that will be used in production.

Snapshots are stored beside the source tree and validated before reuse. A warm
start maps the stored graph instead of reparsing the full tree, provided the
source and extraction configuration still match.

## What it serves

Fifteen MCP tools, over stdio for a local editor or Streamable HTTP for a remote
agent:

- `overview` — the subsystems of an unfamiliar tree and the way into each;
  in a Rust workspace its crates, and each subsystem named by its crate
- `query_graph` — the subgraph relevant to a question; given a file's path,
  every definition in that file
- `shortest_path` — how one symbol reaches another
- `explain_node` — callers, callees and subsystem of one symbol
- `impact` — what breaks if this changes, grouped by distance
- `cycles` — dependency cycles, compiler-resolved edges only by default
- `get_code_snippet` — the source a symbol names, from the range the parser
  recorded, so nothing has to open the file or guess a line; a Markdown
  section returns that section, not the whole document, and `following: N`
  reads on through the next N definitions. An assembly routine that branches
  or falls into another says where it continues
- `find_callers` — the direct callers of one symbol, as one list, and the
  definitions that use it by name without calling it (a type in a signature,
  a constant read, a base class)
- `detect_changes` — a git diff mapped to the definitions whose lines it
  touches (a document's sections likewise, new files included) and what
  depends on them, with a risk level
  and its reasons: `high` when changed code has callers and no test reaching
  it or a removed or renamed definition is still called (those callers are
  listed), `medium` when it has dependents or when files the history says
  usually change too are left out, `low` otherwise

Three answer what to do *before* a commit, which is when an answer is
cheapest to act on:

- `affected_tests` — the tests that reach a symbol or the uncommitted diff,
  nearest first, a page at a time (`limit`, `offset`), with the files to run
  and, for Rust, the `cargo test` runs that cover them. Recognises the test conventions of
  each language (`tests/`, `spec/`, `__tests__/`, `x_test`, `x.spec`,
  `FooTest`, test attributes such as `#[test]` and `@Test`); a name such as
  `test_x` alone counts only in Python and Ruby, whose runners collect by name
- `co_changes` — the files that change in the same commits as one file, from
  the git history, marking those no edge in the graph connects: the hidden
  coupling — a template, a migration, a client in another language — that
  `impact` cannot see because no code names it
- `check_architecture` — the architecture contract in `glasir-rules.txt`
  (`deny <path> -> <path>`, `no-cycles`) checked against the graph, every
  broken rule with the edges that break it; pass rules ad hoc to test a
  boundary before writing it down. Under `serve --watch` the graph follows
  the working tree, so a change is checked before it is committed
- `find_unused` — definitions nothing in the tree refers to, confirmed against
  every text file rather than the call graph alone, with tests, annotated and
  generated code, overrides and framework conventions left out. Definitions in
  a Rust file no `mod` reaches from a crate root are listed apart, as code the
  compiler never builds; `overview` names those files. On six real
  repositories in five languages, every name it reported appeared nowhere but
  in its own definition; what it cannot see — a library's public API, a name
  built at run time — is stated in each answer
- `change_history` — the commits that changed one definition, newest first,
  with their messages (the first `body_lines` of each, 6 by default): why the
  code is the way it is, before it is changed. A
  commit counts when its changed lines fall inside the definition as the file
  was then, not inside one nested in it. Read from git when asked; commit
  messages are kept out of the search index, where measured they crowded out
  the code they describe

One is for joining trees:

- `http_surface` — the HTTP routes this tree declares with their handlers, and
  the requests it sends with their senders, as matchable segments. Within a
  tree `find_callers` and `impact` already follow a request to its handler;
  Glasir Control uses this to do the same across the repositories of a
  workspace, where the client and its server live apart

Every tool declares itself read-only, idempotent and closed-world
(`readOnlyHint`, `openWorldHint: false`), so a client in a planning or
read-only mode may call all of them. The five that list without bound —
`impact`, `find_callers`, `find_unused`, `overview` and `detect_changes` — take
`limit` and `offset` and return `next_offset` while more remain; the order is
stable, so pages add up to the whole answer. In `find_callers`, `limit` also caps
`undecided_callers` and `named_elsewhere` (`named_elsewhere_total` keeps the
full count); in `detect_changes` one `offset` pages `changed_symbols` and the
dependents together (`changed_symbols_total` keeps the count), and the risk
level always judges the whole change. Every count declares its `minimum` and `maximum` in the
tool's input schema: a value below the minimum is refused, one above the
maximum is held to it.

**"Nothing calls this" is checked against the source.** The graph records
calls; a type in a signature, a constant read or a handler wired up in a
template is a use it has no edge for. `impact`, `find_callers` and
`affected_tests` therefore also name the files whose text names the symbol
without an edge connecting them (`named_elsewhere`), for every name the tree
defines exactly once — so an interface injected into three controllers is no
longer reported as breaking nothing.

**Every answer comes twice: as prose and as `structuredContent`.** The text is
laid out for a person to read; the structured half is the same facts as data,
against a schema each tool declares, so an agent parses fields instead of
matching on wording that may be reworded. The text is rendered from that value,
so the two cannot disagree.

`GET /health` answers `{"status":"ok",...}` without a token, so a container
orchestrator can probe liveness; everything else needs one.

Under `serve --watch` a `GET` opens an event stream that pushes
`notifications/resources/updated` when the tree is re-indexed, so a client
holding cached answers learns they describe a tree that has moved on.

**The same commit answers the same way, on any machine.** No model and no
sampling in the index path: embedding signatures are hashed, every ranking
breaks ties on node id, and `glasir selfcheck` analyses a fixture twice from
cold and requires ids, edges, partition, embeddings, layout and search
rankings to match. That is what makes a retrieved answer citable rather than
merely plausible.

**Every edge says how it was resolved.** `extracted` is compiler-verified
(SCIP/LSP), `inferred` is syntax from native scanners, `ambiguous` is a name match.
A method called on a value whose type is unknown is `ambiguous` too, however
unique its name: `x.is_empty()` may be the standard library's. An answer is
therefore citable: a caller can tell what the tool knows from what it guessed. In Python, Go and JavaScript/TypeScript a call through an import —
`util.Do()`, `from pkg.b import helper as h; h()`, `import * as x from './x'` —
resolves to the file or package the import names, so a name defined in several
places still links to the right one instead of to none. Erlang and Elixir
resolve a call through its module, and Java a call through a variable to the
class its declared type names. Rust reads `use crate::…`, `super::…` and
`self::…` the same way, and a method on a typed value finds the `impl` that
defines it wherever it is; a type outside the tree (`HashMap`) holds its own.
A Rust call matched by name alone reaches only its own crate and the crates
its `Cargo.toml` depends on by path, and a standard method (`len`,
`is_empty`, `iter`, …) on a value of unknown type reaches nothing in the tree;
`find_callers` lists such calls from the definition's crate as undecided.

**A request reaches its handler.** A client's HTTP call is an edge to the
server handler whose route it names: routes from Spring annotations, NestJS
decorators, ASP.NET controllers and minimal APIs, Express-style and Go registrations, Python
decorators and OpenAPI documents (`paths`, verb, `operationId`); requests from
Angular's `HttpClient`, `fetch`, .NET's `HttpClient`, Spring's `RestTemplate`,
MockMvc and Go's `http.NewRequest`, with URLs assembled from constants,
templates or `+`. `find_callers`, `impact` and `affected_tests` follow these
edges, so a test or a front end calling an endpoint counts as its caller.

## Languages

148 languages are registered in `parsers/`, with native scanners and no
external grammar dependency. Among them Rust, Python, JavaScript,
TypeScript, Go, Java, C, C++, C#, Ruby, PHP, Swift, Scala, Kotlin, Bash, Lua,
Elixir, Dart, Haskell, Zig, Perl, SQL, HCL, R, Julia, OCaml, Solidity,
Erlang and assembly (Motorola 68000, GNU as and NASM: labels, `EQU`
constants, macros — including ones that define the name they are given —
and calls through `JSR`/`BSR`/`BRA`/`call`, a routine falling into the next
label, and indirect calls: through a `DC.L` table, or through a field a table
was stored into elsewhere, `MOVE.L MN_OPS(A1),A2` / `MOVE.L OP_READ(A2),A2` /
`JSR (A2)` reaching the entry at offset `OP_READ` of every such table. Values
are followed through registers, branches, calls and the routines they are
handed to, across files. Where an indirect call cannot be traced, `impact` and
`find_callers` name the nearest ones instead of ending silently; library calls
through a base in A6 (`JSR _LVOOpen(A6)`) are counted apart from them). The
checked-in language fixtures exercise extraction floors for every
supported language variant, so an empty or materially degraded scanner fails
the build rather than quietly yielding nothing. Markdown is indexed as a source
in its own right — sections are nodes and backticked names are edges to the
code they name.

Bundled extraction rules work without setup. The public override interface is
currently limited to Go, Rust, and Ruby; other bundled rule files are internal
implementation detail and are not a compatibility promise. To replace a
supported language rule explicitly:

```sh
glasir analyse . --language-rules /path/to/rules
glasir serve . --watch --language-rules /path/to/rules
```

Rules are validated before indexing, stay fixed until restart, and participate
in snapshot validity. See [language rule maintenance](parsers/README.md) for the
schema, examples, tests and current extraction limits.

## Asking in other languages

**English is the preferred language for questions.** Code is almost always
named in English, and `query_graph` matches the words of a question against
identifiers and documentation — it does not translate.

Everything structural is independent of language: `impact`, `find_callers`,
`shortest_path`, `explain_node`, `cycles` and `overview` work on symbols and
edges, and documentation and comments in any language are indexed.

A question in another language still finds English code when its technical
words share a stem with the code's — which technical vocabulary often does:
*server*, *serveur*, *servidor*; *compaction*, *compactage*, *compactación*;
German *Konfiguration* reaches `configuration` and *Aktion* reaches `action`,
because German `k` and `z` are matched against English `c`. Asked in
German, French and Spanish, the same questions about this repository land in
the right file, though English ranks the exact symbol highest.

What does not work is a word pair with no common stem — *Raum* and `room`,
*Leinwand* and `canvas`. Bridging those needs a dictionary or a language model,
and Glasir deliberately has neither in its query path, so the same question
always returns the same answer. When a question misses, the reply lists the
repository's own vocabulary so the assistant can ask again in its words.

| Question language | Status |
|---|---|
| English | Preferred; the reference for all benchmarks |
| German | Supported: question words are filtered, spelling differences to English are bridged |
| Other Latin-script languages | Works through shared technical stems; question words such as *comment* or *qué* are not filtered and count as search terms |
| Other scripts (Cyrillic, CJK, …) | Not measured; free-text questions are unlikely to match English code, structural tools are unaffected |

In practice the assistant in front of Glasir usually phrases its tool calls in
the code's own terms, whatever language you ask it in.

## Running it for a team

```
glasir serve /srv/repo --http 0.0.0.0:8899   # refuses to start: no auth
glasir token add anna --days 90              # prints the token once
glasir serve /srv/repo --http 0.0.0.0:8899 --watch
```

- **Per-user tokens**, stored as SHA-256 only. Revoking takes effect on the next
  request, without a restart.
- **Audit log** in JSONL: timestamp, identity, tool, question and result size,
  written off the request path so a full disk costs records, never requests.
- **A non-loopback address with no authentication refuses to start.** Loopback
  stays open — that is the single-machine case.
- `Origin` validation and a bounded connection pool, per the MCP transport spec.

## Deployment boundary

For an enterprise deployment, run the separate
[Glasir Control](https://github.com/Attackwave/glasir-control) service at the
public edge. It supplies OIDC resource-server validation, repository routing,
code-host permission mirroring, central audit and the public TLS boundary.
Glasir Core remains the private data plane for an individual source tree and
does not expose those control-plane capabilities itself. Run every Core process
without a public shared secret:

```sh
cd /srv/alpha && CONTROL_TOKEN="$(glasir token add control)"
glasir serve /srv/alpha --http 7001 --behind-control-plane --watch
# rights.tsv in glasir-control contains the one-time CONTROL_TOKEN for alpha.
```

`--behind-control-plane` refuses `--token` or a missing per-service token and
remains loopback-only unless the explicit CIDR gate below is supplied. The
public proxy validates the browser origin and removes it before forwarding;
the Core keeps its loopback DNS-rebinding defence.

For Kubernetes, the Core may bind to a pod interface only with an explicit
network boundary. Pair the Core's Service with a default-deny NetworkPolicy and
pass the exact pod CIDR of the control plane:

```sh
glasir serve /srv/alpha --http 0.0.0.0:7001 --behind-control-plane \
  --control-plane-cidr 10.1.0.0/16 \
  --tls-cert /run/tls/core.crt --tls-key /run/tls/core.key \
  --control-plane-client-ca /run/tls/ca.crt --watch
```

The CIDR is an additional connection gate, not an authentication substitute:
the per-service token remains mandatory. Connections outside it are dropped
before HTTP parsing and receive no oracle response. IPv6 is intentionally not
accepted by this first networked data-plane mode.

For a production control plane, CIDR plus the per-service token is only a
first boundary: use mutual TLS. `--control-plane-client-ca` is accepted only
with `--behind-control-plane` and a server certificate/key. The Core then
requires the forwarding control-plane client certificate to chain to that CA;
the certificate name must match the Core Service DNS name. Keep the CA,
server certificate/key and control-plane client certificate in a workload
secret (or an external-secrets provider), rotate them independently, and do
not terminate this hop at a plaintext sidecar.

The Core's standalone scope excludes public identity administration and
cross-repository orchestration. TLS is available (`--tls-cert` / `--tls-key`)
for standalone use or terminates at the reverse proxy. Current Core boundaries
and guarantees are documented in `docs/architecture.md`.

## Building

Tagged releases publish signed, multi-architecture (`linux/amd64`,
`linux/arm64`) Core images to GHCR. Release assets include a CycloneDX SBOM;
the release workflow also creates build provenance for every archive and for
the published image manifest, and a keyless Cosign signature for the latter. Deploy by digest, not a mutable
tag. CI also rebuilds the production Dockerfile and verifies its non-root
runtime on every change.

```
cargo build --release
cargo test          # root checks and CLI integration tests
cargo test --manifest-path parsers/Cargo.toml --target-dir target/parser-tests
glasir selfcheck   # the same checks in one pass, in order
glasir benchmark . --check          # recall against bench/baseline.txt
glasir langcheck bench/langs --check # extraction against bench/languages.txt
glasir langcheck bench/langs --anomalies --check  # names no fixture may show
```

The benchmark is a guard, not a report: a set falling below its floor fails the
build.

`langcheck` guards the other half. The recall floors read this repository, which
is Rust, so they cannot see a scanner that stopped extracting from Julia; this
reports definitions and edges per 1,000 lines per language, plus the share of
references attributed to the file rather than to an enclosing definition — the
number that moves from 3% to 99% when a language keyword stops being
recognised.

`--anomalies` reads what the counts cannot: a definition named like a keyword
or like a word its own rule file gives a role (`fun ref charge` read as `ref`),
names holding whitespace or quotes, and ranges that cannot exist, with the
places to read. Pointed at real code it is a triage report; on the fixtures
it fails the build.

## Operating it

`/health` answers without a credential for liveness. `/ready` is the deployment
probe: it proves a graph is loaded and returns its `indexed_at`, publish
`generation` and any last re-index error. A server asleep after
`--sleep-after` reports `"asleep":true` with the size and `indexed_at` of the
graph the next request loads again. `/metrics` answers without a
credential with Prometheus counters — calls, errors and time per tool, refusals,
a latency histogram, and the graph's size. `/mcp` stays behind the token either
way.

Set `--max-index-age 900` on a watched production server to make `/ready`
return `503` once its loaded graph is older than the agreed 15-minute SLO. The
last valid graph remains available while the orchestrator replaces or repairs
the instance.

## Several repositories at once

A client and the server it talks to usually live in two repositories. Serve
the directory holding both, and they are one graph:

```sh
cd ~/work            # holds shop-web/ and shop-api/, each a git repository
glasir install .     # registers the server for this directory, hooks in each repository
```

An HTTP request in one repository reaches its handler in the other, so
`find_callers`, `impact` and `affected_tests` cross the boundary without a
control plane. Symbols carry the repository as the first path segment
(`shop-api/src/orders.rs#create`). The tools that ask git — `detect_changes`,
`affected_tests`, `co_changes`, `change_history`, `review` — ask each
repository and prefix what it answers; a revision that only one repository
has diffs that one. A directory with no repository at or under it is refused
rather than reported as unchanged.

## Pull requests

`glasir review [rev]` prints what `detect_changes` and `affected_tests` say
about a change, as Markdown: the risk level and its reasons, the changed
symbols, their dependents by distance, the tests that reach the change, and
the files the graph does not cover. `--fail-on medium` makes it a gate.

The repository ships a composite GitHub Action that runs it on every pull
request and keeps one comment up to date:

```yaml
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0          # the base commit has to be in the clone
      - uses: Attackwave/glasir@v0.13.3
        with:
          version: v0.13.3        # the release to run; "latest" when left out
          fail-on: high           # optional: block the merge at this risk
```

The graph is built on the runner from the checked-out tree; no source leaves
it. The action downloads the release `version` names and checks the archive
against the published SHA-256 and its build provenance (releases before
0.11.0 carry none and are refused). Without `version` it downloads the
latest release, whatever the action itself is pinned to: the tag or commit
after `@` selects the action's steps, not the binary they run. A repository
that pins actions to a commit writes
`Attackwave/glasir@<commit of the tag> # v0.13.3` and sets `version` beside it.

With `fail-on`, a pull request that changes a `.gitignore` or `.glasirignore`
together with a source file that is present but outside the indexed scope is
rated high: the scope is read from the reviewed tree, so such a change could
hide itself from the review.

## Feedback and contributing

Report a bug or ask for a feature in
[GitHub Issues](https://github.com/Attackwave/glasir/issues). Changes come in as
pull requests; [CONTRIBUTING.md](CONTRIBUTING.md) lists what a pull request
needs. Report a vulnerability privately as [SECURITY.md](SECURITY.md) describes.

## Licence

Apache-2.0. See `LICENSE` and `NOTICE`.

Every dependency linked into the binary is permissively licensed — MIT,
Apache-2.0, ISC, BSD-3-Clause, Unicode-3.0 or Unlicense — with no copyleft.
Each release archive carries their copyright notices and licence texts in
`THIRD-PARTY-LICENSES.txt`, generated by `cargo about` from the tagged
`Cargo.lock`; `about.toml` lists the accepted licences and the release fails on
any other. CI also generates a CycloneDX SBOM on every run, so the claim is
checkable rather than asserted.
