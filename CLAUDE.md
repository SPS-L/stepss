# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Umbrella repo for the STEPSS simulation platform (https://stepss.sps-lab.org). It contains **no code of its own**: every `stepss-*` directory, and `homebrew-stepss`, is a git submodule pointing at the matching repo in the SPS-L GitHub org, pinned to a commit and tracking that repo's default branch (a mix of `main` and `master`; see `.gitmodules`). Nine components are private: ramses, pfc, helios, Codegen, dyngraph, license-gen, licensing, test-systems, and sterope. The first eight are private for good; sterope is Apache 2.0 by design and stays private only until its first validated milestone.

Submodule URLs in `.gitmodules` are **relative** (`../<name>.git`) so the repo works over both SSH and HTTPS. Keep them relative when adding a component.

## Archived projects

**`stepss-pfc` and `stepss-eigenanalysis` are archived, historical projects.** PFC was the power-flow program that Helios replaced, and stepss-eigenanalysis was the MATLAB small-signal tool that the analysis inside RAMSES replaced. Both stay submodules here for the record, but neither may appear in user-facing text: not on the stepss-docs site (the repository index and the licence table included), not in stepss-userguide, and not as a live, deprecated or "historical note" alternative anywhere a user reads. The userguide's generated chapters come from stepss-docs, so a mention removed there is removed from the guide by running `tools/from_docs.py`, not by editing `generated/`. Check both with:

```sh
grep -rniE 'stepss-pfc|\bpfc\b|stepss-eigenanalysis' stepss-docs/src stepss-docs/README.md stepss-docs/astro.config.mjs stepss-userguide --include='*.md' --include='*.mdx' --include='*.mjs' --include='*.tex'
```

One dependency remains and is internal only: `stepss-ramses/tests/baselines/README.md` records that the Kundur small-signal reference eigenvalues were captured by `capture_golden.py` in stepss-eigenanalysis, independently of RAMSES. That provenance note is correct and stays.

## Commands

```sh
# Sync all submodules to the commits pinned by this repo
git submodule update --init --recursive

# Move every submodule to the latest tip of its tracked branch
./update.sh
# ...then commit the bumped pointers:
git commit -am "Update components to latest" && git push

# Add a new component (use a relative URL and its default branch)
git submodule add -b <default-branch> ../<repo-name>.git <repo-name>
```

## Working in components

- Code changes belong in the component repos, not here. Work inside `stepss-<name>/` as a normal git repo: commit and push there first, then `git add stepss-<name>` and commit the pointer bump here. Never pin a commit that hasn't been pushed to the component's remote, because that breaks cloning for everyone else.
- Most components have their own `CLAUDE.md`, and those apply when working inside them: cg-studio, ci, Codegen, docs, dyngraph, helios, python-ui, ramses, sterope, test-systems, uramses, userguide. The nine without one are java-ui, pfc, license-gen, licensing, eigenanalysis, RamsesNN, apt, scoop and videos, plus the Homebrew tap, which is the one component not named `stepss-*`: Homebrew resolves `sps-l/stepss` to a repository called `homebrew-stepss` and to nothing else. That list goes stale every time a component gains one, so check rather than trust it. The loop reads the checkouts this repo pins, not the components' remotes, so a component whose pin predates its `CLAUDE.md` prints nothing here although the file exists upstream; stepss-ci was in that state on 2026-10-13:
  ```sh
  for d in stepss-*/ homebrew-stepss/; do [ -f "$d/CLAUDE.md" ] && echo "${d%/}"; done
  ```
- A commit touching a `stepss-*` path in this repo is only ever a pointer (gitlink) change. If `git status` here shows a component as modified, that's uncommitted work inside the component; resolve it there.
- Never commit `.claude/` directories: one stray committed gitlink under `.claude/worktrees/` in a component previously broke `git clone --recurse-submodules` for the whole umbrella. A component should gitignore `/.claude/` and `.mcp.json`, and a new one needs both lines before its first commit. Every component carries both today, which was not true when this note was written (pfc had neither; helios, license-gen and test-systems covered `.claude` alone), so the check below should print nothing at all and any name it does print is a regression rather than a known gap:
  ```sh
  # prints every component missing one of the two lines
  for d in stepss-*/ homebrew-stepss/; do
    grep -q 'claude' "$d.gitignore" 2>/dev/null &&
      grep -q 'mcp.json' "$d.gitignore" 2>/dev/null || echo "${d%/}"
  done
  ```

## Fixing an issue: keep to its scope

