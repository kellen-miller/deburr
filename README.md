# deburr

Find the rough edges that accumulate as code evolves.

Deburr is a deterministic code-quality CLI for Go, TypeScript, and Rust. It reports
function metrics, complexity, nesting, branch findings, and copy-pasted code
with source locations, so developers, coding agents, and CI can see where code
has grown hard to follow. Every result is tied to the same function
identities, so findings, complexity, and clones can be reviewed together. It
does not use models, rewrite files, or produce a composite quality score.

Deburr is a single Rust binary. Clone detection is built in; there is nothing
else to install.

**Status:** `1.0.0` rewrote Deburr in Rust. Reports now use schema `4`, which
added Rust analysis; they are not comparable with reports from the Go versions
or from earlier Rust releases. Each report records the analyzer version of the
binary that wrote it. See
[Changes from the Go version](#changes-from-the-go-version).

## What it analyzes

- Go, TypeScript, and Rust: `.go`, `.ts`, `.tsx`, `.mts`, `.cts`, `.rs`.
- Parser-only analysis with tree-sitter, including files excluded by build
  constraints. No type-checking, import resolution, or execution of target
  code.
- Tests are analyzed separately from production code. `vendor`, generated
  files, and `testdata` are excluded by default.
- Rust: files under a `tests` or `benches` directory are tests, and inline
  test code is split out of production files at function level (see
  [Rust](#rust)). Cargo's `target/` output directory is skipped.
- Coverage reports what was analyzed, excluded, unsupported, or unparsed.
- JavaScript and framework component files are not supported.

Findings are advisory. Deburr exits nonzero for usage errors and for files it
cannot read or parse, not because findings exist.

## Install

Download a prebuilt binary from the
[releases page](https://github.com/kellen-miller/deburr/releases). Archives
exist for `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`,
`x86_64-apple-darwin`, `aarch64-apple-darwin`, and `x86_64-pc-windows-msvc`,
next to a `SHA256SUMS` file. The install script downloads over HTTPS, verifies
the checksum, and refuses to install on a mismatch:

```sh
version=1.0.0
target=aarch64-apple-darwin
curl --proto '=https' --fail --location --output install-deburr.sh \
  "https://raw.githubusercontent.com/kellen-miller/deburr/v$version/scripts/install-deburr.sh"
bash install-deburr.sh "$version" "$target" \
  "https://github.com/kellen-miller/deburr/releases/download/v$version" "$HOME/.local/bin"
```

To build from source, run `cargo build --release --locked` with a stable Rust
toolchain (1.97 or newer) and use `target/release/deburr`. A C compiler is
needed for the tree-sitter grammars.

## Quick start

```sh
# Print a text report
deburr audit .

# Write a JSON report outside the audited tree
deburr audit . --format json --output /tmp/deburr-before.json

# After changes, compare against the baseline
deburr audit . --format json --output /tmp/deburr-after.json
deburr compare /tmp/deburr-before.json /tmp/deburr-after.json
```

Reports can be rendered as `text` (default), `markdown`, `html`, `github`, or
`json`. `audit --output` rejects paths inside the audited directory, so keep
reports somewhere else. Audits print phase updates and file counts to stderr;
stdout stays report-only. Use `--quiet` to suppress progress. Run
`deburr audit --help` for all flags.

### Report formats

`json` is the complete, stable machine contract: every function, finding,
clone, and coverage fact, under the schema version recorded in the report.

`text`, `markdown`, `html`, and `github` are human formats. They show one
shared summary: a verdict, setup hints, a ranked "Start here" list (findings,
then production code, then tests, each by size), and where the problems
concentrate. Every item says what is wrong in words, gives a rule-based hint,
and links to the code when a link is possible.

| Format | Shows |
| --- | --- |
| `text` | The summary and the top 10 items; color only on a terminal and never with `NO_COLOR` |
| `markdown` | The same summary as GitHub-flavored markdown, for job summaries and pull-request text |
| `html` | The summary plus every item with its source, all functions, and the full JSON report embedded for tools |
| `github` | One verdict notice and at most 10 annotations (`::warning`/`::error`) on the code |

**Only `json` is a stable interface.** The wording, ordering, layout, and
content of `text`, `markdown`, `html`, and `github` output may change in any
release, so parse JSON, not the human formats.

Locations become links (`blob/<commit>/<path>#Lx-Ly`) when the source has a
GitHub `origin` remote and a known, clean commit (in GitHub Actions, from
`GITHUB_SERVER_URL` and `GITHUB_REPOSITORY`). Otherwise they print as
`file:line`. The HTML report embeds source for up to 300 items when the source tree is
available.

`deburr render` writes any format from a saved JSON report, so one audit can
feed every format without reanalyzing the tree:

```sh
deburr audit . --format json --output /tmp/deburr.json
deburr render /tmp/deburr.json --format html --source . --output /tmp/deburr.html
deburr render /tmp/deburr.json --format markdown
```

`--source DIR` names the tree the report was taken from, for source snippets
and links. `compare` and `review apply` accept `--source` too. deburr uses it
only when the directory is a clean Git checkout at the report's commit; otherwise
the output shows locations only and says why on stderr.

### Baselines and versions

Reports record the analyzer identity (`deburr` and its version, report schema
`4`) and the settings used, including the clone detection settings. `deburr --version`
prints the version of the binary. Changes to the analyzer version or to
measurement settings make reports incompatible, and `deburr compare` says so
instead of drawing a conclusion. Rerun the baseline with the same version and
settings before comparing. See [docs/design.md](docs/design.md) for details.

### Exit codes and the gate

Deburr never fails because of what it finds. Exit codes: `0` success, `1`
failure (Deburr could not run, an audit hit analysis errors, or `compare` could
not draw a conclusion), `2` usage error.

`deburr compare BEFORE AFTER --fail-on-worse` is an opt-in gate. It renders and
writes the comparison exactly as without the flag, then exits `3` when the
comparison's summary lists anything as worse, or when the reports are
incompatible or incomplete (no evidence that nothing got worse). It prints one
line on standard error saying why, such as `deburr: gate failed: 2 items got
worse`. Exit `3` always means "the gate failed after a comparison was written";
exit `1` still means Deburr could not run. Without the flag, nothing changes.

### Reviewing findings

`review init` creates a ledger to annotate with decisions and evidence;
`review apply` validates it and renders the annotated report:

```sh
deburr review init /tmp/deburr-before.json --output /tmp/deburr-review.json
deburr review apply /tmp/deburr-before.json --ledger /tmp/deburr-review.json \
  --format html --output /tmp/deburr-reviewed.html
```

## Rust

Rust files get the same measurements as Go and TypeScript: function metrics,
`nested_branches`, both findings (`redundant-boolean-return` and
`duplicate-branches`), and clones, all on the same function identities. Rust
function IDs read `rust/<path>::<name>`, with names that follow rustc paths:
`module::function`, `Type::method` in an inherent `impl`,
`<Type as Trait>::method` in a trait `impl`, `Trait::method` for a default
body in a trait, and `parent::{closure#N}` for closures. Generic arguments are
dropped from type and trait names.

Four structural signals count ownership and panic hazards per function. Go and
TypeScript always report zero for them.

| Signal | Counts |
| --- | --- |
| `clone_like_calls` | `.clone()`, `.to_owned()`, `.cloned()` with no arguments |
| `unwrap_like_calls` | `.unwrap()`, `.unwrap_unchecked()`, `.unwrap_err()` with no arguments; `.expect(..)`, `.expect_err(..)` with one |
| `panic_macros` | `panic!`, `todo!`, `unimplemented!`, `unreachable!`, by the last segment of the macro path (`std::panic!` counts) |
| `unsafe_blocks` | `unsafe { .. }` blocks |

A signal inside a nested function or closure counts for that function only.
The signals are syntactic: Deburr does not resolve types, so `.clone()` on an
`Rc` counts like any other.

**Inline tests.** Items under `#[cfg(test)]` (including `cfg(all(test, ..))`
and `cfg(any(test, ..))`, never under `not(..)`) and functions with an
attribute whose path ends in `test` (`#[test]`, `#[tokio::test]`,
`#[sqlx::test]`) are test code. Their functions have category `test` and their
code lines count toward the test totals, while the file stays `production` in
coverage. Each file's `inline_test_code_lines` field carries the test share.
With `--exclude-tests`, inline test functions, findings, and lines are dropped
from the report, and the file itself stays analyzed.

**Cyclomatic complexity** starts at 1 and adds one for each `if` (including
`if let` and `else if`), `while` (including `while let`), `for`, `match` arm
other than a bare `_`, match guard (on top of its arm), `let ... else`, `&&`
and `||` (including each `&&` in an `if let` chain). The `?` operator is not
counted: it propagates an error on a straight line. `loop` adds nesting only. Unlike TypeScript, an `else if` does not nest deeper than the
`if` that heads its chain.

**Known limitation: macros.** tree-sitter does not parse the inside of macro
bodies. Code in `macro_rules!` definitions and in macro invocation arguments
(for example `tokio::select!` branches or `vec![x.clone()]`) is not measured:
no complexity, signals, or findings come from it. The invocation itself is
still seen, so `panic!(..)` counts as a `panic_macros` hit.

A Rust file that fails to parse is reported as a parse error, like any other
language.

## Duplication

Every audit looks for clones: repeated runs of code tokens in the files Deburr
analyzes. Production code and test code are searched as separate groups, so a
clone never pairs production code with a test, and each group gets its own
percentage. Inline Rust tests join the test group, so they never pair with the
production code of their own file either. Nothing outside the analyzed files is read.

- `--min-clone-tokens N` (default 80) sets the shortest clone, in tokens.
- `--min-clone-lines N` (default 8) sets the shortest clone, in code lines. A
  clone is kept only when both of its regions cover at least `N` code lines;
  blank and comment lines do not count.
- `--no-duplicates` skips clone detection. The report then records duplication
  as `not_requested`, never as a zero measurement. `--duplicates` is accepted
  and has no effect.
- `.jscpd.json` is not read.

Each clone region lists the functions it overlaps by report ID, so clones,
findings, and complexity join on the same identities. The percentage is the
share of a category's code lines covered by any clone region (each line counted
once), so it never exceeds 100 and does not move when blank lines or comments
change. It differs from the figure a standalone jscpd run prints. Detection
uses the `cpd-core` library from [jscpd](https://github.com/kucherenko/jscpd)
on Deburr's own tree-sitter tokens.

## GitHub Action

At a release tag the action downloads the prebuilt binary for the runner and
verifies its checksum. At any other ref (a branch, a commit, or a local
`uses: ./`) it installs Rust and runs `cargo build --release --locked` on a
copy of the action's source outside your workspace, so your repository's
`.cargo/config.toml` and Cargo environment overrides (`build.target`,
`rustc-wrapper`, `target-dir`) cannot change the build.

```yaml
steps:
  - uses: actions/checkout@v4

  - id: deburr
    uses: kellen-miller/deburr@v1.0.0
    with:
      path: .
```

The action audits once, to JSON, and renders every other file from that report
(`deburr render`), so the tree is analyzed once however many outputs are
written. In a workflow it does four things:

- Prints the `github` render to the log, which creates annotations on the code
  (at most 10).
- Appends the markdown report to the job summary (`summary`).
- Uploads `report.json` and `report.html` as a workflow artifact (`upload`).
- Writes the report in the requested `format` to a temp file outside the
  checkout, exposed as the `report` output. The `directory` output holds
  `report.json`, `report.html`, `report.md`, and `report.github`.

On `pull_request` and `pull_request_target` events the action also audits the
base commit with the same clone settings, compares it with the pull request, and
annotates only what the pull request made worse. The job summary then shows
"This pull request" above the whole-repository report. This needs a relative
`path` and a base commit it can fetch (or that checkout already fetched). If any
part of it fails, the summary says "Pull-request comparison unavailable:
<reason>", the annotations fall back to the whole-repository audit, and the job
status is unchanged. When `path` is a subdirectory, annotations also come from
the whole-repository audit, and the comparison appears only in the summary.
Set `compare-base: false` to skip all of this.

GitHub shows at most 10 warning, 10 error, and 10 notice annotations per step
(50 per job) from workflow commands and drops the rest silently, so the
comparison annotates the 10 worst items that got worse first (weighted by
cyclomatic complexity, copied lines, or finding severity) and a notice says how
many were left out. The "This pull request" table in the job summary is never
capped: every item that got worse or improved, worst first, plus the count of
items that could not be matched.

Annotations do not appear in the pull request's Conversation tab or in
`gh pr view`, so the action also keeps one comment on the pull request:

- It is found by the hidden marker `<!-- deburr-comment -->` and edited in
  place on every run, never duplicated.
- It is created only when at least one item got worse. It holds the same table
  as the job summary and a link to the workflow run. If a later run finds
  nothing worse, the comment is updated to say so.
- It needs `pull-requests: write`. On fork pull requests, without that
  permission, or on events other than pull requests, the action skips the
  comment, emits a notice naming the permission, and the job still passes.
- Set `comment: false` to turn it off.

```yaml
permissions:
  contents: read
  pull-requests: write # for the pull request comment

steps:
  - uses: actions/checkout@v4

  - uses: kellen-miller/deburr@v1.0.0
    with:
      path: .
      compare-base: true # the default
      comment: true # the default
```

Two invocations in one pull request share the one comment; set `comment: false`
on all but one.

The action never fails for findings by default. To require that a pull request
makes nothing worse, set `fail-on-worse: true`:

```yaml
permissions:
  contents: read
  pull-requests: write

steps:
  - uses: actions/checkout@v4

  - uses: kellen-miller/deburr@v1.0.0
    with:
      path: .
      fail-on-worse: true
```

On pull requests with `compare-base: true`, the job then fails when the
comparison lists anything that got worse, reaches no conclusion (incompatible or
incomplete reports), or could not be made at all (for example the base commit
could not be fetched). The decision is `deburr compare --fail-on-worse`. The
action emits one `::error title=deburr::` line saying why, and still writes the
annotations, the job summary, the pull request comment, and the artifact before
the job fails. On other events, or with `compare-base: false`, there is nothing
to compare: the input is ignored with a notice and the job is unaffected, as
with `comment`. Set `fail-on-worse` only where it applies, or the notice is all
you get.

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.` | File or directory to audit |
| `format` | `github` | Format of the file the `report` output points to: `text`, `markdown`, `html`, `github`, or `json` |
| `duplicates` | `true` | Detect clones; `false` skips detection |
| `min-clone-tokens` | `80` | Minimum tokens in a clone |
| `min-clone-lines` | `8` | Minimum code lines in each clone region |
| `summary` | `true` | Write the report to the job summary |
| `upload` | `true` | Upload `report.json` and `report.html` as an artifact |
| `artifact-name` | `deburr-report` | Artifact name; unique per workflow run, so give each invocation in one run its own name or set `upload: false` |
| `compare-base` | `true` | On pull requests, audit the base commit and compare |
| `comment` | `true` | On pull requests, keep one comment listing what got worse (needs `pull-requests: write`) |
| `fail-on-worse` | `false` | On pull requests with `compare-base: true`, fail the job when anything got worse, the comparison reaches no conclusion, or it cannot be made. Ignored with a notice elsewhere |

The action needs neither Go, Node, nor a clone detector. The step fails on
analyzer errors, not on findings alone, unless you opt in with `fail-on-worse`. The artifact upload uses
`actions/upload-artifact` pinned to a commit.

## Changes from the Go version

- Deburr is written in Rust and shipped as prebuilt binaries. `go install` no
  longer applies.
- Clone detection is built in and on by default. The flags `--cpd`, `--jscpd`,
  `--duplicates-config`, and `--enforce-duplicates-threshold`, and the matching
  Action inputs, are removed. Deburr no longer measures a threshold; it
  reports measurements.
- Reports use schema `4` and the analyzer version of the release that wrote
  them. `deburr compare` refuses to compare them with earlier reports.
- Rust is analyzed, which the Go version never did. See [Rust](#rust).
- Findings compare branch bodies by code tokens rather than printed layout, so
  layout and comments never make two branches differ.

## Cleanup guide

`deburr guide cleanup` prints the workflow for acting on a report: keep a
baseline, make behavior-preserving changes, and compare. The portable
[skills/deburr/SKILL.md](skills/deburr/SKILL.md) skill invokes the same guide.

## Development

Run `cargo test --locked`. Pull-request CI runs `cargo fmt`, `cargo clippy`,
`cargo test`, and `cargo build` through
`kellen-miller/ci/.github/actions/rust-check` and its bundled lint policy; fix
findings in code rather than suppressing them. See
[docs/testing.md](docs/testing.md) for the test layers, the parity check
against the Go version, and the pinned VS Code integration test. Releases are
built by `.github/workflows/release.yaml` on pushes to `main`; a release is
published only after its assets are uploaded to a draft and verified (see
[docs/testing.md](docs/testing.md)).

## License

[MIT](LICENSE)
