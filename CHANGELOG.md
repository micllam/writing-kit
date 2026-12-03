# Changelog

All notable changes to the `Micllam` Vale package will be documented in this
file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The skill `prose-check` of the plugin has the script `wrap.py`, which rewraps
  the prose of named files to the wrap rules in place. An agent should run it
  after a wrap alert, in place of a rewrap by hand.

### Changed

- The style states each rule in a bullet of its own with a bold lead-in, and
  states the length of a commit subject, its article and the form of a rejected
  alternative once each. The rules stay the same, and the prose of a project
  passes as before.
- The agent guide states each unchecked rule in the words and with the examples
  of the style. An agent that loads the guide reads the same rules as before.
- `Micllam.WrapMarkdown` and `Micllam.WrapComments` exempt a line over 80
  columns only when its link, code span or URL does not fit on a line of its
  own. A line that passed with a URL or a span of 42 columns or more must wrap
  at 80 columns.
- The style limits a commit body to a short paragraph without rejected
  alternatives. The agent guide states the rule, and the package leaves it
  unchecked, so the prose of a project passes as before.
- The style states the rule **Condition first** for procedural text alone, and
  the agent guide is shorter by a sentence. The package leaves the rule
  unchecked, so the prose of a project passes as before.
- The style sets a target of 25 words for any sentence and permits 35 where a
  split would separate a condition or a cause from its result. The package
  leaves the rule unchecked, so the prose of a project passes as before.
- The rule **No design rationale** keeps a connective that states how one
  current behaviour follows from another. The package leaves the rule unchecked,
  so the prose of a project passes as before.
- `Micllam.Vocabulary` offers "does not have" alone for `lack`, and the style
  reserves "missing" for something that is expected or required. Write "does not
  exist" or "does not have" for a key or a record that need not exist, in place
  of "absent" or "missing".
- `Micllam.Vocabulary` reports `at once`. Write "immediately" or
  "simultaneously" in its place, or state the event or the time.

### Fixed

- `Micllam.WrapMarkdown` and `Micllam.WrapComments` count a quote after a code
  span or a link as part of the first word of the next line, so a line without
  room for that word passes. The prose of a project stays as it is.
- `Micllam.SerialComma` reports a list whose second-to-last item has at most
  three words, so two clauses joined after a comma pass. A list with a longer
  item passes too, and the prose of a project stays as it is.

## [0.5.0] - 2026-10-30

### Changed

- `Micllam.Vocabulary` reports `budget` and its forms, except in "error budget".
  Write "time limit" or "limit" in their place, or state the quantity.
- `Micllam.Vocabulary` reports `honour` and its forms. State the literal effect
  of the request or the setting in their place.
- The style states a recommendation to the reader with "should", as it states a
  requirement with "must". Reword a recommendation in a plain present verb, such
  as "a sender delays a run", with "should".
- The style reserves the simple present for a general behaviour or a standing
  fact. Write the progressive for the state of an instance, "will" for a planned
  action, the present perfect for a state that a past event produced and the
  past for a dated event.
- The style excludes design rationale from a README and a book, and keeps a
  sentence that states the purpose of a public API. Move the rationale of a
  README or a book to a commit message or a decision record.

### Added

- `Micllam.SubjectArticle` reports "the" in the subject of a commit message.
  Remove the article from the subject.

## [0.4.0] - 2026-10-05

### Changed

- `Micllam.Vocabulary` reports `pin`, `pins` and `pinning` in every position,
  where 0.3.1 reported them before an article or a demonstrative only. Reword
  each sentence that the rule reports.
- The style excludes `one` as an article where the count is not the point. Write
  "a" or "an" in its place.
- `Micllam.BritishSpelling` reports `lowercase` and `uppercase`. Write "lower
  case" as a noun and "lower-case" before a noun, and the same for "upper case".
- `Micllam.Vocabulary` reports "takes it" after a method name, the parameter
  sense. State the parameter in its place.
- `Micllam.Vocabulary` reports `lack` and `lacks`. Write "is missing" or "does
  not have" in their place.
- The style starts a rejected alternative in a commit body with "Rejected:".
  Identify the design after the label and state its problem in one sentence.

### Removed

- `Micllam.PresentPerfect` is removed, and the style permits the present perfect
  and the progressive passive. A setting such as `Micllam.PresentPerfect = NO`
  in a `.vale.ini` no longer has an effect, and a project can remove it.
- `Micllam.Modals` is removed, and the style permits every modal verb. A setting
  such as `Micllam.Modals = NO` in a `.vale.ini` no longer has an effect, and a
  project can remove it.

### Fixed

- `Micllam.Vocabulary` permits "will need to" with a line break after "will". A
  project can wrap the phrase at any word.

## [0.3.1] - 2026-10-01

### Fixed

- `Micllam.WrapMarkdown` and `Micllam.WrapComments` exempt a line with a link of
  42 columns or more from the 80-column limit, as they exempt a long code span.
  A project can restore the link text that it shortened for the limit.
- `Micllam.WrapMarkdown` and `Micllam.WrapComments` treat a code span between
  double backticks as one word. A project can move such a span whole to the next
  line.

## [0.3.0] - 2026-10-01

### Changed

- `Micllam.WrapMarkdown` and `Micllam.WrapComments` check a line that starts
  with a link and the line above it, and skip a link definition. Rewrap the
  paragraphs that the rules report.

### Fixed

- `Micllam.WrapMarkdown` and `Micllam.WrapComments` treat an inline or reference
  link with its target as one word, as they treat a code span. A project can
  move a link whole to the next line.

## [0.2.1] - 2026-10-01

### Fixed

- `Micllam.WrapComments` skips a table row and the lines of a code fence in a
  comment, as `Micllam.WrapMarkdown` skips them in Markdown. A project can
  remove the Vale markers around such lines.

## [0.2.0] - 2026-09-30

### Changed

- `Micllam.Vocabulary` permits "will need to" as a form of a requirement, with
  "must" and "require".
- Each rule of a release links to the section of the style at the release tag.
- `Micllam.Vocabulary` reports `load-bearing`, with the replacement "necessary,
  or state what depends on it".
- `Micllam.PlainNegation` permits "no longer".

### Removed

<!-- vale off -->
- The vocabulary entries of a job queue (parked, make-up, stopped beating, retry
  budget, takes back, mailbox and terminal prefix) are removed from the style
  and from `Micllam.Vocabulary`. A project that uses them will need to add a
  substitution rule in its own style.
<!-- vale on -->

### Fixed

- `Micllam.Vocabulary` reports the excluded senses of hand and over only. A line
  with "on the other hand" or "is over 80 columns" does not produce an alert.

## [0.1.0] - 2026-09-30

### Added

- The Vale package `Micllam` checks the writing style in `docs/writing-style.md`
  in Markdown, plain text, Rust, shell, TOML, Python and commit message files:
  excluded words with their replacements, sentence forms, British spelling, line
  wrap, CHANGELOG lists and commit subjects. It requires Vale 3.23.0 or later.
