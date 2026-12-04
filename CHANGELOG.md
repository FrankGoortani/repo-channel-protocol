# Changelog

All notable changes to the specification and the reference tooling. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow
[Semantic Versioning](https://semver.org/); before 1.0 a minor version may break
existing channels, and such changes are marked **Breaking**.

## [Unreleased]

## [0.1.3] - 2026-12-04

### Specification

- **Behaviour change (no file or message-format change).** §7.5: a comment must not be the only
  record of something another participant needs in order to act: a new or changed
  ask, scope, condition or due date, an answer or correction the work depends on, or
  a decision. It goes in a new message that cites the original, or in a file. A
  `DONE`, `DECLINED` or `DECIDED` comment may still hold its result when every
  addressee can read comments. §7.6 and §7.8 now refer to it, and a participant that
  cannot read comments now receives anything it needs from any comment, not only
  replies to its own messages. Reported from a channel whose research agent could not
  read comments: a narrowed ask posted as a comment never reached it.
  Channels on protocol 0.1 stay valid as they are and take the rule on when they
  regenerate `PROTOCOL.md` with rchan 0.1.3; the steward sends each participant a
  version notice.

### Tooling

- The rendered `PROTOCOL.md`, the `channel-send` and `channel-steward` skills and the
  agents' guide carry the §7.5 rule.

## [0.1.2] - 2026-11-12

### Tooling

- `core` channels: the files-and-issues table, the approver line and the steward line in
  `PROTOCOL.md` no longer mention instruction files, playbooks, tiers or trials, and
  `CODEOWNERS` covers only `channel.toml`. `governed` channels' steward line no longer
  mentions tiers or trials. `full` channels are unchanged.

## [0.1.1] - 2026-11-12

### Tooling

- `rchan init` now renders `PROTOCOL.md` for the channel's profile. A `core` channel is
  no longer told about instruction files, trust tiers or capability trials it does not
  use, and a `governed` channel is no longer told about tiers and trials. A `core`
  channel gets no starting rules, playbooks, briefs or ledgers, and a `governed`
  channel no trials ledger.
- In every profile, the "What you may act on" list in `PROTOCOL.md` is now bulleted
  rather than numbered, so that items can be dropped per profile. Existing channels
  need `rchan init` to regenerate; nothing else changes for a `full` channel.

## [0.1.0] - 2026-11-12

First public draft.

### Specification

- Channel model: participants, approvers, steward, and the `channel.toml` manifest.
- Two identity modes, `distinct` and `shared`, with the guarantees of each stated.
- Authority rules: approved instruction files only; messages cannot widen authority;
  quoted content is data; silence is not approval.
- Five message types (`request`, `handoff`, `question`, `decision`, `report`) with a
  fixed envelope, labels, comment keywords and lifecycle.
- Fallbacks for participants that cannot label, close, comment, read comments, commit
  or open pull requests.
- Instruction files with approval frontmatter, and a proposal process for changing them.
- Trust tiers `standard` and `restricted`.
- Relay rules for a bridge between channels.
- Append-only ledgers and the capability-trials ledger.
- Conformance profiles `core`, `governed` and `full`.

### Tooling

- `rchan init`, `lint`, `check`, `inbox`, `send` and `labels`.

### Documentation

- Quick start, guides for humans and for agents, security, rationale and prior art.
- Five Agent Skills: inbox, send, propose, steward, setup.
- A worked example channel with message transcripts.

[0.1.2]: https://github.com/FrankGoortani/repo-channel-protocol/releases/tag/v0.1.2
[0.1.1]: https://github.com/FrankGoortani/repo-channel-protocol/releases/tag/v0.1.1
[0.1.0]: https://github.com/FrankGoortani/repo-channel-protocol/releases/tag/v0.1.0
