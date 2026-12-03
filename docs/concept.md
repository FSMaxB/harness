# `h`: a personal AI harness in Rust

Concept and requirements, distilled from a grilling session on 2026-12-03.
`h` is a placeholder name. This document records decisions and open
questions. It is not a stable spec: the harness only has to work for its
author.

## Goal

Replace the current setup, Pi plus about 26 custom TypeScript extensions
(`~/config/pi/extensions`), with a harness in Rust that:

- runs every session in one local server and survives restarts and crashes,
- bridges third-party harnesses (Claude Code first) without losing the prompt cache,
- sandboxes tool execution on the host and in containers,
- can be controlled remotely and can run unattended,
- starts fast and ships as one executable for Linux and macOS.

The replacement is gradual. Pi stays the daily driver until `h` covers the
switch-over set (see [Pi feature inventory](#pi-feature-inventory)); after
that Pi becomes the fallback.

## Requirements

| Id | Requirement |
| --- | --- |
| R1 | Append-only session log as the core abstraction, with branching (a tree, like Pi). |
| R2 | Bridges to third-party harnesses, Claude Code first. Aborting during a tool run must not lose the prompt cache. |
| R3 | Tools can be enabled and disabled dynamically without cache misses. |
| R4 | Flexible terminal UI: full-screen with panes and overlays, widgets added by modules, mouse support. |
| R5 | Locally, one server hosts all sessions and persists them to disk, so they continue after a code change, restart or crash. |
| R6 | Sandboxing: containers and devcontainers, plus host sandboxing. Linux uses FUSE so every file access can be intercepted. |
| R7 | Very few built-in tools. |
| R8 | Sessions can be controlled remotely over the internet. |
| R9 | Sessions can run autonomously. |
| R10 | The multi-session UI is Zellij. |
| R11 | Multiple API providers. |
| R12 | Optional in-process LLM inference, so LM Studio is not needed. |
| R13 | Extensible by recompiling. No stable extension API. |
| R14 | Fast startup. |
| R15 | Google subscription models through Antigravity. |
| R16 | Built incrementally from a small working base. |
| R17 | Ideally distributed as a single executable. |
| R18 | Runs on Linux and macOS. |

## Principles

1. **The log is the truth.** Everything that happens in a session is an
   appended entry. UI state, mode, capability toggles and grants are
   derived by replaying entries.
2. **Prompt-cache stability is a design constraint, not an optimization.**
   After the session starts, the system prompt and tool schemas never
   change. State changes (mode, capabilities, environment) reach the model
   as appended messages.
3. **Bridged harnesses own their transcript.** `h` mirrors it and does not
   fight it.
4. **One protocol, many clients.** The TUI, web UI, chat bridge and native
   app all use the same client protocol.
5. **Functional core, imperative shell.** Session replay, policy decisions
   and prompt assembly are pure. Providers, sandbox, FUSE, sockets and
   processes form the shell.

## Architecture

```mermaid
flowchart LR
  subgraph clients[Clients]
    tui[TUI in Zellij pane]
    web[Web UI / phone]
    chat[Chat bridge]
    app[Native app]
  end
  subgraph daemon[h daemon]
    sessions[Session actors]
    log[(Session store)]
    policy[Permission policy]
    mcp[MCP tool server]
    modules[Modules]
  end
  subgraph providers[Model access]
    cc[Claude Code bridge]
    oai[OpenAI-compatible HTTP]
    acp[Antigravity ACP]
    local[In-process inference]
  end
  subgraph exec[Execution environments]
    host[Host sandbox]
    container[Container / devcontainer]
  end
  clients -- unix socket / WS --> sessions
  sessions --> log
  sessions --> providers
  cc -- MCP --> mcp
  sessions --> exec
  mcp --> exec
  policy --> exec
```

### Process model

- There is one binary. `h` is both the client and, through a subcommand,
  the daemon.
- The client starts the daemon automatically if it is not running and
  connects over a unix socket. Starting a client must stay fast (R14), so
  nothing heavy runs on that path.
- **Milestone 0 is a single process.** The session core is built as a
  library with a session actor API, so wrapping it in the daemon later
  only adds a transport.
- On restart the daemon keeps only disk state. Turns that were running are
  recorded as interrupted and can be resumed. Bridged sessions resume
  through the bridged harness's own resume. Worker processes that outlive
  the daemon are a possible later upgrade.

### Session

- Append-only. Every entry has an id and a parent id, which forms a tree,
  as in Pi. Branch heads are derived, not stored separately.
- Each entry is written durably before it takes effect (fsync per entry).
- Subagents are child sessions in the same daemon, linked to their parent.
  They inherit the parent's mode and permission policy, and they can be
  attached and inspected like any other session, for example in their own
  Zellij pane.
- No automatic compaction. Instead there is a manual `/compact` and a
  "fresh session from summary or plan" handoff (the Pi plan handoff).
- Bridged sessions are **mirrors**: the bridged harness's transcript is
  authoritative. `h` records its events plus a mapping between entries and
  the bridged session's ids. Navigating the tree in a bridged session uses
  the harness's own resume-at or fork. Switching a session to another
  provider is a one-time transcript conversion, and that cache miss is
  accepted.
- Storage format is open (see [O2](#o2-session-storage-jsonl-or-sqlite)).

Sketch of the entry type. This is illustrative, not final:

```rust
struct Entry {
    id: EntryId,
    parent: Option<EntryId>,
    at: Timestamp,
    kind: EntryKind,
}

enum EntryKind {
    UserMessage(UserMessage),
    AssistantMessage(AssistantMessage),
    ToolCall(ToolCall),
    ToolResult(ToolResult),
    TurnInterrupted(Interruption),
    ModeChanged(Mode),
    CapabilitiesChanged(CapabilitySet),
    GrantRecorded(Grant),
    FileAccessed(FileAccess),
    BridgeEvent(BridgeEvent),
    Module { module: ModuleId, payload: serde_json::Value },
}
```

### Providers and bridges

The core needs two abstractions:

- **Provider (owned transcript).** `h` builds each request from the
  session. Examples: OpenAI-compatible HTTP (LM Studio, llama-server),
  later the Anthropic API, OpenAI, Gemini API keys, and in-process
  inference.
- **Bridge (mirrored transcript).** `h` drives another harness through a
  native adapter, one per harness, behind an internal `Bridge` trait. Each
  adapter uses the best protocol that harness offers (interrupt,
  resume-at, fork, cache behavior). ACP is not used as the common
  denominator.

Needed before switch-over: the **Claude Code bridge** (subscription) and an
**OpenAI-compatible local server**.

Later: Anthropic API, OpenAI (API key or a Codex bridge), Gemini API,
Antigravity, in-process inference.

#### Claude Code bridge

- Claude Code's built-in tools are disabled. The daemon hosts an MCP
  server that exposes `h`'s tools (bash, read, write, edit). Execution
  therefore always goes through `h`'s sandbox, permission policy and
  execution environment, and every call is mirrored into the log.
- The system prompt is entirely `h`'s own: AGENTS.md, the skills list and
  `h` conventions. Claude Code's preset prompt is not used.
- **Aborting without losing the cache:**
  - The pending MCP tool call gets a real result: "aborted by user", with
    any partial output.
  - Claude Code receives an interrupt control message, so it closes the
    turn itself.
  - The process is only killed if it does not respond.
  - Siblings of a parallel batch that already finished keep their real
    results. Only the unfinished ones are marked as aborted.
- **User input queued while a turn runs** is delivered as Claude Code's
  next streamed input and is never dropped.
- Lessons from the Pi bridge (`~/config/pi/extensions/claude-bridge`). It
  loses the cache when:
  - the child process is still running after its 3 s grace period,
  - queued user input was dropped,
  - an interrupted call has no result in the transcript,
  - and every time Pi rewrites the Claude session (provider switch,
    compaction, tree navigation onto tool messages).

  Mirror mode removes most of these by design. In this grilling session,
  the Pi bridge also mismatched results for parallel `question` tool calls
  ("no matching tool_call id"). Correlating parallel calls by id is a
  bridge invariant to test.
- Transport is open (see [O3](#o3-claude-code-transport)).

#### Antigravity (R15)

- Facts checked 2026-12-03:
  - The `agy` CLI has a headless mode (`-p`, `--output-format stream-json`).
  - Google ships an `antigravity-acp` binary that speaks ACP.
  - A Google reply on the AI developers forum (2026-11-11) says running the
    **unmodified `antigravity-acp` binary with its own browser OAuth, in an
    ACP-compatible editor, for single-user interactive coding** is
    supported.
  - The same reply says wrapping `agy` inside third-party tools, or reading
    its credentials, is prohibited. Its recommendation for third-party
    harnesses is an AI Studio API key or Vertex AI.
- The consequence: `h` may only act as an ACP client of the unmodified
  binary, interactively, and must never touch its credentials. That is a
  ToS grey area, so the account could be at risk. Antigravity is a late
  milestone, and the Gemini API key is the safe alternative.

#### In-process inference (R12)

- A cargo feature that is off by default, in a later milestone. It is
  never on the startup path.
- Candidate backends: mistral.rs or llama.cpp bindings, with Metal and
  CUDA.

### Tools and capabilities

- The model sees four tools: **bash, read, write, edit**. Their schemas
  are fixed for the life of a session.
- Extra capabilities (question, web search and fetch, plan tools, session
  name, subagent, tuicr, crit, and others) are toggled per mode or session
  without changing the tool schema list. A toggle is an appended hidden
  message plus enforcement at call time. How the extras are exposed is
  open (see [O1](#o1-exposing-extra-capabilities)).
- File access detection (for example, which skills were read) should not
  depend on the tool. The FUSE audit on Linux sees accesses made through
  bash too. On macOS, detection is limited to the read tool and parsed
  commands.

### Sandbox and execution environments

Each session has one execution environment:

```rust
enum ExecutionEnvironment {
    Host(HostSandbox),
    Container(ContainerSpec),
    Devcontainer(DevcontainerConfig),
}
```

- **Only tool execution** runs inside the environment. The daemon, model
  calls and credentials stay on the host.
- **Linux host:** user, mount and network namespaces plus seccomp. The
  sandboxed process sees the filesystem through a FUSE layer served by the
  daemon. It serves two goals:
  - **Prompt at access time.** A syscall on an unknown path blocks until
    the user allows or denies it, so there is no deny, prompt and rerun
    cycle.
  - **Full audit.** Every access can become a log entry.

  Known-allowed paths take the fast path (FUSE passthrough where the
  kernel supports it).
- **macOS host:** a Seatbelt profile generated from path rules. Violations
  produce a prompt and then a rerun, as Pi's sandbox does today. Prompting
  at access time is not a goal on macOS.
- **Network:** deny by default, with a host allowlist and interactive host
  prompts. Secrets are passed as sentinels in the environment and
  substituted by an egress proxy, only for allowed hosts (as in Pi).
- **Policy model:**
  - Path rules per mode.
  - Grants: once, session or always. Session grants are log entries.
  - Secret paths are denied even under broad grants.
  - A protected write layer covers `h`'s own config.
  - Sandbox profiles are triggered by command name.
  - An unsandboxed escape hatch requires confirmation for every call.
- **Containers:** tools run through `exec` in a per-session container or
  devcontainer. The runtime (podman, docker, Apple `container`) is decided
  when this milestone arrives.

### Permission prompts and questions

- Prompts go to every attached client. The first answer wins, and the
  other clients see the prompt as resolved.
- With no client attached, `h` sends a notification (desktop, phone,
  chat).
- In autonomous sessions, a per-session policy decides what happens
  instead: queue the prompt for a remote answer, wait with a timeout, or
  deny automatically. An unattended session never blocks indefinitely.

### Clients and UI

- **TUI:** a full-screen app on the alternate screen, with panes and
  overlays, switchable layouts, module-provided widgets (sidebar, footer
  items, pickers) and clickable elements. A likely library is ratatui;
  confirm it in M2.
- **Zellij:** one TUI client per pane or tab. `h` opens panes with `zellij
  action`. The session list is a small picker client. There is no Zellij
  plugin.
- **Remote:** a WebSocket or HTTP API on the daemon. Transport and auth
  are open (see [O4](#o4-remote-transport-and-auth)). Clients, in order:
  1. a web UI served by the daemon (phone browser),
  2. the laptop TUI connecting remotely,
  3. a chat bridge (Telegram, Signal, Matrix),
  4. a native mobile app.

### Autonomy (R9)

- **Unattended long runs** never block. Prompts are queued or handled by
  policy (see above).
- **Triggered sessions:** cron, webhooks and GitHub events start sessions.
- **Goal loops:** the harness re-prompts until a check passes (tests pass,
  plan steps done).

### Extensibility (R13)

- In-tree Rust modules in a cargo workspace implement a hook trait and
  are switched on by config. Everything is compiled into the single
  binary.
- Hook points to start with:
  - request assembly (before a request),
  - after a tool call,
  - on each appended entry,
  - slash commands,
  - UI widgets,
  - permission decisions.

### Configuration

- **Reused as-is:** the Agent Skills format (`SKILL.md`), AGENTS.md and
  CLAUDE.md discovery, and an equivalent of `APPEND_SYSTEM.md`. The
  existing skills in `~/config/pi/skills` must work unchanged.
- **New formats:** settings, path rules, sandbox profiles and the network
  allowlist. Pi's versions are imported once.
- Pi sessions are not imported.

### Distribution

- One static executable each for Linux (x86_64, aarch64) and macOS
  (aarch64).
- Heavy optional parts (in-process inference) sit behind cargo features.

## Pi feature inventory

Nothing is dropped. Features are either needed before switch-over or come
later.

**Before switch-over:**

- Skills and AGENTS.md loading
- Sandbox and path permissions: grants, network allowlist, profiles,
  secret substitution
- Plan mode and explore mode: read-only modes via mode-state messages,
  `plan_path`, `submit_plan` and the fresh-session handoff
- The `question` tool
- Session name and "waiting for input" notifications
- Web tools: search and fetch

**Later:**

- Subagents (as child sessions)
- tuicr and crit integration
- The sidebar: loaded plans, skills and session grants
- Diagnostics: cache-debug, context usage, token rate and print system
  prompt. cache-debug is cheap to add early given principle 2.
- The foreign-thinking policy: drop, text or keep thinking blocks across
  models
- The i-have-adhd output mode
- codemode
- Input niceties: @-file completion, prompt history, footer pickers and
  pause

## Open decisions

### O1: Exposing extra capabilities

How does the model reach capabilities beyond bash, read, write and edit
without the tool schema list changing?

| Option | For | Against |
| --- | --- | --- |
| **Provider-native deferred tools** (Anthropic tool search or `defer_loading`; Claude Code's MCP tool search) | Native tool calling quality, parallel calls, structured arguments | Per-provider behavior. Providers without it need a fallback. Behavior through the CC bridge depends on CC. |
| **Own tool-call syntax** (calls written in text, parsed by `h`) | Works with every provider and bridge. Enabling a tool is an appended message. | Models are trained on native tool calling. Weaker reliability, no constrained decoding, `h` has to handle parsing and streaming edge cases. |
| `h <cmd>` subcommands called through bash | Already fits the four-tool surface. Works everywhere. | Was not preferred in grilling. Arguments go through shell quoting. |
| Declare every tool always and gate at call time (Pi's plan mode) | Simple, cache-stable while the set is fixed | Adding a tool mid-session breaks the cache. Every schema costs context. |

A hybrid is plausible: native deferral where it exists, and one fallback
everywhere else.

### O2: Session storage, JSONL or SQLite

The author leans towards JSONL.

| Option | For | Against |
| --- | --- | --- |
| **JSONL per session**, entries with a parent id | Append and fsync are crash-safe and simple. Greppable. Matches Pi. | Queries across sessions need an index. Tree lookups need replay or an in-memory index. |
| **SQLite**, one database | Queries across sessions, transactions, indexes | Less greppable, schema migrations, one file shared by all sessions |

Put the store behind a trait so the decision can wait until after M0.

### O3: Claude Code transport

| Option | For | Against |
| --- | --- | --- |
| **Spawn the `claude` CLI with stream-json** and reimplement the Agent SDK's thin protocol in Rust (control messages, interrupt, MCP) | Keeps the single executable. No Node runtime. Full control over abort and resume behavior. | The protocol is semi-internal and can change with Claude Code releases. Needs version pinning and a protocol test suite. |
| **Node sidecar using the Claude Agent SDK** | Officially supported API. Upstream absorbs protocol changes. The Pi bridge's code and know-how can be reused. | Breaks the single executable (R17). Needs Node at runtime. Slower startup for bridged sessions. A second process boundary to keep reliable. |

The Bridge trait hides this choice. M0 can start with either.

### O4: Remote transport and auth

It will be a WebSocket or HTTP API. Still open:

- reachability: a tailnet (Tailscale or WireGuard), a self-hosted relay
  that the daemon dials out to, or exposing the daemon directly,
- authentication: tailnet identity, a daemon token, or per-device keys.

### O5: Name

`h` is a placeholder.

## Milestones

Each milestone ends with something usable. The order up to switch-over is
a proposal. Revise it as you go.

| # | Milestone | Proves |
| --- | --- | --- |
| M0 | Single process: CC bridge in mirror mode, linear append-only log, own system prompt, bash, read, write and edit through MCP (unsandboxed), line-mode client | Mirror log, aborting mid-tool without losing the cache, resuming after a crash, ids of parallel calls |
| M1 | Daemon plus client protocol over a unix socket, multiple sessions, restart resumes, Zellij pane opening, cache-debug | R5, R10, R14 |
| M2 | Full-screen TUI: layouts, module widgets, mouse | R4 |
| M3 | Skills and AGENTS.md, session name, notifications, the question capability, the module hook trait | Config compatibility, R13 |
| M4 | Host sandbox: macOS Seatbelt plus path rules and grants; Linux namespaces plus FUSE with prompts at access time and audit; network allowlist and secret proxy | R6 (host) |
| M5 | Capability toggling (decide O1), plan and explore modes, web tools | R3 |
| M6 | OpenAI-compatible local provider (owned transcript), tree branching | R1 (tree), R11. **Switch-over.** |
| Later | Subagents · containers and devcontainers · remote API and web UI · autonomy (policy, triggers, goal loops) · chat bridge · tuicr and crit · sidebar and diagnostics · Anthropic, OpenAI and Gemini providers · Antigravity ACP · in-process inference · native app | |

## Risks

- **Claude Code protocol drift** (O3, stream-json option): bridge breakage
  after CC updates. Pin the version and keep a protocol test suite.
- **Own system prompt on the Claude subscription:** verify that Claude Code
  accepts a full system prompt replacement under subscription auth, and
  that the model behaves well without CC's preset.
- **FUSE cost:** latency on hot paths (builds, `node_modules`), and
  deadlocks if the daemon itself touches the FUSE view while a prompt
  blocks. This needs a passthrough fast path and strict separation of
  daemon I/O.
- **Antigravity ToS:** the account is at risk. Unmodified binary,
  interactive use and no credential access only.
- **Weaker sandbox on macOS:** no prompt at access time and no bash-level
  file audit.
- **Scope:** the requirement list is large. Keep each milestone shippable
  and resist building later milestones early.
