# Dadigua 插件市场

这里收录我为 Codex 制作的插件。添加一次市场，以后就能从同一个来源查找和安装新插件。

## <img src="plugins/paper-helper/assets/logo.png" width="32" alt=""> [论文帮手](plugins/paper-helper)

读论文时，可以先用中文了解全文，再逐段精读关键章节。两个技能随插件一起安装。

| 阅读方式 | 提供什么 | 你会得到什么 |
| --- | --- | --- |
| [快速阅读](plugins/paper-helper/skills/paper-quick-read/SKILL.md) | 论文 PDF 或全文链接 | 作者背景、研究问题、方法、关键结果和结论，以及重要数据对应的图表或页码 |
| [逐段精读](plugins/paper-helper/skills/paper-reading-helper/SKILL.md) | 一段或多段原文 | 中文译文和难点解释。继续粘贴下一段时，会沿用之前的术语和符号定义 |

## 安装

先安装 [Codex CLI](https://developers.openai.com/codex/cli/) 和 Git。在终端中依次运行以下两条命令，无需手动下载仓库。

```sh
codex plugin marketplace add bigoldcat123/dadigua-plugins
codex plugin add paper-helper@dadigua-plugins
```

第一条添加市场，只需运行一次。第二条安装论文帮手。运行 `codex plugin list`，看到 `paper-helper@dadigua-plugins` 显示 `installed, enabled` 就表示安装成功。

如果提示无法识别 `plugin` 子命令，请先升级 Codex CLI。本文命令使用 Codex CLI 0.179.0 测试。

## 试读一篇论文

安装后新开一个 Codex 对话。上传 PDF，或把论文链接放在消息里，然后试试这样问。

> 用论文帮手通读这篇论文。作者想解决什么问题？和最强的基线方法相比，哪些指标有改善？请标出对应的图表，也说说哪些结果没有改善。

如果链接只能打开摘要，可以直接上传你有权使用的全文 PDF。

遇到难懂的段落时，粘贴原文并加上这句话。

> 请先翻译这段，再解释公式里的每个符号，以及这个公式和上一段的关系。

在同一对话里继续粘贴下一段即可。

## 更新与卸载

刷新市场后，重新安装论文帮手以获取新版本。

```sh
codex plugin marketplace upgrade dadigua-plugins
codex plugin add paper-helper@dadigua-plugins
```

只卸载论文帮手，保留市场。

```sh
codex plugin remove paper-helper@dadigua-plugins
```

## 仓库结构

[市场清单](.agents/plugins/marketplace.json) 列出可安装的插件。每个插件在 [plugins](plugins) 下有独立目录，包含自己的配置、技能和图标。新增插件时，在清单中登记对应目录即可。
