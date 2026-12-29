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

Each link shows the latest review status, test results and limitations. Upstream maintainers decide whether to merge.

## More pull requests

| Project | Proposed change | Pull request |
| --- | --- | --- |
| 004 · [classy-config](https://github.com/GDWR/classy-config/issues/15) | Isolate nested configuration values between lookups | [PR #242](https://github.com/GDWR/classy-config/pull/242) |
| 005 · [chess_ng](https://github.com/rbaltrusch/chess_ng/issues/8) | Detect insufficient material before search and after captures | [PR #127](https://github.com/rbaltrusch/chess_ng/pull/127) |
| 006 · [note-system](https://github.com/twanh/note-system/issues/87) | Keep YAML frontmatter delimiters out of separator fixes | [PR #99](https://github.com/twanh/note-system/pull/99) |
| 008 · [random-grouping](https://github.com/timmens/random-grouping/issues/20) | Document create_matching with runnable CSV examples | [PR #25](https://github.com/timmens/random-grouping/pull/25) |
| 009 · [poligrain](https://github.com/OpenSenseAction/poligrain/issues/51) | Default n_closest to the number of candidate points | [PR #130](https://github.com/OpenSenseAction/poligrain/pull/130) |
| 010 · [mastoBot](https://github.com/e-dreyer/mastoBot/issues/11) | Align the combined module and function in log messages | [PR #15](https://github.com/e-dreyer/mastoBot/pull/15) |
| 011 · [genno](https://github.com/khaeru/genno/issues/130) | Document how distinct tags prevent collisions between reduced keys | [PR #209](https://github.com/khaeru/genno/pull/209) |
| 013 · [DaGet](https://github.com/snd-sweden/daget/issues/5) | Reuse matching downloads without overwriting unrelated files | [PR #20](https://github.com/snd-sweden/daget/pull/20) |
| 014 · [Dionysus](https://github.com/toonarmycaptain/dionysus/issues/100) | Explain how to use the default avatar when choosing a PNG | [PR #951](https://github.com/toonarmycaptain/dionysus/pull/951) |
| 015 · [PlotView](https://github.com/fa201/PlotView/issues/86) | Clear stale curve IDs when loading another session | [PR #87](https://github.com/fa201/PlotView/pull/87) |

## Assignment requests

These projects ask contributors to request assignment first. The links below lead to issue comments.

- 007 · [d8s-dates](https://github.com/democritus-project/d8s-dates/issues/10) · Test invalid time inputs · [Assignment request](https://github.com/democritus-project/d8s-dates/issues/10#issuecomment-8169238877)
- 012 · [d8s-python](https://github.com/democritus-project/d8s-python/issues/22) · Read class and module docstrings without running source code · [Assignment request](https://github.com/democritus-project/d8s-python/issues/22#issuecomment-8169281016)
- 019 · [d8s-converters](https://github.com/democritus-project/d8s-converters/issues/4) · Convert biblical cubits to other distance units · [Assignment request](https://github.com/democritus-project/d8s-converters/issues/4#issuecomment-8169357801)

## Join in

Check the project's contribution and AI policies. Read the issue discussion, recent commits and pending PRs before starting. Work locally with synthetic data, submit the smallest useful change, and describe what you tested and what you could not test. A reproducible bug report alone can save someone hours.

To suggest a project, open an issue here with a public link, a short description of who is affected and any relevant contribution rules. Please leave out private data and credentials.

---

Started by [BottleNoko](https://github.com/BottleNoko) with AI assistance from GPT小姐 (OpenAI Codex).
