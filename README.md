# Automedon

Automedon drives your workflows.

A framework for defining and executing multi-agent workflows as a directed
control-flow graph of executable Steps — LLM-agnostic, total, and observable.

![language: Rust](https://img.shields.io/badge/language-Rust-orange)
![edition: 2021](https://img.shields.io/badge/edition-2021-blue)
![built with: cargo](https://img.shields.io/badge/built%20with-cargo-brightgreen)
![status: pre--1.0](https://img.shields.io/badge/status-pre--1.0-yellow)

## Contents

- [The problem](#the-problem)
- [Key features](#key-features)
- [Installation / Quick start](#installation--quick-start)
- [Usage](#usage)
- [Building workflows with AI](#building-workflows-with-ai)
- [Execution model](#execution-model)
- [Crate layout](#crate-layout)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Configuration](#configuration)
- [Contributing and feedback](#contributing-and-feedback)
- [License](#license)

## The problem

I have a set of AI agents, and I want them to work together to solve a problem.

A classic example: writing code.

```mermaid
flowchart LR
  code --> review
  review -- changes requested --> code
  review -- approved --> commit
```

A naive solution for this problem is to define a [skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
wherein the step-by-step process and its participants are defined in prose. This can work well and
is often a time-efficient solution, but there are a couple of things about it I am not satisfied with:

1. The strength of LLMs is that they can reason through problems where it is difficult to write code for every possibility. For a pre-defined
workflow, you already know every path you want to take. In that case, the non-deterministic nature of LLMs can actually work against you.
2. I felt like I was re-inventing the same solution every time.

**Design principles:**

* A Workflow can be modeled as a directed graph whose nodes are scripts and whose edges are exit codes.
* Inspired by the Unix philosophy: build specialized agents which are each good at a particular task.
Compose those agents together with the output of one becoming the input
of the next.
* The core engine is a [microkernel](docs/microkernel-boundary.md): it executes a Step and routes
on its exit code. Loading Workflows, running processes, and logging all live outside it — a
separation the crate layout enforces.

Capitalized terms — Workflow, Step, Gate, Budget, Message, Run — are the project's
vocabulary, defined in [`CONTEXT.md`](CONTEXT.md).

## Key features

**1. LLM-agnostic Steps.** LLMs are deliberately not first-class citizens of the
Kernel, which keeps the engine unopinionated about a fast-moving ecosystem. A Step
is any subprocess — wrap whatever model you want in a script and run it as a node
in your Workflow, alongside the compilers, test suites, and plain shell that make
up the rest of the graph.

**2. Tailored for AI development.** The repo ships an
[`/automedon` Skill](skills/automedon) that teaches your LLM of choice how to
build and run Workflows on this engine — the schema, the CLI, and how to read a
Run's trace when something goes wrong.

**3. The engine writes itself.** The first milestone of this repo was to implement
the [`/autocoder`](skills/autocoder) Workflow: hand it a GitHub issue, get back a
ready-for-review PR. It is the Workflow used to continue building this package,
and the worked example of everything above.

## Installation / Quick start

End users can install a prebuilt `automedon` binary onto their `PATH` with one
command — no Rust toolchain and no repo clone needed:

```sh
curl -fsSL https://raw.githubusercontent.com/pop-dog/automedon/main/install.sh | bash
```

The installer downloads the release matching your platform, verifies it against
the published checksums, and installs it to `~/.local/bin` (override with
`--bin-dir <dir>` or `AUTOMEDON_BIN_DIR`). Pin a version with `--version <v>` or
the `VERSION` env var.

Contributors working on the engine build from source instead. This requires a
[Rust toolchain](https://rustup.rs/) (edition 2021) with `cargo`:

```sh
git clone https://github.com/pop-dog/automedon.git
cd automedon
cargo build
```

`scripts/dev-install.sh` installs the `automedon` binary from source and symlinks
the bundled Claude Skills; re-run it after changing the engine.

Run the totality demo — a Workflow that loops a failing Step 3 times (its
Budget), then takes the `EXHAUSTED` Gate to `EXIT 42`, showing that every Run
terminates:

```sh
automedon run examples/loop.yaml ; echo "exit=$?"
```

## Usage

Point the `automedon` binary at a Workflow YAML file and, optionally, seed the
entry Step with an initial Message:

```sh
automedon run <workflow.yaml> --message "<text>"
```

`automedon graph <workflow.yaml>` exports the same Workflow as a Mermaid diagram,
which is the fastest way to see what you actually wrote; `automedon validate
<workflow.yaml>` statically checks it for graph errors, and `run --dry-run`
prints the resolved plan without executing a Step.

Contributors building from source in-repo run the same commands via `cargo run
-p orchestrator --`, e.g. `cargo run -p orchestrator -- run
examples/loop.yaml`, instead of installing the `automedon` binary.

A Step in a Workflow is non-interactive, so any agent it invokes must run
unattended. The bundled examples show the two ways to do that: narrow Steps run
under scoped permission policies (`examples/coder/*.permissions.json`) whose deny
rules enforce the invariants that matter — `commit` never pushes, `review` never
edits crate source — while skipping prompts so the Step cannot hang; the broad
`code` Step has a toolset too wide to allowlist, so it uses
`--dangerously-skip-permissions` and relies on running against a throwaway branch
a human reviews before merging.

### Step environment

Before running a Step, the orchestrator injects an ambient, Run-constant **Step
environment** — read-only context every Step inherits, distinct from the Message
it is piped:

- `$AUTOMEDON_WORKFLOW_DIR` — the directory of the Workflow file, so a Step can name its
  scripts (`command: "$AUTOMEDON_WORKFLOW_DIR/build.sh"`) independently of the working
  directory (left as the target repository the Step operates on).
- `$AUTOMEDON_RUN_DIR` — the `scratch/` region of the Run's own directory under
  `$XDG_STATE_HOME/automedon/runs/<run-id>/scratch/` (see "Run logs" below), for
  bulk bookkeeping a Step must keep out of that repository. It is created
  `0700` before the first Step runs, is recorded in the run's `meta.json`, is
  printed to stderr when a Run fails, and is removed along with the rest of the
  Run's directory when that Run is pruned by retention. The coder example
  writes its review findings and build output here.

One member varies per Step rather than being Run-constant: `$AUTOMEDON_GATES`,
the Step's own routing contract — its integer and `*` Gates as JSON
`{ key, when }` pairs describing how the Step's exit code will be routed. A
Step-side helper (like the example LLM prompt generator in
[`examples/lib/llm.sh`](examples/lib/llm.sh)) reads it, so what a Step is told
about its routing can never drift from what the engine actually routes on.

The Step environment is the Executor's concern, never the Kernel's (see
[`docs/microkernel-boundary.md`](docs/microkernel-boundary.md)).

### Run logs

A file Sink persists every Run to its own directory under
`$XDG_STATE_HOME/automedon/runs/<run-id>/` (falling back to
`~/.local/state/...`), where `<run-id>` is a time-sortable UUIDv7. Each directory
holds:

- `events.jsonl` — one JSON record per Kernel transition (the Step/Gate trace),
  each stamped with a Sink-assigned monotonic `seq` and wall-clock `ts`.
- `<step>.<activation>.<stream>` — the raw stdout/stderr a Step produced, one
  sidecar per stream per activation, referenced from `events.jsonl`. To see *why*
  a Step failed, read its `.stderr` sidecar.
- `meta.json` — orchestrator-owned Run metadata (currently the Step environment,
  including `$AUTOMEDON_RUN_DIR`), kept out of the Kernel's `events.jsonl`.
- `scratch/` — the Run Directory (`$AUTOMEDON_RUN_DIR`), described above.

The control-plane trace is kept lean by carrying bulk Step output on its own
channel; the Kernel emits, the Sink persists.

Flags (each with an environment fallback):

| Flag | Env | Effect |
| --- | --- | --- |
| `--log-dir <dir>` | `AUTOMEDON_LOG_DIR` | Write Run directories under `<dir>` instead of the default. |
| `--keep <n>` | `AUTOMEDON_KEEP` | Retain the newest `n` Runs, pruning oldest first at startup (default 100, minimum 1). |
| `--max-depth <n>` | `AUTOMEDON_MAX_DEPTH` | Cap how deeply Composite Steps may nest (default 10, minimum 1). |
| `-q`, `--quiet` | — | Suppress the live tee of Step output; the control trace still prints. |

## Building workflows with AI

**The `/automedon` Skill** ([`skills/automedon`](skills/automedon)) installs with
no clone needed:

```sh
curl -fsSL https://raw.githubusercontent.com/pop-dog/automedon/main/install-skill.sh | bash
```

It copies the Skill into `~/.claude/skills/automedon` (override with
`--skills-dir <dir>` or `AUTOMEDON_SKILLS_DIR`); pick a source ref with `--ref
<ref>` or `AUTOMEDON_SKILL_REF`.

**The `autocoder` Skill and Workflow** ([`skills/autocoder`](skills/autocoder),
[`examples/autocoder.yaml`](examples/autocoder.yaml)) demonstrate the pattern
worth stealing: **wrap a Workflow in a Skill**, so the primary LLM agent delegates
a whole task to an asynchronous, long-running Workflow instead of doing the work
itself — preserving its own context for the conversation while a fleet of
fresh-context agents grinds through the task.

```mermaid
flowchart LR
  distill[distill<br/><i>agent</i>] --> checkout[checkout<br/><i>git</i>]
  checkout --> code[code<br/><i>agent</i>]
  code --> build[build-test<br/><i>cargo</i>]
  build -- red --> code
  build -- green --> review[review<br/><i>agent</i>]
  review -- blocking --> code
  review -- approved --> commit[commit<br/><i>agent</i>]
  commit --> pr([create-pr])
```

`distill` turns the issue into a `TASK.md`, `checkout` creates a dedicated
worktree, and the inner `code → build-test → review` loop
([`examples/coder.yaml`](examples/coder.yaml), reused unchanged as a Composite
Step) iterates until the build is green and the review has no Blocking findings.
The loop is bounded by `code`'s Budget: on non-convergence the `EXHAUSTED` Gate
exits 90, leaving the branch and the findings file for a human. Un-approved code
is never committed.

The `autocoder` Skill is a repo-only example/template — it reads repo files at
run time and has no remote installer. Get it by cloning and running
`scripts/dev-install.sh`. The Steps expect `claude`, `gh`, and `cargo` on `PATH`.

## Execution model

- **Steps are subprocesses.** The engine pipes one Step's stdout into the next as
  the Message and routes its exit code.
- **Exit-code routing through Gates.** Outcomes are matched against
  `integer | * | EXHAUSTED | EXIT` Gates to decide the next Step or return value.
- **Budget-bounded looping (totality).** Every loop carries a Budget; a spent
  Budget takes the `EXHAUSTED` Gate, so a Run can never hang.
- **Composite Steps.** A Step may run another Workflow — in the same file or
  another — so a Workflow is reusable as a node in a larger one.
- **Workflow arguments and return values.** A Run is seeded with an initial
  Message (`--message` or stdin); an Exit Gate's out-Message is the return value.
- **Faults as diagnostics.** An unhandled outcome raises a Fault that aborts the
  Run with a clear diagnostic rather than failing silently.
- **Observability as an Event stream.** The run loop emits Events to a Sink (a
  console trace and a file log today), keeping the engine decoupled from output.

## Crate layout

This is a Cargo workspace (edition 2021). Dependency arrows point only at
`kernel` — it is depended on but never depends back (see
[`docs/microkernel-boundary.md`](docs/microkernel-boundary.md)).

```text
crates/kernel/         lib: IR types; WorkflowSource + Sink + StepExecutor traits;
                       the routing core (run loop) + the subprocess StepExecutor.
crates/sinks/          lib: the file Sink and its run-directory/retention config.
crates/orchestrator/   bin: serde_yaml loader + console Sink + main().
examples/              example Workflows (loop.yaml, coder.yaml, autocoder.yaml).
skills/                Claude Skills (automedon, autocoder).
docs/                  developer docs (design boundary, conventions).
```

## Testing

```sh
cargo test
```

The run-loop tests (Gate routing, the Budget cascade, Exhaustion, Faults,
Message piping) live in `crates/kernel`; the YAML-parsing tests live in
`crates/orchestrator`, keeping the Kernel free of any format dependency. The
`kernel` crate is the coverage target (the project requires 60% line coverage),
measured with [`cargo-llvm-cov`](https://github.com/taiki-e/cargo-llvm-cov):

```sh
rustup component add llvm-tools-preview   # one-time
cargo install cargo-llvm-cov              # one-time
cargo llvm-cov                            # summary table
cargo llvm-cov --html --open              # browsable line-by-line report
```

## Roadmap

The plan and the current status of each vertical slice are tracked as GitHub
issues grouped under the [`v0.1` milestone](https://github.com/pop-dog/automedon/milestones).

## Configuration

Workflows are authored as YAML — see the annotated
[`examples/loop.yaml`](examples/loop.yaml),
[`examples/coder.yaml`](examples/coder.yaml), and
[`examples/autocoder.yaml`](examples/autocoder.yaml) for the Step, Gate, and
Budget schema. The authoritative vocabulary for every term (Step, Gate, Budget,
Frame, Message, Fault, Sink) is defined in [`CONTEXT.md`](CONTEXT.md).

## Contributing and feedback

Feedback is genuinely wanted — this is pre-1.0 and the shape of the thing is
still moving. Open an [issue](https://github.com/pop-dog/automedon/issues), send
a pull request, or email **de.pop.dog@gmail.com**. Bug reports, "this vocabulary
confused me", and "here is a workflow I could not express" are all useful.

Before opening a pull request, read [`CONTEXT.md`](CONTEXT.md) for the domain
vocabulary and the [milestones](https://github.com/pop-dog/automedon/milestones)
for where the work is headed. The project follows Conventional Commits for commit
subjects and targets 60% test coverage; new work lands as thin, end-to-end
vertical slices, each covered by tests.

## License

This project is licensed under the [MIT License](LICENSE).
