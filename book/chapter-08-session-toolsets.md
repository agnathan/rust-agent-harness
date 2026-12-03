# Chapter 8: Session Toolsets

On 2,000 tools, a fake "rename a file" succeeds three ways. Showing every schema costs 45,104 estimated tokens. A static handful costs 153. Search plus one describe costs 135. The dynamic arm is the one this chapter measures as the small list, and the 135 is a sum you can recompute from the two strings `search_tools` and `describe` build. This chapter is the session view that produces that third number.

Chapter 7's gateway has one catalog, so every caller who can search it can see every name. A session should see a smaller set: the tools a task starter picked, plus the names a search revealed, with the full schema staying off that list until something asks for it. The step crate is `steps/ch08-session-toolsets`, package `ch08-session-toolsets`, library `gw_session`. It depends on `ch07-catalog` by path. It binds no socket.

`SessionGateway` is the type a client holds. `set_task` installs a starter set for a task description and does not add to `schema_tokens`. `search_tools` returns a short line per hit, `name — blurb`, and refuses more than 7 queries. `describe` returns the server and the full description, refuses more than 10 names, and does not reveal a name by itself. Those two caps are the ones Hermes puts on its bridge tools. Revealed names accumulate on the session. `SessionView` is what `session_tools` returns: the names this session may see, not the whole catalog. `take_list_changed` flips a flag back to false, which is the bit a later socket would send as `notifications/tools/list_changed`. Results page at 2,000 characters. `Telemetry` records schema tokens, call tokens, and result tokens. `Arm` and `TaskReport` are the three-way comparison. `run_rename_task` is the fake task those arms share. Token estimates divide byte length by 4, rounding up.

The server stays a separate program because the session filter is a catalog decision. The harness already knows how to keep a prompt prefix stable. It should receive a small list, rather than download every schema and throw most of them away. Putting `set_task` and the revealed-name filter in the gateway means two harness processes can share one catalog and still see different sessions. Hermes refuses a session-keyed catalog on the client, because that copy would drift from the live definitions. This server is the source of the list, so the session stores names and the catalog stores cards. The process crate [`mcp-gateway`](../mcp-gateway/src/lib.rs) re-exports `run_rename_task`, `Arm`, `Telemetry`, and `SessionView` from this library, beside the later gateway type. The re-export is how that crate stays thin. It still binds no socket.

The three arms are the measurement chapter 51 reports again, on a copied catalog, with task success beside the token count. A learned offer, chapter 23, changes which names `session_tools` returns, on this same session type.

`cargo run -p ch08-session-toolsets` prints the fake task. No port is opened.

**In this chapter**

- What this chapter decides
- 8.1 A session is a list of names
- 8.2 Search reveals, describe does not
- 8.3 `set_task` picks a server
- 8.4 `call` drops the lock
- 8.5 Three arms, and where 135 comes from
- 8.6 What the tests lock in
- Build, run, and benchmark
- Pitfalls
- Exercises

| Section | Step | What it adds |
|---|---|---|
| 8 | `steps/ch08-session-toolsets` | `set_task`, `search_tools`, `describe`, paging, telemetry |

> **How Hermes does it**
>
> `tools/tool_search.py` caps one bridge call at `_MAX_QUERIES_PER_CALL` (7) and `_MAX_DESCRIBE_NAMES_PER_CALL` (10). The module doc says a session-keyed catalog drifts from the live definitions, so Hermes rebuilds on every assembly. `tools/mcp_tool_health.py` treats `tools/list_changed` as the signal to refresh, and it ignores `prompts/list_changed` and `resources/list_changed`. `CHARS_PER_TOKEN` in `tools/tool_search_catalog.py` is 4.0. I searched for a `set_task` tool. Hermes does not have one. `tools.include` and `tools.exclude` are install-time filters, described in the gateway notes.
>
> **Adopted.** More than 7 queries is `TooManyQueries`. More than 10 describe names is `TooManyNames`. A search returns a short line per hit, `name — blurb`, and `describe` returns the server and the full description. Token estimates divide bytes by 4. `take_list_changed` flips back to false, which is the flag a later socket will send as `notifications/tools/list_changed`.
>
> **Adapted.** The session is keyed. Hermes refuses that for the client's catalog because it would drift. This server is the source of the list, so the session stores names and the catalog stores cards. When the revealed names change, `list_changed` becomes true. The client in chapter 4 already drops its cache on that notification. This chapter only sets the flag. `set_task` scores servers by token overlap and reveals up to 8 names from the winning server. That starter set is the runtime version of an include list. I did not find it in Hermes, so the box does not cite a function for it.
>
> **Deferred.** Putting `list_changed` on the wire waits for chapter 42. Untrusted-output wrapping (F4, `agent/tool_dispatch_helpers.py`) waits for chapter 34. The load-test capstone that reports these three arms under real traffic is chapter 51.

