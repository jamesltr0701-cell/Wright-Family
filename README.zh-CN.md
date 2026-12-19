# Wright Family

<p align="center"><img src="docs/assets/wright-family-hero-banner.png" alt="Wright Family — seven filmmaking skills" width="100%"></p>

[English](README.md)

> 一支为 AI 电影制作而组建的剧组。**你来导演。**

旅客把钥匙递回柜台。前台看见 **407**，手里的毛巾还在叠。旅客发现她认得这个号码。观众该在哪一刻看见它？

同一个决定会影响台词、机位、袖口、钥匙牌朝向和剪辑点。你可以从其中任何一处开始。每个工具都能单独安装。

## 七个部门，一场戏

| 工具 | 职责 | 这一场怎么用 | 安装目录 |
|---|---|---|---|
| **[Playwright](https://github.com/jamesltr0701-cell/Playwright/blob/main/README.zh-CN.md)** | 编剧 | 写一场退房戏。前台看清号码，手上还在叠毛巾。让旅客察觉，别用对白解释。 | [`$playwright`](https://github.com/jamesltr0701-cell/Playwright/tree/main/skill/playwright) |
| **[Castwright](https://github.com/jamesltr0701-cell/Castwright/blob/main/README.zh-CN.md)** | 选角、服化与人物卡 | 设计夜班前台。先看到卷起的袖口，再看到脸，也要能认出是她。给我探索卡和独立肖像两条提示词，只交文字。 | [`$castwright`](https://github.com/jamesltr0701-cell/Castwright/tree/main/skill/castwright) |
| **[Scoutwright](https://github.com/jamesltr0701-cell/Scoutwright/blob/main/README.zh-CN.md)** | 场景与虚拟勘景 | 先看选中的大堂图。要看得见门口的旅客，还能拍正反打，镜子会不会提前露出号码？ | [`$scoutwright`](https://github.com/jamesltr0701-cell/Scoutwright/tree/main/skill/scoutwright) |
| **[Propwright](https://github.com/jamesltr0701-cell/Propwright/blob/main/README.zh-CN.md)** | 道具、接触与机械结构 | 旅客把写着 407 的一面递向前台。过旅客肩能读到什么？检查拇指遮挡和反打时的朝向。 | [`$propwright`](https://github.com/jamesltr0701-cell/Propwright/tree/main/skill/propwright) |
| **[Framewright](https://github.com/jamesltr0701-cell/Framewright/blob/main/README.zh-CN.md)** | 分镜与提示词编译 | 用三镜设计交钥匙。前台翻牌之前不能露出 407。先给我切点，暂不写视频提示词。 | [`$framewright`](https://github.com/jamesltr0701-cell/Framewright/tree/main/skill/framewright) |
| **[Slatewright](https://github.com/jamesltr0701-cell/Slatewright/blob/main/README.zh-CN.md)** | 制片统筹与开拍核对 | 核对第二镜获批的大堂、钥匙牌和实际挂图。缺图或者模型选错就告诉我，别提交。 | [`$production-orchestrator`](https://github.com/jamesltr0701-cell/Slatewright/tree/main/skill/production-orchestrator) |
| **[Cutwright](https://github.com/jamesltr0701-cell/Cutwright/blob/main/README.zh-CN.md)** | 审片、选段与粗剪 | 第二条钥匙牌翻早了，但前台那一眼很好。能保住吗？给我可用区间和声音能跨过去的切点。 | [`$cutwright`](https://github.com/jamesltr0701-cell/Cutwright/tree/main/skill/cutwright) |

## 先试一个工具

例如在 Codex 中安装 Castwright。它已包含 Character Board 的两种布局。

```text
$skill-installer install the skill from https://github.com/jamesltr0701-cell/Castwright/tree/main/skill/castwright
```

安装后新开对话，试试这句。

```text
$castwright 设计夜班前台。先看到卷起的袖口，再看到脸，也要能认出是她。给我探索卡和独立肖像两条提示词，只交文字。
```

## 决定留给导演

把真正选中的版本和适用范围交给下一位。选了袖口，不等于选了整张脸。要是大堂的镜面给了你更好的揭晓方式，可以改拍法，再核对受影响的镜头。涉及生成、付费或发布时单独确认。

Slatewright 沿用 `$production-orchestrator`。旧版 `$character-board` 和 `$character-board-classic` 仍可从 Castwright 单独安装。

© 2026 Tairan Li · [License](LICENSE) · [Notice](NOTICE) · 各工具使用各自仓库的许可条款。