When asked to address an issue, change only what that issue needs. Any other problem found along the way (a second bug, a stale doc, a template defect, a wrong comment) is not fixed in the same pass: note it, keep working on the issue, and at the end list each one with its evidence and ask whether to open new issues for them. Open those issues only after a yes.

The one exception is a problem that affects the issue being fixed, for example one that makes the fix wrong, or that has to be solved for the fix to be tested. Fix that one as part of the work, and say in the report that it went beyond the issue and why.

This applies across components too: fixing a model in stepss-ramses does not license a change to CODEGEN, the docs of an unrelated model or another repository, unless that change is the fix (see the next section for when it is) or the exception above.

## Where a model fix goes

Every dynamic model has exactly one source, and a fix goes there:

- **A model with a CODEGEN `.txt` description:** the `.txt` is the source. Fix the `.txt` and regenerate the `.f90` with CODEGEN; never hand-edit the generated `.f90`, because the next regeneration overwrites it.
- **A model with no `.txt`:** the RAMSES `.f90` is the source and is edited directly.
- **A fault in a CODEGEN block itself** (a template such as `tfder1p`, `tf1plim` or `lim`, or how CODEGEN substitutes expressions): fix it in the CODEGEN source code in `stepss-Codegen/src`, not by working around it in the `.txt` or `.f90` of the models that use the block. Then regenerate the affected models from their `.txt`.