## What this chapter decides

A new session's revealed list is empty. `call` returns `NotOffered` until `search_tools` or `set_task` has revealed that name. `describe` does not reveal. The catalog can hold the tool, and `describe` can even return its text, while `call` still refuses.

`search_tools` refuses a query list longer than `MAX_QUERIES_PER_CALL` (7) before it searches. Each accepted query goes through chapter 7's `search` with `SEARCH_LIMIT` (5). The first hit for each name is kept. Those names are revealed in order. The listing's token estimate is added to `schema_tokens`. The listing is a short line, not the full schema.

`describe` refuses more than `MAX_DESCRIBE_NAMES` (10) names, then adds the full text's token estimate to the same `schema_tokens` counter. There is no separate describe field.

`set_task` picks the server with the highest overlap. A token that is a prefix of the server name, or a server name that is a prefix of the token, scores an extra 2. That bonus is why `rename a file` prefers `files` over `calendar` on the synthetic catalog: `files` starts with `file`, and `calendar` does not. Up to `STARTER_LIMIT` (8) names are revealed. Names that contain a query token sort first. `set_task` does not touch `schema_tokens`.

`page_text` slices on characters, `PAGE_CHARS` 2,000. A page that is not the last one ends with `[page N continues]`. `approx_tokens` divides `str::len`, which is bytes, by `CHARS_PER_TOKEN` (4), rounding up.

`offered_unused` is the revealed names that have not been `call`ed.

The demo on 2,000 tools prints three successes: every tool at 45,104 schema tokens, static at 153, dynamic at 135. All three call tokens are 4. Result tokens are 14, 14, and 15. Section 8.5 is the trace of those integers back to the strings.

## 8.1 A session is a list of names

The error enum is the session's own failures plus the catalog's, through `#[from]`.

```rust
#[derive(Debug, Error, PartialEq, Eq)]
pub enum SessionError {
    #[error("unknown session {0}")]
    UnknownSession(String),
    #[error("too many queries ({got} > {MAX_QUERIES_PER_CALL})")]
    TooManyQueries { got: usize },
    #[error("too many names ({got} > {MAX_DESCRIBE_NAMES})")]
    TooManyNames { got: usize },
    #[error("tool {name} is not in this session")]
    NotOffered { name: String },
    #[error(transparent)]
    Catalog(#[from] CatalogError),
}
```

`#[from]` on `Catalog` lets a `CatalogError` convert with `?`. `call` uses that when the catalog returns `Unknown` or `BadArgs`. A missing session is `UnknownSession`, which is this crate's error, not the catalog's. The catalog has no sessions.

The session record is private. Callers see `SessionView`, which is a clone of the names plus the flag.

```rust
struct Session {
    revealed: Vec<String>,
    list_changed: bool,
    schema_tokens: u64,
    call_tokens: u64,
    result_tokens: u64,
    called: BTreeSet<String>,
}

impl Session {
    fn reveal(&mut self, name: &str) -> bool {
        if self.revealed.iter().any(|got| got == name) {
            return false;
        }
        self.revealed.push(name.to_string());
        self.list_changed = true;
        true
    }
}
```

`reveal` returns `false` when the name is already there, and it does not set the flag again. A second search that only rediscovers known names leaves `list_changed` alone. The order of `revealed` is the order of the first successful reveals. `BTreeSet` for `called` keeps `offered_unused` deterministic, because the filter walks `revealed` and checks membership. The set is not the order the caller sees.

