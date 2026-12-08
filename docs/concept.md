# `h`: a personal AI harness in Rust

Concept and requirements, distilled from grilling sessions on 2026-12-03 and
2026-12-07.
`h` is a placeholder name. This document records decisions and open
questions. It is not a stable spec: the harness only has to work for its
author.

## Goal

Replace the current setup, Pi plus about 26 custom TypeScript extensions
(`~/config/pi/extensions`), with a harness in Rust that:

- runs every session of a machine in one local server and survives restarts and crashes,
- bridges third-party harnesses (Claude Code first) without losing the prompt cache,
- sandboxes tool execution on the host and in containers,
- can be controlled remotely and can run unattended,
- lets sessions supervise other sessions, on any connected machine,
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
| R6 | Sandboxing: containers and devcontainers, plus host sandboxing. On Linux, file access can be intercepted and prompted for at access time. |
| R7 | Very few built-in tools. |
| R8 | Sessions can be controlled remotely over the internet. |
| R9 | Sessions can run autonomously. |
| R10 | The multi-session UI is Zellij. |
| R11 | Multiple API providers. |
| R12 | Optional in-process LLM inference, so LM Studio is not needed. |
| R13 | Extensible by recompiling. No stable extension API. |
| R14 | Fast startup: a client attaches to a running daemon in under 50 ms, measured from process start to first frame. A cold start that includes the daemon takes under 300 ms. |
| R15 | Google subscription models through Antigravity. |
| R16 | Built incrementally from a small working base. |
| R17 | Ideally distributed as a single executable. |
| R18 | Runs on Linux and macOS. |
| R19 | No cross-platform GUI framework. Every frontend implements a pre-defined set of UI elements itself. Only the data model is shared. |
| R20 | Image support: images in user messages and in tool results. |
| R21 | Stretch goal: decision models (such as Jev) for auto-permissions, routing and decisions on demand. |
| R22 | Stretch goal: voice in and voice out, for a spoken conversation with a session. |
| R23 | Mermaid diagrams in model output are drawn in the terminal. |
| R24 | Modes (execute, plan, explore) are defined as data: allowed tools, sandbox restrictions and a prompt. The core has no logic for a specific mode. |
| R25 | Sessions can control other sessions through tool calls: create, list, inspect, wait for a turn to end, subscribe, answer questions, send messages, interrupt, pause and resume. A supervising session can look after other sessions. |
| R26 | There can be several daemons, one per machine that runs sessions. A relay connects them, so clients and session control reach every daemon. |
| R27 | Sessions can be paused at once, without waiting for the turn to end, and resumed later, also after a reboot. Open questions stay open. Stopping the daemon pauses every session. |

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
   app all use the same client protocol. They share its data model, not
   UI code.
