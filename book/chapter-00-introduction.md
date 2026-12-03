# Chapter 0: Why I'm learning Rust by building a multi-agent harness

I'm learning Rust by building the thing I actually want: a continuously improving harness, one that can run a team of agents and can get better at a kind of task because it keeps what it learned. The loop is short. You send the messages so far and the tools the model is allowed to see. If the model answers with text, the turn is over. If it asks for a tool, you run the tool, append the result, and ask again. The harness is most of the work. A tutorial that introduces `struct` and then stops would teach the syntax and leave the design untested, because a real harness has to keep a conversation, call a tool, refuse a bad call, remember a fact, and hand work to another agent. Each of those problems forces a language feature at the moment it is needed, which is the pace this book uses.

What "keeps what it learned" means here is the set of stores the later chapters actually build. Sessions land on disk, memory is a file the agent can read back, a skill is a procedure it can write and reuse, reflection looks at a finished turn, and curation decides what is worth keeping. That is the closed loop [Hermes Agent](https://github.com/NousResearch/hermes-agent) already runs, and it is the loop this book rebuilds in Rust, one chapter at a time, with tests. Every chapter's demo runs offline. The exercises that belong to the harness live in `my-harness/tests/`. The finished reference for each step is in `steps/`.

By the last chapter you can point at four things, and then at one run that uses them together. One agent that talks, calls tools, and stops. Guardrails around that agent: approvals, a sandbox, a budget, and a recovery path when a call fails. The learning loop just named, so a later run can start from a memory and a skill instead of a blank prompt. And a team, plus a separate server that compares three ways of offering a large tool catalog. Chapter 53 is where that learning loop is actually run: the same task fails, the harness keeps a skill, and the second attempt passes. The model in that run is the fake one. The chapter says what that does and does not prove. The long inventory lives in [`book/book-outline.md`](book-outline.md).

The book grows two programs, and it keeps them apart on purpose. The harness decides what enters a prompt. The MCP gateway is a separate server the harness talks to as a client. The server holds a large catalog and, later, limits, a learned offer, pools, and a service front. Merging them would make every agent carry every tool. Chapters 5, 7, 8, 15, 23, 37, 42, and 51 are that server. They bind no socket. The other chapters copy the previous harness forward and add one module.

Rust shows up in sidebars when the design needs it. Nothing here assumes you've written Rust before. If you already have, the sidebars are short and the design is the point. Overhead in this book is measured without model latency. A number attached to a harness function is the cost of the function, not the cost of waiting on a provider.

**In this chapter**

- What this chapter decides
- 0.1 The loop
- 0.2 Two programs
- 0.3 The stores
- 0.4 What the language is for
- 0.5 How a chapter is built
- 0.6 Six parts
- 0.7 How to read
- Pitfalls
- Exercises

## What this chapter decides

The book commits to one harness that keeps what it learned, and to a second program that only offers tools. Sessions, memory, skills, and reflection are the stores behind that promise, and they arrive before any team exists. Curation, the librarian, and the eval suite come after those stores. Chapter 53 is the run where those stores share one task and a score is allowed to change. The gateway chapters stay on their own lineage, so a catalog lesson never rewrites the prompt.

A fact the agent learned does not get written into the front of the conversation. Hermes will not change the beginning of a conversation mid-session, because providers cache that prefix, and a changed prefix makes every later call slower and more expensive. Context compression is the single allowed exception. This book treats that as a constraint on every later chapter that wants to add a fact: the fact lands in a store, and the prompt prefix stays byte-stable. A later sentence that says it expected something is naming a wrong guess about a file, and the next sentence is the file. There is no diary in that sentence.

The toolchain is pinned. `rust-toolchain.toml` selects Rust 1.99.1 because Rust 1.100 moved test executables out of `target/debug/deps`. The step crates find sibling binaries by walking `current_exe()`, and that walk looks in the wrong directory on 1.100. 1.99.1 is the stable the book's CI last passed on. Chapters do not bump that pin to chase a newer compiler.

## 0.1 The loop

An agent, stripped of the product language, is that loop. The *harness* is everything around it that turns the loop from a demo into something you can leave running: talking to more than one model provider, defining and running tools, enforcing a budget so the agent cannot loop forever, recovering from rate limits and network errors, compressing the conversation when it gets too long, saving the session, letting a human interrupt, and, once there is more than one agent, handing work across, running it in parallel, and cancelling it cleanly.

Chapter 1 starts smaller than that list. A message is a role and some text. The roles at that point are three.

```rust
pub enum Role {
    System,
    User,
    Assistant,
}
```

That enum is `steps/ch01-1-messages`. `System` is the standing instruction. `User` is the person. `Assistant` is the model. Chapter 9 adds `Tool`, because a tool result has to sit in the same vec as the other messages or the next model call cannot see it. The loop this book is heading for lives in `steps/ch09-1-live`, in `run_loop`. Later sections of chapter 9 add validation, stall detection, and the rest. The shape of the turn is already this function.

```rust
pub async fn run_loop(
    messages: &mut Vec<Message>,
    provider: &dyn Provider,
    registry: &ToolRegistry,
    dispatcher: &Dispatcher,
    budget: &Budget,
    cancel: &CancelFlag,
    started: Instant,
) -> TurnOutcome {
```

Read the signature before the body. `messages` is a vector the caller owns. The loop borrows it, and the borrow is mutable, because a tool result has to be pushed onto that same vector. `provider` is a shared reference to something that implements `Provider`. The loop does not name OpenRouter, or the mock, in this signature. `registry` is the tools that exist. `dispatcher` is what runs a call. `budget` and `cancel` are how the turn stops when the model would have gone on. `started` is the clock the budget reads. The return value is a `TurnOutcome`: the events, the usage, and a `StopReason`.

`StopReason` in that crate has three variants: `Finished`, `Cancelled`, and `Budget`. The path that means "the model is done" is the empty tool-call list.

```rust
let requested = assistant.tool_calls.clone();
messages.push(assistant);
if requested.is_empty() {
    return TurnOutcome {
        events,
        usage,
        stop: StopReason::Finished,
    };
}
```

Walk one turn with that branch. The caller has already pushed a system message and a user message. `run_loop` asks the provider. The provider's `Done` event carries an assistant message. The loop pushes that message onto the vec, so the transcript grows by one. If `tool_calls` is empty, the assistant's text is the answer and the reason is `Finished`. The function returns. The caller still owns the vec, now one message longer.

If `tool_calls` is not empty, the loop asks the dispatcher to run them. Each result becomes a tool message, appended after the assistant message, and the loop asks the provider again with the longer vec. That is the whole agent. Budgets, approvals, memory, and teams are decisions about what may happen on either side of those lines. Chapter 9 is where the lines are built. This chapter only needs you to see that the harness is the code around them, and that the conversation is a value the loop borrows rather than a global it reaches for.

> **Rust sidebar: ownership, `&mut`, and `&dyn`**
>
> A value has one owner. `Vec<Message>` owns the messages. When the owner drops, the messages drop. `&mut Vec<Message>` is an exclusive borrow: for the duration of `run_loop`, the caller cannot also lend that vec to another task. Two agents that need to speak at once need two vecs, or a snapshot they can share without mutating it. Later chapters use `Arc` for the snapshot case. `Arc` keeps the allocation alive until the last handle drops, and the thing inside is shared, not exclusively borrowed.
>
> `&dyn Provider` is a shared borrow of a trait object. A trait is a set of methods. `Provider` is the method that completes a chat. The concrete type might be the mock or an HTTP client. The loop calls the method and does not name the type. Chapter 1 builds the trait and the `Event` enum the provider returns (`TextDelta`, `ToolCall`, `Usage`, `Done`, `Error`). The sidebar there is the one that walks `serde` and `async` on a small crate. This chapter only needs the reason the signature looks like this: the conversation is owned data, the provider is swappable, and a turn is a function that borrows both.

A gate runs before the provider call. Cancellation and the budget can return `Cancelled` or `Budget` without asking the model again. That check is why a stuck turn has a way out that is not "kill the process." The body of the check arrives with chapter 9. The signature already reserves the parameters, which is how you can see the design before the chapters that fill it in.

## 0.2 Two programs

The harness decides what enters a prompt. It knows the task, the context budget, and the prefix cache. Ordering of a revealed tool is append-only so a cached prefix stays byte-stable. Eviction happens at checkpoints.

The server holds the catalog: native tools, tools copied from an in-memory upstream list, and tools from a plugin load. It searches that catalog. It exposes a filtered toolset per session. Schemas on the wire stay short until something asks for the full text. Chapters 5, 7, and 8 are that split as code. Chapter 5's `Gateway::new` starts empty on purpose.

```rust
pub fn new() -> Self {
    Self {
        tools: Vec::new(),
        gate: CallGate::new(ACCEPT_BOUND, EXECUTE_BOUND),
    }
}
```

`ACCEPT_BOUND` is 32 and `EXECUTE_BOUND` is 8. An empty vec means a tool exists only after `register`. The process crate `mcp-gateway` does not re-export this first slice. Its `lib.rs` re-exports the later gateway and a few session types from chapter 8, and the comment at the top of that file says the crate still binds no socket. Chapter 6 is the client half of the same split, inside the harness: schema cost, a BM25 index, a lazy prompt. Chapter 7 moves the index into the server and publishes a new catalog by swapping an `Arc`. Chapter 8 gives each session its own revealed names. The measurements in chapter 8, on 2,000 synthetic tools, are 45,104 estimated schema tokens for every tool, 153 for a static handful, and 135 for search plus one describe. Those three numbers are why the catalog is a server. The agent should be handed the small list.

The notes from Hermes and from the public gateways, and the line of what each server chapter adopts, are in [`docs/mcp-gateway.md`](../docs/mcp-gateway.md). The harness layout and the per-chapter plan are in [`docs/harness-architecture.md`](../docs/harness-architecture.md). Server chapters in the table of contents are marked *(server)*. They are interleaved with the harness so a client chapter exists before the server chapter that answers it. They are not modules you paste into `my-harness/`.

## 0.3 The stores

"Keeps what it learned" is five stores and a run that uses them. Each one has a chapter, a step crate, and a reason it is not the system prompt.

**Sessions.** Chapter 20 writes the transcript to SQLite in WAL mode, after a redaction pass. A key that showed up in a tool result must not become a row you replay forever. Chapter 2 can already save a conversation as JSON. Chapter 20 is the store you can resume. Full-text search of that store is chapter 22, which is why chapter 20 queues row ids and does not run a query on the request path.

**Memory.** Chapter 21 is the file the agent can read back, behind the memory hook from chapter 12. A write during the session does not rewrite the snapshot already in the prompt. That is the prefix rule from the decision section, applied to a file.

**Skills.** Chapter 24 loads procedures into a stable index. Chapter 25 lets the agent write one, and the write goes through a scan. A skill is how a later attempt does the task differently without a longer system prompt.

**Reflection and curation.** Chapter 26 looks at a finished turn from a forked reviewer that does not run on the user turn. Chapter 27 decides what is worth keeping, off the request path. The librarian that shares a skill with other agents is chapter 48.

**The run.** Chapter 53 takes the harness from chapter 52 and runs one task twice on the fake model. The outline records that run as a failed checksum, then a passing one, on the same task. A skill is written between the two attempts. That is the sentence "keeps what it learned" with a test. It does not call OpenRouter.

Part III's team patterns sit on top of one agent that already has these stores. The default team is a supervisor that calls specialists as tools. The rules for which pattern to pick are in [`docs/team-patterns.md`](../docs/team-patterns.md). The design of the learning loop is in [`docs/self-improvement.md`](../docs/self-improvement.md).

## 0.4 What the language is for

I started because I wanted many agents in one process, cooperating, and Hermes's own shape shows where a thread-per-agent runtime fights that. The agent loop is synchronous. The messaging gateway is asynchronous, and it hands each conversation turn to a worker thread. Child agents run in thread pools, and parallel tool calls run in another pool. Python's global interpreter lock means only one of those threads runs Python at a time. Python also cannot forcibly stop a thread, so cancelling a stuck subagent depends on flags, heartbeats, and timeouts. One process that serves several profiles across many threads spends real code on "the right settings are on the right thread."

Rust's async runtime, tokio, polls futures on a handful of threads. A future is a state machine that can pause at `.await`. Thousands of them fit where thousands of OS threads do not, because a future does not reserve an operating-system stack for the whole time it is waiting on a model. Dropping a future stops it being polled. That is cancellation. The compiler rejects a program where two tasks mutate the same data without synchronization. `&mut` in the `run_loop` signature is that rule on the conversation. Those three properties line up with what a multi-agent harness needs, which is the reason to rebuild the ideas here instead of wrapping the Python.

The ideas worth carrying are the ones the later chapters name in their Hermes boxes: a stable prompt prefix, summary-only results from subagents, a restricted toolset for a child, classifying an error before deciding how to recover. The years of product integrations around Hermes stay in Hermes. Each chapter's box says what was adopted, what was changed, and what was left for a later chapter, and it cites a file that was opened. A box that cannot name a file does not invent one.

Guardrails are a catalog, not a mood. [`docs/hermes-guardrails.md`](../docs/hermes-guardrails.md) lists them in layers L1 through L9 plus a cross-cutting layer. A chapter names the layer its code covers and the ids it leaves for later. Chapter 5's layer is the concurrency cap. Chapter 20's layer is redaction before a session hits disk. You do not need the catalog to read chapter 1. You need it the moment a chapter claims a safety property, so the claim points at an id.

## 0.5 How a chapter is built

A chapter that adds code follows one shape, written down in [`docs/chapter-template.md`](../docs/chapter-template.md) and [`docs/writing-a-chapter.md`](../docs/writing-a-chapter.md).

The opening says what the previous chapter cannot do. A short table names the step crate. The Hermes box cites files and marks each idea adopted, adapted, or deferred. **What this chapter decides** is the behavior you can check against a test. Numbered sections walk one type or one function, with the listing copied from the step crate. A sidebar explains the language feature at the moment the listing uses it. **Build, run, and benchmark** has a command and the output of that command. **Pitfalls** is the way the code fails when a reasonable reading is wrong. **What you implement**, on chapters that have a harness milestone, names `my-harness/tests/chNN.rs` and the assertion. The stub panics with `todo!` until the function is real. The solution is not pasted into `my-harness/`.

Two trees keep the reference and the exercise apart. `steps/chNN-…` is the finished crate. `my-harness/` is the crate you fill in. Chapters 1 and 2 have milestone tests. Chapters 3 through 10 keep their tests in the step crates. From chapter 11 on, `my-harness/tests/chNN.rs` is the milestone, including the server chapters in that range. Those tests call a function in `my-harness` and assert a property. They do not import the step crate and they do not merge the gateway into the harness package. Chapters 5, 7, and 8 are the early server slices. Their tests are `steps/ch05-minimal-server/tests`, `steps/ch07-catalog/tests`, and `steps/ch08-session-toolsets/tests`. The exercises at the end of those chapters are questions about that code.

A benchmark table reports the mean. Criterion prints a `time:` line that is the slope of a regression, not the mean. The mean is `mean.point_estimate` in the run's `estimates.json`. [How the numbers were measured](appendix-benchmark-method.md) is the rest of that distinction, including which chapters were measured on a local machine and which cite a Benchmarks workflow run. If a chapter shows a transcript from a live model, the command was actually run. A missing API key is a missing-key result, not an invented reply.

Demos default to a mock or to a keyless binary. `cargo run -p ch05-minimal-server` registers `echo` and prints `hello`. It does not listen, and it does not ask for a key. That pattern holds: you can finish a chapter on a plane.

The workspace `Cargo.toml` lists the step packages as members, so `cargo test -p` and `cargo run -p` find them from the repository root. `--locked` uses `Cargo.lock` as it is committed. CI runs those tests on Ubuntu, macOS, and Windows. The bench for a section runs on Ubuntu.

## 0.6 Six parts

The outline is the map. What follows is the decision each part is there to force, so the table of contents is not the only way to see the shape.

1. **Part I, one agent.** Chapters 1 through 19. Messages, a provider trait, tools, an MCP client, then the server in chapters 5, 7, 8, and 15. The agent loop and the turn table are chapters 9 and 10. Approvals, hooks, a sandbox, and failure handling sit on that harness. Built-in tools, more providers, and streaming follow. The decision is that one agent is real before a team exists: it can refuse a call, stop on a budget, and survive a failed request.

2. **Part II, learning.** Chapters 20 through 27. Sessions, memory, recall, a server chapter for learned tools, skills, reflection, and curation. The decision is that learning stays off the hot path. A request does not wait for the curator.

3. **Part III, team patterns.** Chapters 28 through 33. A pipeline, a supervisor, handoffs, fan-out, a critic, and composing those patterns. The decision is that the default team is a supervisor calling specialists as tools, with a bound on how wide the fan-out gets.

4. **Part IV, making it robust.** Chapters 34 through 37. Context compression, actors with a bounded inbox, supervision and restart, and a server chapter that balances upstream MCP servers in memory. The decision is that a stuck child is detectable and a full inbox does not grow without a bound.

5. **Part V, running as a service.** Chapters 38 through 44. Profiles, a chat gateway into the session inbox, browser and vision tools, the MCP gateway as a service that still binds no socket, cron, and an editor protocol. The chat gateway and the MCP server are different programs. Chapter 39 is the chat gateway. Chapter 42 is the MCP service.

6. **Part VI, loosely coupled teams.** Chapters 45 through 53. A blackboard, a kanban board, a message bus, shared skills, A2A for agents outside this process, tracing, a load and token capstone on the server, evals, and the closing run. The decision is that agents that do not share a stack still need a place to leave work, and that the last chapter has to move a score.

I'm borrowing the ideas that carry that design, and leaving the integrations that assume a specific chat product. Then the interesting question is what changes when ownership, `Drop`, and the type checker do some of the work the Python keeps in conventions.

## 0.7 How to read this book

If you're new to Rust, read the chapters in order and do the exercises. The compiler is strict, and the early chapters are where that strictness shows up against a small program. Chapter 1 is `cargo test` on a message type. Let it fail for a reason you can read. The sidebar next to the listing is the vocabulary for that error.

If you already know Rust and you're here for the agent architecture, the chapters that carry the design are Chapter 9 (the loop), Chapter 10 (the turn state machine), and Chapters 29, 35, and 36 (the supervisor, actors, and supervision). Each has a Hermes box with file paths, so you can read the Python next to the Rust. Skimming is safe when you still stop for **What this chapter decides** and for the pitfall that mentions a lock held across `.await` or a prefix that moved. Those are the sentences the later code assumes.

The step crates, the milestone stubs, the sidebars, and the two boxes are spelled out again in [How to read this book](preface-how-to-read-this-book.md). The measurements are in [How the numbers were measured](appendix-benchmark-method.md).

A chapter's social draft, under `book/social/`, is a short public note. It is not a second source of the API. When the draft and the listing disagree, the step crate wins.

## Pitfalls

**The server is not a module of the harness.** Chapters 5, 7, and 8 build `gw_minimal`, `gw_catalog`, and `gw_session`. Importing those into `my-harness` to "get them over with" collapses the split the book is about. A harness exercise calls the harness. A server exercise reads the server crate.

**Copying `steps/` into `my-harness/` passes the test and skips the design.** The milestone is `todo!` until the function exists. The step crate is the reference you read, the way the Hermes box is the Python you read. The point of the failing test is the compiler pointing at the function you have not written.

**`time:` is not the mean.** A table's Mean column is `mean.point_estimate`. The line Criterion prints as `time:` is a slope. Quoting the slope as the mean makes a later chapter look like a regression when the machine merely fitted a line a different way. The appendix is the short version of that sentence.

**A learned fact does not go at the front of the prompt.** The prefix stays stable so a provider cache stays valid. Memory, a skill, and a revealed tool land somewhere else. A chapter that "just adds a line to the system prompt" is fighting the constraint in the decision section.

**Chapter 53's passing score is the fake model.** It shows that the stores can change the next attempt inside this process. It does not show that a hosted model got better. The chapter is responsible for saying so, and a reader who quotes the score without the model is quoting a different result.

**No socket, on purpose.** `cargo run` on the server chapters prints a line and exits. A connection refused on a port is not a failed demo. Streamable HTTP is a later chapter's decision, and the in-memory server is what the tests run.

## Exercises

These are reading exercises. There is no `my-harness/tests/ch00.rs`. The first code you write is chapter 1.

1. In `run_loop`, the assistant message has an empty `tool_calls` vec. What `StopReason` does the function return, and which lines decide it? What does the function do with the assistant message before that return?
2. Name the two packages for the minimal gateway: the step package, and the process crate that does not re-export that step. Which of them is allowed to bind a socket in this book? The file to check is `mcp-gateway/src/lib.rs`.
3. A tool result contains a fact the next attempt should reuse. Which of these is the store the book assigns it to: the front of the system prompt, the chapter 20 session, the chapter 21 memory file, a chapter 25 skill? Why does the prefix rule remove one of those four?
4. From the outline table, which chapters are marked *(server)*? Which of those come before the agent loop, and which one is the load and token capstone?

## What's next

Chapter 1 builds the message, the provider trait, and a keyless ask. The first command is `cargo test` on `steps/ch01-1-messages`. The enum in section 0.1 is the type that test is about to make you serialize.
