# manasight-corpus

Sanitized MTG Arena game log corpus for testing [manasight-parser](https://github.com/manasight/manasight-parser), the log parsing engine behind [Manasight](https://manasight.gg).

## About this fork

This is a community-maintained copy of the Manasight log corpus. The original
repository, `manasight/manasight-corpus`, is no longer public. This fork keeps its
sessions available and keeps adding new ones.

What differs from the original:

- **Re-sanitized on 2026-11-26.** Every inherited session was scrubbed again with
  [manasight-parser](https://github.com/manasight/manasight-parser) 0.8.1, and its
  manifest rows were updated. 37 of the 38 files changed: older scrubber versions had
  left real deck IDs, player-written deck names and, in seven files, hardware lines.
  The earlier versions of those files remain in this repository's history, as they
  were already public.
- **New sessions are added by a weekly export.** Each one goes through
  manasight-parser's `scrub`, then a second pass for two lines that scrubber does not
  cover yet (the display name on the client's "Logged in successfully" line, which is
  kept with the name redacted, and Steam's "Caching Steam ID" line). A file is written
  only if every check passes: no identifier harvested from the raw session survives,
  no handle, e-mail, token, home path or platform ID pattern appears, every name field
  holds the placeholder, and a rules cross-check reads the same game events from the
  scrubbed text as from the raw text. The tool is `arena-log-export` in
  [mtg-skills](https://github.com/dan-blanchard/mtg-skills) (see its ADR-0067).
- **Match and draft IDs are kept**, as in the original corpus.
- **Workflows.** The files under `.github/workflows/` come from the original
  repository. The release and parser-dispatch steps targeted Manasight's own
  repositories and are not active here, and `sessions.md` is not updated for the
  sessions this fork adds.

Found something identifying in a file? Please report it privately through
[Report a vulnerability](https://github.com/dan-blanchard/manasight-corpus/security/advisories/new)
(the repository's Security tab), naming the file and the kind of data. See
[SECURITY.md](SECURITY.md).

## What is this?

This repository contains sanitized `Player.log` captures from MTG Arena. These files serve as a real-world test corpus for parser smoke testing, ensuring compatibility across game modes, patch versions, and edge cases.

All log files have personally identifiable information (account IDs, display names, tokens) removed via [manasight-parser](https://github.com/manasight/manasight-parser)'s `scrub` module.

## How it works

### Adding logs

1. Fork the repo, sanitize your `Player.log` with manasight-parser's `scrub` binary, compress it (`gzip`), and place it in `corpus/`
2. Open a PR — CI auto-sanitizes files via [`check-log-sanitization.yml`](.github/workflows/check-log-sanitization.yml) and validates naming conventions
3. See [CONTRIBUTING.md](CONTRIBUTING.md) for details

### Release publishing

When a PR that adds or updates `corpus/` files is merged to `main`, [`publish-corpus.yml`](.github/workflows/publish-corpus.yml) automatically:
1. Bundles all `corpus/*.log.gz` files into a tarball
2. Creates a new GitHub release with an auto-incremented tag (`manasight-corpus-v1`, `v2`, ...)

### Automatic parser baseline updates

After publishing a release, the workflow triggers [manasight-parser](https://github.com/manasight/manasight-parser)'s smoke test CI via `repository_dispatch`. The full pipeline:

```
corpus PR merged → publish-corpus.yml → GitHub Release
                                       → repository_dispatch → parser smoke test
                                                              → ratchet comparison
                                                              → baseline PR (if improved)
```

This means new log files flow through to parser coverage updates without manual intervention.

## Repository structure

```text
manasight-corpus/
├── corpus/           # Sanitized .log.gz files
├── CONTRIBUTING.md   # How to contribute log files
├── README.md
├── LICENSE-MIT
└── LICENSE-APACHE
```

## Contributing

We welcome log file contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for how to sanitize and submit your MTG Arena logs.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

> This project is not affiliated with, endorsed by, or associated with Wizards of the Coast, Hasbro, or Magic: The Gathering Arena. All trademarks are the property of their respective owners.
