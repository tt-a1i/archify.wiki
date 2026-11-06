# Node package conditions and source-resolution boundaries

Validation date: 2026-11-06. Base: [`labs/code-analysis@bf0a29e7`](https://github.com/tt-a1i/archify/tree/bf0a29e7664f52973d06a8e6a608df2db1ecbd39). Candidate: [`f160d1deb`](https://github.com/tt-a1i/archify/commit/f160d1deb412a16f5eccb58af7130740d69607dd), submitted as [Draft #1219](https://github.com/tt-a1i/archify/pull/1219). This is a validation and review record; the candidate is not merged. [Validation index](Code-Analysis-Validation)

## What was wrong

With a package map that gives `import` and `require` different files, Labs can mark an ESM import as resolved to the CommonJS target. Dynamic `import()` inside a CommonJS file also selects the wrong branch. This was first reproduced in a constructed six-file probe during source inspection. It is a wrong-target problem even when the resolved count does not change.

The adapter called TypeScript's resolver without its usage mode. In the installed TypeScript 5.9.3 implementation, NodeNext resolution without a mode selects `require` conditions. The candidate gets the mode from `program.getModeForUsageLocation` for each literal reference. That API accounts for the file/package format, compiler options, emitted syntax, and explicit type-only `resolution-mode` attributes. The existing snapshot host, parser and resolver remain in use.

## Independent checks and fixed inputs

| Input | Scope and oracle | Labs → candidate |
| --- | --- | --- |
| Authored conditional-import probe | 6 files, 6 references; direct Node execution and `import.meta.resolve` / `require.resolve` | Four wrong targets corrected; total resolved count stays 6 |
| [Node package-import fixture at `aa4c7758`](https://github.com/nodejs/node/tree/aa4c77582be995286fc6e00aaf530dc7ade102a9/test/fixtures/es-modules/pkgimports) | Five unchanged upstream files plus two explicitly authored literal callers; 6 JS files, 6 references | Three wrong targets corrected. Four literal references agree with Node; the upstream importer's two computed references remain opaque |
| [dependency-cruiser at `e6517db0`](https://github.com/sverweij/dependency-cruiser/tree/e6517db02e169f3db5c838bb1565ebd0fefeb452) | `src/**/*.mjs`, `bin/**/*.mjs`, `test/api.spec.mjs`, `test/report/mermaid/mermaid.spec.mjs`; 198 files, 550 references | All import records unchanged; six API self-references remain unresolved as described below |
| [kleur 4.1.5 at `fa345448`](https://github.com/lukeed/kleur/tree/fa3454483899ddab550d08c18c028e6db1aab0e5) | Default scan; 10 selected files, 23 references | All import records unchanged |

All four scopes have zero parse errors. File records and function measurements are unchanged. The normal CLI and the unpacked archive produce byte-identical raw facts for each input. The two real projects are compatibility controls and sources of remaining gaps; this experiment does not claim that they experienced the constructed wrong-branch incident. Node's upstream fixture was adapted with authored callers, not presented as a full Node repository scan.

Three added regressions fail on the exact Labs base and pass with the fix. They cover JavaScript import/export/require/dynamic import, TypeScript emission and explicit type-only mode overrides, and unavailable or directly null-mapped imports. The module suite passed 231/231; after selecting adapter revision 5, all 52 affected semantic, identity, comparability and revision checks passed. Revisions 2 and 4 already belong to separate TS candidates #1213 and #1214. Combining candidates will require its own distinct extraction identity.

The archive was built twice with official Node 22.23.2, with SHA256 `650b2cfd38d34bd4f716cb8be53917e42882531e887fb161dd94bedb5644a95f`. CLI/oracle checks used Node 22.23.3 and TypeScript 5.9.3. Local Python-dependent module tests used Python 3.13.16. CI status is recorded on the PR; local checks do not establish remote acceptance.

## What the other analyzers teach us

[dependency-cruiser uses enhanced-resolve](https://github.com/sverweij/dependency-cruiser/blob/e6517db02e169f3db5c838bb1565ebd0fefeb452/src/extract/resolve/resolve.mjs), with [caller-configurable conditions](https://github.com/sverweij/dependency-cruiser/blob/e6517db02e169f3db5c838bb1565ebd0fefeb452/doc/options-reference.md). Its generated configuration includes `import`, `require`, `node`, `default` and `types` together. Its lower-level default also disables export-map processing for compatibility unless configuration enables it. These are explicit policy choices; a run's configuration must be known before its result can be used as a comparison.

For Archify's present per-import evidence, the useful design is to preserve the loading context of each reference and reuse the existing compiler API. Adding another resolver would create a second policy to maintain. Node execution or its resolver provides a separate oracle for the particular runtime case; TypeScript's source/declaration resolver answers a different question. A larger resolved count alone cannot establish accuracy.

## Remaining gaps, with counterexamples

1. **Declarations can conceal executable entries.** The six real self-imports in dependency-cruiser's API tests are still unresolved in the selected source scope. Its export map has `types` entries before `import`. TypeScript finds declaration files outside the selected set, while Node independently resolves all six imports to captured `.mjs` implementation files. Expanding the selected set to include declarations would answer a type-dependency question; it would not establish the runtime target. This is separate from #1214's relative CommonJS directory-entry fix.
2. **Matched null conditions can fall through.** With `"#blocked": {"import": null, "default": "./fallback.cjs"}`, TypeScript 5.9.3 resolves an ESM reference to the fallback. Node rejects it. The mode fix does not repair this resolver behavior. The same class of discrepancy is discussed in [TypeScript #62439](https://github.com/microsoft/TypeScript/issues/62439). A directly null-mapped import is covered by the passing negative control; the nested conditional-null case is retained as a separate failing research case.
3. **Runtime context remains bounded.** User conditions, custom loaders, generated outputs and execution success are not established by these scans. The analyzer does not execute the analyzed application. Source location, type dependency and actual runtime target need to remain distinguishable in follow-up work.

## Reproduce the published candidate

Requires Git, curl, unzip and Node 22. The commands install the locked analyzer dependencies only in a temporary checkout and in its unpacked archive. The five Node fixture files are fetched at an immutable commit. The two small callers below are authored for this validation. Only those callers and the inspected string-export fixture modules are executed.

```sh
#!/usr/bin/env bash
set -euo pipefail
nodeconditions_tmp=$(mktemp -d)
printf 'Reproduction directory: %s\n' "$nodeconditions_tmp"
git init -q "$nodeconditions_tmp/archify"
git -C "$nodeconditions_tmp/archify" fetch -q --depth=1 https://github.com/tt-a1i/archify.git f160d1deb412a16f5eccb58af7130740d69607dd
git -C "$nodeconditions_tmp/archify" checkout -q --detach FETCH_HEAD
(cd "$nodeconditions_tmp/archify/archify/modules/code-analysis" && npm ci --ignore-scripts --no-audit --no-fund)
mkdir "$nodeconditions_tmp/fixture"
for file in package.json importer.js importbranch.js requirebranch.js test.js; do
  curl -fsSL "https://raw.githubusercontent.com/nodejs/node/aa4c77582be995286fc6e00aaf530dc7ade102a9/test/fixtures/es-modules/pkgimports/$file" > "$nodeconditions_tmp/fixture/$file"
done
cat > "$nodeconditions_tmp/fixture/probe.cjs" <<'JS'
const branch = require('#branch');
import('#branch').then(m => console.log(JSON.stringify([branch, m.default])));
JS
cat > "$nodeconditions_tmp/fixture/probe.mjs" <<'JS'
import branch from '#branch';
export {default} from '#branch';
console.log(branch);
JS
cli="$nodeconditions_tmp/archify/archify/bin/archify.mjs"
node "$cli" code-analysis check "$nodeconditions_tmp/fixture" --language ts --fail-on never --json --out "$nodeconditions_tmp/source-out" > "$nodeconditions_tmp/source-receipt.json"
node - "$nodeconditions_tmp" <<'JS'
const assert = require('node:assert/strict');
const path = require('node:path');
const {spawnSync} = require('node:child_process');
const root = process.argv[2];
const facts = require(path.join(root, 'source-out/raw-facts.json'));
assert.equal(facts.repository.adapterRevision, 5);
assert.deepEqual(facts.imports.filter(e => e.specifier === '#branch').map(e => [e.from,e.kind,e.to]), [
  ['probe.cjs','require','requirebranch.js'],
  ['probe.cjs','dynamic','importbranch.js'],
  ['probe.mjs','static','importbranch.js'],
  ['probe.mjs','export','importbranch.js'],
]);
for (const [file, expected] of [['probe.cjs','["requirebranch","importbranch"]'],['probe.mjs','importbranch']]) {
  const actual = spawnSync(process.execPath, [path.join(root,'fixture',file)], {encoding:'utf8'});
  assert.equal(actual.status, 0, actual.stderr);
  assert.equal(actual.stdout.trim(), expected);
}
console.log('Four conditional references agree with independent Node execution.');
JS
unzip -q "$nodeconditions_tmp/archify/archify.zip" -d "$nodeconditions_tmp/unpacked"
node "$nodeconditions_tmp/unpacked/archify/bin/archify.mjs" code-analysis check "$nodeconditions_tmp/fixture" --language ts --fail-on never --json --out "$nodeconditions_tmp/package-out" > "$nodeconditions_tmp/package-receipt.json"
cmp "$nodeconditions_tmp/source-out/raw-facts.json" "$nodeconditions_tmp/package-out/raw-facts.json"
printf 'Published archive and source raw facts match.\n'
```

Expected output includes `Four conditional references agree with independent Node execution.` and `Published archive and source raw facts match.` On the Labs base, the require reference is correct, while both ESM references and the CJS dynamic import point to `requirebranch.js`.

Prepared with Codex assistance under @tt-a1i's direction. This record separates source inspection, authored probes, adapted upstream fixtures and real-project compatibility checks; it does not establish production completeness or a measured improvement in user outcomes.
