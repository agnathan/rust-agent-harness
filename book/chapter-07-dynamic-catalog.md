# Chapter 7: Dynamic Catalog

A search is already running when a reload lands. The call that cloned the old `Arc` keeps the old index, finishes on the tool it started with, and never sees the plugin that just arrived. The next call clones the new pointer and sees the new catalog. That swap is this chapter.

Chapter 5's gateway could only list the tools it was given by `register`, so a plugin or a second server meant building a new `Gateway`. Chapter 6 measured a 10,000-tool search that was fast and still ran inside the agent. Moving the index here means the agent asks and the server answers. The step crate is `steps/ch07-catalog`, package `ch07-catalog`, library `gw_catalog`. It binds no socket. A live connection to an upstream MCP server waits until chapter 37. `call` in this crate does not `.await`. The semaphore gate stays in chapter 5 until chapter 15 puts a gate on each tool.

`Gateway` holds a `Snapshot` behind `RwLock<Arc<Snapshot>>`. The snapshot is the merged list: native tools, a `PluginSet`, and an in-memory `Upstream`. `Origin` says which of those lists a card was pushed from. `Bm25Index` ranks with k1 of 1.2 and b of 0.75, and an exact name match ranks first with an infinite score. `Embedder` is the trait chapter 6 introduced, and `HashEmbedder` is the stand-in that buckets bytes and does not call a network. `reload` builds a new index, then replaces the `Arc`. A caller that already cloned the old `Arc` keeps it. `call` clones the `Arc` before it reads the card. A duplicate name is `CatalogError`, and the previous snapshot stays.

The server stays a separate program because the index is the catalog's job. The harness, from chapter 6, decides what may enter the prompt and keeps that prefix append-only. The gateway decides what the catalog contains. Hermes rebuilds a client-side catalog on every assembly, so a session-keyed copy on the client cannot drift from the live definitions. This server is the source of the list, so it can keep a snapshot and publish a new one by swapping an `Arc`. Chapter 8 keys a session view on that snapshot. The notification chapter 4 already honors is how a client hears that the list changed. [`mcp-gateway`](../mcp-gateway/src/lib.rs) re-exports a later copy of this gateway and still opens no port.

`cargo run -p ch07-catalog` loads two cards and searches. Nothing listens.

**In this chapter**

- What this chapter decides
- 7.1 Three lists, one snapshot
- 7.2 Tokens, postings, and BM25
- 7.3 The embedder is a seam
- 7.4 Reload stores a pointer
- 7.5 What the tests lock in
- Build, run, and benchmark
- Pitfalls
- Exercises

| Section | Step | What it adds |
|---|---|---|
| 7 | `steps/ch07-catalog` | BM25, exact-name rank, plugin and upstream merge, `Arc` reload |

> **How Hermes does it**
>
> I read `tools/tool_search_catalog.py` and `tools/tool_search.py` on current Hermes `main`. `search_catalog` ranks by BM25 and puts an exact name match first (`score` is infinity for that row). The module doc in `tool_search.py` says the catalog is stateless: it is rebuilt from the live definitions on every assembly, because a session-keyed catalog drifts. `CHARS_PER_TOKEN` is 4.0. `_MAX_QUERIES_PER_CALL` is 7 and `_MAX_DESCRIBE_NAMES_PER_CALL` is 10. Those two caps are chapter 8. `tools/registry.py` says a same-name, same-toolset `register()` overwrites.
>
> **Adopted.** BM25 with k1 = 1.2 and b = 0.75, the same constants as chapter 6. An exact name match is the first hit, with an infinite score. A duplicate name is an error, and the previous snapshot stays.
>
> **Adapted.** Hermes rebuilds on every assembly. This server keeps a `Snapshot` behind `RwLock<Arc<Snapshot>>`. `reload` builds the new index, then replaces the `Arc`. A caller that already cloned the old `Arc` keeps it. `call` clones the `Arc` before it reads the card, so a reload during the body does not change that call's tool. The rarest-token admission in `search_catalog` (`_gate_token`, and `_required_term_coverage`) is not in this index. Chapter 6's client search does not have it either. `HashEmbedder` buckets bytes into eight floats. Search calls it when one is installed, and ranking stays BM25. That is the same seam as chapter 6.
>
> **Deferred.** A real embedder, a real upstream MCP connection, and hot reload across replicas wait. Federation of live servers is chapter 37. Per-session views are chapter 8. The 7-query and 10-describe caps are chapter 8.

