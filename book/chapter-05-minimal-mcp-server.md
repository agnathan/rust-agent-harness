# Chapter 5: A Minimal MCP Server

The client from the last chapter can list tools and call them. Someone still has to hold the list and run the body. If that someone is the harness, every agent binary is also the catalog, and a change to who may call a tool is a change to the prompt builder. This chapter starts the other program. It is small enough to be a server and nothing else.

The step crate is `steps/ch05-minimal-server`. The package name is `ch05-minimal-server`. The library name, which is what a test writes after `use`, is `gw_minimal`. The types worth knowing up front are `Gateway`, `ToolCard`, `SessionView`, `CallGate`, and `GatewayError`. The binary is the same package. `cargo run -p ch05-minimal-server` registers one tool and calls it. Nothing listens on a port.

What it offers is a fixed list, one real tool named `echo`, and a gate of 32 accepted calls with 8 running. `Gateway::new` starts empty. A second registration of the same name is `GatewayError::Duplicate`, the same refusal chapter 3 already uses for a tool registry. There is no per-session filter yet. An unknown name is refused before it takes a slot. The interesting part is the gate, and the way a retry inside a tool body can stall the gate, which the pitfalls walk once the permits are on the page.

Hermes's own `mcp_serve.py` is a small stdio server with a fixed list, separate from the agent loop that calls other servers. This chapter keeps the fixed list and the registration order, and it stays in-process. Streamable HTTP, replicas, and a bearer check are chapter 42. Search over a changing catalog is chapter 7. A session-sized view is chapter 8. Limits, retries, and a breaker wrap this gate in chapter 15. The process crate [`mcp-gateway`](../mcp-gateway/src/lib.rs) re-exports a later server, not this first slice, and that crate still binds no socket.

A permit is a value. Dropping it gives the slot back, including when the body returns `BadArgs`. That is why the gate can be two semaphores instead of a counter someone has to remember to decrement.

**In this chapter**

- What this chapter decides
- 5.1 Cards, sessions, and the error
- 5.2 Registration order is the list
- 5.3 Two semaphores
- 5.4 `call` checks the name, then the gate
- 5.5 What the tests lock in
- Build, run, and benchmark
- Pitfalls
- Exercises

| Section | Step | What it adds |
|---|---|---|
| 5 | `steps/ch05-minimal-server` | a fixed tool list, `echo`, and a gate of 32 accepted calls with 8 running |

> **How Hermes does it**
>
> I read `mcp_serve.py` on current Hermes `main`. `create_mcp_server` builds an MCP server named `hermes` and registers a fixed list. The comment above `_TOOL_NAMES` says registration order is `list_tools` order. The names are `conversations_list`, `conversation_get`, `messages_read`, `attachments_fetch`, `events_poll`, `events_wait`, `messages_send`, `channels_list`, `permissions_list_open`, `permissions_respond`. `run_mcp_server` serves that list on stdio. It is a messaging bridge. It does not search a catalog and it does not federate other servers.
>
> **Adopted.** A server has a fixed list, and the list order is the registration order. Every session sees that same list. `echo` is this chapter's one real tool, the way the bridge's handlers are ordinary functions behind the protocol.
>
> **Adapted.** Hermes `register()` in `tools/registry.py` lets a same-name, same-toolset duplicate overwrite. This server returns `GatewayError::Duplicate` and keeps the first tool, which is the rule chapter 3 already uses. Hermes serves stdio. This chapter stays in-process. The book's budget for this row is 32 accepted calls and 8 executing. Those two numbers are not in `mcp_serve.py`. Eight is the same bound as `_MAX_TOOL_WORKERS` in `agent/tool_executor.py`. Thirty-two is the number of accept permits.
>
> **Deferred.** A socket, streamable HTTP, and OAuth 2.1 as a resource server wait for chapter 42. Server-side search waits for chapter 7. Per-session filtering waits for chapter 8.

## What this chapter decides

`Gateway::new` starts with an empty `Vec` and a `CallGate` built from `ACCEPT_BOUND` (32) and `EXECUTE_BOUND` (8). `register` appends a name and a description, and a name that is already in the vec is `Duplicate` with the first card left in place. `session_tools` returns that vec, cloned, in registration order, for every session id. There is no per-session filter yet. Passing `"demo"` or `"session-1"` changes the id on the view and does not change the tools.