Before regenerating a model, check that its committed `.f90` still matches what its `.txt` generates (see SPS-L/stepss-ramses#30). Where they differ, find out why before regenerating, because a plain regeneration can change the model's behaviour.

## CI workflows

Every component's workflows live in its own repo, but the action versions are kept **uniform across all of them**. When adding or editing a workflow anywhere in `stepss-*`, use these versions:

| Action | Version |
|---|---|
| `actions/checkout` | `@v7` |
| `actions/setup-python` | `@v7` |
| `actions/setup-node` | `@v7` |
| `actions/setup-java` | `@v5` |
| `actions/upload-artifact` | `@v7` |
| `actions/download-artifact` | `@v8` |
| `actions/upload-pages-artifact` | `@v5` |
| `actions/deploy-pages` | `@v5` |
| `softprops/action-gh-release` | `@v3` |
| `msys2/setup-msys2` | `@v2` |
| `pypa/gh-action-pypi-publish` | `@release/v1` (rolling tag, leave as is) |

Pin the **major** only (`@v7`, not `@v7.0.1`) so patch fixes arrive without a commit. `pypa/gh-action-pypi-publish` is the one exception: upstream publishes it through a rolling `release/v1` branch.

Rules for keeping this uniform:

- **Never pick a version by incrementing the major.** Two of the entries above are not the obvious next number, and both would have silently left the deprecation in place: `download-artifact` v5 *and* v6 still declare `node20` (v7 was the first that did not, and v8 is now current), and `upload-pages-artifact` is a composite action with no runtime of its own that warned through the `upload-artifact@v4` it called internally. Check the actual `action.yml` before trusting a version:
  ```sh
  curl -s https://raw.githubusercontent.com/actions/download-artifact/v8/action.yml | grep using:
  ```
  Anything reporting `node20` is deprecated; GitHub force-runs it on Node 24 and annotates every run.
- **A green run is not proof the warning is gone.** Deprecation notices surface as run *annotations*, not as log lines or failures. Check with `gh run view <run-id> --repo SPS-L/<repo>` and read the `ANNOTATIONS` section; a clean run prints none.
- **`download-artifact@v8` errors on a digest mismatch** where earlier versions only warned (`digest-mismatch` defaults to `error`). A corrupted artifact now fails the run instead of passing quietly. Do not downgrade this to silence a red run; investigate the artifact.
- **`checkout@v6+` stores persisted credentials in a separate file.** Workflows that `git push` in a later step rely on those credentials rather than passing a token explicitly: currently java-ui `release.yml`, uramses `sync-ramses-release.yml` and python-ui `sync-upstream-release.yml`. Those are the runs to check first after any `checkout` bump.
- **Bumping actions in a release workflow does not test it.** Codegen, dyngraph and ramses only run their release workflow on `release`/`workflow_dispatch`, and java-ui's runs on `repository_dispatch`/`workflow_dispatch`, where a manual dispatch *always cuts* a release, publishing it once all three bundle legs succeed; python-ui `python-publish.yml` publishes to PyPI. Those paths get exercised by the next genuine release, not by a test run.

## Secrets and cross-repo contracts

Every cross-repo call uses one secret name, **`STEPSS_TOKEN`**, held in each repo that needs it. It is what ramses dispatches to uramses and python-ui with, what ramses, helios, dyngraph and codegen dispatch to java-ui with, what codegen dispatches to cg-studio with, what java-ui dispatches to apt, scoop and the Homebrew tap with, what uramses, python-ui and cg-studio read upstream releases with, and what java-ui checks out and re-pins components with. It is the only **token** anywhere in `stepss-*`; anything else that looks like one is GitHub's built-in token, spelled `${{ github.token }}` everywhere. Verify both halves with:

```sh
grep -rho 'secrets\.[A-Z0-9_]*' stepss-*/.github/workflows/*.yml homebrew-stepss/.github/workflows/*.yml | sort -u
# expect STEPSS_TOKEN, APT_GPG_PRIVATE_KEY, APPLE_SIGNING_P12,
# APPLE_SIGNING_P12_PASSWORD and APPLE_NOTARY_KEY_P8, and nothing else
```

**`APT_GPG_PRIVATE_KEY` is the one other configured secret, and it is not an exception to the rule.** It is a signing key rather than a credential for reaching another repository: it lives in `stepss-apt` alone, nothing else can use it, and there is nothing for it to share a name with. Do not fold it into `STEPSS_TOKEN`, and do not add a third name without the same justification.

`APPLE_SIGNING_P12`, `APPLE_SIGNING_P12_PASSWORD` and `APPLE_NOTARY_KEY_P8` are the same class of thing as `APT_GPG_PRIVATE_KEY`: signing material, not a credential for reaching another repository, so none of the three folds into `STEPSS_TOKEN` either. They differ from the apt key in one respect, which is why the grep above lists three new names instead of one: they live at organization level, scoped to the five repositories that sign a macOS binary (ramses, Codegen, helios, dyngraph and java-ui), rather than being copied into each repository's own secret store. `stepss-python-ui` and `stepss-cg-studio` are deliberately not among them: their wheels bundle binaries that were already signed upstream, so neither needs a credential of its own. `APPLE_NOTARY_KEY_ID` and `APPLE_NOTARY_ISSUER_ID`, the two identifiers notarization needs alongside the key, are deliberately organization *variables* rather than secrets, since neither is sensitive on its own; keeping them out of the secret store is also what keeps the grep above answering the question it is asked, because a `vars.` reference would not match it and a fourth or fifth secret name would silently widen what "nothing else" means.

Its public half belongs beside it, committed as `stepss-apt/sps-l-archive-keyring.asc`, and the two must always move together: users install the committed half once and never touch it again, so rotating the secret without committing the matching `.asc` breaks `apt update` for every one of them. The publish workflow refuses to run when the two fingerprints disagree, and warns a year before the key expires, which is the other way this breaks for everybody at once.

The key in use is `125ABE6917ED2F2965D6545B3600A756077AD061`, `SPS-L Packaging <stepss@sps-lab.org>`, RSA-4096, and it **expires on 2031-08-15**. Every user's `apt update` fails on the same day if it is allowed to. `stepss-apt/README.md` carries the rotation commands, and the private half lives offline and in the secret, never in a working tree: it exports as plain text and one `git add -A` publishes it.

Keeping the built-in on one spelling is the point: `${{ secrets.GITHUB_TOKEN }}` is the same value, but mixing the two spellings makes that grep answer "which of these is a real secret?" wrongly, which is how three divergent PAT names went unnoticed. PyPI and Pages publishing use OIDC trusted publishers (`id-token: write`) and no token at all; a trusted publisher binds to the workflow **filename**, so renaming a publishing workflow breaks it.

Five failure modes to know about, because none of them is loud:

- **A dispatch under a name the repo has no secret for 401s**, and the downstream simply never hears about the release. Nothing fails on the receiving side, because nothing arrives. When renaming or rotating, change the workflow reference and the repository secret in the same pass, in every repo.
- **codegen has two downstreams, not one.** `notify-java-ui` and `notify-cg-studio` both hang off `publish`, deliberately not off each other: java-ui re-pins CODEGEN inside the desktop bundle, and cg-studio refreshes the three executables in its PyPI wheel and derives its own version from the tag (CODEGEN v5.3 makes the next cg-studio release 5.3.0, a python-only change after it 5.3.1). That is why **CODEGEN versions are `vX.Y` from v5.3 onwards** and its release workflow rejects a three-component tag: a third component there becomes a fourth in every wheel. cg-studio needs `STEPSS_TOKEN` of its own too, because stepss-Codegen is private and the built-in token cannot read its release assets.

- **java-ui is now dispatch-driven, and dispatches do not retry.** It used to re-pin its five components off a daily schedule, which quietly absorbed any lost dispatch within 24 h. It now runs only on `repository_dispatch` from ramses, helios, dyngraph and codegen (uramses is covered by the ramses dispatch, since it only ever releases under the same tag), so a 401 or a dropped event means java-ui silently stops tracking that component until someone runs it by hand. A red `notify-java-ui` in a component repo is a real failure. Check which repos actually hold the secret before assuming an edge works:
  ```sh
  for r in ramses helios dyngraph Codegen; do
    printf '%-10s ' "$r"; gh api "repos/SPS-L/stepss-$r/actions/secrets" --jq .total_count
  done
  ```
- **The ramses → java-ui edge is ordered, not immediate.** java-ui pins ramses *and* uramses, and ramses dispatches to both java-ui and uramses from the same `publish` job, so java-ui wakes several minutes before uramses has published its matching tag. java-ui's first step waits for that tag (15 min ceiling, then fails loudly) so the two pins move together. Do not "optimise" that wait away, and do not let a uramses sync failure fall through to a bump.
- **Release-asset names are a contract between two repos.** RAMSES publishes `ramses-libs-{linux,windows,macos-arm64}-<ver>.zip` and python-ui's `tools/update_ramses_libs.sh` hard-fails when one is missing. CODEGEN publishes `codegen-{linux-x86_64,windows-x86_64,macos-arm64}-<tag>.{tar.gz,zip}`, which java-ui's `versions.properties` patterns and cg-studio's `tools/update_codegen.sh` both hard-fail on. java-ui publishes `STEPSS-<ver>-windows.zip` and stepss-scoop builds its download URL out of that exact name. It also publishes `STEPSS-<ver>.dmg`, which the cask in `homebrew-stepss` builds its URL out of in the same way. Renaming assets on one side alone breaks every sync, and a renamed asset exists only on releases cut *after* the rename, so older tags stop being re-syncable.
- **The bundled examples are a contract with stepss-test-systems, and the scenario file is the contract.** The four example test systems (`stepss-Kundur-Two-Area-System`, `stepss-IEEE-Nordic-Test-system`, `stepss-5-bus-test-system`, `stepss-6-bus-MG`) are submodules of stepss-test-systems, pinned by tag in java-ui's `versions.properties` and fetched at build time. Each ships a `.cfg` named by `<id>.cfg` in `src/my/stepss/examples/examples.properties`, and Open Examples loads it through `ScenarioFile` rather than rebuilding the configuration. Which file fills which slot therefore lives upstream, once, and an example that opens onto the wrong load flow is fixed in the repository that owns the case.

  Two build-time guards make that safe, and both fail the build rather than shipping a broken menu entry: `ExamplesPack` checks every name in `<id>.extra` against the pinned archive, and it *also* parses the shipped `.cfg` and refuses a payload whose scenario names a file `.extra` forgot. Adding a data file to an example means adding it to `.extra` in the same pass. A scenario naming a path that needs `..` is stored absolute and will not travel, which is why each `.cfg` sits at the shallowest directory holding everything its case names.

  An example release does **not** cut a STEPSS release: `tools/ci` reports these as `refreshed` rather than `changed`, and `proceed` counts only `changed`, so a re-tagged example rides along with the next real release. Bumping one is `version`, `tag`, `source.url` and `manifest.sha256` together; the digest is recomputed with `java -cp build/classes my.stepss.examples.ExamplesPack <descriptor> <id> <cached.zip> /dev/null COMPUTE`.

- **A STEPSS release is all platforms or none, and the draft is what enforces it.** java-ui's `release` job creates the release as a **draft**, which creates no tag and shows nothing to users. The three `bundles` legs attach their installers to that draft, building the pin **commit** rather than the tag, because the tag does not exist yet. A `promote` job then publishes it and fires all three package-manager dispatches (`stepss-apt`, `stepss-scoop`, `homebrew-stepss`). A plain `needs:` makes `promote` *skip* when any leg fails, and a skipped job leaves a run green, so a `discard` job deletes the draft and exits 1. A failed release therefore leaves no tag, no release and no half-published set, and re-running reuses the same version number: the `release` job removes an abandoned draft for the same version before creating one, checking `.draft` so a published release can never be deleted by a re-run. `discard` fires on `result == 'failure' || 'cancelled'` and deliberately not on `!= 'success'`, because *skipped* is the third value and `bundles` is skipped when the release job itself failed before any platform ran.

  This reverses an earlier deliberate arrangement, so do not "restore" it. The dispatches used to fire from inside their own matrix legs precisely so that a partial release still reached the package managers: `bundles` is `fail-fast: false`, its aggregate result fails whenever any platform fails, and v3.74.8 shipped a `.deb` and a `.dmg` and no `.msi`. The case against that is v3.74.17, which published the Windows artifacts and neither the `.deb` nor the `.dmg` after two legs hit a transient GitHub 500 fetching pinned payloads: apt went on serving the previous version while the release page advertised a new one, and it took a hand re-run of two legs plus four of stepss-scoop's workflow to repair. Skipping a dispatch is right when there is nothing worth announcing.

  `fail-fast: false` stays, so one run reports every broken platform rather than only the first. All three weekly `schedule:` fallbacks stay too, and remain affordable only because every run is idempotent: apt rebuilds the same site from the same releases, scoop rewrites three fields and the tap two lines, and both commit nothing when they have not moved. One trap in the promote job: its cleanup step is gated on `steps.publish.outcome`, not a bare `failure()`, because once the draft is published the release is real and a later dispatch failure must not delete it.

- **Nothing in the release workflow addresses a release by tag, because a draft has not got one.** The `release` job creates the draft through `POST /repos/{owner}/{repo}/releases` rather than `gh release create`, purely for the id that comes back, and publishes it as the `release_id` job output. Every attach, the publish (`PATCH .../releases/<id>` with `draft=false`, `make_latest=true`) and both discards address that id. `tools/attach-asset.sh` in stepss-java-ui does the attaching and replaces an asset of the same name, which is what `gh release upload --clobber` used to buy.

  This is not stylistic. `gh release upload <tag>` resolves a published release with a direct `GET /releases/tags/{tag}`, but a draft answers that 404, so gh falls back to **listing every release in the repository and scanning it for a matching `tag_name`**. That makes each attach two calls, one of them a paginated listing, and it is what broke the first draft-based run: two legs attached to the draft and the third got `release not found` for a draft that demonstrably existed, then the discard step got the same answer and left the draft behind. Switching to a draft had quietly traded a one-shot direct read for a lookup on the least reliable endpoint in the API. Do not reintroduce `gh release <verb> "$VERSION"` anywhere between the draft's creation and its publication.

  Two exceptions, both correct: the abandoned-draft cleanup looks up by tag once, is allowed to find nothing, and is what makes a re-run reuse the number; and the URAMSES wait looks up a tag in `stepss-uramses`, which is a *published* release and has one. `attach-asset.sh` uses gh's built-in `--jq` rather than system `jq`, which is not on every runner, and the workflow calls it through `bash` so a missing exec bit on the Windows runner cannot matter.

## macOS signing

The signing action lives in `stepss-ci` and is called by every repository that ships a macOS artifact, so what follows is worth stating once here rather than being rediscovered inside each caller. Three of these facts are invisible from inside any single repository, because each one only makes sense once two or more callers of the action are compared against each other.

**Library validation has to be off, and that is not a preference.** Notarization requires the hardened runtime, and the hardened runtime turns library validation on by default, which rejects any dylib not signed by the same team as the host binary. Three of the four engines, RAMSES, CODEGEN and DYNGRAPH, link Homebrew's GCC runtime at load time, and Homebrew's binaries are not signed by SPS-L, so the entitlement `com.apple.security.cs.disable-library-validation` is mandatory on those three and on the app that launches them, not an option to trim later for a stricter posture. Helios is the exception, and an earlier version of this paragraph said all four: its macOS binary links `libSystem` and `libc++` and nothing from Homebrew. It carries the entitlement anyway, because the signing action applies one set to everything, so do not read its presence there as evidence of a dependency.

What each one links matters outside signing too, because nothing in the `.dmg` supplies these libraries. `otool -L` on the binaries shipped in STEPSS 3.83 gives:

| Engine | Homebrew libraries it loads |
|---|---|
| RAMSES | `openblas/lib/libopenblas.0.dylib`, and `libgfortran.5`, `libgomp.1`, `libquadmath.0` from `gcc/lib/gcc/current/` |
| CODEGEN | `libgfortran.5`, `libquadmath.0` |
| DYNGRAPH | `libgfortran.5`, `libquadmath.0` |
| Helios | none |

All of them are absolute paths under `/opt/homebrew/opt/`, so a Mac needs Homebrew's `gcc` and `openblas` for a simulation to run, and an Intel Homebrew under `/usr/local` would not satisfy them. This is the macOS counterpart of `bundle.linux.deps` in java-ui's `build.xml`, with one difference worth knowing: on Linux only RAMSES has runtime dependencies and the other three are statically linked, which is not true here.

**A notarization ticket staples to a container, not to a file.** It is keyed on the code directory hash of what was submitted, and `stapler` only knows how to attach it to a `.dmg`, `.pkg` or `.app`. The command-line engines ship inside `.tar.gz` archives, which have nowhere to staple a ticket, so those binaries travel notarized but unstapled: Gatekeeper re-checks them online against Apple's servers on first run instead of reading a local staple, which is a behavioural difference from the installers but not a gap in the signing coverage. This is also why the tarball asset names were left exactly as they were before signing was added: `update_ramses_libs.sh`, `update_codegen.sh` and java-ui's `versions.properties` all hard-fail on a renamed asset, and stapling would have needed a new container format and therefore a new name.

**`jpackage` cannot sign what it cannot see inside its own bundle.** The RAMSES, Helios, CODEGEN and DYNGRAPH binaries travel as opaque `.tar.gz` resources inside `stepss.jar`, and `jpackage` signs the `.app` it builds without ever unpacking that jar, so signing java-ui's bundle alone would produce a correctly signed container wrapped around four unsigned engines. Each engine is therefore signed in its own repository before it is packaged into anything downstream. That same fact is why `stepss-python-ui`'s wheel and `stepss-cg-studio`'s wheel needed no separate signing step of their own once their bundled binaries arrived pre-signed: both just bundle the same already-signed engine binaries, they do not build a `.app`.

**Apple's notary service opens jars, and `jpackage` still does not.** The two tools disagree about what is inside the bundle, and the gap between them rejected STEPSS 3.82 outright. `jpackage` copies `--input` verbatim into `Contents/app`, so the Mach-O libraries FlatLaf ships inside its jar, `libflatlaf-macos-arm64.dylib` and `libflatlaf-macos-x86_64.dylib`, reached Apple unsigned, once in the FlatLaf jar and again in the fat `stepss.jar` that merges it. java-ui therefore signs them itself with `tools/sign-jar-natives.sh`, in `lib/` as well as `dist/`, because `ant bundle` rebuilds `dist/` from `lib/` and signing `dist/` alone is undone in silence. The engines are untouched by this: the notary does not open a `.tar.gz` resource. A new dependency that ships a native library for macOS lands in the same gap.

**The `.dmg` carries the ticket and no signature, and the `.app` carries the signature and no ticket.** Both halves are deliberate and both look like a fault when checked alone. On the 3.83 image `stapler validate` succeeds while `codesign -dv` reports "code object is not signed at all" and `spctl --assess --type open` rejects it for "no usable signature"; on the `.app` copied out of it `spctl --assess --type execute` answers "accepted, source=Notarized Developer ID" while `stapler validate` reports no ticket stapled. The workflow notarizes and staples the image, not the app inside it, so anything that installs by copying the `.app` out of the image, which is what a drag to Applications and a Homebrew cask both do, leaves an app that Gatekeeper verifies online on first launch. That is a first-launch network dependency, not an unsigned or un-notarized app.

**The tap is where the macOS runtime dependencies are declared, and nothing derives them.** `homebrew-stepss` carries `depends_on formula: ["openblas", "gcc"]`, written by hand from the table above, because the engines sit inside a jar where neither `jpackage` nor Homebrew can inspect them. Its `tools/check-engine-libs.sh` is what catches that line going stale: it extracts the engines from the installed `stepss.jar`, traces every Homebrew path they link to its formula, and fails when the formula is not named in the cask. Presence on disk is deliberately not the test, because a runner or a developer's Mac has formulae installed for unrelated reasons. An engine that starts linking something new therefore reddens the tap's next run, not the engine's own release.

**The tap installs a cask before it publishes it, and that order is the design.** `update-cask.yml` is one job on macOS: `tools/update-cask.sh` rewrites `version` and `sha256`, the job commits locally, installs the cask from that local commit, runs the library check, and only then pushes. The first version pushed from one job and checked in the next, which would have put a cask with a renamed `.app` on every user's `brew upgrade` before going red. Two further guards came from the same review and neither is visible in a green run: the script refuses to move the cask to a version older than the one it carries, since a failed API call or a release that lost its `.dmg` otherwise reads as "take the previous release"; and the audit step passes the built-in token as `HOMEBREW_GITHUB_API_TOKEN`, because `brew audit --online` unauthenticated shares 60 requests an hour with everything on the runner's address and failed two runs over a correct cask.

Two dates sit alongside the apt key's expiry, and only one of them is guarded. The Developer ID certificate expires **2031-09-12**, four weeks after the apt archive key's 2031-08-15, and `sign.sh`'s `cert-expiry` command checks it on every run: a run within the warning window fails loudly rather than signing with a certificate that is about to stop verifying. The Apple Developer Program membership itself renews annually on **18 December**, only the Account Holder can renew it, and nothing in the action guards that date at all: a lapsed membership revokes the certificate immediately regardless of its own stated expiry, so the membership date is the harder failure of the two and the one nobody gets warned about in advance. It shows up as notarization failing with `HTTP status code: 403. A required agreement is missing or has expired` even though every agreement is accepted; pull-request runs do not sign, so they stay green while every signing run on `main` fails.

Two things about this were learned the hard way and should not need re-learning. First, `codesign --test-requirement="=notarized"` does not establish that a piece of standalone code has been notarized when it carries no stapled ticket: on a real macOS runner, `notarytool` reported `status: Accepted` for a submission and then, on the same unmodified binary twenty seconds later, the requirement test reported no ticket present. The closing check in `sign.sh` therefore verifies the code signature itself and treats `notarytool`'s own gated verdict, not a requirement test against the binary, as the evidence that notarization happened. Second, a fully green run of the Ubuntu-hosted test suite is evidence about the suite's fakes, not about Apple's tools, and has been wrong twice: once when a fake let `ditto` be called with more than one source path, which the real `ditto` refuses, and once on the `=notarized` requirement test above. Both times a green suite reflected what the fake's author believed the real tool did rather than what it does, which is why a change to the signing or notarization steps needs a real macOS run before it is trusted, not just a passing suite.

`jpackage`'s default entitlements on macOS already include `disable-library-validation`, so java-ui's build does not pass `--mac-entitlements` to add it: that option replaces the JVM's entire entitlement set rather than adding to it, and the JVM's own default entitlements are needed for the app to run at all. Instead, java-ui's packaging step asserts that the key is present on the entitlements `jpackage` already wrote into the built `.app`, which catches a future JDK dropping the default without silently losing the other entitlements a replacement plist would have discarded.

## Eigenanalysis moved into the engine

Small-signal stability analysis is performed by RAMSES, triggered by the `EIG`
disturbance or the `run_ssa` C entry. Both take a basename and nothing else.

**The engine writes every mode into all three results files, and the
interfaces decide which are worth showing.** From RAMSES 3.79 this is the
contract across the whole platform, and it is worth stating here because it
spans five repos and reads like an implementation detail in each of them.
`real_limit` used to gate `_pf.dat` and `_ms.dat` while `_modes.dat` carried
everything, so a mode a reader could see had no participation behind it and no
mode shape, and widening the limit meant running the case again. It is now a
live control in `stepss-java-ui`'s results window and a `dominant()` helper in
the `stepss-python-ui` notebook, applied to results already in hand.
`pf_threshold` became the `$PF_THRES` solver setting, a size guard on the one
output quadratic in the state count. An `EIG` record still carrying either
parameter is refused rather than ignored, because the values changed what the
old engine wrote.

The three file banners are at **v2**, and this matters to anything that parses
them: v1 carried a `dom` column exactly where v2 puts `smp`, at the same width,
so a positional reader that ignores the banner does not fail on the wrong
version, it reports the simplicity flag as the dominance flag. `SsaModes` in
java-ui and `read_modes` in the notebook both branch on the banner and refuse a
version they do not know; keep any new consumer doing the same.

**java-ui reads v2 and refuses v1**, as of v3.81.2. It used to read both, so
that an archive saved by an older engine still opened, and `Mode.dominant` was
a nullable `Boolean` to carry v1's dominance column. That is gone: the field,
the `real_limit`/`pf_threshold` header keys and the matching `SsaArchive`
manifest fields with it. Two consequences worth knowing before "fixing" either.
An `.ssa` archive written by a RAMSES older than 3.79 no longer opens at all,
and the refusal names the version rather than guessing at a column that moved.
And the Analysis tab's engine note is now a **warning before the run** rather
than a caveat after it: `EngineVersion.writesReadableSsa` gates it, and an old
engine still runs every other kind of study. `read_modes` in the notebook is
a separate decision and still reads what it reads.

**A time constant of exactly zero is an algebraic constraint, not a state.**
This spans the engine and everything that reads its Jacobian dump, which is
why it is here and not only in `stepss-ramses/CLAUDE.md`. Device equations are
written `tc*dx/dt = f`, so `tc = 0` degenerates the block to `f = 0`; the
time-domain solver has always read it that way because it *multiplies* by `tc`
to algebraize, while small-signal analysis *divides*. The analysis used to
classify those rows from `eqtyp` alone, so `TR = 0` in an AVR record, which is
what most real AVR data says, put +-Inf and NaN across the row and LAPACK refused
the whole state matrix. `eq_is_differential` in `ssa.f90` is now
the single decision, and the visible consequence is that **the state count is
smaller than the number of equations naming a state**: the Cyprus grid-forming
case reports 280 states, not 287, and the run logs the seven it demoted. Do not
"restore" the missing states in an interface, and do not treat the `d`/`a`
column of `<basename>_eqs.dat` as derivable from `eqtyp`.

**The MATLAB tool that used to do it is retired.** Do not reintroduce it or
document it as an alternative. `stepss-eigenanalysis` is archived (see
[Archived projects](#archived-projects)): it still holds the reference spectra
and the `capture_golden.py` script that produced the Kundur goldens in
stepss-ramses, which is internal test material, not a user path.

`stepss-java-ui` carries no MATLAB path at all: no launcher, no generated
`.m`, no reference outside the archived design notes under
`docs/superpowers/`. The removal is done, so do not add a caveat describing
one as a known leftover, and do not go looking for the code to delete. This
paragraph replaced exactly such a caveat, which outlived the launcher it
described and then survived a rename that updated the filename in it without
checking whether the sentence was still true.

The Java interface's package is `my.stepss` and its main class `StepssUI`, as
of v3.74.7. RAMSES keeps its own name wherever it means the engine, so
`ramsesLicense.txt`, `ramsesExec`, `toolchain.ramses()` and `ramses.version`
are all correct and not leftovers.

The preferences node followed the package to `my.stepss.StepssUI`. A
`PreferenceMigration` class made that free, copying every key out of the old
`my.ramses.RamsesUI` node on the first call to `preferences()` and converting
the first-run flag from the empty string to `stepssFirstTime`. **It was deleted
in v3.81.2, deliberately, and must not be reintroduced.** This paragraph used to
say the opposite in bold, so do not "restore" it on the strength of a stale
sentence: the decision was taken with the cost stated, which is that any
installation predating v3.74.7 starts as a fresh one, in the default theme,
being asked to accept a licence it accepted years ago.

`preferences()` is now one line returning `Preferences.userRoot().node(...)`,
and the node name is still a literal rather than `getClass().getName()`, which
is the part that does still matter: a stored-preferences key is a compatibility
surface and must not follow a refactor on its own. The migration's third job
went with it, dropping the seven session keys (window geometry, working
directory, examples root) that old installations carry. Nothing reads them, so
they sit inert in the abandoned node.

## Licensing is per component, not per platform

STEPSS is the umbrella. The two user interfaces, **stepss-java-ui** and **stepss-python-ui**, are Apache 2.0, as are uramses, eigenanalysis, cg-studio and dyngraph (RamsesNN is MIT). **cg-studio's source is Apache 2.0 but the wheel it publishes is not**: it bundles the CODEGEN executables, so `pip install stepss-cg-studio` distributes a proprietary binary, the same way the desktop bundle does. The engines are not: **RAMSES** is the property of the University of Liège and is proprietary, free for non-commercial use and capped at 1000 buses and 2 cores; **Helios** and **CODEGEN** are under Academic Public Licenses. `getting-started/license.md` in stepss-docs is the single owner of these facts.

Two consequences: never describe STEPSS as a whole as Apache 2.0, and never apply a blanket find-and-replace to a bundled licence file. The licence texts under `stepss-java-ui/src/my/stepss/` each name their own component as "the Software", and a rename that swept through them once left the RAMSES and CODEGEN licences both claiming to govern the Apache-2.0 Python package.

Six places now restate this for people who never see a release page, and all six are summaries that must keep pointing at `getting-started/license.md` rather than drifting into second copies: `stepss-java-ui/packaging/linux/copyright`, which ships as `/usr/share/doc/stepss/copyright` in the `.deb`; the landing page at `apt.sps-lab.org`; `Components: non-free` in `stepss-apt/conf/distributions`, which is the word every user copies into their own `.sources` file; the `license` field plus `notes` of `stepss-scoop/bucket/stepss.json`, which Scoop prints after every install; the `caveats` of `homebrew-stepss/Casks/stepss.rb`, which Homebrew prints after every install, together with the tap's README; and `stepss-cg-studio/pyproject.toml`, whose `license` reads `Apache-2.0 AND LicenseRef-STEPSS-Academic-Public-License` and which carries **no** `License :: OSI Approved :: Apache Software License` classifier, because its wheel bundles the CODEGEN executables (the licence text ships beside them as `cg_studio/bin/LICENSE-CODEGEN`). `non-free` is deliberate: `main` is Debian's label for software meeting the Free Software Guidelines, which an archive carrying RAMSES does not. The Scoop manifest's `license` names the mixed terms for the same reason, and is the field most likely to be "corrected" to the `Apache-2.0` that `stepss-java-ui/LICENSE` says, which covers the Java source alone.