## What this chapter decides

`Load` has three lists, `native`, `plugins`, and `upstreams`, because a merged catalog has to remember where a name came from when two sources disagree. `Snapshot::build` walks them in that order. The first time a name appears, it is kept, and its `Origin` is `Native`, `Plugin`, or `Upstream` according to which list it was pushed from. The second time, `build` returns `Duplicate` and `reload` never stores the new `Arc`. A bad load cannot replace a catalog the process is already serving, and the unique names in that same load are discarded with it.

`search` tokenizes on non-alphanumeric runs, drops tokens shorter than 2 characters, and lowercases the rest. There is no stopword list in this crate. An exact case-insensitive name is pulled out and placed first, with `f64::INFINITY` as its score. The rest are BM25 hits with a score above zero, tie-broken by name ascending. A query of `rename a file` does not exact-match `files_rename_file`. The token `a` is dropped because it has length 1.

`call` captures `snapshot()` and then reads that snapshot. `echo` returns the string field `text`. Every other name returns the description from the captured card. The test named `call_uses_the_snapshot_it_captured` checks the echo string and checks that installing `HashEmbedder` leaves the exact-name score infinite. It does not reload in the middle of `call`. The reload test is the one that holds an `Arc` across `reload`.

Plugins and upstreams in this chapter are values in the `Load`. Nothing is spawned and nothing is dialed. The string on `PluginSet.plugin` and the string on `Upstream.name` are not read by `build`. Origin comes from which vec the card was in. The `server` field on the card is whatever the caller wrote, and search prints that field.

## 7.1 Three lists, one snapshot

`CatalogError` is the chapter 5 error without `Saturated`. This crate has no semaphore. Duplicate, unknown, and bad arguments are the three failures.

```rust
#[derive(Debug, Error, PartialEq, Eq)]
pub enum CatalogError {
    #[error("duplicate tool {name}")]
    Duplicate { name: String },
    #[error("unknown tool {name}")]
    Unknown { name: String },
    #[error("{0}")]
    BadArgs(String),
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Origin {
    Native,
    Plugin,
    Upstream,
}
```

> **Rust sidebar: `Copy` on a unit-like enum**
>
> `Origin` has three variants and no fields. `Copy` means assigning it copies the bits, the way assigning an integer does. `Clone` on a `Copy` type is that same copy. `ToolCard` is not `Copy`, because it owns three `String`s and cloning them allocates. Passing an `Origin` into the merge closure is free. Passing a `ToolCard` moves it, which is what the `for card in load.native` loop does.