`SessionGateway` owns a chapter 7 `Gateway` and a `Mutex<HashMap<String, Session>>`. `open_session` inserts a fresh session only when the id is missing.

```rust
pub fn open_session(&self, session_id: impl Into<String>) {
    self.sessions
        .lock()
        .expect("sessions")
        .entry(session_id.into())
        .or_insert_with(Session::new);
}
```

A second `open_session` with the same id keeps the revealed names, the counters, and the flag. It is not a reset.

> **Rust sidebar: `Mutex` and `entry`**
>
> `Mutex<HashMap<...>>` is the exclusive access the session map needs. `lock()` returns a guard. Dropping the guard unlocks. `expect("sessions")` panics if a previous holder panicked while the mutex was held. The map is then poisoned, and this crate does not clear that poison. `entry` looks the key up once. `or_insert_with` calls `Session::new` only on a vacant entry, so the closure is the "create" path and an occupied entry is left as it is. `HashMap` is the right map when the lookup key is the whole id and nobody iterates the sessions in sorted order.

`session_tools` clones the names out under the lock and drops the guard when the function returns. The `bool` on the view is a copy of the flag. Reading it does not clear it. `take_list_changed` clears it.

```rust
pub fn take_list_changed(&self, session_id: &str) -> Result<bool, SessionError> {
    let mut sessions = self.sessions.lock().expect("sessions");
    let session = sessions
        .get_mut(session_id)
        .ok_or_else(|| SessionError::UnknownSession(session_id.to_string()))?;
    Ok(std::mem::take(&mut session.list_changed))
}
```

> **Rust sidebar: `mem::take`**
>
> `std::mem::take` replaces the value with `Default::default()` and returns the old one. `bool`'s default is `false`. One call returns whatever the flag was, and leaves `false` behind. The test searches, takes the flag, and gets `true`, then takes it again and gets `false`. A method named `get` would have left the flag set, and a later socket would send `list_changed` on every read. Take-and-clear matches "the notification fires once per change."

## 8.2 Search reveals, describe does not

`search_tools` checks the cap, searches, then locks.

```rust
pub fn search_tools(
    &self,
    session_id: &str,
    queries: &[String],
) -> Result<String, SessionError> {
    if queries.len() > MAX_QUERIES_PER_CALL {
        return Err(SessionError::TooManyQueries { got: queries.len() });
    }
    let mut hits: Vec<Hit> = Vec::new();
    for query in queries {
        for hit in self.catalog.search(query, SEARCH_LIMIT) {
            if !hits.iter().any(|got| got.name == hit.name) {
                hits.push(hit);
            }
        }
    }
    let snapshot = self.catalog.snapshot();
    let mut lines = Vec::new();
    let mut sessions = self.sessions.lock().expect("sessions");
    let session = sessions
        .get_mut(session_id)
        .ok_or_else(|| SessionError::UnknownSession(session_id.to_string()))?;
    for hit in &hits {
        session.reveal(&hit.name);
        let blurb = snapshot
            .card(&hit.name)
            .map(|card| trim_chars(&card.description, 80))
            .unwrap_or_default();
        lines.push(format!("{} — {blurb}", hit.name));
    }
    let listing = if lines.is_empty() {
        "no tools".to_string()
    } else {
        lines.join("\n")
    };
    session.schema_tokens += approx_tokens(&listing);
    Ok(listing)
}
```

The catalog search runs before the session lock. A slow index does not hold the map. Hits are deduplicated by name across the queries in this call, so two queries that return the same tool produce one line and one `reveal`. `trim_chars` keeps the first 80 characters of the description. The synthetic descriptions are shorter than 80, so the blurb is the whole description. The separator in the format string is an em dash, `—`, which is one character and three UTF-8 bytes (`E2 80 94`). `approx_tokens` counts bytes. Five lines carry five em dashes, fifteen bytes, before any other text.

An empty hit list still reveals nothing and still adds the tokens of the string `no tools`. A session that searches for nonsense pays for that four-byte-rounded string. `no tools` is 8 bytes, which is 2 tokens.

