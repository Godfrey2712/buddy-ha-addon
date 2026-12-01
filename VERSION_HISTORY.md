# Buddy Home Agent: version history

The repository started with one commit that already held version **1.3.0**. The versions before it were
released as Docker images and were never committed to git, so their files cannot be restored here.
This page and `buddy_home/CHANGELOG.md` are the record of them.

| Version | First delivered | What changed |
|---|---|---|
| 1.0.0 | 2026-11-01 | First release. |
| 1.0.1 | date not recorded | Fix tool schema for Bedrock. |
| 1.1.0 | 2026-11-01 | AWS keys can be rotated or set per home from the portal; homes pick up changes automatically. |
| 1.2.0 | 2026-11-02 | "Buddi-and-I" and "Only-Buddy" modes; voice control in the web chat ("Hey Buddy") with spoken replies; the agent code ships compiled. |
| 1.2.1 | 2026-11-02 | Keeps the tool server running between messages (faster replies); logs a TIMING line per message. |
| 1.3.0 | 2026-11-03 | Per-person Buddy Memory and Buddy Preference switches; care-home mode (high-risk actions always ask first; actions reported to the care dashboard). **This is the version in the repository.** |

"First delivered" is the delivery time of the matching build file. The full wording of each change is in
`buddy_home/CHANGELOG.md`.
