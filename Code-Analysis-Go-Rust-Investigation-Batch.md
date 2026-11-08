# Go/Rust real-change investigation batch (2026-11-08)

**Draft, not merged:** [#1290](https://github.com/tt-a1i/archify/pull/1290), head `ac36a4ab0`, base `codex/go-rust-batch-baseline` (`70bdf0227`, merge of Go #1285 and Rust #1288). Review order: #1289 merges both baselines; this PR targets that merged branch. No merge, no `labs/code-analysis` update, no live installation.

This revision started from `c5616d34d` and does four things: it reproduces and fixes a Rust wrong-target, replaces the batch scorer with a counterexample-checked entry, reruns baseline and candidate on the same questions, and replays the final ZIP. The fix changes no real-question hit; it removes a wrong target that the previous heuristic produced on a cargo-check-valid case.

## Question

On real Go and Rust changes, does the normal change query answer four things: which definition changed, who directly calls it, which calls only prove an interface/trait declaration, and where can the reader verify the call in source?

## Fixed baselines

| Line | Commit | Meaning |
| --- | --- | --- |
| Go | `209f4857c` | #1285 accepted interface-candidate work |
| Rust | `fef42b806` | #1288 fixed commit |
| Batch base | `70bdf0227` | merge of both lines; this branch reuses it instead of duplicating history |
| Stage baseline | `c5616d34d` | same 12 questions before the accessor/v7 revision |
| Candidate | `ac36a4ab0` | Rust v7, scorer, comparison and replay |

Sample trees are independent `git worktree` checkouts at the fixed base/head commits. No project build or test was executed. Go used Go 1.27.2, default `GOOS/GOARCH`, cgo disabled. `clap` and `tracing` were read with a generated `Cargo.lock` because the extractor uses `--locked`.

## Cases and change groups

Five previously unused repositories: `caddyserver/certmagic`, `gin-gonic/gin`, `clap-rs/clap`, `tokio-rs/tracing`, `hashicorp/raft`. `marshallpierce/rust-base64` is regression only. Twelve cases form six independent new base/head groups; two questions from one pair count once.

| Group | Cases |
| --- | --- |
| certmagic `16c9db14`→`1a2275d5` | certmagic-load, certmagic-store |
| certmagic `2d114193`→`9a56fcd4` | certmagic-interface, certmagic-interface-load (reserved Go) |
| gin `8d0468f7`→`d75fcd4c` | gin-close, gin-hijack |
| clap `b55ebc9f`→`67202405` | clap-any-value-parser, clap-typed-value-parser (reserved Rust) |
| tracing `d3eb109e`→`f42e7e6d` | tracing-layer-event-enabled, tracing-subscriber-event-enabled |
| raft `d3c91249`→`a2e87783` | raft-stage-commit-index |

The raft group adds a head-only `CommitTrackingLogStore` interface: `StageCommitIndex` is declared at `log.go:211`, called at `raft.go:1401` from `tryStageCommitIndex`, and implemented by `*InmemCommitTrackingStore.StageCommitIndex` at `inmem_store.go:156`.

Reserved answers were committed in `cca4e8066` before any candidate run and executed only after the rules were final. They caused no rule change.

## Whole-batch result

| Scope | Definitions | Calls found | Wrong | Missed | Extras |
| --- | ---: | ---: | ---: | ---: | ---: |
| All 12 cases | 12/12 | 56/73 | 0 | 17 | 0 |
| Go (7) | 7/7 | 51/56 | 0 | 5 | 0 |
| Rust (5) | 5/5 | 5/17 | 0 | 12 | 0 |
| New repositories (9) | 9/9 | 39/55 | 0 | 16 | 0 |
| Existing regression (1) | 1/1 | 4/4 | 0 | 0 | 0 |
| Reserved Go (1) | 1/1 | 13/13 | 0 | 0 | 0 |
| Reserved Rust (1) | 1/1 | 0/1 | 0 | 1 | 0 |

Target mix: 5 determined, 63 candidate (interface/trait declaration), 5 explicitly unknown. The candidate run displayed 5 determined and 51 candidate targets; the five unknown questions (`gin`) produced no call record, so no unknown row was displayed. Every candidate carries `runtimeTarget: "not-determined"`; none is presented as a definite implementation.

Baseline and candidate produced the same per-question counts, wrong/missed/extras and displayed target classes. `evidence/comparison/comparison.md` has the per-case table.

## Wrong-target reproduction

Fixture (`benchmarks/.../fixtures/rust-accessor-shadow`):

```rust
pub trait Gate { fn enabled(&self) -> bool; }
pub struct Other;
impl Other { pub fn enabled(&self) -> bool { false } }
pub struct Wrapper<T> { inner: T }
impl<T: Gate> Wrapper<T> {
    pub fn as_ref(&self) -> &Other { &Other }
    pub fn check(&self) -> bool { self.as_ref().enabled() }
}
```

The fixture passes `cargo check`. Baseline `c5616d34d` (adapter 6 / `rust-source-direct-v6`) reported zero references to `Other::enabled`; its raw facts at line 23 contained `unresolved` plus `rust-trait-method-candidate` → `Gate::enabled` line 2. A reader would be sent to the generic bound even though `as_ref` returns `Other`.

Candidate v7 (adapter 7 / `rust-source-direct-v7`) reports one `Other::enabled` reference from line 23 to `src/lib.rs:8`, via `rust-inherent-source-candidate`, with no trait candidate. The inner `self.as_ref()` is resolved to `Wrapper::as_ref` at line 18.

Targeted sibling checks in `test/rust-calls.test.mjs`: `AsRef<G>`, `Deref { type Target = G; }` and `Borrow<G>` each reach the trait bound; an inherent accessor shadows the wrapping traits; swapped parameters `impl<A: Right, B: Left> Pair<B, A>` map `first` to `Left::make` and `second` to `Right::make`. The old one-parameter-wrapper guess is gone: a `Borrowed<G>(G)` fixture with `self.as_ref()` and no inherent return, `AsRef`, `Borrow` or `Deref` evidence now stays `unresolved` instead of reaching `Gate`.

## Product fixes

1. **Evidence-based receiver typing (Rust v7).** Accessor receivers unwrap only with captured source evidence: an inherent method return type, an `AsRef`/`Borrow` generic target, or a `Deref::Target`. A unique inherent method shadows those wrapping traits. Generic fields are substituted by declaration position, not by parameter name, including swapped and differently instantiated parameters. Calls without evidence stay unresolved. `docs/RUST.md` and the raw-facts schema describe the v7 scope. The version bump is deliberate: baseline and candidate evidence now record different `adapterRevision` and `callModel` values.
2. **Trait-default references.** Default bodies are registered at the `fn` keyword while trait calls target the method name. The change question unions both anchors, restricted to the declaring file. Trigger: `dispatcher.rs:514` resolves to `subscriber.rs:305:8`, caller `event` at line 513. Negative control: a concrete impl call stays resolved to the impl.

## Scoring contract and counterexamples

`run.py` has one `score_case(case, query)` entry. Real runs load the query saved under `<out>/queries`; the counterexample pass mutates that full query and sends it back through the same entry. Each run checked:

- deleting a required target;
- moving a declaration to a wrong line;
- adding an extra call;
- duplicating an existing call;
- changing a direct caller;
- promoting a candidate to a determined target.

Two upstream omissions are preserved: an absent `target.file` means the call file, and end coordinates are compared only when both the frozen answer and the query provide them. Unlisted results are split into `proven-error` (duplicate record, unresolved record carrying a target, invalid navigation) and `needs-source-review`; only proven errors fail the case. Both baseline and candidate executed 56 checks, all passed, and every required kind was covered.

The first baseline attempt aborted with `raft-stage-commit-index: missing sample roots` because the case id expects `raft-stage-commit-index-base/-head` but the worktrees had been created as `raft-stage-commit-base/-head`. The raw output and reason are kept in `evidence/stage-baseline/aborted-run.txt` and `aborted-run-reason.txt`; after `git worktree move`, both complete runs finished and agreed.

## Reader paths

- **Go, raft:** start from `CommitTrackingLogStore.StageCommitIndex` at `log.go:211` (head-only definition), verify the call at `raft.go:1401` with direct caller `tryStageCommitIndex` at line 1393, and the captured implementation `*InmemCommitTrackingStore.StageCommitIndex` at `inmem_store.go:156`.
- **Rust, accessor:** the baseline path said `Gate::enabled`; the candidate path says `Other::enabled` at `src/lib.rs:8`. A reader can open `Wrapper::as_ref` at line 18, see `&Other`, then verify `Other::enabled` at line 8. The question also leaves runtime dispatch unknown where the evidence is only a trait/interface declaration.

## ZIP replay

The final ZIP was unpacked into a fresh directory, the Code Analysis module installed its locked dependencies with `npm ci` inside that disposable copy, and three questions were replayed: the Wrapper counterexample, `raft-stage-commit-index`, and `base64-inner-decode`.

| Run | Rust identity | `Other::enabled` refs | raft result | base64 result |
| --- | --- | ---: | --- | --- |
| Stage baseline `c5616d34d` | adapter 6 / `rust-source-direct-v6` | 0 | raft.go:1401 → log.go:211 | 4 trait candidates |
| Normal candidate | adapter 7 / `rust-source-direct-v7` | 1 at `src/lib.rs:8` | raft.go:1401 → log.go:211 | 4 trait candidates |
| Fresh ZIP | adapter 7 / `rust-source-direct-v7` | 1 at `src/lib.rs:8` | raft.go:1401 → log.go:211 | 4 trait candidates |

Normal and ZIP runs produced the same snapshot IDs and call results. The ZIP raw facts show `rust-inherent-source-candidate` for `as_ref` (line 18) and `enabled` (line 8), with no `Gate::enabled` candidate. ZIP SHA256 `6f6314c95b12a0249dcda61513c821622a53d718caab9cea2f193ae6a4bc3a60`.

## Verification

- `node --test modules/code-analysis/test/*.test.mjs`: 435 pass, 0 fail, 0 skipped.
- Full batch: 56/73 calls found, 0 wrong, 17 missed, 0 extras; 56 counterexample checks passed with full coverage.
- Baseline and candidate used the same cases, sample roots and call positions; the per-case comparison is committed.
- ZIP replay matches the normal candidate CLI for the counterexample and both representative real questions.
- CI run [42496860443](https://github.com/tt-a1i/archify/actions/runs/42496860443) for head `ac36a4ab0` completed successfully; only the deploy jobs were skipped. PR stays Draft and unmerged.

## Limits and next problem

Remaining misses are macro-argument calls (`clap`), external embedded interface implementations (`gin`), and field receivers whose generic name changes between struct and impl, plus macro-produced receivers (`tracing` `layered.rs`, `fmt/mod.rs`).

The most worthwhile next problem is substitution through renamed generics: `Layered<L, I, S = I>` stores `inner: I`, while the impl is `impl<S> Subscriber for Layered<L, S>`. Mapping impl parameters to struct parameters at the type-hint layer would recover several currently missed calls without a broader receiver heuristic.

## Attribution

Benchmark design, scoring, extractor/query changes and tests were written in this session on top of the team baselines. Upstream repositories and commits are the work of their maintainers.