`describe` builds the full block and does not call `reveal`.

```rust
pub fn describe(&self, session_id: &str, names: &[String]) -> Result<String, SessionError> {
    if names.len() > MAX_DESCRIBE_NAMES {
        return Err(SessionError::TooManyNames { got: names.len() });
    }
    let snapshot = self.catalog.snapshot();
    let mut blocks = Vec::new();
    for name in names {
        let Some(card) = snapshot.card(name) else {
            blocks.push(format!("{name}: unknown"));
            continue;
        };
        blocks.push(format!(
            "{name}\nserver: {}\n{}",
            card.server, card.description
        ));
    }
    let text = blocks.join("\n\n");
    let mut sessions = self.sessions.lock().expect("sessions");
    let session = sessions
        .get_mut(session_id)
        .ok_or_else(|| SessionError::UnknownSession(session_id.to_string()))?;
    session.schema_tokens += approx_tokens(&text);
    Ok(text)
}
```

A name the catalog does not have becomes the line `{name}: unknown` and still counts toward `schema_tokens`. It is not pushed onto `revealed`. `call` of that name is `NotOffered` unless a search or a `set_task` revealed it earlier. The cap error returns before any of this. An eleventh name adds nothing to the counter.

`list_compact` prints the same short line for every already-revealed name and does not add tokens. It is the view of the session, not another search.

Tokens and pages are three small functions. They disagree on purpose about what a "character" is.

```rust
pub fn approx_tokens(text: &str) -> u64 {
    (text.len().div_ceil(CHARS_PER_TOKEN)) as u64
}

pub fn trim_chars(text: &str, max_chars: usize) -> String {
    let count = text.chars().count();
    if count <= max_chars {
        return text.to_string();
    }
    text.chars().take(max_chars).collect()
}

pub fn page_text(text: &str, page: usize) -> String {
    let chars: Vec<char> = text.chars().collect();
    let start = page.saturating_mul(PAGE_CHARS).min(chars.len());
    let end = (start + PAGE_CHARS).min(chars.len());
    let body: String = chars[start..end].iter().collect();
    if end < chars.len() {
        format!("{body}\n[page {page} continues]")
    } else {
        body
    }
}
```

> **Rust sidebar: bytes, chars, and `div_ceil`**
>
> `str::len` is the number of bytes. `chars()` walks Unicode scalar values. For ASCII they match. The em dash in a search line is one scalar and three bytes, so a token estimate of that line is larger than a character count divided by 4. `div_ceil(4)` rounds up. A 1-byte string is 1 token. A 4-byte string is 1 token. A 5-byte string is 2. `page_text` collects `char`s, so a page boundary falls on a character, including a multi-byte one, and the marker is appended after the slice. `saturating_mul` keeps a huge page index from wrapping the start offset.

The test builds 2,010 `x` characters. Page 0 contains `[page 0 continues]`. Page 1 is the remaining 10 characters and has no marker, because `end == chars.len()`.

## 8.3 `set_task` picks a server

`set_task` tokenizes the task with chapter 7's `tokenize`, scores every card, sums those scores by server, and reveals up to eight names from the winning server.

```rust
pub fn set_task(&self, session_id: &str, task: &str) -> Result<Vec<String>, SessionError> {
    let snapshot = self.catalog.snapshot();
    let tokens = tokenize(task);
    let mut scores: HashMap<&str, u32> = HashMap::new();
    for card in snapshot.cards() {
        let mut score = 0u32;
        for token in &tokens {
            if card.name.to_ascii_lowercase().contains(token)
                || card.description.to_ascii_lowercase().contains(token)
            {
                score += 1;
            }
            if card.server.starts_with(token.as_str()) || token.starts_with(&card.server) {
                score += 2;
            }
        }
        if score > 0 {
            *scores.entry(card.server.as_str()).or_insert(0) += score;
        }
    }
    let server = scores
        .into_iter()
        .max_by(|left, right| left.1.cmp(&right.1).then_with(|| right.0.cmp(left.0)))
        .map(|(server, _)| server.to_string());
```

