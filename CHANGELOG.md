# Changelog

## [0.1.1] - 2026-12-08

- Linux release binaries now link against glibc 2.17 instead of the release runner's glibc 2.39. The 0.1.0 binaries needed GLIBC_2.38 and failed to start on Debian 11/12, Ubuntu 18.04 to 22.04, RHEL 8, and Amazon Linux 2.
- The release workflow now rejects a Linux binary that references a glibc symbol newer than the baseline, and runs the x64 binary on Debian 11 before publishing.

## [0.1.0] - 2026-11-24

- Browse subreddits, search Reddit, read comment threads, and look up users through the live API or the Arctic Shift archive.
- Save fetched posts and comments in a local SQLite store with offline full-text search.
- Render results as JSON, JSONL, Markdown, or terminal output.
