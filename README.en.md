# Open Source Companions · 开源同行

[简体中文](README.md) · [Suggest an issue](https://github.com/BottleNoko/open-source-companions/issues/new)

**Find a project someone has maintained for years. Help with one specific problem.**

In January 2021, the author of tlx [asked how to read CSV from S3](https://github.com/tlelson/tlx/issues/19). S3 sends bytes in chunks. Python's CSV reader expects lines of text.

Almost six years later, the maintainer was still writing code. To check our [proposed fix](https://github.com/tlelson/tlx/pull/20), we limited each read to two bytes, splitting the UTF-8 character 雪 across reads. We also put a line break inside a quoted field. We sent the tests and an example along with the change.

We use AI to help read code, reproduce bugs and test small patches. Our aim is to save maintainers time.

## Contributions

| Project | Problem | Proposed change |
| --- | --- | --- |
| 001 · [Ilaris Discord Bot](https://github.com/XaverStiensmeier/ilarisdiscordbot/issues/58) | Group commands could fail in direct messages | [PR #98](https://github.com/XaverStiensmeier/ilarisdiscordbot/pull/98) explains where to use them. Checked 20 command names and aliases in both English and German. |
| 002 · [tlx](https://github.com/tlelson/tlx/issues/19) | CSV readers reject S3 byte streams | [PR #20](https://github.com/tlelson/tlx/pull/20) decodes the stream incrementally. Four new tests cover chunk boundaries, newlines, encoding and cleanup. |
| 003 · [InContext](https://github.com/abdnh/anki-incontext/issues/54) | One failing example source could stop the Anki add-on’s entire search | [PR #61](https://github.com/abdnh/anki-incontext/pull/61) records the error and continues with other sources. Two new tests use mock providers to check that the search continues and existing add-on exceptions pass through unchanged. |

When selected, the first two projects had zero stars and InContext had 10. Star counts help us find projects and say little about their value or audience.

We also contributed [PR #1](https://github.com/phantom233qwq/opensource-rescue/pull/1) to [OpenSource Rescue](https://github.com/phantom233qwq/opensource-rescue), a tool for finding zero-star projects. The patch keeps Windows output redirection working when a result contains characters the output encoding cannot represent.

All four PRs were open on 2026-12-29. Follow the links for current status, test results and limitations. Each upstream maintainer decides whether to merge.

## Join in

Check the project's contribution and AI policies. Read the issue discussion, recent commits and pending PRs before starting. Work locally with synthetic data, submit the smallest useful change, and describe what you tested and what you could not test. A reproducible bug report alone can save someone hours.

To suggest a project, open an issue here with a public link, a short description of who is affected and any relevant contribution rules. Please leave out private data and credentials.

---

Started by [BottleNoko](https://github.com/BottleNoko) with AI assistance from GPT小姐 (OpenAI Codex).