`rename a file` tokenizes to `rename` and `file`. The word `a` is shorter than 2 and is gone, the same rule as chapter 7. For a card on server `files`, the token `file` hits the prefix test: `"files".starts_with("file")` is true, so every `files` card gains 2 from that token, on top of whatever the name and description contain. A `calendar` card gains the +1 for a name that contains `rename` or `file`, and it gains no +2, because `calendar` does not start with `file` or `rename` and neither token starts with `calendar`. Scores are summed per server, so a server with more matching cards pulls ahead even when each card's score is modest. The `max_by` comparator prefers the higher score, and on a tie it prefers the server name that sorts later (`right.0.cmp(left.0)` is descending name order). The synthetic catalog does not need the tie-break for this task. `files` wins on the prefix bonus.

The names from that server are then sorted and truncated.

```rust
    let mut picked = Vec::new();
    if let Some(server) = server {
        let mut names: Vec<&ToolCard> = snapshot
            .cards()
            .iter()
            .filter(|card| card.server == server)
            .collect();
        names.sort_by(|left, right| {
            let left_hit = tokens.iter().any(|token| left.name.contains(token));
            let right_hit = tokens.iter().any(|token| right.name.contains(token));
            right_hit
                .cmp(&left_hit)
                .then_with(|| left.name.cmp(&right.name))
        });
        for card in names.into_iter().take(STARTER_LIMIT) {
            picked.push(card.name.clone());
        }
    }
    let mut sessions = self.sessions.lock().expect("sessions");
    let session = sessions
        .get_mut(session_id)
        .ok_or_else(|| SessionError::UnknownSession(session_id.to_string()))?;
    for name in &picked {
        session.reveal(name);
    }
    Ok(picked)
}
```

`sort_by` orders a pair so that `Less` puts the left element first. The closure compares `right_hit` to `left_hit`. When the left name contains a query token and the right name does not, that comparison is `false.cmp(&true)`, which is `Less`, so the hit sorts first. Name order breaks the remaining ties. `take(8)` keeps the first eight after that sort. The test on 64 synthetic tools expects every picked name to start with `files_`.

The session lock is taken after the scoring, the same shape as search. `set_task` on an id that was never opened is `UnknownSession`, and nothing is revealed.

This function does not add `schema_tokens`. A starter set is a list of names in the session. The token counter moves when `search_tools` or `describe` builds text, or when `run_rename_task` assigns the counter itself for the every-tool and static arms.

## 8.4 `call` drops the lock

`call` checks the revealed list, drops the guard, runs the catalog, then locks again to record the call.

```rust
pub fn call(
    &self,
    session_id: &str,
    name: &str,
    arguments: &Value,
) -> Result<String, SessionError> {
    let args_text = arguments.to_string();
    let mut sessions = self.sessions.lock().expect("sessions");
    let session = sessions
        .get_mut(session_id)
        .ok_or_else(|| SessionError::UnknownSession(session_id.to_string()))?;
    if !session.revealed.iter().any(|got| got == name) {
        return Err(SessionError::NotOffered {
            name: name.to_string(),
        });
    }
    drop(sessions);
    let result = self.catalog.call(name, arguments)?;
    let mut sessions = self.sessions.lock().expect("sessions");
    let session = sessions.get_mut(session_id).expect("session");
    session.called.insert(name.to_string());
    session.call_tokens += approx_tokens(&args_text);
    session.result_tokens += approx_tokens(&result);
    Ok(result)
}
```

`arguments.to_string()` is serde_json's compact display. `json!({"text":"a.txt"})` is the 16 bytes `{"text":"a.txt"}`, and `16.div_ceil(4)` is 4. `json!({"to":"b.txt"})` is the 14 bytes `{"to":"b.txt"}`, and `14.div_ceil(4)` is also 4. That is why every arm in the demo prints `call_tokens=4` even though the JSON objects differ.

`NotOffered` returns while the guard is still held, and it returns before `catalog.call`, so a refused name adds no call tokens and no result tokens. The name is not inserted into `called`.