`PluginSet` and `Upstream` are the two wrappers around a vec of cards. `Load` is the argument to `reload`. The fields are public so a test can build a load with a struct literal.

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct PluginSet {
    pub plugin: String,
    pub tools: Vec<ToolCard>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Upstream {
    pub name: String,
    pub tools: Vec<ToolCard>,
}

pub struct Load {
    pub native: Vec<ToolCard>,
    pub plugins: Vec<PluginSet>,
    pub upstreams: Vec<Upstream>,
}
```

`ToolCard` in this crate grew a `server` field. Chapter 5's card was a name and a description. Search results print the server, and chapter 8's `set_task` scores servers. The card lives in `src/index.rs` next to the index that owns the vec.

`Snapshot` owns the index and a parallel `Vec<Origin>`. The origin at position `i` belongs to the card at position `i`. `build` pushes them together, so the vecs stay the same length.

```rust
impl Snapshot {
    fn build(load: Load) -> Result<Self, CatalogError> {
        let mut cards = Vec::new();
        let mut origins = Vec::new();
        let mut seen = std::collections::BTreeSet::new();
        let mut push = |card: ToolCard, origin: Origin| -> Result<(), CatalogError> {
            if !seen.insert(card.name.clone()) {
                return Err(CatalogError::Duplicate { name: card.name });
            }
            cards.push(card);
            origins.push(origin);
            Ok(())
        };
        for card in load.native {
            push(card, Origin::Native)?;
        }
        for plugin in load.plugins {
            for card in plugin.tools {
                push(card, Origin::Plugin)?;
            }
        }
        for upstream in load.upstreams {
            for card in upstream.tools {
                push(card, Origin::Upstream)?;
            }
        }
        Ok(Self {
            origins,
            index: Bm25Index::build(cards),
        })
    }
```

`BTreeSet::insert` returns `true` when the name was not already in the set. The `!` turns "already present" into the error. Card order is the order of these three loops, not the sorted order of the set. The set is only a membership test. A `HashSet` would answer the same question. The `BTreeSet` keeps the membership check deterministic if a later change iterates it. Nothing in this function iterates it.

The closure mutates `cards`, `origins`, and `seen`, which is why those three are `mut` and why the closure is `mut`. `?` after `push(...)` returns from `build`, not from the closure. Inside the closure, the duplicate path uses `return Err`. That `return` leaves the closure. The `?` in the loop is what leaves `build`, and it leaves before `Bm25Index::build` runs. A duplicate therefore costs the walk up to the bad name and does not build postings for a catalog that will be thrown away.

> **Rust sidebar: a closure is a function that borrows its surroundings**
>
> `|card, origin| { ... }` is a closure. It captures `seen`, `cards`, and `origins` from the enclosing function. Because it calls `insert` and `push`, the capture is mutable, and the closure value itself is `let mut push`. The return type is written out, `Result<(), CatalogError>`, so the loop can use `?` on the call. `?` returns from the function whose body contains the `?`. In the loop, that function is `build`. A `?` written inside the closure would return from the closure instead. The duplicate branch uses `return` for that inner exit, and the loop uses `?` for the outer one.

`origin` looks up the name in the index, then indexes the parallel vec. A missing name is `None` from `position`, and `map` is never called. A present name yields `Some(Origin::...)`.

```rust
    pub fn origin(&self, name: &str) -> Option<Origin> {
        self.index
            .cards()
            .iter()
            .position(|card| card.name == name)
            .map(|index| self.origins[index])
    }
```

`position` walks the cards. The index also has `by_name`, a `HashMap` from name to position, used by `card`. `origin` does not use that map. On the catalogs this chapter builds, the walk is the straightforward reading of "same index as the card." Chapter 8 does not call `origin`. The reload test does, for one plugin card and one upstream card.

## 7.2 Tokens, postings, and BM25

`tokenize` is the public function chapter 8 also calls, so a task string and a card string split the same way.

```rust
pub fn tokenize(text: &str) -> Vec<String> {
    text.split(|ch: char| !ch.is_ascii_alphanumeric())
        .filter(|token| token.len() >= 2)
        .map(|token| token.to_ascii_lowercase())
        .collect()
}
```

`split` yields the slices between separators. The separator is any char that is not an ASCII letter or digit, so `_` and space and `-` all break tokens. `len` on a `&str` from this split is a byte length, and the tokens are ASCII, so a length under 2 is one character or empty. `a` in `rename a file` disappears. `to_ascii_lowercase` leaves digits alone and folds `A` to `a` without touching a non-ASCII letter. This catalog's names are ASCII.

The index stores cards, a map from name to position, postings, a length per document, and the average length.

```rust
pub struct Bm25Index {
    cards: Vec<ToolCard>,
    by_name: HashMap<String, usize>,
    postings: HashMap<String, Vec<(u32, u32)>>,
    doc_len: Vec<u32>,
    avgdl: f64,
}
```

A posting entry is `(document index, term frequency)`. `build` counts the term inside one card first, then pushes one pair. That matters for the formula. Document frequency is `posting.len()`, the number of cards that contain the term. If the loop pushed once per occurrence, a card that says `rename` twice would count as two documents.

```rust
for (index, card) in cards.iter().enumerate() {
    by_name.insert(card.name.clone(), index);
    let mut counts: HashMap<String, u32> = HashMap::new();
    for term in tokenize(&format!("{} {}", card.name, card.description)) {
        *counts.entry(term).or_insert(0) += 1;
    }
    let mut len = 0u32;
    for (term, tf) in counts {
        len += tf;
        postings.entry(term).or_default().push((index as u32, tf));
    }
    length_sum += u64::from(len);
    doc_len.push(len);
}
```

The indexed text is the name, a space, and the description. The server string is not indexed. A query of `files` matches a card whose name or description contains that token, which the synthetic names do, because the name starts with the server. `avgdl` is `length_sum / cards.len()` when the vec is non-empty, and `1.0` when it is empty, so a later division has a defined denominator on an empty index. `search` returns before it divides, on an empty catalog.

`search` has two paths that meet in one vec. The exact path runs first.

```rust
pub fn search(&self, query: &str, k: usize) -> Vec<Hit> {
    if k == 0 || self.cards.is_empty() {
        return Vec::new();
    }
    let exact = query.trim().to_ascii_lowercase();
    let mut exact_hit = None;
    if let Some(index) = self
        .cards
        .iter()
        .position(|card| card.name.eq_ignore_ascii_case(&exact))
    {
        exact_hit = Some(Hit {
            name: self.cards[index].name.clone(),
            server: self.cards[index].server.clone(),
            score: f64::INFINITY,
        });
    }
```

`trim` removes leading and trailing whitespace. The comparison is the whole remaining string against the whole name. `rename a file` does not equal `files_rename_file`. `calendar_rename_file` does equal that card, and the test `an_exact_name_ranks_first` checks `score.is_infinite()`. `k == 0` returns an empty vec even when the query is an exact name. The caller asked for nothing.

The BM25 path scores every card, then sorts.

```rust
    let terms = tokenize(query);
    if terms.is_empty() && exact_hit.is_none() {
        return Vec::new();
    }
    let mut scores = vec![0.0; self.cards.len()];
    let n = self.cards.len() as f64;
    for term in terms {
        let Some(posting) = self.postings.get(&term) else {
            continue;
        };
        let df = posting.len() as f64;
        let idf = ((n - df + 0.5) / (df + 0.5) + 1.0).ln();
        for &(doc, tf) in posting {
            let tf = f64::from(tf);
            let dl = f64::from(self.doc_len[doc as usize]);
            let denom = tf + K1 * (1.0 - B + B * dl / self.avgdl);
            scores[doc as usize] += idf * (tf * (K1 + 1.0)) / denom;
        }
    }
```

`K1` is 1.2 and `B` is 0.75, both `f64` constants at the top of `index.rs`. For each query term that exists in the postings, the code adds one term's contribution into `scores[doc]`. A term that no card contains is skipped. The contribution is the standard BM25 term:

`idf * (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * dl / avgdl))`

`tf` is how often this card said the term. `dl` is that card's token count. `avgdl` is the mean of those counts. A longer card is discounted, because `b` is 0.75 and the length ratio sits inside the denominator. `idf` is `ln((n - df + 0.5) / (df + 0.5) + 1)`. The `+ 1` inside the logarithm keeps the value positive when a term appears in most of the catalog. A term in every card still adds a small positive number rather than a negative one. `n` is the number of cards.

> **Rust sidebar: `f64`, `let else`, and a score of infinity**
>
> `f64` is a floating-point number. BM25 needs the division and the logarithm, so the scores are not integers. `partial_cmp` is how those scores get ordered, because `f64` does not implement `Ord` (a NaN cannot be sorted against a number). `let Some(posting) = ... else { continue; }` is a `let`-`else`. If the `get` was `None`, the loop continues to the next term. `f64::INFINITY` compares greater than every finite score, and `is_infinite()` is the test the exact-name case uses. Equality on a finite BM25 score is a different question. Two cards with the same `tf` and the same `dl` for every query term get the same `f64`, and the sort falls through to the name.

The sort keeps scores above zero, drops the exact-name card so it is not listed twice, orders by score descending, and breaks ties by name ascending.

```rust
    let mut order: Vec<usize> = (0..self.cards.len())
        .filter(|&index| scores[index] > 0.0)
        .filter(|&index| {
            exact_hit
                .as_ref()
                .is_none_or(|hit| self.cards[index].name != hit.name)
        })
        .collect();
    order.sort_by(|left, right| {
        scores[*right]
            .partial_cmp(&scores[*left])
            .unwrap_or(std::cmp::Ordering::Equal)
            .then_with(|| self.cards[*left].name.cmp(&self.cards[*right].name))
    });
    let room = k.saturating_sub(usize::from(exact_hit.is_some()));
    order.truncate(room);
    let mut hits = Vec::with_capacity(order.len() + usize::from(exact_hit.is_some()));
    if let Some(hit) = exact_hit {
        hits.push(hit);
    }
    hits.extend(order.into_iter().map(|index| Hit {
        name: self.cards[index].name.clone(),
        server: self.cards[index].server.clone(),
        score: scores[index],
    }));
    hits
```

`is_none_or` keeps the index when there is no exact hit, and keeps it when the name differs from the exact hit. `saturating_sub` is the subtraction that stays at zero instead of wrapping. If the caller asked for one hit and the exact name filled it, `room` is 0 and the BM25 list is truncated to nothing. `Hit` carries the name, the server, and the score. It does not carry the description. Chapter 8 looks the description up on the snapshot when it builds a blurb.

A tie is not rare on the synthetic catalog. Cards that contain `rename` twice and `file` twice, and that have the same document length, produce the same score for the query `rename a file`. The name order then decides. `calendar_rename_file_...` sorts before `files_rename_file_...` because `c` sorts before `f`. Chapter 8's dynamic arm calls that first hit and still counts the task as a success, because success looks at the name, not the server. The scorer that creates the tie is this function.

## 7.3 The embedder is a seam

The trait asks for one method. `Send + Sync` is the bound that lets the value live in an `Arc` shared across threads and sit inside a `RwLock`.

```rust
pub trait Embedder: Send + Sync {
    fn embed(&self, text: &str) -> Vec<f32>;
}

/// Eight buckets of byte counts. Not a model. Search does not rank with it.
pub struct HashEmbedder;

impl Embedder for HashEmbedder {
    fn embed(&self, text: &str) -> Vec<f32> {
        let mut buckets = [0f32; 8];
        for byte in text.bytes() {
            buckets[(byte % 8) as usize] += 1.0;
        }
        buckets.to_vec()
    }
}
```

`text.bytes()` walks raw bytes, not characters. For the four ASCII bytes of `echo`, the buckets are index `104 % 8 = 0` for `h`, `99 % 8 = 3` for `c`, `101 % 8 = 5` for `e`, and `111 % 8 = 7` for `o`. The vector is `[1, 0, 0, 1, 0, 1, 0, 1]`. A reader can recompute that on any other short string. Nothing in `search` reads those floats back.

```rust
pub fn search(&self, query: &str, k: usize) -> Vec<Hit> {
    if let Some(embedder) = self.embedder.read().expect("embedder").as_ref() {
        std::hint::black_box(embedder.embed(query));
    }
    self.snapshot().search(query, k)
}
```

`black_box` is an optimization fence. The compiler must treat the vector as used, so a bench that installs an embedder cannot delete the call. The next line still ranks with BM25. The read guard on the embedder ends at the end of the `if let`, before `snapshot()` takes the catalog lock. The two locks are not held together.

> **Rust sidebar: a trait object**
>
> `Arc<dyn Embedder>` is a pointer to some type that implements `Embedder`, plus the table of methods. `set_embedder` stores that pointer. `Gateway` does not name `HashEmbedder` in its struct. A later real model implements the same trait and is passed to `set_embedder` the same way. `dyn` is the opposite of the generics on chapter 5's `CallGate::run`. Generics monomorphize a known closure. A trait object lets the gateway hold one of several embedders chosen at runtime. The cost is an indirect call and the `Send + Sync` bound, because the object can be shared.

`Gateway` stores the embedder beside the snapshot, in its own `RwLock`. Replacing the embedder does not rebuild the index. Ranking does not consult it, so a reload is not required when the embedder changes. That is also why a test can call `set_embedder` after `reload` and still see the same top hit.

## 7.4 Reload stores a pointer

`Gateway::new` installs an empty snapshot. `is_empty` is true. `reload` is the only way a card arrives. There is no `register` on this type.

```rust
pub struct Gateway {
    current: RwLock<Arc<Snapshot>>,
    embedder: RwLock<Option<Arc<dyn Embedder>>>,
}

impl Gateway {
    pub fn snapshot(&self) -> Arc<Snapshot> {
        Arc::clone(&self.current.read().expect("catalog"))
    }

    pub fn reload(&self, load: Load) -> Result<(), CatalogError> {
        let snapshot = Snapshot::build(load)?;
        *self.current.write().expect("catalog") = Arc::new(snapshot);
        Ok(())
    }
```

`Snapshot::build` runs before `write()` is called. The write lock is held for the assignment of a pointer. A search that already cloned the old `Arc` does not take that write lock, and it does not see the new cards. A search that starts after the assignment clones the new pointer. Readers take `read()`, clone the `Arc`, and drop the guard before they score. `search` does that through `snapshot()`.

> **Rust sidebar: `Arc` and `RwLock`**
>
> `Arc::clone` increments a count and copies a pointer. The index stays where it is. Two calls can hold two different snapshots after a reload, because each holds a different `Arc`. The old index is freed when the last `Arc` drops, which is when the last search that cloned it returns and the gateway no longer stores it. `RwLock` allows many readers or one writer. `read()` and `write()` return guards. Dropping the guard unlocks. `expect("catalog")` panics if a previous holder panicked while the lock was held. The lock is then poisoned. This crate does not clear the poison. A panic inside `build` cannot poison the catalog lock, because `build` runs before `write()`.

`call` is synchronous. It clones the snapshot, looks up the card on that clone, and either returns `text` or the description.

```rust
    pub fn call(&self, name: &str, arguments: &Value) -> Result<String, CatalogError> {
        let snapshot = self.snapshot();
        let card = snapshot.card(name).ok_or_else(|| CatalogError::Unknown {
            name: name.to_string(),
        })?;
        if name == "echo" {
            let text = arguments
                .get("text")
                .and_then(Value::as_str)
                .ok_or_else(|| CatalogError::BadArgs("echo requires text".into()))?;
            return Ok(text.to_string());
        }
        Ok(card.description.clone())
    }
```

The `?` on `ok_or_else` returns `Unknown` from `call`. The clone of the description happens after that, so an unknown name does not allocate a description. `echo` does not use the description. The card was still required to exist, which is the "registered, then special-cased" rule from chapter 5. A missing `text` is `BadArgs` and does not touch a semaphore, because this crate has none.

`synthetic` builds the catalog the bench and the 10,000-tool test share. Eight servers, eight verbs, and eight nouns. Tool `i` is `{server}_{verb}_{noun}_{i}`.

```rust
let server = SERVERS[index % SERVERS.len()];
let verb = VERBS[(index / SERVERS.len()) % VERBS.len()];
let noun = NOUNS[(index / (SERVERS.len() * VERBS.len())) % NOUNS.len()];
```

Server changes on every index, verb changes every 8, noun changes every 64. The description is `Use the {server} server to {verb} a {noun}. Tool number {index}.` The generator is in this crate so the server bench does not depend on the chapter 6 crate. Chapter 8 imports `synthetic` from here. The demo uses two hand-built cards instead, so the printed hit is obvious.

```rust
fn main() {
    let gateway = Gateway::new();
    gateway
        .reload(Load {
            native: vec![card(
                "files_rename_file",
                "Rename a file on the files server.",
                "files",
            )],
            plugins: vec![],
            upstreams: vec![gw_catalog::Upstream {
                name: "mail".into(),
                tools: vec![card(
                    "mail_search_message",
                    "Search a mail message.",
                    "mail",
                )],
            }],
        })
        .expect("reload");
    let hits = gateway.search("rename a file", DEFAULT_SEARCH_LIMIT);
    println!("tools={}", gateway.len());
    for hit in hits {
        println!("{} ({})", hit.name, hit.server);
    }
}
```

`DEFAULT_SEARCH_LIMIT` is 5. The query shares the tokens `rename` and `file` with the first card's description. The mail card shares neither. One hit is printed.

## 7.5 What the tests lock in

The tests are `steps/ch07-catalog/tests/catalog.rs`.

`reload_swaps_the_arc_and_keeps_the_old_snapshot` loads `echo`, clones the snapshot into `held`, then reloads three cards: a native `files_rename_file`, a plugin `notes_read_note`, and an upstream `mail_search_message`. `held.len()` stays 1 and `held.card("echo")` is still `Some`. `gateway.len()` is 3. `origin("notes_read_note")` is `Plugin` and `origin("mail_search_message")` is `Upstream`. A search for `rename a file` returns `files_rename_file` first. The held `Arc` is the proof that reload publishes a new pointer.

`a_duplicate_name_does_not_replace_the_catalog` loads `echo`, then reloads a load whose native list and plugin list both contain `echo`. The error is `Duplicate { name: "echo" }` and `len` stays 1. The second load's cards are gone, including the fact that a plugin tried to add one.

`an_exact_name_ranks_first` loads `files_rename_file` and `calendar_rename_file`, searches the second name, and checks that hit 0 is that name with an infinite score.

`call_uses_the_snapshot_it_captured` calls `echo` with `{"text":"hello"}` and expects `hello`. It then installs `HashEmbedder` and searches `echo`. Hit 0 is infinite. The test name describes `call`'s first line, the `snapshot()` clone. The assertions check the echo result and the embedder seam.

`ten_thousand_tools_find_rename` loads `synthetic(10_000)` as native tools and searches `rename a file` with limit 5. It expects five hits, and it expects at least one name that contains both `rename` and `file`. It does not require the first hit to be a `files_` tool. The tie-break in section 7.2 is why that requirement would be the wrong assertion.

## Build, run, and benchmark

```bash
cargo nextest run --locked -p ch07-catalog
```

```text
Starting 5 tests across 3 binaries
        PASS [   0.003s] (1/5) ch07-catalog::catalog a_duplicate_name_does_not_replace_the_catalog
        PASS [   0.004s] (2/5) ch07-catalog::catalog reload_swaps_the_arc_and_keeps_the_old_snapshot
        PASS [   0.004s] (3/5) ch07-catalog::catalog an_exact_name_ranks_first
        PASS [   0.003s] (4/5) ch07-catalog::catalog call_uses_the_snapshot_it_captured
        PASS [   0.154s] (5/5) ch07-catalog::catalog ten_thousand_tools_find_rename
     Summary [   0.158s] 5 tests run: 5 passed, 0 skipped
```

The 10,000-tool test is the slow one, 0.154 s in this run. It builds the index and searches once. The summary is 0.158 s.

```bash
cargo run -p ch07-catalog
```

```text
tools=2
files_rename_file (files)
```

The binary loads one native tool and one upstream tool and searches `rename a file`. No key, no socket.

| Benchmark | Mean | Target | What it is |
|---|---|---|---|
| `catalog_search_10k` | 299.0 µs | search under 1 ms | top-8 BM25 over 10,000 tools |
| `catalog_reload_10k` | 27.42 ms | rebuild plus the `Arc` store | clone 10,000 cards, build the index, store it |
| `catalog_arc_swap` | 2.467 µs | the pointer swap on a 1-tool catalog | hold the old `Arc`, reload one card |

`catalog_search_10k` builds the gateway and the 10,000-card index outside the sample. The timed closure is `search("rename a file", 8)` and `black_box` of the hits. No embedder is installed, so the timed search does not call `embed`. `catalog_reload_10k` clones the 10,000 cards and rebuilds the index inside the sample. That clone is part of the reload the caller pays. `catalog_arc_swap` times a reload of one card while an `Arc` from before the reload is still held. The search number is the server. Chapter 6's client search of 10,000 tools was 146.8 µs. This server search measured 299.0 µs on the Benchmarks runner. They are different crates and different machines. This search also walks the cards once for an exact name before it scores.

The table is `mean.point_estimate` from the Benchmarks workflow on ubuntu-latest, [Benchmarks run 38863938100](https://github.com/agnathan/rust-agent-harness/actions/runs/38863938100), section `7` (recorded as `gw7`). How to read the `time:` line is in [How the numbers were measured](appendix-benchmark-method.md).

## Pitfalls

`reload` of a duplicate returns the error and leaves the old snapshot. Code that ignores the `Result` and then searches will see the old catalog and treat the load as landed. The unique cards in the rejected load are not merged in. Duplicate is fail-closed for the whole `Load`.

The write lock is short only if the caller clones the `Arc` and drops the guard. A search that holds the `RwLockReadGuard` across the BM25 walk blocks `reload` for the whole scan. `search` clones, drops the guard, then scores. A new function that scores while the guard is in scope gives the lock back the long critical section this chapter removed.

`HashEmbedder` is not a ranking signal. A test that expects nearest-neighbor order from those eight floats is testing a model this chapter does not have. `black_box` forces the call to happen. It does not feed the vector into `scores`.

Exact-name ranking uses the trimmed query as the whole name. A query of `rename a file` takes the BM25 path. A query of `files_rename_file` with a different case takes the infinite-score path, because the comparison is `eq_ignore_ascii_case`. The registry in chapter 5 did not fold case. This search does, and only for the exact path. BM25 folds case in `tokenize`, so the two paths agree on ASCII case and still disagree on what "exact" means.

`PluginSet.plugin` and `Upstream.name` are not the origin and not the server. `build` never reads them. Two cards can share a server string and still have different origins if one was in `native` and one was in `upstreams`. `origin()` answers the list. `Hit.server` answers the card.

An empty token stream makes `avgdl` zero when every card's name and description tokenize to nothing. `search` on a normal catalog does not hit that. A catalog of one-character names would, and `dl / avgdl` becomes a division by zero inside the BM25 denominator. The synthetic generator and the demo cards are all longer than that. A loader that accepts arbitrary descriptions should know the formula assumes a positive average length. The empty-catalog branch sets `avgdl` to `1.0` and `search` returns before using it.

`call` on a name that is not `echo` returns the description and ignores the JSON. A client that sends `{"to":"b.txt"}` still gets the description string back. Chapter 8's token count for the result is the length of that string.

## Exercises

The reference is `steps/ch07-catalog`. There is no `my-harness` stub. The catalog stays in the gateway process.

1. Build a `Load` whose native list is `echo` on server `core` and whose plugin list is also `echo`. What is `gateway.len()` after `reload` returns, and which `CatalogError` variant is it? Which snapshot is `snapshot()` equal to, the failed load or the previous one?
2. Search `calendar_rename_file` against the two-card catalog in `an_exact_name_ranks_first`. Why is the score infinite, and what is `room` when `k` is 1? What does `search` return when `k` is 0?
3. Hold the `Arc` from `snapshot()`, reload a one-card catalog, and call `card("echo")` on the held value and on `gateway.snapshot()`. Which one still has `echo`? Point at the line in `reload` that makes that true.
4. `tokenize("rename a file")` drops a token. Which one, and which comparison drops it? Separately, would `search` treat a card named `rename a file` as the infinite-score exact hit for that same query? Would it treat a card named `rename_a_file` as the exact hit? The exact path compares the whole trimmed string. The BM25 path only sees the tokens.

## Guardrails in this chapter

The catalog boundary is still not a security boundary. The catalog is [`docs/hermes-guardrails.md`](../docs/hermes-guardrails.md).

**Duplicate names fail closed.** A second `echo` does not overwrite. The previous `Arc` stays. Hermes overwrites a same-toolset duplicate (`tools/registry.py`). This chapter refuses, and it refuses the whole load.

**Reload does not edit a snapshot a call already holds.** `call` and `search` clone the `Arc` first. That is the consistency rule. It is not authentication.

Plugin tools are whatever the `Load` contains. Hermes scans plugins at install (`tools/plugin_guard.py`, H3: 400 files, 10 MB total, 1 MB per file). This chapter does not scan. Upstream tools are an in-memory list. The OSV check before an npx or uvx launch (H4, `tools/osv_check.py`) is noted on chapter 42. Live federation is chapter 37.

Context-file injection scanning (F2) and the 20,000-character cap (F3) are chapter 34. They are not applied to tool descriptions here.

## Chapter summary

- **Load.** Native, then plugins, then upstreams. A duplicate name aborts the reload and leaves the previous `Arc`.
- **Search.** BM25 with k1 1.2 and b 0.75, exact name first at infinite score, ties broken by name. 10,000 tools, top 8, measured **299.0 µs**.
- **Reload.** The index is built, then the `Arc` is stored. Rebuilding 10,000 tools measured **27.42 ms**. Swapping a one-tool snapshot while holding the old `Arc` measured **2.467 µs**.
- **Embedder.** Optional, eight byte buckets, fenced with `black_box`. Ranking does not read the vector.

## What's next

Chapter 8 gives each session its own revealed set on top of this snapshot. `search_tools` and `describe` are capped, `set_task` picks a server, and a fake rename task counts schema tokens three ways. The index this chapter just built is the one those searches call.