5. **Functional core, imperative shell.** Session replay, policy decisions
   and prompt assembly are pure. Providers, sandbox, file interception,
   sockets and processes form the shell.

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
  relay[Relay]
  others[Other daemons]
  clients -- unix socket --> sessions
  clients -- WS --> relay
  daemon -- dials out --> relay
  others -- dial out --> relay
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
- On restart the daemon keeps only disk state. A SIGTERM pauses every
  session before the daemon exits (see
  [Pause and resume](#pause-and-resume-r27)). After a crash or SIGKILL,
  turns that were running are recorded as interrupted and can be
  resumed. Bridged sessions resume through the bridged harness's own
  resume. Worker processes that outlive the daemon are a possible later
  upgrade.
- Until then, tool processes die with the daemon, so a command cannot
  keep changing the working tree after its turn was recorded as
  interrupted. On Linux this is a process group plus a parent-death
  signal. On macOS a small supervisor kills the group when its pipe to the
  daemon closes. On recovery the daemon kills any leftovers before it
  marks their turn as interrupted, or finishes the pause when a `Paused`
  entry was already written.

### Multiple daemons (R26)

- There is one daemon per machine that runs sessions, for example a
  laptop, a home server and a cloud machine. The daemons are peers.
- A session lives on exactly one daemon. That daemon runs its model
  calls, its bridge process, its tools and its log. Credentials stay on
  the machine that uses them.
- Containers and devcontainers stay execution environments of their
  host's daemon. They do not run a daemon of their own.
- Session ids are global: a daemon id plus an id that is unique on that
  daemon. The daemon id is random, generated on the first start and
  stored in the data directory. M0 already writes ids in this form, so
  connecting daemons later changes no ids.
- Every daemon dials out to one self-hosted **relay**. Daemons dial out,
  so this works behind NAT. The relay routes traffic between daemons and
  remote clients and authenticates both. It stores no session state. Auth and how much the
  relay may see are open (see [O4](#o4-remote-auth-and-relay-trust)).
- Local clients still connect to their own daemon over the unix socket.
  They reach sessions on other daemons through their own daemon, which
  forwards over its relay connection. A local client therefore keeps one
  connection and needs no relay credentials.
- A daemon works without the relay. Its clients then list only its own
  sessions. Remote clients, the session list across daemons and session
  control across daemons need the relay.
- The session list in a client spans all connected daemons.
- Sessions do not move between daemons. To continue on another machine,
  use the "fresh session from summary or plan" handoff into a new session
  on the other daemon.

### Session

- Append-only. Every entry has an id and a parent id, which forms a tree,
  as in Pi. Branch heads are derived, not stored separately.
- Each entry is written durably before it takes effect (fsync per entry).
  File-access audit entries are the exception: they are appended without
  their own fsync and become durable with the result entry of the tool
  call that caused them.
- Subagents are child sessions in the same daemon, linked to their parent.
  They inherit the parent's permission policy. The parent's mode at the
  moment a child starts bounds the child for as long as it runs (see
  [Modes](#modes-r24)). They can be attached and inspected like any other
  session, for example in their own Zellij pane. Session control can
  start children as well (see [Session control](#session-control-r25)).
- No automatic compaction. Instead there is a manual `/compact` and a
  "fresh session from summary or plan" handoff (the Pi plan handoff).
- Bridged sessions are **mirrors**: the bridged harness's transcript is
  authoritative. `h` records its events plus a mapping between entries and
  the bridged session's ids. Navigating the tree in a bridged session uses
  the harness's own resume-at or fork.
- The bridged harness has already acted when `h` sees an event, so a
  crash can leave the two transcripts disagreeing. On resume the last
  entry that both sides have wins: `h` resumes the harness at that entry
  with resume-at. A tail that only one side has is abandoned. In `h`'s
  log it stays as a branch that is no longer the head. Recovery does not
  read the harness's session file.
- Switching a session to another provider works in both directions and is
  a one-time transcript conversion. That cache miss is accepted. Switching
  from an owned transcript into a bridge means `h` writes the bridged
  harness's session file, which ties `h` to that file format.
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
    UserMessage { author: Author, message: UserMessage },
    AssistantMessage(AssistantMessage),
    ToolCall(ToolCall),
    /// The author is the harness for an executed tool, and whoever
    /// answered for a question.
    ToolResult { author: Author, result: ToolResult },
    TurnInterrupted(Interruption),
    /// A pause at the next turn boundary. A later `Paused` or `Resumed`
    /// settles it.
    PauseScheduled { author: Author },
    Paused(PauseCause),
    Resumed { author: Author },
    ModeChanged { mode: Mode, message: String },
    CapabilitiesChanged(CapabilitySet),
    GrantRecorded { author: Author, grant: Grant },
    FileAccessed(FileAccess),
    Subscribed(SessionId),
    Unsubscribed(SessionId),
    BridgeEvent(BridgeEvent),
    Module { module: ModuleId, payload: serde_json::Value },
}

/// Who wrote an input or made a decision. The model is never an author:
/// the kinds it produces fix their author. Only the log records it, so
/// input from a supervising session reaches the model as an ordinary
/// user message.
enum Author {
    User(ClientId),
    Session(SessionId),
    Trigger(TriggerId),
    Harness,
}

/// Why a session is paused. Resuming a session also resumes the
/// children whose cause names it.
enum PauseCause {
    /// A user, a supervising session or, after a SIGTERM, the harness.
    By(Author),
    WithParent(SessionId),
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
- `h` supplies the system prompt: AGENTS.md, the skills list and `h`
  conventions. Claude Code's preset prompt is not used.
- Claude Code still assembles the request, so principle 2 only holds if
  its additions are stable. M0 pins them and lists what remains:
  - Claude Code loads no instruction files itself, because `h` already
    does.
  - Auto-compaction is off.
  - The tool-search mode is fixed.

  `h` cannot see the request, so cache-debug for a bridged session reads
  the usage counters only.
- **State changes** (mode, capabilities) are queued and attached to the
  next user message or the next tool result, whichever comes first. A
  standalone message would start a model turn of its own.
- **Aborting without losing the cache:**
  - The pending MCP tool call gets a real result: "aborted by user", with
    any partial output.
  - Claude Code receives an interrupt control message, so it closes the
    turn itself.
  - The process is only killed if it does not respond.
  - Siblings of a parallel batch that already finished keep their real
    results. Only the unfinished ones are marked as aborted.
  - The cache counts as kept when the first request after the abort
    reports `cache_read_input_tokens` that cover the prefix before the
    aborted turn.
  - The order of the first two steps is open: result first or interrupt
    first. M0's first experiment tries both, and this document then
    records the winner.
  - The same criterion applies to an abort while the model streams, with
    no tool call pending.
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
  - A [Google reply on the AI developers forum](https://discuss.ai.google.dev/t/tos-clarification-dsh-antigravity-acp/199574/2)
    (2026-11-11) says running the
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
  name, subagent, session control, tuicr, crit, and others) are toggled
  per mode and session without changing the tool schema list. A toggle
  is an appended hidden message plus enforcement at call time. How the extras are exposed is
  open (see [O1](#o1-exposing-extra-capabilities)).
- File access detection (for example, which skills were read) should not
  depend on the tool. File interception on Linux (see
  [O6](#o6-linux-file-interception)) sees accesses made through bash too.
  On macOS, detection is limited to the read tool and parsed commands.

### Modes (R24)

- A mode (execute, plan, explore) is a value, not code. The core never
  names a specific mode. It reads the fields of the current mode and
  applies them, so adding a mode means adding a value.
- The modes are a table compiled into the binary. Nothing loads them from
  config. The table marks one mode as the default. A new session starts
  in it, and session start appends its `ModeChanged` entry like any other
  mode change.
- A mode encodes:
  - **Prompt:** the mode's part of the hidden message that is appended
    when the session enters the mode. A pure function renders that
    message from the mode and the session's capability toggles
    (principle 5), so it only names capabilities that can be called. The
    message describes the complete state and says that it supersedes
    earlier mode messages, so leaving a mode needs no text of its own.
  - **Capabilities:** which of the four tools and which extra
    capabilities may be called. The schemas stay declared (principle 2).
    A call outside the set is rejected at call time. The session's own
    toggles apply as well: a capability can be called when both the mode
    and the session allow it.
  - **Sandbox restrictions:** path rules to start with, for example a
    read-only working tree in plan mode. Whether a mode can also restrict
    the network or the unsandboxed escape hatch is decided in M5.
- A mode sets what is allowed while it is active, so a mode change can
  widen or narrow that. Secret paths, the protected write layer and the
  confirmation for the escape hatch hold in every mode.
- Narrowing only exists for child sessions. A child has two layers of
  limits: its own, and the parent's from the moment the child starts. A
  call needs both layers to allow it. The layers are never merged into
  one value. A later mode change in the parent does not reach a running
  child.
- Behavior that looks specific to a mode belongs to a capability.
  `submit_plan` and the fresh-session handoff are part of the plan
  capability. The plan mode's capability set contains it; the mode adds
  no logic. The capability, not the core, names the mode that the
  handoff session starts in.
- A `ModeChanged` entry holds the whole definition and the rendered
  message, not an id. Replay then does not depend on the table in the
  binary, and a recompile that edits a mode's prompt or the rendering
  cannot change a message the model already received (principles 1 and
  2).
- A session keeps the limits from its entry until its next mode change.
  A recompile that changes a mode's limits therefore does not reach a
  resumed session, and the limits always agree with the message the
  model was given.
- **Subagent types** probably build on the same data. A subagent type
  would name a mode and add what only a child session needs: a
  description for the parent model to choose by, a task prompt, and a
  default model and thinking level. The explore subagent is then a child
  session that starts in the explore mode. How much the two share is open
  (see [O8](#o8-modes-and-subagent-types)).

Sketch of the mode type. This is illustrative, not final:

```rust
struct Mode {
    id: ModeId,
    label: String,
    prompt: String,
    limits: Limits,
}

/// What a session may do. It is one value so that a mode and a subagent
/// type can share it, and so that a child session can hold its parent's
/// limits as a second layer.
struct Limits {
    capabilities: CapabilitySet,
    path_rules: Vec<PathRule>,
}
```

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
  daemon intercepts file access by the sandboxed process. That serves two
  goals:
  - **Prompt at access time.** A syscall on an unknown path blocks until
    the user allows or denies it, so there is no deny, prompt and rerun
    cycle.
  - **Full audit.** Every access can become a log entry.

  The mechanism is open (see [O6](#o6-linux-file-interception)).
  Known-allowed paths need a fast path that does not go through the
  daemon.
- **macOS host:** a Seatbelt profile generated from path rules. Violations
  produce a prompt and then a rerun, as Pi's sandbox does today. Prompting
  at access time is not a goal on macOS.
- **Network:** deny by default, with a host allowlist and interactive host
  prompts. Secrets are passed as sentinels in the environment and
  substituted by an egress proxy, only for allowed hosts (as in Pi).
- **Policy model:**
  - Path rules per mode (see [Modes](#modes-r24)).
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
  instead: queue the prompt for a remote answer, delegate it to a
  supervising session, wait with a timeout, or deny automatically. An unattended session never blocks indefinitely.
- A supervising session can answer questions like an attached client,
  and permission prompts only when the session's policy delegates them
  (see [Session control](#session-control-r25)). The first answer wins
  here too, and attached clients show who answered.
- A supervising session does not count as attached for notifications.
  With no client attached, `h` notifies the user even when a supervisor
  may answer.
- A pause keeps open questions, and prompts that block no process, open
  until the session resumes (see
  [Pause and resume](#pause-and-resume-r27)).

### Pause and resume (R27)

- A pause stops a session at once, without waiting for the turn to end,
  and keeps what is needed to continue it later, also after a reboot.
  Open questions stay open.
- There are two variants:
  - **Pause now** (`/pause`) stops the session as described below.
  - **Pause at the next boundary** (`/pause next`) lets the running tool
    batch finish and pauses before the next model request. Nothing is
    killed. If the turn ends first, the session pauses at the end of the
    turn. `/resume` cancels it before the boundary, and `/pause` turns it
    into a pause now. A bridged harness runs its loop itself and sends
    the next request as soon as it has the results. There the boundary
    pause interrupts that request, which counts as an aborted reply.
- Pausing a session pauses its children. Resuming it resumes the children
  that were paused with it. A child that was paused on its own stays
  paused.
- **Pause all** (`h pause --all`) pauses every session on the local
  daemon, then the daemon exits. A SIGTERM to the daemon does the same,
  so shutting down or logging out pauses everything without a command.
  Only a crash or SIGKILL leaves turns interrupted (see
  [Process model](#process-model)). Sessions on other daemons are not
  affected.
- **Pause now, step by step:**
  1. The `Paused` entry is appended first. If the daemon dies during the
     next steps, recovery finishes the pause instead of marking the turn
     as interrupted.
  2. A streaming reply is aborted with the cache-preserving abort (see
     [Claude Code bridge](#claude-code-bridge)).
  3. Running tool calls get a grace period to finish:
     `pause.grace` (default 30 s) for a pause by command or by a
     supervisor, `pause.shutdown_grace` (default 3 s) after a SIGTERM,
     because the OS sends SIGKILL soon after. Calls still running then
     are killed. Their result says that a pause stopped them after the
     grace period and contains the partial output. Calls that finished
     keep their real results.
  4. A permission prompt that blocks a running process (a file prompt on
     Linux, a network host prompt) ends with that process. A prompt that
     blocks nothing, such as the macOS prompt before a rerun, stays open
     like a question.
  5. A bridged session's harness process is stopped once it has its
     results and the interrupt. This happens on every pause, so resume
     always uses the harness's own resume, as after a restart.
- **Open questions** stay open across the pause and across restarts.
  Clients show them while the session is paused. In an owned transcript
  the tool call stays without a result until it is answered. How a
  bridged session keeps the call open while its harness process is
  stopped is open (see
  [O10](#o10-open-questions-across-a-pause-in-a-bridge)).
- **A partial reply** is handled by a setting per provider and bridge:
  - **Redo** (the default): the partial reply is dropped. It stays in the
    log as a branch that is no longer the head. On resume the step is
    repeated: an owned transcript sends the same request again, and a
    bridged session resumes its harness at the entry before the partial
    reply.
  - **Continue:** the partial reply is kept, and on resume the model is
    asked to continue it.
- **Resuming:** a paused session stays paused, also across restarts,
  until one of these resumes it:
  - `/resume` in the session, or `h resume --all`,
  - a message from a user or a supervising session,
  - an answer to one of its open questions, from a user or a supervising
    session.

  Other input, such as supervisor wake-ups and triggers, is queued until
  the session resumes. Answering a child's question resumes only that
  child and its children. The session list marks paused sessions.
- **What the model sees:** the model learns about a pause only when the
  pause killed a tool call or aborted a reply. On resume, a hidden note
  with the start and end of the pause is attached to the next input, like
  a state change. A bridged session whose turn was interrupted needs a
  message to continue at all, and the note is that message. A pause that
  killed and aborted nothing is invisible to the model.
- A supervising session can pause and resume sessions through the steer
  capability (see [Session control](#session-control-r25)).
- Paused time does not count against wall-time budgets or prompt
  timeouts (see [Autonomy](#autonomy-r9)).

### Clients and UI

- **Shared data model, bespoke frontends (R19):** there is no
  cross-platform GUI framework. The client protocol defines a fixed set
  of UI elements as data, for example transcript, prompt, picker, sidebar
  section and footer item. Each frontend implements these elements
  itself, in the way that suits its platform, and may leave out elements
  it cannot show. Modules contribute widgets as data built from these
  elements, so a module widget needs no frontend-specific code.
- **TUI:** a full-screen app on the alternate screen, with panes and
  overlays, switchable layouts, module-provided widgets (sidebar, footer
  items, pickers) and clickable elements. A likely library is ratatui;
  confirm it in M2.
- **Zellij:** one TUI client per pane or tab. `h` opens panes with `zellij
  action`. The session list is a small picker client. There is no Zellij
  plugin.
- **Remote:** a WebSocket or HTTP API on the daemon, reached through the
  relay (see [Multiple daemons](#multiple-daemons-r26)). Auth and relay
  trust are open (see [O4](#o4-remote-auth-and-relay-trust)). Clients, in
  order:
  1. a web UI, served by the relay or by a daemon (phone browser),
  2. the laptop TUI connecting remotely,
  3. a chat bridge (Telegram, Signal, Matrix),
  4. a native mobile app.

### Autonomy (R9)

- **Unattended long runs** never block. Prompts are queued or handled by
  policy (see above).
- **Triggered sessions:** cron, webhooks and GitHub events start sessions.
- **Goal loops:** the harness re-prompts until a check passes (tests pass,
  plan steps done).
- **Budgets:** per-session limits on turns, tokens and wall time stop
  runaway loops, including chains of supervisor wake-ups. A created
  session draws on its creator's budget. Hitting a limit notifies the
  user. Paused time does not count as wall time.

### Session control (R25)

- A session can control other sessions through tool calls. A supervising
  session can then look after others: watch them, answer their questions,
  keep them going and start new ones.
- The tools form four capabilities, toggled per mode and session like
  every other extra (see [Tools and capabilities](#tools-and-capabilities)):
  - **observe:** list sessions, inspect a session (status, pending
    questions and delegated permission prompts, recent entries), wait
    for an event, subscribe and unsubscribe.
  - **steer:** send a message, answer a question or a delegated
    permission prompt, interrupt a turn, pause and resume a session
    (see [Pause and resume](#pause-and-resume-r27)).
  - **create child:** start a child session. It is bounded by its
    creator's limits, like a subagent (see [Modes](#modes-r24)).
  - **create independent:** start an ordinary top-level session with a
    mode of its own.

  Changing another session's mode and archiving a session are left out
  for now.
- The plan and explore modes leave out steer and create independent.
  Both would let a read-only session cause writes in another session.
  create child stays safe in every mode, because the child is bounded by
  its creator.
- The subagent capability stays separate. It is the short path: start a
  child, wait, return its final message. The create child capability
  starts children too, for long-running work that a supervisor steers.
- A child stays on its creator's daemon, so the two layers of limits never
  cross machines. An independent session can be created on any daemon,
  subject to [O9](#o9-permissions-for-remote-session-control).
- **Events** are what a supervisor waits for: a watched session ends a
  turn (also when the turn is interrupted or paused), asks a question or
  raises a delegated permission prompt.
- **Waiting** works in two ways:
  - `wait` blocks the tool call until the next event, up to a short
    timeout.
  - For longer waits the supervisor subscribes and ends its turn. A long
    blocking call has no advantage: it holds the turn open, and the
    prompt cache expires during the wait. An event is appended to the
    supervisor's session as a message, which starts a new turn. During a
    running turn it is queued like user input.
  - Subscriptions are entries in the supervisor's log, so replay restores
    them after a restart. Each wake-up message records the watched
    session's last entry id, so replay also restores how far events were
    delivered. Events missed while a daemon was down or unreachable
    arrive as one catch-up message.
- **Author:** input from a supervisor is recorded in the supervised
  session's log with the supervising session as its author. The supervised
  model sees an ordinary user message.
- **Prompts:** a supervisor answers questions like any attached client.
  It answers permission prompts only when the supervised session's policy
  delegates them. Fixed policy rules still run first, and the unsandboxed
  escape hatch always needs a human.
- **Other daemons:** session control reaches sessions on other daemons
  through the relay, but needs additional permissions. Which ones is open
  (see [O9](#o9-permissions-for-remote-session-control)).
- **Loops:** wake-ups can chain, and supervisors can supervise
  supervisors. There are no structural limits. Budgets stop runaway loops
  (see [Autonomy](#autonomy-r9)).

### Diagrams (R23)

- The TUI draws top-level `mermaid` code blocks in assistant output as
  box-drawing art, as Pi does with the `lovely-mermaid` package. That
  covers every place where the TUI shows assistant markdown, including
  summaries. Thinking is not drawn.
- The log and the protocol carry the markdown source only. Each frontend
  draws the diagram as its platform allows (R19): the TUI as box-drawing
  art, the web UI with mermaid.js.
- The client draws, not the daemon, because the result depends on the
  width of the pane. The renderer is a pure function from source and
  width to styled text (principle 5).
- The `interactive-mermaid` skill must work unchanged. It fixes the
  behavior the model relies on:
  - the nine diagram types: flowchart, sequence, state, class, ER,
    gitGraph, timeline, mindmap and pie,
  - a diagram that is wider than the message area is shown as source,
  - a diagram with a parse warning is shown as source, but only once the
    message is complete. While it streams, the TUI draws what it has,
  - `click` and `link` targets become clickable labels,
  - `classDef` colors are painted.
- A setting turns the drawing off.
- The renderer is Rust code compiled into the binary (R17). It is not on
  the startup path (R14). Which renderer is open (see
  [O7](#o7-mermaid-renderer)).

### Images (R20)

- Images can appear in user messages (pasted or attached) and in tool
  results (read on an image file).
- Each frontend shows them as its platform allows (R19).
- This comes after switch-over.

### Decision models (R21, stretch goal)

A decision model such as
[Jev](https://www.langchain.com/blog/building-a-harness-with-jev) does not
generate text. It reads a state and one question with fixed options, and
returns a probability for each option. Three uses:

- **Auto-permissions:** the decision model answers permission prompts with
  allow, deny or "ask the user". Fixed policy rules still run first:
  secret paths stay denied and the unsandboxed escape hatch still needs
  confirmation. Below a confidence threshold the prompt goes to the user,
  or to the session's policy when nobody is attached.
- **Routing:** it picks the model or thinking level for a task, for
  example for a subagent.
- **On demand:** a capability lets the model put a question with options
  to the decision model.

Every decision is a log entry, with its options and probabilities.

### Voice (R22, stretch goal)

- **Voice in:** dictation into the input.
- **Voice out:** replies are spoken, so a session can be driven as a
  hands-free conversation.
- The session and the protocol stay text. Where recognition and synthesis
  run is open: in the frontend, or in the daemon next to in-process
  inference (R12).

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
- Pause: at once or at the next turn boundary, kept across restarts
  (see [Pause and resume](#pause-and-resume-r27))
- Mermaid diagrams drawn in the transcript, with the `interactive-mermaid`
  skill unchanged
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
- Input niceties: @-file completion, prompt history and footer pickers
- Images in user messages and in tool results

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

Until M5 decides this, the `question` capability from M3 uses the last
option provisionally: it is declared as a tool from session start.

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

### O4: Remote auth and relay trust

It will be a WebSocket or HTTP API, reached through a self-hosted relay
that every daemon dials out to (see
[Multiple daemons](#multiple-daemons-r26)). Still open:

- authentication of daemons and clients at the relay: per-device keys or
  a token,
- how much the relay sees: a trusted relay that terminates TLS and sees
  plaintext, or end-to-end encryption between devices, where the relay
  only forwards ciphertext. End-to-end encryption is safer on a rented
  server, but the web UI then needs keys in the browser.

### O5: Name

`h` is a placeholder.

### O6: Linux file interception

How does the daemon intercept file access on a Linux host, so it can
prompt at access time and audit (R6)?

| Option | For | Against |
| --- | --- | --- |
| **FUSE over unknown paths**, allowed paths bind-mounted | Any syscall on an unknown path blocks until answered. Allowed paths have no per-access cost. | Audit covers only the paths behind FUSE. Deadlocks if the daemon touches the FUSE view while a prompt blocks. FUSE passthrough is no general fast path: it [needs `CAP_SYS_ADMIN` and covers only read, write, splice and mmap](https://docs.kernel.org/filesystems/fuse/fuse-passthrough.html), so lookup, getattr and readdir still reach the daemon. |
| **seccomp user notification** on the open family; the daemon opens the file and injects the descriptor | No filesystem layer. Prompts at access time. Sees every intercepted syscall. | A round trip to the daemon per intercepted call. Every path-taking syscall needs its own handling. The path argument cannot be trusted after the check, which is why the daemon has to open the file itself. |
| **Landlock plus prompt and rerun** | Simplest. Same model as macOS. No cost on allowed paths. | No prompt at access time and no bash-level audit. |

Full audit and a fast path exclude each other on the same path, so the
choice also decides how much is audited. Decide when the Linux sandbox
milestone arrives.

### O7: Mermaid renderer

Which Rust renderer draws the diagrams (R23)? Pi's `lovely-mermaid` is
TypeScript, so it cannot be compiled in. Its README (checked 2026-12-03)
says it began as a byte-faithful port of the Rust renderer in the Grok
CLI
([xai-org/grok-build](https://github.com/xai-org/grok-build),
`crates/codegen/xai-grok-markdown/src/mermaid.rs`, Apache-2.0) and has
since diverged: lenient parsing built for streaming, color spans, author
classes and grapheme-correct width.

| Option | For | Against |
| --- | --- | --- |
| **Vendor the Grok CLI renderer** and add what is missing | Already Rust, with the layout that `lovely-mermaid` descends from, so output stays close to Pi's | The additions of `lovely-mermaid` have to be ported back. Its coverage of the nine types is unchecked. |
| **Port `lovely-mermaid` to Rust** | Same behavior as Pi, so the skill's measured widths and failure rules stay true | The largest amount of work. The port has to follow upstream by hand. |
| **An existing crate** (for example `mermaid-text`, `mmdflux`) | No renderer to maintain | Different layout and type coverage, so the skill's rules no longer match. No candidate has been evaluated. |

Decide in M2. The check is the skill: its rules have to hold for the
chosen renderer.

### O8: Modes and subagent types

A mode and a subagent type both say which capabilities are allowed, how
the sandbox is narrowed and what the model is told (R24). How much do they
share?

| Option | For | Against |
| --- | --- | --- |
| **A subagent type names a mode** and adds a description, a task prompt and a default model and thinking level | One definition for the explore mode and the explore subagent. One place that enforces limits. A child session is an ordinary session in a mode. | A type whose limits match no interactive mode needs a mode of its own, which the mode switcher then has to hide. |
| **Both hold a `Limits` value**, in two separate tables | Each table has only the fields it needs | Two definitions to keep equal when a mode and a type mean the same limits |
| **One table**: every mode can be started as a subagent | The smallest model | Modes get fields that only subagents use (description, model). Types get a label for a switcher they never appear in. |

Decided for every option: how the parent's mode bounds the child. A
session in plan mode must not get a subagent that writes, so a child has
two layers of limits, its own and the parent's from the moment it starts,
and a call needs both to allow it. A later mode change in the parent does
not reach a running child.

Decide when the subagent milestone arrives. Until then M5 keeps
capabilities and sandbox restrictions in one `Limits` value, which every
option can use.

### O9: Permissions for remote session control

Controlling a session on another daemon needs more than the session
control capabilities (R25). What else?

| Option | For | Against |
| --- | --- | --- |
| **A grant per target daemon**: the first call that targets daemon B raises a permission prompt, answered with once, session or always | Reuses the grant model | Decided on the supervisor's side only. Daemon B has no say. |
| **A separate capability** for remote session control, toggled per mode or session | No prompts | All or nothing across daemons |
| **Both**: the capability, plus a grant per target daemon | Two independent checks | Most friction |
| **The target daemon decides**: daemon B lists which daemons or sessions may control its sessions | The machine that runs the controlled session decides | Config on every daemon |

Decide when session control and the relay both exist.

### O10: Open questions across a pause in a bridge

A pause stops a bridged session's harness process (see
[Pause and resume](#pause-and-resume-r27)). An open question is a pending
MCP tool call in that process. How does it stay open?

| Option | For | Against |
| --- | --- | --- |
| **Placeholder result, answer as a message**: at pause the call gets a result that says the question stays open and the answer comes as a message. After resume the answer is sent as a user message. | Touches no harness file. Every call has a result, which the Pi bridge lessons require for the cache. | The model sees a placeholder and a later message instead of one tool result. |
| **`h` writes the real result into the harness's session file** before it resumes the harness | The transcript looks as if there had been no pause | `h` edits the harness's file format on every resume with an open question. Provider switches already accept this, but they are rare. |

Decide in M3 by experiment: for each option, check that the cache prefix
before the question survives, measured in cache-read tokens as for the
abort.

## Milestones

Each milestone ends with something usable. The order up to switch-over is
a proposal. Revise it as you go.

| # | Milestone | Proves |
| --- | --- | --- |
| M0 | Single process: CC bridge in mirror mode with pinned CC settings, linear append-only log with global session ids, own system prompt, bash, read, write and edit through MCP (unsandboxed), line-mode client | Mirror log, aborting mid-tool without losing the cache (measured in cache-read tokens, abort order decided), resuming after a crash, ids of parallel calls |
| M1 | Daemon plus client protocol over a unix socket, multiple sessions, restart resumes, Zellij pane opening, cache-debug, a minimal OpenAI-compatible provider (owned transcript, text and the four tools) | R5, R10, R14, one session core for both transcript modes |
| M2 | Full-screen TUI: layouts, module widgets, mouse, mermaid diagrams in the transcript (decide O7) | R4, R23 |
| M3 | Skills and AGENTS.md, session name, notifications, the question capability (an always-declared tool, provisional until O1), the module hook trait, pause and resume with pause all and SIGTERM (decide O10) | Config compatibility, R13, R27 |
| M4 | Host sandbox on macOS: Seatbelt plus path rules and grants; network allowlist and secret proxy | R6 (host, macOS) |
| M5 | Capability toggling (decide O1), modes as data (execute, plan, explore), web tools | R3, R24 |
| M6 | OpenAI-compatible local provider at parity with the bridge (capabilities, modes), tree branching | R1 (tree), R11. **Switch-over.** |
| Later | Linux host sandbox: namespaces plus file interception with prompts at access time and audit (decide O6) · Subagents (decide O8) · session control for supervising sessions (decide O9) · containers and devcontainers · relay, multiple daemons, remote API and web UI (decide O4) · autonomy (policy, triggers, goal loops, budgets) · chat bridge · tuicr and crit · sidebar and diagnostics · Anthropic, OpenAI and Gemini providers · Antigravity ACP · in-process inference · native app · images · stretch goals: decision models, voice | |

## Risks

- **Claude Code protocol drift** (O3, stream-json option): bridge breakage
  after CC updates. Pin the version and keep a protocol test suite.
- **Own system prompt on the Claude subscription:** verify that Claude Code
  accepts a full system prompt replacement under subscription auth, and
  that the model behaves well without CC's preset.
- **Cost of file interception on Linux** (O6): latency on hot paths
  (builds, `node_modules`). With FUSE there are also deadlocks if the
  daemon itself touches the FUSE view while a prompt blocks. This needs a
  fast path for allowed paths and strict separation of daemon I/O.
- **Antigravity ToS:** the account is at risk. Unmodified binary,
  interactive use and no credential access only.
- **Weaker sandbox on macOS:** no prompt at access time and no bash-level
  file audit.
- **Supervisor loops:** wake-ups between supervisors and workers can run
  up token costs unattended. Budgets have to exist before session control
  is used unattended.
- **Scope:** the requirement list is large. Keep each milestone shippable
  and resist building later milestones early.
- **Shutdown time:** after a SIGTERM the pause has to abort streams,
  stop bridge processes and write its entries before the OS sends
  SIGKILL. Recovery finishes an incomplete pause, but a bridged harness
  that got no results or interrupt can lose its prompt cache.