> **Rust sidebar: drop the guard before the tool runs**
>
> The `MutexGuard` unlocks when it drops. Returning from the function drops it. An explicit `drop(sessions)` drops it in the middle, which is what you want when the next line might need the same mutex. `catalog.call` on this crate only reads a snapshot, so it does not lock the session map. A later body that called back into `search_tools` on the same gateway would deadlock if the guard were still held, because `search_tools` locks the same mutex and a `std::sync::Mutex` is not reentrant. The lock covers the session record. It does not cover the tool. The second `lock` after the call records tokens. `expect("session")` is the assertion that nobody removed the id in between. Nothing in this crate removes a session.

`telemetry` copies the three counters out. `offered_unused` walks `revealed` and keeps names absent from `called`. After the only revealed tool has been called, that vec is empty, which is what the paging test checks once `echo` has run.

## 8.5 Three arms, and where 135 comes from

`Arm` is the three experiments. It is `Copy`, so `run_rename_task(Arm::Dynamic, 2_000)` copies the variant.

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Arm {
    Every,
    Static,
    Dynamic,
}
```

`run_rename_task` builds a `SessionGateway`, loads `synthetic(count)` as native cards, and opens the session `"task"`. The target name is the first card whose server is `files` and whose name contains `rename_file`. On the generator from chapter 7, index 24 is `files_rename_file_24`: server index `24 % 8` is `files`, verb index `(24 / 8) % 8` is `rename`, noun index `(24 / 64) % 8` is `file`.

The every-tool arm reveals every name, then overwrites `schema_tokens` with `approx_tokens` of the schema blob. The blob is one block per card, `name`, `server: {server}`, and the description, joined by newlines. For 2,000 cards that string is 180,415 bytes. `180_415.div_ceil(4)` is 45,104. The arm then calls the target with `{"text":"a.txt"}`. Success is `result.contains("rename") || !result.is_empty()`. The description of a synthetic card is non-empty, so the second clause passes for any of these tools. The result string is `Use the files server to rename a file. Tool number 24.`, which is 54 bytes, 14 tokens.

The static arm reveals the target, then reveals up to seven more `files` cards in generator order. `reveal` ignores a duplicate, and `files_rename_file_24` is already among those seven (indices 0, 8, 16, 24, 32, 40, 48 are the first seven `files` tools). The revealed set has seven names. Their schema blob is 611 bytes, and `611.div_ceil(4)` is 153. The call uses `{"to":"b.txt"}`. Success is `result.contains("rename") || result.contains("file")`. The same 54-byte description is the result, so result tokens are 14 again.

The dynamic arm does not pick the target by scanning for `files`. It searches.

```rust
Arm::Dynamic => {
    let listing = gateway
        .search_tools("task", &["rename a file".into()])
        .expect("search");
    let name = listing
        .lines()
        .next()
        .and_then(|line| line.split(" — ").next())
        .unwrap_or("")
        .to_string();
    if !name.is_empty() {
        let _ = gateway.describe("task", std::slice::from_ref(&name));
        let result = gateway
            .call("task", &name, &serde_json::json!({"to": "b.txt"}))
            .expect("call");
        let success = name.contains("rename") && name.contains("file");
        let _ = result;
        return report(&gateway, success);
    }
    report(&gateway, false)
}
```

Chapter 7's scorer gives the same BM25 score to every `rename` + `file` card of the same document length. The sort then orders those ties by name ascending. `calendar_` sorts before `files_`. The first line of the listing is

`calendar_rename_file_1050 — Use the calendar server to rename a file. Tool number 1050.`

and the next lines are the other tied names in that order. Five hits, five em dashes, descriptions included, joined by newlines: 435 bytes, `435.div_ceil(4)` = 109 schema tokens from the listing alone. `describe` of that first name is

```text
calendar_rename_file_1050
server: calendar
Use the calendar server to rename a file. Tool number 1050.
```

which is 102 bytes and 26 tokens. `search_tools` and `describe` both add to `schema_tokens`, so the counter is 109 + 26 = 135. That is the number the binary prints. The name contains `rename` and `file`, so `success` is true even though the server is `calendar`. The result text is the calendar description, 59 bytes, 15 tokens. The files description was 54 bytes and 14 tokens. The extra tokens are the longer server word and the longer tool number, which is why the dynamic line says `result_tokens=15` and the other two say 14.

`let _ = result` is the dynamic arm ignoring the body. Success is a property of the name it decided to call. The every-tool arm's success check would pass on an empty-named tool that returned any description. The three arms do not share one predicate. They share the catalog and the session, and each one writes down a different notion of "the task worked."

`report` reads `telemetry("task")` into a `TaskReport`. The binary prints one line per arm.

## 8.6 What the tests lock in

`search_reveals_names_and_describe_is_capped` loads four cards across native, plugin, and upstream lists, opens `s`, and checks that the revealed list starts empty. A search for `rename a file` returns a listing that contains `files_rename_file` and does not contain `server:`, which is the short line rather than the describe block. `take_list_changed` is true, then false. `describe` of that name contains `Rename a file on disk.` Eight queries (`MAX_QUERIES_PER_CALL + 1`) are `TooManyQueries`. Eleven names are `TooManyNames`.

`a_call_must_be_offered_and_paging_splits_long_text` calls `echo` before any reveal and expects `NotOffered`. After `search_tools` for `echo`, the call with `{"text":"hi"}` returns `hi`, and `offered_unused` is empty because that name was inserted into `called`. A 2,010-character page 0 contains the marker, and page 1 has 10 characters.

`set_task_prefers_the_files_server` loads `synthetic(64)` and expects every name from `set_task(s, "rename a file")` to start with `files_`.

`three_arms_succeed_and_dynamic_sends_fewer_schema_tokens` runs all three arms on 256 tools, expects every `success` flag, and expects `dynamic.schema_tokens < static < every`. The 256-tool counts are not the demo's 2,000-tool counts. The inequality is the assertion. The demo is the place the chapter quotes 45,104, 153, and 135.

## Build, run, and benchmark

```bash
cargo nextest run --locked -p ch08-session-toolsets
```

```text
Starting 4 tests across 3 binaries
        PASS [   0.003s] (1/4) ch08-session-toolsets::session search_reveals_names_and_describe_is_capped
        PASS [   0.004s] (2/4) ch08-session-toolsets::session a_call_must_be_offered_and_paging_splits_long_text
        PASS [   0.005s] (3/4) ch08-session-toolsets::session set_task_prefers_the_files_server
        PASS [   0.014s] (4/4) ch08-session-toolsets::session three_arms_succeed_and_dynamic_sends_fewer_schema_tokens
     Summary [   0.015s] 4 tests run: 4 passed, 0 skipped