`call` looks up the name before it takes a permit, so an unknown name never occupies a slot. `echo` reads the string field `text` and returns it. Any other registered name returns its description. A missing `text` on `echo` is `BadArgs`. The gate's own refusal is `Saturated { bound }`, and the bound it reports is the accept bound stored on that gate.

The gate is two semaphores. `CallGate::run` tries to take an accept permit and refuses when none are free, then waits for an execute permit. The accept permit is held through that wait and through the tool body. The 33rd `run` fails instead of joining a longer queue. The overlap test sleeps 30 ms inside 32 tasks, checks that the peak inside the body is at most 8 and at least 2, and checks that one more `run` returns `Saturated`.

This process does not authenticate a caller, scrub a secret, or sandbox the body. The gate is a concurrency limit. Those other boundaries have their own chapters, named in the guardrails section.

## 5.1 Cards, sessions, and the error

The file is `steps/ch05-minimal-server/src/lib.rs`. It is one module. There is no `src/catalog/` and no path dependency on a harness crate. The server track stays a separate program, which is why this package does not live under `my-harness/` and why a later harness chapter does not `mod` this file in.

The two constants are the whole budget. They are `pub` so the tests and the bench can name them instead of repeating the numbers.

```rust
/// Calls waiting or running. The 33rd is refused.
pub const ACCEPT_BOUND: usize = 32;
/// Calls inside a tool body at once.
pub const EXECUTE_BOUND: usize = 8;
```

