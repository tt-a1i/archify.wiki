> 本页记录 2026 年 11 月的 Labs 实验。当前进展见 [Code Analysis](https://github.com/tt-a1i/archify/wiki/Code-Analysis-%C2%B7-One-Page)，其他实验见[历史验证记录](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Archive)。

# Code Analysis: reliable source investigation

This experimental work makes source investigations more traceable: locate definitions and imports, inventory Python calls with explicit unknowns, and compare selected definitions across two revisions. A fixed evaluation of seven real projects found useful improvements, with substantial limits on call resolution and no claim of runtime behavior or general accuracy.

## Status and versions

The work is an unmerged native stack, [#1237](https://github.com/tt-a1i/archify/stack/1237), consisting of Draft PRs [#1235](https://github.com/tt-a1i/archify/pull/1235), [#1236](https://github.com/tt-a1i/archify/pull/1236), and [#1243](https://github.com/tt-a1i/archify/pull/1243). No PR has been merged; the original 14 contributor branches remain. This is experimental, not a release or live installation.

| Revision | Role |
| --- | --- |
| [`bf0a29e`](https://github.com/tt-a1i/archify/commit/bf0a29e7664f52973d06a8e6a608df2db1ecbd39) | Labs baseline |
| [`7fa8827`](https://github.com/tt-a1i/archify/commit/7fa882747cda2fc150c120b62a039c6d783d1ccf) | Combined investigation baseline |
| [`8739a97`](https://github.com/tt-a1i/archify/commit/8739a9769e69eb822ad9459eb15baa2884b35209) | Python lexical calls |
| [`92606d7`](https://github.com/tt-a1i/archify/commit/92606d7e8d1a55a800c0ee0ea34753630682c0f5) | Final paired-definition candidate |

**Public replay:** a fresh GitHub fetch of the pinned analyzer and all 12 target roots passed the source/committed-ZIP replay. The executable bundle and structured receipts are in `assets/reliable-investigation/` in this Wiki Git repository. Local tests, public replay, CI and human review remain separate evidence.

**CI, 6 November 2026 17:33 UTC:** [#1235](https://github.com/tt-a1i/archify/actions/runs/42259535367) and [#1236](https://github.com/tt-a1i/archify/actions/runs/42259552840) completed with the previously reproduced Labs README motion-proof digest failure and its dependent Node 22 gate; all other executed jobs passed, including Code Analysis and ZIP freshness. [#1243](https://github.com/tt-a1i/archify/actions/runs/42260656265) also completed with the same verified failure. Each run has 17 successful jobs, the README regression and dependent Node 22 gate failed, and two deployment jobs skipped. Code Analysis, ZIP freshness, browser/WebM, Windows portability and package smoke passed. CI is not green. The mismatch is expected `ca273484a235600f96a74351ac3976cdb6bffb1cfb5d0b86f9ced8c21bd1aa80`, actual `7f68d7303c86988cfbe228202d25fc6da42fb174be47df5f637d57c39fbf5766`.

## What was measured

The original questions were informed by source-first investigations. The atomic scoring units were frozen after prior analyzer exposure: this is a targeted regression evaluation, **not a blind or held-out benchmark**. The expected source facts were derived independently of analyzer output. Grading checks selected identities, spans, source hashes and navigation where applicable; manual source reading and runtime observations are not credited as analyzer answers.

| Selected units | Labs | Combined | Python | Final |
| --- | --- | --- | --- | --- |
| Function locations (8) | 7 correct, 1 omitted | 8 correct | 8 correct | 8 correct |
| Import sites (7) | 7 correct | 7 correct | 7 correct | 7 correct |
| Python callsites (52) | 52 omitted | 52 omitted | 4 targets, 48 unknown | 4 targets, 48 unknown |
| Commander dynamic/member calls (2) | 2 omitted | 2 unknown | 2 unknown | 2 unknown |
| Changed definitions (8) | 8 omitted | 3 correct, 5 omitted | 3 correct, 5 omitted | 8 correct |
| Outgoing import sites (4) | — | — | — | 4 correct |

The final evaluation also records two Java call boundaries as explicitly unavailable, with null totals. The four Python targets match the supported frozen subset; 48 unknowns are not recovered targets. There were no wrong or omitted expected units in the final **selected** set. The scorer does not inventory every extra assertion across each project, so this is not an all-output precision or zero-false-positive claim.

Eight changed definitions come from four projects: Commander (3), HTTPX (2), pluggy (1), and SLF4J (2). Redux is the fifth paired change, but its selected change is an export, not a scored changed definition. These source facts do not answer runtime questions such as which plugin or provider executes, callback identity, or transitive impact.

## Projects and pinned sources

Five rows have base and head revisions; Guava and pandas are single-revision source questions. Links point to the exact public commits.

| Project | Base | Head | Selected investigation |
| --- | --- | --- | --- |
| Redux | [85d7f27](https://github.com/reduxjs/redux/commit/85d7f27a0f017c80798207b5e799899078a90ca0) | [c9e0650](https://github.com/reduxjs/redux/commit/c9e06506f88926e252daf5275495eba0c04bf8e3) | Public export and existing callers |
| Commander | [3ae30a2](https://github.com/tj/commander.js/commit/3ae30a291a777ad1f748d86f49903579277f9ea0) | [2c7f687](https://github.com/tj/commander.js/commit/2c7f687eaea6e7b29b917db8d71a06fe6fbfb53e) | Hook registration and dispatch |
| pluggy | [2e916c2](https://github.com/pytest-dev/pluggy/commit/2e916c21f3e5b60865d3f1f2d6f0932d61c77707) | [3d5417a](https://github.com/pytest-dev/pluggy/commit/3d5417a4eff449e17e5bb3e1545b63cbf0e0c768) | Hook filtering and invocation |
| HTTPX | [eeb5e3c](https://github.com/encode/httpx/commit/eeb5e3c2a3ff2403ec47b5926715ecd61143d92d) | [e9cabc8](https://github.com/encode/httpx/commit/e9cabc8e1deb6548c5c5e2f453e343d39a2a5321) | Deferred imports and constructor paths |
| SLF4J | [aa13da3](https://github.com/qos-ch/slf4j/commit/aa13da39edd4195c25eecb1263c4bf3f8902a3e4) | [9783320](https://github.com/qos-ch/slf4j/commit/9783320b6c4411a0b120cad9e32cd9a981b1dac2) | Explicit provider selection |
| Guava | — | [f06690f](https://github.com/google/guava/commit/f06690fa3e874f65515e8fd338a74d636e2c792f) | Java Unicode source locations; `guava/src` scope |
| pandas | — | [0691c5c](https://github.com/pandas-dev/pandas/commit/0691c5cf90477d3503834d983f69350f250a6ff7) | Indexing definitions and calls |

The cases cover JavaScript, TypeScript, Python and Java; Ruby and other languages are not covered. Captured and role-filtered file counts do not include files excluded before capture and do not establish whole-repository coverage.

## Final local verification

At `92606d7`, source and the committed ZIP produced byte-identical raw facts for **12/12 checks**, equivalent normalized results for **10/10 saved questions** and **5/5 paired questions**, and matching exits for all 27 commands. Normalization only removes run-specific raw-facts and workflow paths. This equality checks packaging consistency, not correctness by itself.

Four paired workflows were ready with exit 0. SLF4J returned exit 1 and an incomplete, partial result on both modes: [`slf4j-migrator/jcl/jclcontent.java`](https://github.com/qos-ch/slf4j/blob/9783320b6c4411a0b120cad9e32cd9a981b1dac2/slf4j-migrator/jcl/jclcontent.java#L19) is a conversion example containing top-level assignments. The selected definitions remained available and gradeable; the repository scan was not complete.

The final module suite passed **331/331** tests. An independent agent review reran **9 library probe groups and 4 CLI cases**; this is not human review. The committed `archify.zip` has SHA-256 `5580acd25f745f34eb4d4f1e8e5f3d2cb0468ff76ba5baeefeb63417378e4ea3`; all 153 tracked Code Analysis module files matched the archive. No target application was executed.

## Design and boundaries

The Python design inventories source calls separately from resolving bindings. It resolves only a conservative supported subset of direct names and preserves unresolved cases explicitly. The [Python 3.13 execution model](https://docs.python.org/3.13/reference/executionmodel.html#resolution-of-names) explains why function-wide bindings and scope matter; the pinned [Pyright binder](https://github.com/microsoft/pyright/blob/3afce1fa9c668e051f9f762c5e9d7b43d0494933/packages/pyright-internal/src/analyzer/binder.ts#L638-L700) shows separate handling of function headers; and pinned [scip-python import handling](https://github.com/sourcegraph/scip-python/blob/5be9d93187112aa0ef1cbc52e1c5ea927463c988/packages/pyright-scip/src/treeVisitor.ts#L433-L454) illustrates preserving import provenance. These sources informed design choices, not a measured comparison against those tools.

A lexical edge is not a guarantee of runtime dispatch. Decorated targets, dynamic calls, member resolution, reexports and other unsupported binding cases require caution. Java call tracing is unavailable in this pinned `92606d7` composition; changed-definition comparison does not infer renames, moves or runtime impact. The independently developed [Java call Draft #1239](https://github.com/tt-a1i/archify/pull/1239) has its own [evaluation and limitations](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Java-Calls). It is not included in this matrix; combining the two Java adapter changes still requires revision reconciliation and validation.

## Reproduce

The Wiki replay bundle contains the frozen public inputs, scorer and provenance. It fetches the exact source projects and product commit, executes the analyzer from both source and its committed ZIP, and compares receipts; it does not run the target applications. GitHub and npm network access, Git, Node **22.23.2**, npm and Python **3.13** are required; install these runtimes separately. Each full run needs a new work directory and space for the checkouts and outputs.

```sh
git clone https://github.com/tt-a1i/archify.wiki.git
cd archify.wiki/assets/reliable-investigation
python3.13 replay.py --revision paired --work /path/to/new-replay
```

Inspect the preflight, command records, unit grades, paired contract and source/ZIP comparison in the work directory. A partial directory is not a successful run. The bundle's `README.md` describes the contract and oracle provenance. The recorded run completed on macOS with Node 22.23.2 / Python 3.13.16. See `receipts/public-replay-92606.json`, `receipts/unit-results.json`, `receipts/baseline-unit-results.json` and `receipts/source-vs-archive.json` in the bundle. Personal execution paths are replaced by placeholders; source facts and outcome statuses are unchanged.

## Python explicit-import follow-up (2026-11-07)

[Draft #1252](https://github.com/tt-a1i/archify/pull/1252) builds on fixed #1250 without rewriting the retained team contributions. A source-first Click/Jinja sample recovered three missed function-local explicit-import targets: selected correct targets increased from 2 to 5, with 0 wrong targets, 0 omitted calls and 5 expected unknowns in both candidate source and extracted ZIP. [The separate validation record](Code-Analysis-Python-Explicit-Imports) contains fixed commits, per-unit evidence, repeatable commands, the rejected initial package, and the retained baseline TypeScript test failure. This follow-up does not replace the historical matrix above or establish general call accuracy.
