# hvtiRlifetables

US reference survival: the R replacement for the CORR macro library’s
`%usmatchd` family (`uslife.sas`, `usmatchd.sas`, `usmtch08.sas`). Four
exports —
[`us_matched()`](https://ehrlinger.github.io/hvtiRlifetables/reference/us_matched.md),
[`us_cohort_curve()`](https://ehrlinger.github.io/hvtiRlifetables/reference/us_cohort_curve.md),
[`us_lifetable_vintages()`](https://ehrlinger.github.io/hvtiRlifetables/reference/us_lifetable_vintages.md),
[`us_lifetable_model()`](https://ehrlinger.github.io/hvtiRlifetables/reference/us_lifetable_model.md)
— plus the fitted models shipped as `data/us_lifetable_models.rda`.

This file is the operational contract and applies in full. It is tool
neutral, so Codex and any other agent read the same rules. Claude Code
affordances live in `CLAUDE.md`, which imports this file.

**Read `HANDOFF.md` before starting.** It carries “The three things that
will bite”, “Two more things that will bite”, and — importantly —
**“Decisions already made — do not relitigate”**. The design and
implementation documents are in `docs/specs/` and `docs/plans/`. None of
that is restated here.

## Definition of done

- `devtools::test()` passes. The runner is `tests/testthat.R`.
- `devtools::check()` is **0 errors, 0 warnings**. Verified 2026-08-31
  at 0.1.3, with the manual, from a clean `git archive` export. ⚠️ **Not
  0 notes, and it never will be.** `--as-cran` emits one NOTE from the
  CRAN incoming-feasibility check, carrying `New submission` and
  `Unknown, possibly misspelled, fields in DESCRIPTION: 'Remotes'`. That
  NOTE is the price of the `Remotes:` line that resolves
  `TemporalHazard` from GitHub, which must not be removed — see “Rules
  for this repo”. And **this package is not going to CRAN**
  (maintainer’s decision, recorded 2026-08-31), so `New submission` will
  not clear either. The bar is therefore *that one NOTE and no other*: a
  second note, or a different one, is the failure. An earlier version of
  this line claimed 0 notes at 0.1.0; do not restore it.
- [`lintr::lint_package()`](https://lintr.r-lib.org/reference/lint.html)
  returns **zero** lints. CI runs with `LINTR_ERROR_ON_LINT: true`, so
  any lint fails the build. `R/` and `tests/` were brought to zero on
  2026-08-20; keep them there.
- `devtools::document()` has been run and `man/` and `NAMESPACE` are
  committed with the source change.

## The standard of care

**This package is not headed to CRAN, and it is held to the CRAN
standard anyway.** The hvtiR packages are distributed internally to get
feedback faster than a public release allows, not to lower the bar.

- Before a release, audit against every chapter of the [CRAN
  Cookbook](https://contributor.r-project.org/cran-cookbook/), run
  `R CMD check --as-cran` with the manual and vignettes built, check
  reverse dependencies within the hvtiR family and check URLs.
- Every Cookbook or `--as-cran` finding is real work to do. Order
  findings by effort and risk, never by “would CRAN care”, and never
  offer “skip it, it’s internal” as an option.

## The automated gates

Six workflow files. Five were adopted 2026-08-20; `house-style` came
later. Verified 2026-08-30 against the live repo and PR \#21, where the
`house-style` check ran and passed.

⚠️ **`house-style` is no longer absent.** It used to be, deliberately —
it needs `.claude/house-style.md` and a `repos.yml` registration, and
this repo had neither. Both have since landed: the file is committed
here, and the workflow asserts this repo’s entry is still present in the
registry it checks out. An older note calling the gate deliberately
absent is stale.

| workflow | fails on | runs on |
|----|----|----|
| `R-CMD-check.yaml` | `R CMD check` across platforms | push to `main`, PR |
| `check-manual.yaml` | the PDF manual build | push to `main`, dispatch — **not PRs** |
| `house-style.yaml` | `.claude/house-style.md` drifting from the vault sources it was composed from | push to `main`, PR |
| `lint.yaml` | any lint at all (`LINTR_ERROR_ON_LINT: true`), and generated docs drifting from their roxygen sources | push to `main`, PR |
| `pkgdown.yaml` | the site build, and deploy on `main` | push to `main`, PR, dispatch — **not releases** (the workflow’s comment says why) |
| `test-coverage.yaml` | coverage upload | push to `main`, PR |

⚠️ **`check-manual` does not gate pull requests.** It has no
`pull_request:` trigger, so it runs post-merge on `main`, and on demand
via `workflow_dispatch`. That is deliberate and the file’s own header
comment explains it — do not “fix” the trigger. The consequence is what
matters: a PR green across every check is **not** evidence that the PDF
manual builds, and the raw-Unicode-in-`.Rd` failure this workflow exists
to catch will surface after the merge, not before it. Dispatch it by
hand if you need that assurance first.

⚠️ **Check names do not map one-to-one onto workflow filenames.** Six
files produce ten check runs on a PR, because GitHub names a check run
after the *job*, not the file:

| file | check runs on a PR |
|----|----|
| `R-CMD-check.yaml` | `macos-latest (release)`, `windows-latest (release)`, `ubuntu-latest (devel)`, `ubuntu-latest (release)`, `ubuntu-latest (oldrel-1)` — five matrix legs, and **nothing named `R-CMD-check`** |
| `check-manual.yaml` | none, per the trigger above |
| `house-style.yaml` | `house-style` |
| `lint.yaml` | `lint` **and** `docs-current` — two jobs sharing one workflow run id |
| `pkgdown.yaml` | `pkgdown` |
| `test-coverage.yaml` | `test-coverage` |

`docs-current` is `pull_request`-only: it regenerates the roxygen output
and fails on the diff, so a push to `main` gets only `lint` from
`lint.yaml`. Two practical consequences. Searching the Actions UI for a
check named after a workflow file will not find it. And a
`required_status_checks` rule — the fifth rule type `ggRandomForests`
carries, described below — has to name the **job**, so gating “R CMD
check” there means naming the five matrix legs individually.

## The rule that matters most

⚠️ **In the `table2023` vintage, the stratum code `"b"` does NOT mean
Black.** It is a risk-weighted average of Black, Asian, American Indian
and Hispanic death rates, weighted by number at risk — *despite the
stratum code, and despite the macro’s own comment saying otherwise*.
`VINTAGE_META` records this in `nonwhite_meaning`, and
[`us_lifetable_vintages()`](https://ehrlinger.github.io/hvtiRlifetables/reference/us_lifetable_vintages.md)
surfaces it.

Anything that reports a stratum to a reader — a table, a figure legend,
a manuscript sentence — must use `nonwhite_meaning`, not the code.
Writing “Black” because the code says `b` produces a **clinically wrong
statement** that will survive review, because it looks exactly like what
everyone expects.

## Rules for this repo

- **`vintage` has no default and must be supplied.** That is deliberate:
  the vintages differ in how they name and construct the non-white
  category, so there is no safe default. Some entries in `VINTAGE_META`
  carry `usable = FALSE` and are deliberately not offered —
  `usable_vintages()` is the list, not `names(VINTAGE_META)`.
- **The year length is `365.2425`, not `365.241`.** From
  `usmatchd.sas:202-204`. The survival package uses the other constant
  elsewhere, and the difference is real; do not “correct” one to the
  other.
- **`data-raw/sas/` holds the original macros.** They are the parity
  reference. When a behaviour is in question, read the macro rather than
  reasoning from the R.
- **`data/us_lifetable_models.rda` is shipped fitted data.**
  Regenerating it via `data-raw/build-models.R` is a *data* change, not
  a code change: it alters what every downstream analysis gets. Say so
  explicitly in the PR, and check whether a vintage’s stratum set moved.
- **`TemporalHazard` comes from GitHub, not CRAN.** This package Imports
  `>= 1.2.0` and CRAN carries an older release, so `DESCRIPTION` has
  `Remotes: TemporalHazard=ehrlinger/TemporalHazard` and every workflow
  pulls `github::ehrlinger/TemporalHazard` explicitly. Removing either
  breaks CI resolution.
- **`docs/` is PROSE here** — `docs/specs/` and `docs/plans/` are
  tracked design documents, not a generated site. ⚠️ **pkgdown’s site
  goes to `pkgdown-site/`, and `destination:` in `_pkgdown.yml` is not
  enough on its own.**
  [`pkgdown::build_site_github_pages()`](https://pkgdown.r-lib.org/reference/build_site_github_pages.html)
  takes `dest_dir = "docs"` as its default and **overrides** the config.
  The workflow passes `dest_dir` explicitly and its deploy step names
  the same folder; the two must agree. Getting this wrong deletes
  tracked design documents, which is why pkgdown refuses and errors
  instead.
- **Roxygen markdown IS enabled**: `DESCRIPTION` carries
  `Roxygen: list(markdown = TRUE)`, so backticks, `**bold**` and
  `[fn()]` links render. Rd macros such as `\code{}` still work, and
  `R/cohort.R` is written in them; do not convert either style to the
  other for its own sake. ⚠️ **Until issue \#20 this rule said the
  opposite, and the sources ignored it.** 129 backtick spans, 10 bold
  spans and 6 dead `[fn()]` cross-references shipped literally in
  `man/`, past `R CMD check`, pkgdown and `docs-current`, because all of
  it is legal Rd text. The `No literal markdown in man/` step in
  `lint.yaml` is what catches a regression now. ⚠️ Sibling packages
  differ: `hvtiRtemplates` has markdown OFF. Check `DESCRIPTION` before
  writing roxygen in a repo you have not just read.
- **`.lintr` disables three linters, each for a stated reason**:
  `object_name_linter` (`muE`/`muC`/`muL` are the Blackstone phase
  amplitudes and match the SAS parameter table), `commented_code_linter`
  (it flags mathematical notation such as
  `H(a) = muE * G(a) + muC * a + muL * G3(a)`), and `indentation_linter`
  (aligned-argument style). `line_length` is 100. `data-raw/` is
  excluded — developer scripts that never ship. Do not disable a fourth
  linter to reach green; fix the code, as was done for the brace and
  semicolon lints.
- **`testthat` edition 3.** Test files are `test-*.R` with a hyphen.
- **A file this package copies into a study for the analyst to edit
  carries a stamp:** a comment, in the file’s own syntax, naming this
  package, its version and the sha256 of the text copied, as
  hvtiRtemplates’ jobs carry
  `<!-- hvtiRtemplates: <template> <version> sha256:<hash> -->` (in an R
  file, `# hvtiRlifetables: <file> <version> sha256:<hash>`). Keep every
  text the package has shipped, as hvtiRtemplates’
  `inst/extdata/template-history.rds` does (rebuilt by
  `dev/template-history/build.R` at every bump), so an upgrade can find
  the base the analyst started from. Output the package generates,
  rather than text it copies, needs none. Code called at render time
  needs no stamp: `renv.lock` keeps the installed commit (or the CRAN
  version), and the run record keeps the package versions and the
  lockfile’s hash.

## Gotchas

- **The pkgdown site is live and its URL is in `DESCRIPTION`**
  (2026-08-24, 0.1.1). It was held out until then because
  `R CMD check --as-cran` fetches every `DESCRIPTION` URL and would
  report a 404 while the site was unpublished. `_pkgdown.yml` carries
  the same URL and the two must stay in sync. ⚠️ **A green `pkgdown` run
  is not evidence that the site serves.** The workflow deploys to the
  `gh-pages` branch and succeeds whether or not GitHub Pages is
  configured to serve it. Pages had never been enabled here, so every
  run was green from 2026-08-20 while the site returned 404 for four
  days. Check the site itself, not the workflow:

      curl -s -o /dev/null -w '%{http_code}\n' https://ehrlinger.github.io/hvtiRlifetables/

- **`object_usage_linter` over-reports until the package is installed.**
  22 such lints disappeared once it was; CI installs, so they are an
  artifact locally rather than a defect.

- The package is **0.x** — the API is not frozen, but the vintage
  semantics above are not an API question.

## Git and versioning

- **Never push to `main`.** Branch, then open a PR and let the
  maintainer merge.

- **`main` is protected by a GitHub ruleset, and nothing in this repo
  records that.** A clone shows no trace of it, so it is stated here.
  The ruleset is named `protect main` and enforces **four** rules on the
  default branch: no deletion, no force-push, pull-request-only, and an
  **automatic Copilot code review** on every PR. A rejected push comes
  from the server, not a local hook. It requires **zero approvals**, and
  `require_code_owner_review` is set but inert because no repository in
  the family has a `CODEOWNERS` file.
  `require_extra_approval_for_unattributed_changes` is `true`; a
  `Co-Authored-By:` trailer does not trip it (measured on PR \#9). ⚠️
  **`required_review_thread_resolution` was `true` until 2026-08-21 and
  is now `false`.** Do not reason from an older note that says otherwise
  — including this file’s own earlier wording, and the “five rules”
  phrasing that went with it. While it was on, a PR with nine green
  checks, `mergeable: MERGEABLE` and zero required approvals still sat
  at `mergeStateStatus: BLOCKED` until two Copilot threads were
  explicitly resolved (measured on PR \#6), and replying to a thread did
  not resolve it. That failure mode is currently switched off
  family-wide. Re-read the live ruleset rather than trusting this
  paragraph if a merge is blocked for no visible reason:

      gh api repos/ehrlinger/<repo>/rulesets --jq '.[]|select(.name=="protect main")|.id'

  🔴 **The family is not uniform, despite what this file used to
  claim.** Measured 2026-08-24 across the **fourteen** repositories
  carrying `protect main` (not twelve): `hvtiPlotR`, `hvtiRtables`,
  `hvtiRdatabuild`, `hvtiBoostmtree` and `TemporalHazard` have
  `require_code_owner_review` `false` where the rest have `true`
  (`hvtiBoostmtree` was deleted on 2026-11-18) — inert either way.
  `ggRandomForests` alone adds a fifth rule type,
  `required_status_checks`, gating on the three `R CMD check` platforms
  — kept deliberately, as that package’s CRAN merge gate.
  **`bypass_actors` is now empty in all fourteen**,
  `current_user_can_bypass` is `never`, and nobody can push through the
  ruleset — maintainer included. That is a *change*, not a standing
  fact: `TemporalHazard` and `hvtiRtemplates` granted repository admins
  `bypass_mode: always` until 2026-08-24, when both were cleared to
  match the other twelve. Restoring either means re-adding
  `{"actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always"}`.

  If a review thread ever does need resolving — the setting can come
  back — the state lives where neither `gh pr view` nor `gh pr checks`
  shows it by default:

      gh api graphql -f query='{repository(owner:"ehrlinger",name:"<repo>"){pullRequest(number:<n>){
        reviewThreads(first:100){nodes{id isResolved isOutdated path}}}}}'

  `first:100` is the page maximum and is deliberate: a page size that
  silently truncates would let this query report “all resolved” while an
  unresolved thread sat past the cut — a false all-clear from the very
  diagnostic meant to prevent one.

  Resolve with the `resolveReviewThread` mutation, passing the id as a
  typed variable (`-F threadId=...`) — inlining a `PRRT_…` id in the
  query string fails to parse.

- Versions are **straight three digits** (`0.1.0`). Never a `.9000`
  suffix or a fourth digit.

- **Patch-digit bumps only**, as fixes land. Minor and major are the
  maintainer’s decision.

- **Bump when you name a version, not when you merge.** A pull request
  lands without touching `Version:` and without editing `NEWS.md`. Its
  entry goes in a file of its own, `news/<branch>.md` with `/` in the
  branch name replaced by `-`: the bullet or bullets exactly as they
  will read in `NEWS.md`, and no heading. Two pull requests open at once
  never touch the same file, so they no longer conflict at the top of
  `NEWS.md`. A separate commit then moves `Version:` in `DESCRIPTION`
  and its `Date`, at most once a day, and runs
  `python3 .github/scripts/news.py collect`, which files the fragments
  under `# hvtiRlifetables X.Y.Z` in merge order and deletes them. The
  `news-fragment` job in `lint.yaml` fails a pull request that ships
  something and adds no fragment. `.claude/house-style.md` carries the
  rule and the reasoning.

- **A change that ships nothing gets no `news/` fragment and no bump.**
  That is a pull request whose every changed file is left out of the
  tarball `R CMD build` produces, meaning the base branch’s
  `.Rbuildignore` excludes it: here `.github/`, `AGENTS.md` and
  `CLAUDE.md` among others. One shipped file means the change ships, and
  the usual rules apply. No user can observe a change that ships
  nothing, so the pull request and its commit message are the record.
  Read `.Rbuildignore` rather than judging by feel.

## Looking up a dependency’s API

Read the installed documentation before calling a function from a
dependency you have not used in this session. Arguments get renamed,
defaults change and functions are deprecated between releases, so recall
is not a reliable source. The version that matters is the one installed
in the library the gates run against; the minimum in `DESCRIPTION` is
the oldest version the code must still work with.

- Version: `Rscript -e 'packageVersion("pkg")'`.
- Help page as text:
  `Rscript -e 'tools::Rd2txt(utils:::.getHelpFile(help("fn", package = "pkg")))'`.
- Signature and exports: `args(pkg::fn)`, `getNamespaceExports("pkg")`.
- What changed between versions: `news(package = "pkg")` or the
  package’s `NEWS.md`.
- The source, when the help page is thin: `pkg:::fn` prints it.

pkgdown sites and CRAN pages describe the latest release, which may not
be the installed one; confirm the version before relying on them. If the
installed docs contradict what you expected, the docs win. If an
argument you need does not exist, say so instead of substituting a
guess.

## Change discipline

1.  **Think before coding.** Do not assume, ask. Read `HANDOFF.md`’s “do
    not relitigate” section before proposing a design change — several
    were settled deliberately.
2.  **Simplicity first.** Write the minimum that solves the stated
    problem.
3.  **Surgical changes.** Touch only what the task requires. Raise
    nearby problems separately.
4.  **Goal-driven execution.** State what done looks like before
    starting, and use tests as the criterion. For anything touching
    strata or vintages, “done” includes checking what a reader would
    conclude from the label.

## Prose

Documentation prose follows the house voice. This package’s
documentation has one obligation above style: **never let a stratum code
stand in for its meaning.** The `"b"` case above is the reason.

## Release ordering

This package is **tier 1** in the hvtiR release order. It depends on no
other hvtiR package. `hvtiRtemplates` suggests it.

- **Order follows hard dependencies (`Imports`) only.** `Suggests` never
  forces an order; it matters only when a version floor moves.
- **A floor on another hvtiR package moves only in this package’s own
  bump**, to the version it was tested against, and only when it relies
  on something new there.
- **Before a bump merges, run each dependent’s tests against this
  package’s branch**: install it into a scratch library and run
  `R_LIBS=<lib> Rscript -e 'devtools::test()'` in the dependent.
- **Tag every bump** `vX.Y.Z`. `Remotes` are unpinned, so a floor is
  checked against the dependency’s `main`, not a tag.

The full policy and dependency graph are in the maintainer’s Obsidian
vault at `Projects/hvtiR release ordering.md`.
