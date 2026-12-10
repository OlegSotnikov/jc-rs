# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

`jc-rs` converts the output of ~236 command-line tools, file formats and strings
to JSON, as a single static binary. It is a Rust implementation of the schemas
defined by [jc](https://github.com/kellyjonbrazil/jc) (Python), pinned as a git
submodule at `./jc` (v1.25.7).

**The product is a compatibility number anyone can check, not speed.**
That premise decides most design arguments:

- Never invent a schema. jc is the authority; where the two disagree, jc-rs has the bug.
- Never edit a fixture to make a test pass. `make check-fixtures` will catch it.
- Never exclude an awkward fixture from the count; report it in a category.
- Publish the number even when it is bad.

Current state: 934/934 = 100% (`tests/differential/REPORT.md`). The workspace
version lives in the root `Cargo.toml`; `./ci/release.sh X.Y.Z` bumps it and
every internal pin in one step.

## Commands

```bash
make build              # cargo build --release
make check              # lint + fixture sync + tests + differential; the universal gate
make lint               # cargo clippy --workspace --all-targets -- -D warnings; cargo fmt --check
make test               # unit + integration tests, pinned to TZ=PST8PDT
make differential       # full jc corpus; rewrites tests/differential/{REPORT.md,report.json}
make bench              # criterion, -p jc-rs-bench
make wasm               # build + Node-test the npm package (needs wasm-pack)
make submodule deps-py  # one-time setup: pin the jc oracle + its optional Python deps
```

Narrower runs:

```bash
TZ=PST8PDT cargo test -p jc-rs-parsers disk::mdadm          # one module's tests
TZ=PST8PDT cargo test -p jc-rs --test integration           # CLI integration tests
python3 tests/differential/validate.py --parser mdadm -v    # differential for one parser
python3 tests/differential/validate.py --fail-under 100     # the CI floor
```

`TZ=PST8PDT` is mandatory and non-obvious: jc's fixtures carry `*_epoch` fields
computed in local time and jc's own `runtests.sh` pins that zone. A bare
`cargo test` produces a pile of meaningless timestamp failures, and a
differential run in another zone silently drops 146 pairs from the denominator.
The Makefile, the CI test job and the differential harness all set it;
hand-run cargo does not.

## The compatibility floor

`--fail-under 100` in `.github/workflows/ci.yml` is what stops the number
sliding. Raise the floor in the same commit that raises the number; never lower
it silently.

## Architecture

Five crates, dependency order `core → utils → parsers → jc-rs`:

| Crate | Role |
|---|---|
| `jc-rs-core` | `Parser`/`StreamingParser`/`LineParser` traits, `ParseOutput`, `ParserInfo`, `ParseError`/`CjError`, and the registry |
| `jc-rs-utils` | shared helpers: `simple_table_parse`/`sparse_table_parse`, `convert_to_*`, `normalize_key`, `parse_timestamp`, `slice_lines` |
| `jc-rs-parsers` | every parser, grouped by domain (`disk/ format/ log/ misc/ network/ package/ proc/ security/ string/ system/`) |
| `jc-rs` | the CLI binary: `args`, `magic`, `meta`, `output`, `streaming` |
| `jc-rs-wasm` | `wasm-bindgen` wrapper: `parse`, `parseRaw`, `parsers`, `StreamSession` |
| `jc-rs-bench` | criterion benchmarks |

**Registration is link-time via `inventory`.** There is no central parser list:
each parser declares a `static INFO: ParserInfo`, a `static X_PARSER`, and an
`inventory::submit! { ParserEntry::new(&X_PARSER) }`. The CLI has
`extern crate jc_rs_parsers;` solely to force linking so those submissions run.
Lookup goes through `find_parser()` (accepts `name`, `kebab-case`, or
`--argument`) and `find_magic_parser()` (matches argv against `magic_commands`).

**Streaming state lives in a session object, not on the parser.** The registry holds
`&'static dyn Parser`, which cannot be downcast, so `Parser::as_streaming()`
hands back the sub-trait and `StreamingParser::session()` mints an owned
`LineParser` carrying the per-run state. A streaming parser's `Parser::parse()`
must be `parse_via_session(self, input, quiet)`. The batch path and the live
path have to be the same code, because the differential only exercises the
batch one.

`docs/api-contracts.md` is the authoritative spec for these interfaces: types,
error-variant semantics, naming conventions (`name` is snake_case, `argument` is
`--kebab-case`), the `_jc_meta` object shape, and exit codes (0 ok, 100 error).
Read it before adding to `jc-rs-core` or writing a parser.

Parser unit tests live in each parser file and `include_str!` fixtures straight
out of `tests/fixtures/`, e.g.
`include_str!("../../../../tests/fixtures/generic/swapon-all-v1.out")` compared
against the sibling `.json`.

## How the compatibility number is produced

`tests/differential/validate.py` walks every `.json` fixture in the pinned jc
submodule and applies one rule: **a fixture pair enters the denominator only when
jc itself reproduces that fixture exactly.** Everything else is reported by
category (`oracle_reject`, `unmapped`, `no_input`) and never dropped.

`tests/fixtures/` is a verbatim mirror of the submodule, enforced by
`make check-fixtures` and refreshed with `make sync-fixtures`. Fixtures that are
this project's own test data (no jc counterpart) are left alone; what must never
happen is a fixture jc ships being edited here to match our output. The imported
codebase's "100% (687/687)" claim came from exactly those two mechanisms: a
harness that dropped 39% of the corpus and 17 rewritten fixtures. Do not
reintroduce either.

Bumping the `jc` submodule is a deliberate act: re-run the differential, expect
the number to move, and update the CI floor.

## Known structural gaps

- **`-r/--raw` is implemented where the corpus proves it.** `Parser::parse_raw`
  defaults to forwarding to `parse`, which is correct wherever jc's `_process`
  is a no-op; seven parsers override it. A parser with conversions but no raw
  fixture is still unproven; if you add one, check `-r` too.
- **Key order.** Keys serialise alphabetically; jc preserves schema order. Values
  agree so the differential passes, but no two outputs ever `diff` clean. Fixing
  it needs `serde_json`'s `preserve_order` plus per-parser key sequences.
- **Lint debt.** Three clippy allows are left in the workspace manifest, each
  with the site count and the reason it has not been cleared: `manual_strip`
  (47), `type_complexity` (7), `if_same_then_else` (2). CI is at `-D warnings`,
  so removing one is self-verifying. Nothing else is bulk-allowed; if you add
  an allow, write down why next to it.
- **Streaming is only live under `-u`.** Without it both jc and jc-rs
  block-buffer stdout when piped; that is jc's behaviour, not an oversight.
  `crates/jc-rs/tests/streaming.rs` covers what the differential structurally
  cannot: its fixtures are arrays and its input ends immediately, so a parser
  that buffers to EOF scores identically to one that streams.
- **`ifconfig` pays 10 ms before it reads anything.** Every pattern a parser
  needs is now compiled once per process rather than once per call, which is
  worth 65× to 129× per parse for `ifconfig` and `iwconfig` — but a CLI parses
  once, so single-shot runs saw none of it. `ifconfig` holds 31 patterns and
  applies all 23 of the detail ones to every line, so nothing is skippable and
  a 3-line input costs exactly what a full dump does. Cutting it means
  detecting the platform from the interface line first and only then touching
  that family's patterns. Parsers whose patterns were rebuilt *per record*
  (`traceroute`, `ufw`, `ping`) did gain end-to-end: 2× to 4×.
  `jc_rs_utils::cached_regex` exists for the case a pattern arrives as an
  argument and cannot be a `static`.

`tests/differential/report.json` has every failing case with paths and diffs.

## Dependencies

Two rules, both enforced rather than remembered:

- **Nothing abandoned ships.** `cargo deny check advisories` runs on every push
  with an empty ignore list, and an upstream archive counts against a crate even
  when no advisory exists. That is why YAML goes through `serde-saphyr` and not
  `serde_yaml`: dtolnay archived `serde_yaml` in March 2024 and it pulls
  `unsafe-libyaml` behind it. The swap costs ~590 KB of binary, which
  `cargo bloat --crates` puts on `granit_parser` (249 KB of `.text`),
  `serde_saphyr` itself (176 KB) and `annotate_snippets` (121 KB); `encoding_rs`
  comes along in the tree but the linker drops nearly all of it. That is the
  price of not shipping an abandoned parser.
  It carries one known deviation from jc that no fixture covers: a zero-padded
  scalar such as `007` types as a float, where jc gives the integer `7`.
  (`serde_yaml` gave the string `"007"`, so this was already wrong before.)
- **`chrono` is flagged.** RustSec published RUSTSEC-2026-0543 ("chrono is
  unmaintained", no patched version) on 2026-12-08, so `cargo deny check
  advisories` is red until the timestamp code moves to `jiff` or `time`. That
  move rewrites how every `*_epoch` field is computed, so it is a deliberate
  change with the differential as its gate, not a dependency bump; the GitLab
  job reports it on every pipeline without holding the deploy.
- **`serde-saphyr` stays on 2.x.** 3.0.0 refuses a whole YAML document that
  holds an integer outside the 64-bit range (2.x reads it as a float, jc as an
  exact integer). Take 3.x together with a decision on that case.
- **A dependency nobody imports is a bug.** v0.5.0 dropped six declared-but-unused
  crates, one of which (`ini`, last released 2020, pinning `configparser` 1.0.0)
  was the only thing standing between this workspace and a Debian archive that
  already packages every other crate it needs. Before adding a crate, grep for
  the one it would replace; before a release, check that each declared dep is
  reachable from code.

## Commits

Every commit is authored and committed by `Oleg Sotnikov <os@g1sw.com>`. Never
add a `Co-Authored-By` trailer or any other attribution line: this is a
single-owner repository and the contributor list has to say so.

## Where the code lives

The original is on GitLab (`appmaster/jc-rs`); commit and push there. Its
`.gitlab-ci.yml` tests everything, deploys the website, and keeps
github.com/OlegSotnikov/jc-rs a public mirror of everything except `website/`
and `.gitlab-ci.yml`: each GitLab commit becomes one ordinary GitHub commit
(same author, dates and message, plus a `Mirrored-from:` trailer), never a
rewrite or a force-push. A commit that touches only those two paths produces no
GitHub commit. Never commit or merge on GitHub: the mirror job stops when
GitHub master is not its own last commit. Tags are not mirrored; a release's
tag reaches GitHub with its GitHub Release (below).

## The website

`website/` is jc-rs.com: Next.js 16, exported as static files that nginx on
the web host serves, deployed by every push to GitLab `master`. Its rules are
in `website/CLAUDE.md`; `website/README.md` has the pipeline and the
infrastructure table.

The thing to know from here: **nothing on the site is hand-written data**.
`website/src/data/*.json` is generated by `website/scripts/build-data.py` from
`jc-rs -a`, the `ParserInfo` literals, `tests/differential/report.json` and
`tests/fixtures/`. Run `make site` after a release, or the site keeps
advertising the previous version and the previous number.

The front page runs `jc-rs-wasm` in the browser, so the converter there is the
same parser set the binary ships. `make site-wasm` rebuilds it;
`website/public/wasm/` is a gitignored build artefact.

## Release and publishing

Cutting a release is a `vX.Y.Z` tag on GitLab (`./ci/release.sh X.Y.Z` bumps,
tags and pushes). The tag pipeline runs the Rust checks, then the release jobs
at the end of `.gitlab-ci.yml`: the static musl binaries for x86_64 and aarch64
(built with zig as the C toolchain, completions and the opt-in `jc` alias in
each archive, `SHA256SUMS`), the GitHub Release at the mirror's commit for the
tagged commit (draft first, published once every file is attached), the crates
in dependency order, the npm package `jc-rs-wasm`, and the `scratch` image
`appmasterio/jc-rs` on Docker Hub. Every job skips a version that is already
published, so a re-run is safe.

**GitHub runs no deploy and holds no key** (owner, 2026-12-08). Every
publishing credential is a protected, masked GitLab variable, read by the one
job that needs it; a job whose credential is unset says so in one line and
publishes nothing. Protected variables reach a tag pipeline only for a
protected tag, so `v*` is a protected tag on GitLab. The credentials:
`GITHUB_RELEASE_TOKEN` (fine-grained, contents on this repository only),
`CARGO_REGISTRY_TOKEN` (crates.io, publish-update on the five crates),
`NPM_TOKEN` (granular, `jc-rs-wasm` only), Docker Hub through the GitLab
group's own pair. Trusted Publishing (OIDC) is gone with the GitHub workflows:
crates.io and npm accept it only from GitHub Actions and gitlab.com, not from
our GitLab.

Not built since the move: the macOS and Windows archives and the Homebrew
formula that points at the macOS ones. They need a macOS runner (and a Windows
runner or the gnu target): the owner's call. The GitHub CI still compiles and
smoke-tests all three systems on every mirrored commit.

**Package the workspace, never a crate at a time.** `cargo package -p X`
resolves X's siblings against *crates.io*, so it cannot verify a version that
is not on the index yet, which is every version between the bump and the
upload. `cargo package --workspace --exclude jc-rs-bench` packages the members
into a temporary local registry and verifies each against that, so it holds at
any version. (`jc-rs-bench` is excluded as the one unpublished member: its path
dependencies carry no version, and packaging refuses that.)

- `.github/workflows/ci.yml` is the only workflow left on GitHub: tests on
  three systems, no secret, `contents: read`. Third-party actions there are
  pinned to commit SHAs; keep it that way.
- `CARGO_TERM_COLOR: always` is set in these pipelines; never match cargo
  output with an anchored pattern (crate names arrive wrapped in ANSI escapes).
  The re-run guard queries the crates.io API instead.
- The published binary is `jc-rs`, never `jc`, because installing `jc` would
  shadow the original in `PATH`. The crate name `cj` on crates.io belongs to an unrelated
  2022 package; never document or publish under it.
- `LICENSE` keeps two upstream copyright lines. They are the MIT condition for
  the imported parser code and jc's fixture corpus, so they stay.