A card is the pair the list stores. A session view is that list plus the id the caller passed. Both derive `Clone`, because `session_tools` has to hand the caller a value the caller owns after the call returns. `PartialEq` and `Eq` are there so a test can `assert_eq!` a view. `Debug` is what a failed assert prints.

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ToolCard {
    pub name: String,
    pub description: String,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct SessionView {
    pub session_id: String,
    pub tools: Vec<ToolCard>,
}
```

> **Rust sidebar: a struct owns its fields**
>
> A `struct` is a named group of fields. `ToolCard` owns two `String`s. A `String` owns its bytes on the heap. When the card is dropped, those strings are dropped with it. `Clone` on the struct is a field-by-field clone, so cloning a card allocates two new strings. A later function that only needs to read the name can take `&ToolCard` or `&str` and leave the owned card where it is. Chapter 1's `Message` is the same shape: owned data, cloned when a caller has to keep a copy.

The error enum is the fourth type a caller has to match on. Each variant carries the fact that makes the failure specific. `thiserror` writes the `Display` text from the `#[error(...)]` attribute, and it implements `Error`. `PartialEq` is not part of `Error`. It is derived so the tests can compare an error to the variant they expect.

```rust
#[derive(Debug, Error, PartialEq, Eq)]
pub enum GatewayError {
    #[error("duplicate tool {name}")]
    Duplicate { name: String },
    #[error("unknown tool {name}")]
    Unknown { name: String },
    #[error("gateway saturated ({bound} calls already accepted)")]
    Saturated { bound: usize },
    #[error("{0}")]
    BadArgs(String),
}
```

> **Rust sidebar: an enum is one value, of one variant**
>
> A `GatewayError` is a `Duplicate`, or an `Unknown`, or a `Saturated`, or a `BadArgs`. It is never two of those at once. The curly braces are named fields. The parentheses on `BadArgs(String)` are a single unnamed field, which the format string calls `{0}`. `Result<T, GatewayError>` is the other enum this file returns. `Ok` carries the success value. `Err` carries one of these four. A caller that ignores the `Result` with `let _ = gateway.register(...)` has thrown away the only signal that the name was already taken. The tests use `unwrap_err` so a surprise `Ok` fails the test.

`Saturated` stores the bound it refused against. A gate built with `CallGate::new(4, 2)` reports `bound: 4`, because the field is `accept_bound` from the constructor, not a reread of the constant. The constants are what `Gateway::new` passes. A test that builds a gate of zero is a different server, which the pitfalls come back to.

## 5.2 Registration order is the list

`Gateway` owns the vec and the gate. `Clone` on this struct is worth reading before you use it. Cloning a `Vec<ToolCard>` clones every card. Cloning a `CallGate` clones two `Arc`s, so the semaphores are shared. A cloned gateway has its own list and the same permits. The pitfalls section is the consequence.

```rust
#[derive(Clone)]
pub struct Gateway {
    tools: Vec<ToolCard>,
    gate: CallGate,
}

impl Gateway {
    pub fn new() -> Self {
        Self {
            tools: Vec::new(),
            gate: CallGate::new(ACCEPT_BOUND, EXECUTE_BOUND),
        }
    }
```

`new` does not take a list. The empty vec is the decision. A process that started with a baked-in catalog would hide the moment a tool arrives. `register` is that moment.

```rust
    pub fn register(
        &mut self,
        name: impl Into<String>,
        description: impl Into<String>,
    ) -> Result<(), GatewayError> {
        let name = name.into();
        if self.tools.iter().any(|tool| tool.name == name) {
            return Err(GatewayError::Duplicate { name });
        }
        self.tools.push(ToolCard {
            name,
            description: description.into(),
        });
        Ok(())
    }
```

The signature takes `&mut self` because it pushes onto the vec. `call` takes `&self` because it only reads. You cannot register on a gateway that a call is currently borrowing. That is the borrow checker doing the work a lock would do in a language that allowed both.

> **Rust sidebar: `impl Into<String>` and an early return**
>
> `impl Into<String>` means "any type that can turn into a `String`." A `&str` literal can. An owned `String` can, and `into` on a `String` moves it instead of copying. The function names the concrete type once, at `name.into()`. `return Err(...)` leaves the function immediately. The vec is unchanged because the `push` has not run. Rust checks that every path returns the declared type. The `Ok(())` at the bottom is the success path, and `()` is the unit value, the `T` in `Result<(), GatewayError>` when there is nothing to hand back.

`any` stops at the first equal name. The comparison is `String`'s equality, which is byte equality, so `"Echo"` and `"echo"` are different tools. Nothing in this chapter case-folds the registry. Chapter 7's exact-name search does fold case. This list does not.

`len` and `is_empty` read the vec. `session_tools` clones it into a view. `gate` lends the gate so the overlap test and the bench can call `CallGate::run` without going through `echo`.

```rust
    pub fn len(&self) -> usize {
        self.tools.len()
    }

    pub fn is_empty(&self) -> bool {
        self.tools.is_empty()
    }

    /// Registration order is list order. Every session sees the same fixed list.
    pub fn session_tools(&self, session_id: impl Into<String>) -> SessionView {
        SessionView {
            session_id: session_id.into(),
            tools: self.tools.clone(),
        }
    }

    pub fn gate(&self) -> &CallGate {
        &self.gate
    }
```

The clone in `session_tools` is the whole catalog. On a two-tool gateway it is noise. It is still the right shape: the caller of `session_tools` must be able to drop the gateway, or register another tool, without the view changing underneath. The view is a snapshot of the vec at that call. Chapter 7 makes the same promise with an `Arc` so a 10,000-card snapshot is a pointer bump. This chapter has nothing that large, so a clone of the vec is the snapshot.

`Default` is the trait a generic context uses when it wants "a fresh one" without naming `new`. It forwards.

```rust
impl Default for Gateway {
    fn default() -> Self {
        Self::new()
    }
}
```

> **Rust sidebar: `&self`, `&mut self`, and a shared reference to the gate**
>
> `&self` is a shared borrow. Any number of shared borrows can exist together, and none of them may mutate the value. `&mut self` is an exclusive borrow. `register` needs exclusive access because `Vec::push` may reallocate. `gate()` returns `&CallGate`, a borrow tied to the gateway. The overlap test does not use that borrow across threads. It clones the `CallGate` value, and the clone is what each task owns. Cloning is explicit. A shared reference would not be `Send` into a spawned task if the gateway were a local that the task outlived.

## 5.3 Two semaphores

`CallGate` holds two semaphores behind `Arc`, plus the accept bound it will report in `Saturated`. The `Arc` is why `Clone` shares the permits. `Semaphore::new(n)` starts with `n` permits available.

```rust
#[derive(Clone)]
pub struct CallGate {
    accept: Arc<Semaphore>,
    execute: Arc<Semaphore>,
    accept_bound: usize,
}

impl CallGate {
    pub fn new(accept_bound: usize, execute_bound: usize) -> Self {
        Self {
            accept: Arc::new(Semaphore::new(accept_bound)),
            execute: Arc::new(Semaphore::new(execute_bound)),
            accept_bound,
        }
    }

    pub fn accept_bound(&self) -> usize {
        self.accept_bound
    }
```

`run` is generic because the tool body is a different future every call. The caller passes a closure that builds the future. The gate awaits that future between the two permits.

```rust
    pub async fn run<T, F, Fut>(&self, body: F) -> Result<T, GatewayError>
    where
        F: FnOnce() -> Fut,
        Fut: Future<Output = T>,
    {
        let _accept = self.acquire_accept()?;
        let _execute = self
            .execute
            .clone()
            .acquire_owned()
            .await
            .expect("execute semaphore");
        Ok(body().await)
    }

    fn acquire_accept(&self) -> Result<OwnedSemaphorePermit, GatewayError> {
        self.accept
            .clone()
            .try_acquire_owned()
            .map_err(|_| GatewayError::Saturated {
                bound: self.accept_bound,
            })
    }
}
```

Read it in order.

`acquire_accept` clones the `Arc` and calls `try_acquire_owned`. "Try" means it does not wait. The semaphore either has a permit now, or the call fails and `map_err` turns that failure into `Saturated`. The `?` on `let _accept = self.acquire_accept()?` returns that error from `run` before any execute permit is touched. An unknown name never reaches `run` at all, which is `call`'s job in the next section. A saturated gate never reaches the body.

`acquire_owned` on the execute semaphore does wait. The `.await` is the point where this task yields. Other tasks run. When a permit is free, the future resumes and `_execute` holds it. `expect` panics if the semaphore is closed. Nothing in this crate closes it, so the panic is the "this cannot happen" branch, not a gateway error a caller is supposed to match.

Then `body().await` runs the tool. The value `T` can be anything the closure produces. `run` wraps it in `Ok`. Both permits are local variables whose names start with `_` because the code never reads them. Their job is to exist until `run` returns. When the function returns, the locals drop, and dropping an `OwnedSemaphorePermit` returns the permit to its semaphore. That includes the path where `body().await` produced a `T` that happens to be `Err(BadArgs)`. The gate still returns `Ok(that result)`. The body's error is inside `T`. The permits drop either way.

> **Rust sidebar: `async`, a closure, and `Drop`**
>
> `async fn` returns a future. The code between `.await` points is the state machine the runtime polls. `run` is generic over `F` and `Fut` because each call site has its own closure and its own future type, and those types have no name a human writes. `FnOnce()` means the closure is called once. It may move values it captured. `Future<Output = T>` means polling it eventually produces a `T`.
>
> `Drop` is the trait with one method, `drop`, and you almost never call it yourself. Leaving a scope drops the locals. `OwnedSemaphorePermit`'s `Drop` implementation adds one permit back. A hand-counted `i32` would need a `fetch_sub` on every return path, and a panic between the add and the sub would leak the slot forever. The permit value cannot forget. A `Mutex` held across the tool body would pin one worker for the whole call and would deadlock if the body needed the same mutex. The permit does not.

The accept permit is held while the task waits for an execute permit. That is the queue. At most 32 calls are inside `run`. At most 8 of them are inside `body`. The other accepted calls are parked on `acquire_owned`. A 33rd call hits `try_acquire_owned`, gets `Saturated`, and does not park. There is no vec of waiters past 32.

`self.execute.clone()` clones the `Arc`, not the semaphore. `acquire_owned` needs an owned `Arc` so the permit can keep the semaphore alive until the permit drops, even if the `CallGate` were dropped first. The gate in this chapter lives as long as the tasks, so the extra `Arc` is the type the method asks for.

## 5.4 `call` checks the name, then the gate

`call` is the only function a tool client in this chapter needs. It borrows the gateway, the name, and the JSON arguments.

```rust
    pub async fn call(&self, name: &str, arguments: &Value) -> Result<String, GatewayError> {
        if !self.tools.iter().any(|tool| tool.name == name) {
            return Err(GatewayError::Unknown {
                name: name.to_string(),
            });
        }
        let description = self
            .tools
            .iter()
            .find(|tool| tool.name == name)
            .map(|tool| tool.description.clone())
            .unwrap_or_default();
        let arguments = arguments.clone();
        self.gate
            .run(|| async move {
                if name == "echo" {
                    let text = arguments
                        .get("text")
                        .and_then(Value::as_str)
                        .ok_or_else(|| GatewayError::BadArgs("echo requires text".into()))?;
                    Ok(text.to_string())
                } else {
                    Ok(description)
                }
            })
            .await?
    }
```

The first `any` is the permit decision. `Unknown` returns here, and `run` is not called. A burst of bad names does not fill the 32 slots, and it does not wait behind the eight bodies.

The description is cloned before `run`. The closure is `async move`, so everything it uses is moved in. `name` is a `&str`. A shared reference is `Copy`, so the closure keeps a copy of the pointer and the length, still pointing at the caller's string. `arguments` was cloned into an owned `Value` on the line above, and that owned value moves into the closure. `description` moves in too. The future the gate awaits does not borrow `self.tools`. The lookup and the body agree because the name was checked, and the description was copied, before the first `.await` inside `run`.

`echo` reads JSON with `get` and `as_str`. `get` returns `Option<&Value>`. `and_then(Value::as_str)` is `Some` only when the field exists and is a JSON string. A missing field, a number, or a nested object becomes `BadArgs`. `ok_or_else` builds the error lazily, only on the `None` path. The `?` inside the closure returns from the closure's async block, which produces `Err(BadArgs(...))` as the future's output. It does not return from `call` by itself.

That nesting is the part worth slowing down on. The closure's output type is `Result<String, GatewayError>`. `run` wraps whatever the future produces, so `run(...).await` has type `Result<Result<String, GatewayError>, GatewayError>`. The outer `Result` is the gate: `Err` means `Saturated`. The inner `Result` is the body: `Err` means `BadArgs`, `Ok` means the string. The trailing `?` peels the outer layer. If the gate failed, `?` returns that `GatewayError` from `call`. If the gate returned `Ok(inner)`, the value of the `?` expression is `inner`, and because that expression is the last expression of `call`, the function returns the body's `Result` as its own. A `BadArgs` from `echo` and a `Saturated` from the gate both surface as `Err` from `call`, and they are different variants. The permits have already dropped, because `run` returned before `call` hit the `?`.

`unwrap_or_default` on the description is unreachable after the `any` check succeeded, for a single-threaded caller that is not mutating the vec. It is the type-driven way to turn `Option<String>` into `String` without a second panic. `find` returns `Option`. The `any` check does not hand back the card it found, so the code searches twice. On a fixed list of a handful of tools the second walk is the clarity of "check, then copy the description."

A registered name other than `echo` ignores `arguments` and returns the description. That is the stand-in for a tool whose body is not written yet. Chapter 7 keeps the same `echo` rule and the same description fallback, on a snapshot instead of a vec.

The binary shows the happy path. It is `src/main.rs`, and it is the whole demo.

```rust
#[tokio::main]
async fn main() {
    let mut gateway = Gateway::new();
    gateway
        .register("echo", "Return the text argument.")
        .expect("echo");
    let view = gateway.session_tools("demo");
    let names: Vec<&str> = view.tools.iter().map(|tool| tool.name.as_str()).collect();
    let text = gateway
        .call("echo", &json!({"text": "hello"}))
        .await
        .expect("call");
    println!("tools: {}", names.join(", "));
    println!("echo: {text}");
    println!("accept_bound: {}", gateway.gate().accept_bound());
}
```

> **Rust sidebar: `#[tokio::main]` and `json!`**
>
> An `async fn main` is not something the process entry point knows how to poll. `#[tokio::main]` builds a runtime and blocks the main thread on the future. The attribute is why this file can `.await` a call. `json!` is a `serde_json` macro. `json!({"text": "hello"})` is a `Value::Object` with one string field. The `&` passes a reference into `call`, which clones it before the first await. There is no model in this binary, so there is no API key and no `--mock` flag.

`expect("echo")` panics if registration fails. The demo has just created the gateway, so the only way that fires is a bug in `new`. `expect` is the right call in a binary that has no user to show a `Result` to. A library function in this file returns the `Result` instead.

## 5.5 What the tests lock in

The tests are `steps/ch05-minimal-server/tests/smoke.rs`. An integration test is a separate crate that can see only the public items of `gw_minimal`. `tools` is private. The tests go through `is_empty`, `session_tools`, `register`, `call`, and `CallGate`.

`a_new_gateway_lists_nothing` builds a gateway and checks the empty catalog and an empty session view. The session id is the string the test passed, `"session-1"`. A new gateway is empty for every id.

`echo_returns_text_and_a_duplicate_is_refused` registers `echo`, refuses the second `echo`, calls it with `{"text": "hello"}`, and calls `nope`. The duplicate error is compared with `assert_eq!`, which is why `GatewayError` derives `PartialEq`. The unknown error is the same. The test does not check `BadArgs`. A call with `json!({})` on `echo` is the exercise at the end of the chapter.

The overlap test is the one that takes time.

```rust
async fn thirty_two_are_accepted_and_eight_run() {
    let gate = CallGate::new(ACCEPT_BOUND, EXECUTE_BOUND);
    let running = Arc::new(AtomicUsize::new(0));
    let peak = Arc::new(AtomicUsize::new(0));
    let mut tasks = Vec::new();
    for _ in 0..ACCEPT_BOUND {
        let gate = gate.clone();
        let running = Arc::clone(&running);
        let peak = Arc::clone(&peak);
        tasks.push(tokio::spawn(async move {
            gate.run(|| async move {
                let now = running.fetch_add(1, Ordering::SeqCst) + 1;
                peak.fetch_max(now, Ordering::SeqCst);
                tokio::time::sleep(Duration::from_millis(30)).await;
                running.fetch_sub(1, Ordering::SeqCst);
            })
            .await
            .unwrap();
        }));
    }
    tokio::time::sleep(Duration::from_millis(5)).await;
    let refused = gate.run(|| async {}).await.expect_err("33rd call");
    assert_eq!(
        refused,
        GatewayError::Saturated {
            bound: ACCEPT_BOUND
        }
    );
    for task in tasks {
        task.await.unwrap();
    }
    assert!(peak.load(Ordering::SeqCst) <= EXECUTE_BOUND);
    assert!(peak.load(Ordering::SeqCst) >= 2);
}
```

Each of the 32 tasks clones the gate and the two counters, then enters `run`. Inside the body it increments `running`, stores the max into `peak`, sleeps 30 ms, and decrements. The sleep is long enough that several bodies are inside it together. The peak is a high-water mark, not a sample taken at one instant. After the tasks are joined, the test checks `peak <= 8` and `peak >= 2`. It does not require the peak to be exactly 8. A run that overlapped two bodies and never eight still passes the lower bound. The upper bound is the one the execute semaphore is there to make true.

The 5 ms sleep before the 33rd `run` is there so the spawned tasks have time to take their accept permits. `try_acquire_owned` fails only when the permits are already gone. The assertion `expect_err("33rd call")` is the test's statement that those 32 acquires happened during the sleep. The join loop then waits until every body has finished, which is when the peak is final.

> **Rust sidebar: `Arc`, an atomic, and `spawn`**
>
> `tokio::spawn` needs a future that owns its data and is `Send`. `Arc::clone` bumps a reference count and gives the task its own handle on the same allocation. `AtomicUsize` is a counter many tasks can update without a `Mutex`. `fetch_add` returns the old value, so `+ 1` is the value after this task arrived. `Ordering::SeqCst` is the strictest ordering. It is more than this counter needs, and it is the ordering a first concurrent test can use without a second lesson on memory orderings. `fetch_max` keeps the larger of the stored peak and `now`. The `Arc` around the atomic is what makes the counter shared. The atomic is what makes the update a single instruction instead of a locked section.

`SeqCst` on a test counter is not a pattern to copy into a hot path without measuring. The bench in the next section is the hot path, and it does not use an atomic at all. It takes one permit and returns a string.

## Build, run, and benchmark

From the repository root, on the toolchain in `rust-toolchain.toml`.

```bash
cargo nextest run --locked -p ch05-minimal-server
```

```text
Starting 3 tests across 3 binaries
        PASS [   0.003s] (1/3) ch05-minimal-server::smoke a_new_gateway_lists_nothing
        PASS [   0.004s] (2/3) ch05-minimal-server::smoke echo_returns_text_and_a_duplicate_is_refused
        PASS [   0.129s] (3/3) ch05-minimal-server::smoke thirty_two_are_accepted_and_eight_run
     Summary [   0.129s] 3 tests run: 3 passed, 0 skipped
```

The three tests are the empty gateway, echo plus the duplicate, and the 32/8 gate. All three are the `smoke` integration test. The gate test is the slow one, 0.129 s in this run, because the tasks sleep 30 ms. The three functions live in `tests/smoke.rs`.

```bash
cargo run -p ch05-minimal-server
```

```text
tools: echo
echo: hello
accept_bound: 32
```

The binary registers `echo` and calls it. There is no model in this process.

| Benchmark | Mean | Target | What it is |
|---|---|---|---|
| `echo_through_gate` | 45.53 ns | the permit round trip | one `CallGate::run` that returns `hello`, no sleep |
| `eight_concurrent_sleeps` | 2.129 ms | eight 1 ms sleeps on the execute bound | eight tasks, each sleeping 1 ms inside `run` |

The bench is `steps/ch05-minimal-server/benches/gate.rs`. `echo_through_gate` builds a multi-thread runtime with 4 workers, and builds the gate, outside the sample. The timed closure takes one accept permit, waits for an execute permit, and returns the string `hello`. `black_box` keeps the compiler from deleting the call as unused.

```rust
fn echo_through_gate(c: &mut Criterion) {
    let runtime = Builder::new_multi_thread()
        .worker_threads(4)
        .enable_time()
        .build()
        .expect("runtime");
    let gate = CallGate::new(ACCEPT_BOUND, EXECUTE_BOUND);
    c.bench_function("echo_through_gate", |b| {
        b.to_async(&runtime).iter(|| async {
            let text = gate
                .run(|| async { black_box("hello") })
                .await
                .expect("permit");
            black_box(text);
        });
    });
}
```

`eight_concurrent_sleeps` spawns eight tasks inside the sample. Each sleeps 1 ms while holding an execute permit. Setup of the runtime is excluded. Eight 1 ms sleeps that truly run together land near 1 ms plus scheduling. The measured 2.129 ms is that wave. A sequential loop of eight sleeps would land near 8 ms. The execute bound of 8 is what lets this wave overlap. The accept bound of 32 is not what the bench is stressing. Only eight calls are in flight.

The means are `mean.point_estimate` from [Benchmarks run 38863938100](https://github.com/agnathan/rust-agent-harness/actions/runs/38863938100), section `5`. Criterion's printed `time:` line is the slope of a regression, not this mean. How to read that line is in [How the numbers were measured](appendix-benchmark-method.md).

## Pitfalls

**A retry inside the body can stall the gate.** Picture 32 calls that have each taken an accept permit. Eight of them are inside the body. The other 24 are parked on `acquire_owned`, still holding their accept permits. Those eight bodies call back into the same `run`. `try_acquire_owned` does not wait, so one nested call returns `Saturated` immediately and the body can finish. The stall happens when the body treats `Saturated` as "try again" and keeps its execute permit across the retry. The retries need an accept permit. The 24 waiters are holding all of them, and those waiters need an execute permit that the retrying bodies will not drop. Nothing moves. A tool that calls another tool through this gate has to treat `Saturated` as a finished call, or it has to use a different gate. The tools in this chapter return a string and stop, so the tests never trip the retry.

**`Clone` on `Gateway` copies the list and shares the permits.** `#[derive(Clone)]` clones the `Vec<ToolCard>` and clones the `CallGate`. The clone of the gate clones two `Arc`s. Registering `echo` on the clone does not make it appear on the original, and both values draw from the same 32 accept permits. The way to share the gate on purpose is to clone a `CallGate`, which is what the overlap test does. Cloning a `Gateway` to send it into tasks gives each task the list as it was at the clone, which is empty if you clone before `register`.

**The name check and the gate are different refusals.** `call` checks the name before `run`, so a burst of unknown names leaves `Saturated` alone. The bound is for work the server accepted. A client that counts every `Err` as "the server is full" will back off on a typo.

**`Semaphore::new(0)` refuses every call.** `try_acquire_owned` fails when the count is zero. The constants are 32 and 8. A test that constructs `CallGate::new(0, 8)` is testing a different server, and `Saturated { bound: 0 }` is what it should expect. `Gateway::new` does not take a bound, so production code in this crate cannot hit that constructor by accident. The bench and the overlap test can.

**The 5 ms sleep is part of the assertion.** The 33rd `run` is `Saturated` only if the 32 spawned tasks have already taken their permits. The test sleeps 5 ms to let that happen, then joins the tasks before it reads `peak`. A failure of `expect_err("33rd call")` means the 33rd call was accepted, which means the sleep was not long enough for those acquires on that machine. The peak assertions run after the join, so they see the high-water mark of the whole sleep, not a snapshot taken during the 5 ms.

**`BadArgs` still consumed a slot, briefly.** A missing `text` takes an accept permit and an execute permit, runs the body, returns `Err`, and drops both permits. It does not stick. It does count against the 8 while the body is checking the JSON. A caller that hammers `echo` with empty objects is real accepted work.

## Exercises

The reference is `steps/ch05-minimal-server`. This chapter has no `my-harness` stub. The gateway stays a separate program from the harness you fill in. Answer these from the crate, and run the tests when you want the compiler to confirm a change you made in a local copy.

1. `gateway.call("echo", &json!({}))` on a gateway that has `echo` registered. Which variant comes back, and which line of `call` builds it? Does that call take a permit before it fails?
2. Register `"echo"` and then `"Echo"`. Does the second `register` return `Duplicate`? After both, what does `session_tools("s").tools` contain, in what order?
3. In `thirty_two_are_accepted_and_eight_run`, why is the lower bound `>= 2` rather than `== EXECUTE_BOUND`? What would a peak of 1 mean about the execute semaphore?
4. Clone a `Gateway` after registering `echo`. Register `"note"` on the clone. Call `echo` on the original and `note` on the original. Which call is `Unknown`, and do the two gateways still share accept permits? Point at the `Clone` you are relying on.

## Guardrails in this chapter

Layer L7, only the concurrency cap, plus the duplicate-name refusal from chapter 3. The catalog is [`docs/hermes-guardrails.md`](../docs/hermes-guardrails.md).

**Accept and execute bounds.** `ACCEPT_BOUND` is 32 and `EXECUTE_BOUND` is 8. The 33rd `run` returns `Saturated` and does not enter the body. Hermes does not put this gate on `mcp_serve.py`. Chapter 15 is where per-tool queues, breakers, and 429/503 backpressure land. This chapter refuses. It does not queue past 32 and it does not retry.

**Duplicate names.** `register` returns `Duplicate` and leaves the first tool in place.

This process does not authenticate a caller. Default-deny and pairing are chapter 39 for the chat gateway, and OAuth for this MCP process is chapter 42. It does not scrub secrets (E1 and E2, `agent/redact.py`). It does not sandbox the tool body. Chapter 13 is that boundary, and Hermes leaves the sandbox off by default (`terminal.backend: "local"`, D1). The gate is a concurrency limit.

## Chapter summary

- **List.** A new gateway is empty. `register` appends. A second registration of the same name is `Duplicate`. `session_tools` returns that list for every session.
- **Call.** `echo` returns `text`. A missing `text` is `BadArgs` after the permits are taken and dropped. An unknown name is `Unknown` and takes no permit.
- **Gate.** 32 calls may be inside `run`. 8 may run the body. One more is `Saturated`. A permit round trip measured **45.53 ns**. Eight 1 ms sleeps measured **2.129 ms**.
- **Clone.** Cloning a `Gateway` copies the cards and shares the semaphores. Cloning a `CallGate` is how a test shares the gate on purpose.

## What's next

Chapter 6 is the client half of a large catalog: schema cost, a BM25 index, and a prompt that stays append-only when a tool is revealed. Chapter 7 puts that index in this server process and reloads it by swapping an `Arc`. The 32/8 gate stays here until chapter 15 makes it per tool.