```

```bash
cargo run -p ch08-session-toolsets
```

```text
every: success=true schema_tokens=45104 call_tokens=4 result_tokens=14
static: success=true schema_tokens=153 call_tokens=4 result_tokens=14
dynamic: success=true schema_tokens=135 call_tokens=4 result_tokens=15
```

No API key. The binary is the three arms at 2,000 tools, including the catalog build each time.

| Benchmark | Mean | Target | What it is |
|---|---|---|---|
| `dynamic_rename_task` | 5.687 ms | the dynamic arm | search, describe, and one call on 2,000 tools |
| `every_tool_rename_task` | 8.355 ms | the every-tool arm | reveal 2,000 schemas, then one call |

Both benches call `run_rename_task` inside the sample, including catalog build. The 2,000-tool `synthetic` vec is built inside the timed closure. There is no model and no sleep. The dynamic arm measured 5.687 ms and the every-tool arm measured 8.355 ms. The demo, not the bench, records 135 schema tokens against 45,104. The bench is the time. The demo is the token count. The static arm is in the demo and the test, and it is not a bench function in `benches/toolset.rs`.

The means are `mean.point_estimate` from [Benchmarks run 38863938100](https://github.com/agnathan/rust-agent-harness/actions/runs/38863938100), section `8`. How to read the `time:` line is in [How the numbers were measured](appendix-benchmark-method.md).

## Pitfalls

`set_task` reveals tools the user did not search for, and it does not charge `schema_tokens`. A session that only wanted one tool should search. A reader who calls `set_task` and then reads telemetry will see a revealed list and a schema counter of 0, and conclude the starter set was free. The counter moves when text is built. The names are already in the session either way.

`describe` does not reveal. A client that describes a name and then `call`s it, without a search or a `set_task` that listed it, gets `NotOffered`. The schema tokens for that describe have already been added.

Paging is on characters. Token estimates are on bytes. A 2,000-character page is a different cut from 500 tokens when the text contains an em dash or any other multi-byte character. The search listing in this chapter is that case. Five em dashes are fifteen bytes inside the 435-byte listing.

The first search hit for `rename a file` on the synthetic catalog is a `calendar_` tool, because the BM25 scores tie and the name sort puts `calendar` before `files`. `set_task` adds the server-name bonus so the starter set stays on `files`. `search_tools` does not add that bonus. The dynamic arm still reports success, because success asks whether the name contains `rename` and `file`. A caller who wanted the `files` server has to look at `Hit.server`, which the listing's short line does not print. `describe` does print it.

`open_session` does not reset. A test that opens, reveals, and opens again still has the revealed names. Clearing a session would be a different method. This crate does not have one.

The every-tool success check passes when the result is non-empty. Comparing the three `success` flags compares three predicates. The token order in the 256-tool test is the part that is one assertion.

## Exercises

The reference is `steps/ch08-session-toolsets`. There is no `my-harness` stub. Session state stays in the gateway.

1. After `open_session("s")` and before any search, `call("s", "echo", ...)`. Which `SessionError` variant returns, and which counter stays 0? After `describe("s", &["echo".into()])` on a catalog that has `echo`, does `call` succeed? Which function would have to call `reveal` for the answer to change?
2. `set_task("s", "rename a file")` on `synthetic(64)`. Why does `files` beat `calendar`? Point at the `starts_with` line. What is `telemetry(s).schema_tokens` immediately after `set_task`, before any search or describe?
3. The demo's dynamic schema count is 135. Split it into the listing and the describe text using `approx_tokens`. Why does the em dash change the byte length, and why is `result_tokens` 15 on that arm and 14 on the other two?
4. `take_list_changed` after a search that only returns names already in `revealed`. What does `reveal` return, and what does the second take return? Why is `mem::take` the right operation for a notification that should fire once?

## Guardrails in this chapter

Layer L2, applied to the tool list the prompt is allowed to carry. The catalog is [`docs/hermes-guardrails.md`](../docs/hermes-guardrails.md).

**Caps on one request.** 7 queries, 10 describe names, 5 hits per query, 8 starter tools. The 7 and the 10 are Hermes. The 5 is `SEARCH_LIMIT`, the same default chapter 7 names `DEFAULT_SEARCH_LIMIT`. The 8 is this chapter's starter cap.

**A session cannot call a tool it was not shown.** `NotOffered` is the filter. It is not an approval. Approvals are chapter 11. `describe` is not an offer.

**Paging.** A long result is split at 2,000 characters. Wrapping untrusted tool output (F4) is chapter 34. This page marker is not that wrapper.

Secret redaction (E1, E2) is still not in this process. Rate limits and the per-turn web-search cap of 50 are chapter 15. This chapter caps one search call's query list. It does not count web searches across a turn.

## Chapter summary

- **Session.** Empty until `search_tools` or `set_task`. `call` checks the revealed list and drops the mutex before the catalog runs. `describe` adds schema tokens and does not reveal.
- **Listing versus schema.** Search returns a short line whose separator is a three-byte em dash. `describe` returns the full text. Both add to `schema_tokens`. `set_task` reveals names and adds nothing to that counter.
- **Three arms, 2,000 tools.** Every tool 45,104 schema tokens, static 153, dynamic 135. The 135 is 109 for the listing and 26 for the describe. All three succeed. The dynamic arm measured **5.687 ms**. The every-tool arm measured **8.355 ms**.
- **Flag.** `take_list_changed` returns the flag and leaves `false`, so the signal fires once per new name.

## What's next

Chapter 9 returns to the harness. The agent loop calls the client-side search from chapter 6. Wiring that loop to this session view waits until both exist in one place. Chapter 10 is the transition table around the loop's exits. This server's next chapter is 15, which puts the chapter 5 gate, a breaker, and the cap of 50 on top of a copy of this session.
