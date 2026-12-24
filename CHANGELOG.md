# Changelog

All notable changes to this project are documented here. The project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Profiles, methods,
adapters, and result schemas also carry their own immutable versions because a
package release may support more than one measurement contract.

## [Unreleased]

## [0.8.2] - 2026-12-24

- Require pypdf 7.2.0 or later within 7.x for the PDF reader fix in
  [GHSA-vxwm-8m4v-3m2w](https://github.com/advisories/GHSA-vxwm-8m4v-3m2w).
  PDF results record the installed reader version. No scoring rules changed.

## [0.8.1] - 2026-11-15

- Word-derived recognition (adapter `hhs-word-derived-html-adapter@0.2.0`):
  recognize a plain-paragraph leading cover section followed by a table of
  contents as `cover_position`, and recognize Builder metadata labels under a
  "Before You Begin" heading as well as "Basic information". Ambiguous layouts
  stay countable. Word Count and the excluded-content counts can change for
  Word uploads; sentence-based scores change only if a recognized line was
  previously part of the sentence inventory. HTML and PDF profiles are
  unchanged. See [#34](https://github.com/agilesix/hhs-nofo-metrics/issues/34).

The private real-document gate was not run for this release; it is deferred
by maintainer decision and recorded as not run, not passed. Evidence is the
synthetic regression coverage from
[#35](https://github.com/agilesix/hhs-nofo-metrics/pull/35).

## [0.8.0] - 2026-11-14

- Add an opt-in Word-derived profile and result schema 1.3.0. Verified
  conversion boundaries support cover, contents, and instruction exclusions,
  with aggregate counts only. The Word profile excludes gallery-marked covers
  and preserves paragraphs with prose outside a shared contents field.
  Released profiles retain their behavior.

The separate real-document validation cohort is deferred for this release.
See [release issue #31](https://github.com/agilesix/hhs-nofo-metrics/issues/31)
for synthetic evidence, the decision record, and Builder adoption checks.

## [0.7.0] - 2026-10-28

Published with an explicitly documented real-document validation deferral.
See [the release record](docs/RELEASE_0_7_0.md) and
[release notes](https://github.com/agilesix/hhs-nofo-metrics/releases/tag/v0.7.0).

### Measurement profiles

- Add HTML `0.6.0`, tagged-PDF `0.7.0` and generic-PDF `0.6.0` profiles selecting
  passive method `0.5.0-provisional`. The public API/CLI can explicitly select
  the new definition-modifier rule. Existing profiles retain their methods.
- Fold the previously unpublished 0.6.1 nested-table correction into this 0.7.0
  preparation. Adapter 0.1.8 / resolver 0.3.8 can change PDF inventories under
  existing profiles; retain the original package for historical reproduction.

### Documentation

- Keep the Readability Checker name and description in the public methodology
  overview without linking directly to the tool.
- Add plain-language readability metrics summaries, with examples of content
  selection and differences between file formats and Microsoft Word. Refer
  readers to FY27 submission guidance and Builder's panel/Readability Checker;
  keep implementation details in technical documentation. Require contributors
  and agents to keep the summaries aligned with calculation changes.
- Correct the Office of Finance attribution in repository guidance and templates;
  cite official HHS strategy, compliance-plan, inventory, and federal executive
  order references while preserving applicable organizational requirements and
  the need for tool/data authorization.
- Document merging through repository access permissions, optional PR approval,
  required CI, and separate release-tag and release-environment controls.
- Explain the package's deterministic calculations and AI-assisted contribution
  practices, with explicit deference to applicable HHS and organizational
  policies. Link the guidance from the README, contributor guide, documentation
  index, and agent instructions; no runtime AI or calculation change is added.
- Keep the README focused on the project overview and move detailed installation,
  profile selection, Python API, and CLI examples into `docs/GETTING_STARTED.md`.
  Update the documentation index and links to the relocated instructions.
- Correct recommended release/profile examples and artifact integrity guidance.
- Explain whole-NOFO content scopes, recognition limits, program and maintenance
  roles, and explicit consumer upgrades without changing calculations.

### Added

- Add an opt-in kernel candidate, passive method `0.5.0-provisional`, that excludes
  the reduced definition modifier “as defined by” as the sole passive evidence.
  Preserve finite passive clauses, other reduced by-phrases and all released
  methods/profiles. Synthetic regressions cover counting and unchanged metric
  scope. New 0.7.0 profiles expose the option; existing consumer references do
  not switch automatically.

- Initial maintainer release-decision policy covering timing, related-PR
  dependencies, recorded scope/technical agreement, patch/minor/major version
  choices during 0.x and after 1.0, and explicit publication/consumer adoption.
- Repository-specific agent guidance, bug/change issue templates, a PR template,
  and a documentation index.
- Explicit public-repository prohibition on using, saving, or publishing
  pre-decisional NOFOs/information, including temporary files and sensitive
  derivatives. Agent/contributor guidance and issue/PR templates identify user
  responsibility under applicable HHS and organizational requirements.
- Document release-tag naming, purpose, and publication steps. CI now checks
  `v*` tag pushes and validates package/fallback version consistency plus a
  matching dated changelog entry for tagged releases. Publication remains manual.

### Fixed

- The nested-table fix originally prepared for 0.6.1 exposes stable identities in tagged
  adapter 0.1.8 / resolver 0.3.8. The same source-declared paragraph inside a
  TD or TH can continue across pages without creating sentence or paragraph
  boundaries. Different paragraphs, headings, and cells stay separate; inline
  spans retain the enclosing block identity and existing table metric scope.
- Mixed direct cell content remains page-local when the cell also contains
  semantic blocks. Existing role, warning, and page-provenance guards remain.
  Metric formulas, profiles, and result schemas are unchanged. Retain package
  0.6.0 for the previous extraction behavior.
- Synthetic fixture and independently enumerated counts cover all five
  Builder-displayed measures. Actual Word-export evidence and downstream
  authenticated Builder verification remain pending; see
  [nested table adoption](docs/NESTED_TABLE_ADOPTION.md).

## [0.6.0] - 2026-10-16

### Added

- Package 0.6.0 adds passive method `0.4.0-provisional` and opt-in
  profiles HTML `0.5.0`, tagged PDF `0.6.0`, and generic PDF `0.5.0`. The
  released profiles and passive method `0.3.0-provisional` remain available
  unchanged. The CLI still requires an explicit profile selection.

### Fixed

- Under the new profiles, recognize bounded passive constructions with
  contracted be auxiliaries and exclude `need` and `indeed` from participle
  detection. Treat `indeed` as an intervening modifier. Ambiguous pronoun `'s`
  forms retain previous behavior; explicit `been` and `being` remain supported.
- Sentence segmentation, percentage arithmetic, and other readability measures
  are unchanged. These corrections do not establish Word parity or recalibrate
  the passive-sentence target.

## [0.5.5] - 2026-10-07

### Fixed

- Preserve sentence scope when one explicitly tagged table cell continues across
  pages. Join only parts of that cell with consistent table roles and no
  extraction warnings; never infer continuity between different cells.
- Keep cells with nested paragraphs or headings page-local because container
  grouping does not expose their individual block identities. Inline spans do
  not prevent continuity. A single nested paragraph that spans pages remains
  subject to the earlier page-local limitation.
- Tagged-PDF adapter is now 0.1.7 and its resolver is 0.3.7. Formulas and released
  profiles are unchanged. Retain package 0.5.4 to reproduce earlier extraction;
  explicit adapter consumers must adopt the new version after its release.

## [0.5.4] - 2026-09-23

### Fixed

- Preserve sentences and paragraph counts when one source-tagged PDF paragraph
  continues across pages. Join only parts of the same declared paragraph with
  consistent body roles and no extraction warnings; retain all original page
  locations in normalized-document metadata.
- Preserve list-body sentences across pages using the same source-identity guards.
- Honor producer-declared cover and contents containers, preserve inline word
  order across font-baseline differences, and exclude explicitly tagged numeric
  list markers from metric word counts while retaining their source evidence.
- Tagged-PDF adapter is now 0.1.6 and its resolver is 0.3.6. Profile policies and
  formulas are unchanged. Explicit adapter @0.1.1 consumers must select @0.1.6
  (or the current alias) when adopting this change.

## [0.5.3] - 2026-09-17

### Fixed

- Preserve navigation, header and footer exclusion roles for nested HTML headings,
  lists and table cells. Genuine body instructions remain included.
- Recognize tagged-PDF running navigation only when matching text and geometry
  are explicitly marked as artifacts on at least two other pages. This bounded
  fallback does not resolve local section contents or all navigation formats.

### Measurement identity

- HTML and tagged-PDF adapters are now 0.1.1; tagged structure resolver is 0.3.1.
  Profile policy, formulas and targets are unchanged. Results retain package and
  adapter identities so extraction changes are distinguishable.
- Consumers explicitly selecting adapter @0.1.0 must select @0.1.1 (or a current
  alias); retain package 0.5.2 to reproduce the previous extraction behavior.
- Builder's administrative-metadata correction is a separate producer change,
  not implemented by stripping metadata-like text from arbitrary documents.

## [0.5.2] - 2026-08-19

### Changed

- Moved the canonical repository and package metadata to the Agile Six GitHub
  organization. Measurement behavior and versioned profiles are unchanged.

## [0.5.1] - 2026-08-17

### Added

- Sentence-bearing semantic-block counts and average sentences per paragraph
  as source-neutral components of every sentence-scope metric result.

## [0.5.0] - 2026-08-11

Initial public release.

### Added

- A single public `analyze()` API for semantic HTML, tagged PDFs, and generic
  PDF estimates.
- Six deterministic metrics: Word Count, average words per sentence,
  characters per word, Flesch Reading Ease, Flesch-Kincaid Grade Level, and
  passive-sentence percentage.
- Versioned profiles, adapters, methods, result schemas, provenance, metric
  statuses, coverage, and warnings.
- Metric-specific reliability and include/exclude sensitivity for PDF
  estimates.
- Three versioned built-in extraction adapters with one validated internal
  contract.
- A compact CLI for analysis and contract inspection.
- MIT licensing with Agile Six Applications, Inc. attribution.
- Public package metadata, repository links, and explicit maintainer and
  non-endorsement language.
- Focused public-contract coverage for the CLI, source materialization,
  tagged-PDF structure and geometry handling, and TOON output, with an 84%
  enforced coverage floor.

### Changed

- Unified HTML and PDF calculations behind one resolved-scope metric kernel.
- Made profile selection explicit; the package no longer implies a universal
  measurement policy.
- Made semantic Builder export HTML the recommended draft-metrics source.
- Replaced the fail-closed tagged-PDF profile with a reliability-aware PDF
  estimate profile.
- Reduced the supported runtime to three intentional profiles: semantic HTML,
  tagged-PDF estimate, and generic-PDF estimate.

### Removed

- Experimental Word-parity, calibration, corpus, producer-specific, and
  historical architecture code from the release repository.
- The strict tagged-PDF profile and legacy no-profile API behavior.
- Automatic third-party adapter discovery and two unused experimental
  classification modules.

### Fixed

- Rejected unpaired Unicode surrogates at the TOON output boundary instead of
  allowing a terminal encoding failure outside the structured CLI envelope.

### Known limitations

- The HHS scope policy and passive-voice method remain provisional and are not
  represented as HHS-approved or Microsoft Word-equivalent.
- Generic flat-PDF results are always estimates with low reliability.
- The package calculates and explains metrics; consumers own display bands,
  persistence, dashboards, and policy interpretation.
