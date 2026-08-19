# PUGbot documentation

## Scope of this document

This wiki explains how to play, configure, operate, and develop PUGbot. Start
with the guide that matches what you want to do.

## The document set

| I want to… | Read |
| --- | --- |
| Understand or install PUGbot | [Project README](https://github.com/sunayadahal/PUGbot/blob/main/README.md) |
| Join queues and play matches | [Player guide](Player-Guide) |
| Configure a channel or moderate games | [Administrator guide](Administrator-Guide) |
| Deploy, monitor, back up, or recover the bot | [Operations runbook](Operations) |
| Understand the code structure and runtime behaviour | [Architecture](Architecture) |
| Understand the PostgreSQL schema | [Data model](Data-Model) |
| Check feature and test coverage | [Requirements traceability](Traceability) |
| Look up project terminology | [Glossary](Glossary) |
| Browse the Rust API | Build it locally with `cargo doc --open` |

## Who the guides are for

The documentation is separated by audience so readers do not have to filter out
irrelevant implementation or administration details:

* **Players** want to join a game. They need a handful of commands and no
  concepts. The player guide never mentions ratings mathematics, schemas, or
  modes.
* **Administrators and moderators** configure a server. They need every setting
  explained with its consequence, and they need to know which actions are
  audited and which are irreversible.
* **Operators and developers** run or change the software. They need the
  architecture, the data model, the runbook, and the API reference.

## Document conventions

* British spelling, sentence case in headings.
* Every user-facing document opens with a **Scope** section stating who it is
  for and what it covers.
* Procedures are numbered steps with a stated outcome; reference material is
  tabular.
* Command names appear as `/command`, settings as `setting-name`, and code
  identifiers as `Identifier`.
* Every non-obvious statement about behaviour cites the test or source that
  makes it true, so a reader can check rather than trust.

## Enforcement

Documentation accuracy is enforced by the build wherever it can be, rather than
by review alone:

| Rule | Enforced by |
| --- | --- |
| Every public item is documented | `#![deny(missing_docs)]` in `src/lib.rs` |
| Every public type is inspectable | `#![deny(missing_debug_implementations)]` |
| Every doc link resolves | `#![deny(rustdoc::broken_intra_doc_links)]` |
| No doc links to private items | `#![deny(rustdoc::private_intra_doc_links)]` |
| Every fallible function documents its errors | `#![warn(clippy::missing_errors_doc)]`, promoted to an error by `-D warnings` in CI |
| Every panicking function documents its panics | `#![warn(clippy::missing_panics_doc)]`, likewise |
| Documented examples still work | rustdoc doctests, run by `cargo test` |
| Translations stay complete and well-formed | `localization::tests` — key parity and placeholder preservation |
| The command surface matches this documentation | `discord::commands::tests` — every specified command is registered |

CI runs `cargo fmt --all --check`, `cargo clippy --all-targets --all-features
-- -D warnings`, and `cargo test --all-features`, so a documentation regression
fails the build in the same way a code regression does.

## Change rule

A change to behaviour is not complete until the documents affected by it are
updated in the same commit. In practice:

| If you change… | Update… |
| --- | --- |
| A public item's signature or behaviour | Its rustdoc, including `# Errors` |
| A slash command or its options | [`player-guide.md`](Player-Guide) or [`administrator-guide.md`](Administrator-Guide), and the command table in [`../README.md`](https://github.com/sunayadahal/PUGbot/blob/main/README.md) |
| A configuration setting | [`administrator-guide.md`](Administrator-Guide) and `.env.example` if it is an environment variable |
| The schema | A new migration, [`data-model.md`](Data-Model), and [`architecture.md`](Architecture) if an invariant moved |
| A requirement's implementation status | [`traceability.md`](Traceability) |
| An operational procedure | [`operations.md`](Operations) |

## Maintenance

* **Owner:** the repository maintainers.
* **Review trigger:** any change matching the table above; otherwise at each
  release.
* **Source of truth:** the code. Where a document and the code disagree, the
  code is correct and the document is a defect — report it as one.
