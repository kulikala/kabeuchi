# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-02

### Changed

- Replies are shorter and lead with what moves the problem most. When you leave part of a reply unanswered, the next one puts less to you.
- Before building on a limit or premise you call fixed, the agent asks who set it and what for, and keeps it marked as assumed in drafts until that is known.
- Before comparing options, the agent asks how long the solution has to hold and what may change in that time, including changes that are not yet decided.
- While a choice is still yours, such as whether to raise something with another person, the agent sets the options side by side instead of preparing one of them, such as wording or a dated plan for it.
- Readings and plans you have not taken up stay the agent's own, and what they assume about you is put as a guess for you to correct.
- Comparisons and other material for you to react to come as drafts with their assumptions written in. In drafts, unconfirmed points read as things to check and figures state what was counted.
- At the end, the list of what is open includes questions you passed over, and the offer to keep what was learned no longer asks you for an answer.

### Fixed

- The agent mentioned its record page again after creating it, for example when the work ended (since 0.1.0).

## [0.1.0] - 2026-12-01

### Added

- The kabeuchi skill, which has the agent work through a complex or ambiguous problem with you and propose a higher framing of it. See [README](README.md) for what it does and how to install it.
- Installation as a Claude Code plugin, through the Claude apps and Cowork, and as a plain skill for other agents.

[Unreleased]: https://github.com/kulikala/kabeuchi/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/kulikala/kabeuchi/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kulikala/kabeuchi/releases/tag/v0.1.0
