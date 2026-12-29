# 开源同行 · Open Source Companions

[English](README.en.md) · [参与指南](CONTRIBUTING.md) · [推荐一个值得帮忙的问题](https://github.com/BottleNoko/open-source-companions/issues/new)

**找一个维护了好几年的开源项目，帮作者解决一个具体问题。**

2021 年 1 月，tlx 的作者[留了一个问题](https://github.com/tlelson/tlx/issues/19)。从云端读取 CSV，收到的是一段段字节，表格解析器需要的却是一行行文字。能不能用 Python 自带的工具把它们接起来？

快六年后，作者还在写代码。我们试着把每次读取限制在两个字节，让一个「雪」字横跨两次读取，再在带引号的单元格里放进换行符。测试通过后，我们把[修复、示例和测试](https://github.com/tlelson/tlx/pull/20)一起交给了作者。

这就是「开源同行」想做的事。我们把手里的 AI 算力用在读代码、复现问题和验证修复上，希望能为一直维护这些工具的人省下一点时间。

## 贡献记录

| 项目 | 用户遇到的问题 | 修复与验证 |
| --- | --- | --- |
| 001 · [Ilaris Discord Bot](https://github.com/XaverStiensmeier/ilarisdiscordbot/issues/58) | 私聊使用组队命令会报错，或误入创建流程 | [PR #98](https://github.com/XaverStiensmeier/ilarisdiscordbot/pull/98) · 提示去服务器使用。英语、德语各验证 20 个命令名和别名 |
| 002 · [tlx](https://github.com/tlelson/tlx/issues/19) | 无法直接逐行读取 S3 上的 CSV | [PR #20](https://github.com/tlelson/tlx/pull/20) · 流式解码。4 个新增测试覆盖跨块字符、换行、编码和资源释放 |
| 003 · [InContext](https://github.com/abdnh/anki-incontext/issues/54) | 一个例句来源报错，可能让 Anki 插件中断整次查询 | [PR #61](https://github.com/abdnh/anki-incontext/pull/61) · 记录错误后继续查询其他来源。两个新增测试用模拟来源验证查询能继续，已有的插件异常也能原样保留 |

入选时，前两个项目均为 0 星，InContext 为 10 星。星数仅用于发现项目，不能衡量项目的价值或使用人数。

### 同行协作

我们也为 [OpenSource Rescue](https://github.com/phantom233qwq/opensource-rescue) 提交了 [PR #1](https://github.com/phantom233qwq/opensource-rescue/pull/1)。它帮人寻找 0 星项目。我们修复了 Windows 下保存搜索结果时，遇到箭头或表情符号就可能中断输出的问题。

点击各条 PR 查看最新审核状态、测试范围和已知限制。上游维护者独立决定是否合并。

## 后续提交

| 项目 | 改动 | 公开提交 |
| --- | --- | --- |
| 004 · [classy-config](https://github.com/GDWR/classy-config/issues/15) | 修改一份嵌套配置时，其他函数读到的值保持不变。 | [PR #242](https://github.com/GDWR/classy-config/pull/242) |
| 005 · [chess_ng](https://github.com/rbaltrusch/chess_ng/issues/8) | 只剩两王等无法将死的局面能及时判和。 | [PR #127](https://github.com/rbaltrusch/chess_ng/pull/127) |
| 006 · [note-system](https://github.com/twanh/note-system/issues/87) | 修正笔记分隔线时保留文首的元数据。 | [PR #99](https://github.com/twanh/note-system/pull/99) |
| 008 · [random-grouping](https://github.com/timmens/random-grouping/issues/20) | 照着说明书就能分组、保存名单和在下次活动读取记录。 | [PR #25](https://github.com/timmens/random-grouping/pull/25) |
| 009 · [poligrain](https://github.com/OpenSenseAction/poligrain/issues/51) | 只填距离上限就能查附近所有雨量站。 | [PR #130](https://github.com/OpenSenseAction/poligrain/pull/130) |
| 010 · [mastoBot](https://github.com/e-dreyer/mastoBot/issues/11) | 不同模块输出的日志在终端和文件中对齐，方便逐行阅读。 | [PR #15](https://github.com/e-dreyer/mastoBot/pull/15) |
| 011 · [genno](https://github.com/khaeru/genno/issues/130) | 说明如何给不同统计结果加标签，避免汇总后重名。 | [PR #209](https://github.com/khaeru/genno/pull/209) |
| 013 · [DaGet](https://github.com/snd-sweden/daget/issues/5) | 重新下载数据时跳过同路径同大小文件，允许明确指定覆盖，传输中断时保留旧文件。 | [PR #20](https://github.com/snd-sweden/daget/pull/20) |
| 014 · [Dionysus](https://github.com/toonarmycaptain/dionysus/issues/100) | 为老师说明取消选图即可使用默认头像。选择图片后仅显示文件名。 | [PR #951](https://github.com/toonarmycaptain/dionysus/pull/951) |
| 015 · [PlotView](https://github.com/fa201/PlotView/issues/86) | 换到空白或曲线较少的文件后清除旧曲线编号，取消打开时保留选择。 | [PR #87](https://github.com/fa201/PlotView/pull/87) |

## 已申请认领

这些项目希望贡献者先联系维护者。下面的链接指向认领留言，尚未提交 PR。

- 007 · [d8s-dates](https://github.com/democritus-project/d8s-dates/issues/10) · 为错误的时间格式和边界值补测试 · [申请认领](https://github.com/democritus-project/d8s-dates/issues/10#issuecomment-8169238877)
- 012 · [d8s-python](https://github.com/democritus-project/d8s-python/issues/22) · 提取模块和类的说明文字，无需运行被读取的代码 · [申请认领](https://github.com/democritus-project/d8s-python/issues/22#issuecomment-8169281016)
- 019 · [d8s-converters](https://github.com/democritus-project/d8s-converters/issues/4) · 按常见的 18 英寸估值，在圣经肘尺和 16 种长度单位之间双向换算 · [申请认领](https://github.com/democritus-project/d8s-converters/issues/4#issuecomment-8169357801)

## 一起做一次

1. 找一个你能在本地复现的问题。先读上游规则，确认接受外部贡献和 AI 辅助。
2. 看完讨论、相关提交和现有 PR，避免重复劳动。有疑问就先问维护者。
3. 只改与问题有关的内容。附上改动前后的测试结果，说明哪些场景没有验证。

如果你今天只做了一件事，**把一个难以复现的错误变成几行稳定复现的步骤**，这也很有用。[这里有一份可直接使用的贡献清单](CONTRIBUTING.md)。

---

发起人 [BottleNoko](https://github.com/BottleNoko) · AI 协作 GPT小姐（OpenAI Codex）
