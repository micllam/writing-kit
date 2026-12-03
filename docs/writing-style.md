# Writing style

These rules apply to every piece of prose in a project: doc comments, code
comments, READMEs, a book, CHANGELOG entries and commit messages. The Vale
package `Micllam` in this repository checks the rules that a pattern can match,
the files in `coverage/` list which ones, and `agent-guide.md` states the rules
that the package does not check.

## Content

- **Essential only.** State the essential only: what a type or function is, its
  non-obvious behaviour, the one fact a reader needs. Write one or two sentences
  for a method and a short paragraph for a type or module. State a correction
  found while investigating in one or two lines, without the investigation.
- **Formal register.** Write in a formal register throughout, as in a reference
  manual. Do not use conversational or informal phrasing ("takes the hit", "the
  queue is happy"). The vocabulary list covers the recurring cases, and a phrase
  absent from the list is not permitted by its absence.
- **No design rationale.** In a docstring, a comment, a README or a book, do not
  argue for a design choice, describe a rejected alternative or narrate the
  mechanism. Keep a sentence that states what a public API is for or when to use
  it. Keep the reason that goes with an instruction to the reader, and a
  connective that states how one current behaviour follows from another. Do not
  list call sites in a comment, and treat a comment longer than its code as a
  signal to move or delete the explanation.
- **Current behaviour.** Write current behaviour. Do not write historical
  narrative or negative space (what a record no longer includes).
- **Cross-references.** Cross-reference only when the reader needs the link. A
  method on the same type is discoverable without a pointer. In a pointer,
  identify its target or write "that follows".
- **No pointer above or below.** Do not point with "above" or "below".
- **Concept terms.** Define a concept term at its first use, in under ten words,
  one definition per sentence. Do not define product names, standard names
  (Postgres, S3, HTTP) or the project the document is about.
- **No reader psychology.** Do not write reader-psychology narration or didactic
  meta-framing ("It is tempting to", "Notice that", "worth internalizing",
  rhetorical questions). Never state the plain-language goal in the text itself.
- **Architectural categories.** In public docs (READMEs, API docs,
  announcements), compare against architectural categories, never named
  products. An integration target that the text compliments can be named.
- **No section divider or title comments.** Do not write section-divider
  comments (a rule of dashes, equals signs or box characters) or a comment that
  only titles a group of items. Group with modules, types or blank lines, and
  describe the groups in the module docstring.

## CHANGELOG entries

- **Public surface only.** Write an entry for a change to the public surface
  only: API, behaviour, on-disk format or dependencies. Do not write an entry
  for an example, a benchmark or another repository addition.
- **Change and migration.** Write an entry as one sentence for the change and
  its consequence for a user and a second sentence for the migration.
- **Relative to last release.** Write an unreleased entry relative to the last
  released version. Fold a fix to an unreleased feature into that feature's
  entry. A type that never shipped does not break anything, so do not write an
  entry for it.
- **No blank line between bullets.** Put blank lines around headings only, never
  between bullets.
- **Append at end.** Append a new entry at the end of its section's list, so
  that a section reads in the order of the changes.
- **Released entries.** Do not repair the entries of released versions, which
  are historical records.

## Commit messages

- **Subject style.** Write the subject in the repository's style. Without an
  established style, write the subject as `area: summary` in the imperative, in
  lower case after the prefix. Keep it under 50 characters where possible.
- **Subject line.** End the subject without a full stop, and separate it from
  the body with a blank line.
- **Subject article.** In every repository, omit "the" from the subject
  ("readme: drop rule count"). Keep the articles of the body.
- **Body content.** Write a body only for a reason that the subject and the
  diff, including any code comments and CHANGELOG entries, do not show. Keep it
  to a short paragraph, and do not describe the code, narrate the work or list
  designs that the change did not take.
- **Line length.** Keep every line of the message within 72 columns.

## Sentences

- **Sentence length.** Aim for at most 25 words in a sentence, and split a
  longer sentence where it changes topic. Keep a longer sentence, up to 35
  words, when a split would separate a condition or a cause from its result.
  Count an identifier or a backticked name as one word.
- **Paragraph length.** Write at most six sentences in a paragraph and one topic
  per paragraph, with two to four sentences in a book or a README. Split a
  longer paragraph at its topic change.
- **Active voice.** Use the active voice by default, with the component named as
  the actor ("the cache evicts the entry"). In descriptive prose a passive is
  correct when its subject is the paragraph's topic and the actor is named in
  the paragraph. In a paragraph about the entry, "the entry is evicted by the
  cache" is correct. Do not give a task, worker or code path a person-like verb.
- **No reader address.** Do not address the reader as "you".
- **No action verb for a setting.** Do not give a parameter, a limit or a
  setting an action verb. Make the component that applies the value the actor:
  "the operator kills the program".
- **Verb over copula.** Use a verb, never a copula that equates two noun
  phrases: "the invoice is issued at the deadline", never "the issue time is the
  deadline".
- **No classifying predicate.** Do not write a classifying predicate that files
  a subject under a noun with a relative clause ("is a state that", "is a case
  where"). Name the actor and state the fact with a verb: "the runtime does not
  write a pointer without its job", never "a pointer without its job is a state
  that no runtime write produces".
- **Must and should.** State a requirement with "must", "require" or "will need
  to" and a recommendation with "should". Never state an action that the reader
  takes with a plain present verb ("a caller sets `timeout`", "a sender delays a
  run with `run_at`"). When a type imposes the requirement, make the type the
  subject ("`SubprocessParams` and `ShellParams` require `timeout`").
- **Tense and aspect.** Use the simple present for a general behaviour, a kind
  or a standing fact ("a job that waits for a signal wakes at the signal"). Use
  the progressive or a participle for the state of a particular instance at a
  time ("the id of the job waiting for zero"). Write "will" for a planned action
  or a decision about a future action ("the maintainer will remove the flag in
  the next release"). Use the present perfect for a state that a past event
  produced ("the writer has released the lock") and the past for a dated event
  ("the store was compacted on 2026-09-03").
- **Rejected design.** Give a rejected design one counterfactual sentence, or a
  sentence that states what the design prevents ("The lock prevents two writers
  from overwriting each other"). Write a longer description of that design in
  the present tense.
- **No "ing" clause after a comma.** Do not write an "-ing" clause after a comma
  (", leaving a key that looks untouched"). Write a sentence with a subject.
- **Condition first.** In procedural text, put a condition before the
  instruction it applies to, with a comma.
- **Complete grammar.** Write complete grammar without contractions.
- **No pronoun for a type.** Do not use a pronoun to stand for a type, a value
  or a record ("every builder takes one", "the field is one", "compares with
  one"). Name the type or the value, or restate the relation ("the parameter
  type of every builder").
- **No cleft.** Do not write an "X is what does Y" cleft. State the fact ("the
  order makes the write safe"). For emphasis, write "It is the order that makes
  the write safe".
- **No possessive predicate.** Do not write a possessive predicate that files
  items under a subject ("`A`, `B` and `C` are its errors", "`X` is its
  handle"). Name the relation: "It fails with `A`, `B` or `C`", "It exposes
  `X`".
- **No caller consequence.** Do not write a clause that spells out what a caller
  can therefore do ("is sorted, so a caller can binary-search it").
- **Plain negation.** Use plain negation in place of a verb plus "no", "nothing"
  or "none". Write "does not include an expiry", never "includes no expiry", and
  "do not share a key", never "share no key". Existential and subject-position
  negation is correct ("there is no such record", "no task observes it"), and so
  is "no longer".
- **No contrast.** Do not write an "X, not Y" contrast, "rather than" or
  "instead of". State the property positively. Keep a terse structural contrast
  that is itself the content ("embedded, not operated").

## Punctuation, spelling and formatting

- **No em-dashes and no semicolons.** Do not use em-dashes or semicolons. Use a
  colon, a comma, parentheses, ", so" before a result, or two sentences.
- **No serial comma.** Do not use a serial comma, in "and" lists and "or" lists
  alike: "A, B and C", "X, Y or Z". Keep a comma that joins two independent
  clauses and the comma in a two-item construction. The only exception is a list
  whose meaning is ambiguous without it.
- **No Latin abbreviations.** Do not use Latin abbreviations. Write "for
  example" or "that is", or list the items.
- **British spelling.** Use British spelling in prose (behaviour, amortises,
  favour, catalogue). Keep the spelling of a term taken from an API or a format
  (serialize). Write "lower case" and "upper case" as two words for a noun and
  hyphenated before a noun (lower-case letters).
- **Ad hoc and opt in.** Write "ad hoc" as two words and the phrasal verb as
  "opt in", so "opts in to". Write "Signaller" with two l's.
- **Bold and emoji.** Use bold only as the lead-in of a list item or a paragraph
  that states a rule or an invariant. Do not use emoji.
- **Vertical lists.** Use a vertical list for three or more parallel items. Give
  it a colon on the lead-in and an upper-case start. Do not nest a list in it,
  and never mix facts and instructions in it. Turn three or more parallel
  statements in prose into a list. Turn a bullet that runs to several sentences
  into a subheading with a short paragraph.
- **Short headings.** Write a heading as a short phrase.
- **Warning order.** In a warning, state the command or the condition first and
  the risk second.
- **No rewording of code.** Never reword code, identifiers, commands, flags,
  file paths, quoted error text or product names.
- **Line wrap.** Wrap prose and comment lines at 80 columns. After an edit
  inside a wrapped paragraph, rewrap the paragraph.
- **Wide spans.** When a link, a code span or a URL does not fit on a line of
  its own, take its line past 80 columns with its trailing punctuation and at
  most the word before it.

## Vocabulary

- **One term per concept.** Use one term per concept across a document: do not
  alternate between check, verify and confirm or between config and settings.
- **Noun chains.** Break a noun chain over three words with a preposition.

Avoid, and write instead:

- holds, supplies, carries, rides in, is carried in: contains, includes, is
  stored in, or name the field
- shape, shapes: pattern, form, model, variant
- lands on, lands in: is written to, is recorded against
- writes the store, reads the store (of a process, a writer or a command):
  writes to the store, reads from the store. "Reads the store and never writes":
  only reads from the store
- writes within, written within (a store, a URL, a prefix): writes to. "Within"
  states a position and stays there: "the key is within the prefix"
- governs: enables, determines, or name the control
- walks (a scan): reads sequentially, traverses
- gate, gated on (as a verb): hold until, waits for, conditional on. The noun
  compound (feature gate) is standard
- since (meaning because): because. however: but. therefore: sparingly
- need to, have to: an imperative, "it is necessary to" or "will need to"
- strand: state the literal effect or condition
- out from under, when in doubt: state the literal effect or condition
- drive, drives, driven, driving (of a loop, a test, time or a scenario): runs,
  advances, sends, or state the action
- dies with: terminates when. wiped, cleans: removes
- hand-rolled: in-house, custom. stand up (a server): deploy
- hands (a job) to, hand-over, handed out: assigns to, assignment, or name the
  claim
- mint, mints, minted (of a handle, a token or a value): constructs, creates,
  builds, or name the constructor
- under (a key, a prefix, a tag), meaning stored at or keyed by: at, with,
  within, or name the key, as in "the record's key" or "stored at one key". The
  same for a key space ("the keys under it", "the keys under the prefix"): "the
  keys within it", "the keys with that prefix". "Under a lease" and "under a
  lock" are the standard senses and stay
- serves (a purpose, diagnosis, a view): is for, is used for, or state the
  purpose. serves traffic: accepts calls. leaves with: is removed with
- harmless (of a retry, a redelivery or a repeated pass): state the literal
  effect ("does not submit a second task instance")
- bookkeeping, housekeeping: name the operations (the cursor note, the counter
  increment), or "the work that follows the commit"
- behind, ahead of (of key order relative to a bound or a cursor, or of expiry
  order): before, after, sorts before, sorts after, due after. Of a feature or
  an option (sits behind, is behind a flag): is enabled by, requires,
  conditional on. A reader's lag behind the writer is the literal sense and
  stays
- proves, proved, proven (of a scan, a read or a comparison): establishes,
  records, or state the observation ("ended without a live key"). A theorem is
  proved, a scan is not
- finds nothing, found nothing, yields nothing (of a scan or a read): ended
  without a key, returned an empty page
- dead (of configuration, code, a value or an arm, as a metaphor): unreachable,
  unused, without effect, or state what it does not apply to. The dead-letter
  sense (a dead job, the dead set) stays
- cheap, expensive, keeps X cheap (of an operation, a loss, a choice or a
  design): state the literal cost (a count of reads, writes, scans or lock
  acquisitions)
- costs X, pay a cost, tax (of an operation, a loss, a choice or a design):
  state the literal cost (a count of reads, writes, scans or lock acquisitions)
  or identify the operation or what is avoided
- hot path: name the path
- load-bearing (of a link, a sentence or a decision): necessary, or state what
  depends on it
- for free: by construction. bolted-on: separately maintained
- is noise: is negligible. earns its keep, earns its place: is justified
- dedupe: deduplicate. plumbing, machinery: mechanism, or name the components.
  impls: implementations
- pick: choose. handy: suitable. tells you: states. boasts: has
- name, names (as a verb, of a request, a field, a tag or an expression, meaning
  includes or specifies a value): includes, specifies, identifies, refers to, or
  state the field. The noun (a queue name) stays
- echo, echoes (of a response or a reply): repeats, copies, includes
- arm, arms, armed, re-arms (of a timer or a deadline): schedules, sets, or
  state the deadline. A match arm is the standard sense and stays
- whatever (as a determiner): any, every, or state the set
- one (as an article, where the count is not the point): a, an, as in "the step
  job of a run". A count stays: "one step job per run"
- answer, answers (of a request, a read, a store or a component, including
  "answer 400"): returns, reports, replies with, or state the response. A
  question is answered by a person only
- verdict (of an outcome, a result or a decision): outcome, result, failure, or
  state what was decided ("the operator reported a failure")
- pin, pins, pinned (of a hash, a version or a definition, meaning records and
  keeps a fixed value): records, fixed at, or state the field ("the graph run
  records the definition hash"). A pinned dependency in a manifest is the
  standard sense and stays
- takes it, takes them (of a method and its parameter): state the parameter, as
  in "the key order of a `kv_scan` listing"
- lack, lacks (of a value, a field or a record): does not have
- absent, missing (of a key, a record or a field that need not exist): does not
  exist, does not have
- at once: immediately, simultaneously, or state the event or the time
- budget (of time, a count or a resource): time limit, limit, or state the
  quantity. An error budget is the standard sense and stays
- honour, honours, honoured (of a request, a setting or a contract): state the
  literal effect, as in "the runtime cancels the run" or "`cancel` returns
  `false`"
- stamp, stamped (of a time): is recorded at, is dated. Of a field: sets, writes
- stands in for: is used in place of, or state which one is kept
- at the same version, at the same X (as a trailing qualifier): a sentence that
  states the field is unchanged
- born X, births (of a record's initial state): created in state X, creates
- takes X off, reads X off, reads X out of (a key, a record): parses X from,
  extracts X from, removes X from
- keys by, keyed on, keyed by: uses X as its key
- fits (as a verb, of a choice or an option): is right when, is the correct
  choice, applies when
- over (of a claim, a run or a delivery): ended, complete, finished
- leaves X behind, left behind: stored, held, or name what remains and where
- survive, survives, survived, surviving (of state across a crash, a restart or
  a close): persists across, remains after. Of code across a change: compiles
  after. Of a design or an exception to a rule: stands, stays
- lock, locks, locked, locking test (of a test and a contract): tests, checks,
  asserts, the test of the contract. A mutex lock and "under a lock" are the
  standard senses and stay
- steps over (of a scan): skips
- runs past, goes past (of a limit, a timeout or a deadline): exceeds, with the
  measured quantity as the subject ("the run time exceeds `timeout`")
- left out, leaves out (of a value or an item): omitted, omits, or state the
  condition
- beside (of state or a structure): separate from, together with, contains, or
  name the relation
- next to (of a process or a command that runs with another): alongside. The
  position of a file or an item next to another is the literal sense and stays
- the one writer, its one writer (of a record, a store or a key): the only
  writer. "One writer" as a count ("one process, one writer") stays
- make sense when: are warranted when. addresses the issue: corrects the fault
- cliff: sharp degradation
- floor: lower bound. envelope: range, profile
- collapse (of a metric): fall
- flat out: as fast as possible
- knob: parameter
- cold, warm (of a cache): state the literal property
- bag: collection. nobody: no task. stampede: contend on
- sweet spot, home ground: strongest fit
- leverage, utilize, harness: use. in order to: to. prior to: before
- ensure: make sure that. facilitate: help, make possible. enhance: improve
- functionality: function, feature. enables you to: lets a caller. streamline:
  make simpler
- delve into, dive into: read, examine. out of the box: by default. under the
  hood: internally
- crucial, pivotal, paramount: important. showcase, underscore: show
- foster, empower, bolster: help, support, let. furthermore, moreover: also
- meticulous: careful. holistic: full. paradigm: model. intricate: complex
- gracefully handles, blazingly fast: state what it does, or give the number
- Delete outright: simply, easily, seamlessly, robust, powerful, comprehensive,
  performant, in conclusion, in summary, it is worth noting, grab, spin up,
  baked in, chew through, thundering herd, tapestry, testament, synergy
- just, glue: delete outright
