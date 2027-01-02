<p align="right">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

# newtype OS

**用自己的资料调研、写作、编辑和核查。**

由 [huangyihe（黄益贺）](https://x.com/huangyihe) 创作。

<p>
  <a href="https://github.com/newtype-01/newtype-os/releases/download/workstation-latest/newtype-workstation-mac-arm64.dmg"><strong>下载newtype Workstation</strong></a>
  ·
  <a href="#newtype-cli"><strong>安装newtype CLI</strong></a>
  ·
  <a href="#opencode插件"><strong>使用开源插件版</strong></a>
</p>

<p>
  <a href="https://www.npmjs.com/package/@newtype-os/cli"><img src="https://img.shields.io/npm/v/@newtype-os/cli?label=%40newtype-os%2Fcli" alt="@newtype-os/cli版本" /></a>
  <a href="https://www.npmjs.com/package/@newtype-os/plugin"><img src="https://img.shields.io/npm/v/@newtype-os/plugin?label=%40newtype-os%2Fplugin" alt="@newtype-os/plugin版本" /></a>
  <img src="https://img.shields.io/badge/plugin-maintenance%20mode-6b7280" alt="插件维护模式" />
</p>

[![newtype Workstation——AI内容团队](./assets/social-preview.png)](https://os.newtype.pro/)

> **应该选择哪个版本？**
>
> - **Apple Silicon Mac用户：**推荐使用完整的原生工作台 **newtype Workstation**。
> - **Windows、Linux、Intel Mac或终端工作流：**使用 **newtype CLI**。
> - **已经在使用OpenCode：**可以选择开源兼容版本 **`@newtype-os/plugin`**。

> **仓库范围：**本仓库包含开源的 `@newtype-os/plugin` 插件代码，同时托管newtype Workstation官方安装包。本仓库不包含newtype Workstation和整合版CLI的源代码。

## newtype OS是什么？

newtype OS帮你从自己的资料出发，完成调研、写作和核查。比如准备一篇年度回顾，你可以先让Chief找出两篇观点不同的旧文章，打开引用核对上下文，再决定要不要写成稿子。

在Workstation的0.3.67版和独立命令行版0.2.2中，默认只需要和Chief对话。简单的修改直接处理，复杂的工作按任务拆分，在授权和预算范围内调度。默认优先考虑质量，再兼顾速度和成本。

调研因预算暂停时，回到原会话打开`/runs`。你可以查看用量、确认新上限后继续，也可以在资料齐备时选择“用已有资料起草”。草稿会标明未经核验，原任务保持暂停。新建外部调研任务默认20万Token，已上报的缓存读取单独统计。旧任务保留原有上限，主会话仍可能产生费用。

## 和Chief一起看稿

- **先听判断。** 输入“你看看”，再贴上稿件。Chief会指出哪些地方值得保留、哪里可以改，说明理由。只想改第一段，就说“只顺一下开头”。
- **说清要求。** 正式交付时，如果你要求“结尾必须保留那张车票”，独立审稿者就会核对这一版的结尾。Chief自己提议增加的场景仍是建议。有重要分歧时，Chief会说明取舍。
- **选定一版。** 回到原会话，手动输入“我最终决定用这一版。”再换行贴出完整定稿。能唯一匹配时，系统会结束对应任务，不改文件、不发布。用`/runs`可以单独核查作者稿，也可以纠正关联。
- **决定哪些经验能沿用。** 创作学习默认关闭。在独立CLI的空输入框里单独输入或粘贴`/memory`，按回车打开“记忆管理”。选择第一项“创作学习 · 未开启”，核对当前项目，再选择“确认开启”。
- **审核和关闭学习。** 在“待确认的创作经验”里查看依据，逐条决定是否采用，以及适用于本项目、同体裁还是本人跨项目。只有你确认的偏好才会生效。在“创作经验历史”里可以撤回决定。关闭学习会保留已有记录。也可以输入`/memory review`审核，或输入`/memory creative help`查看命令说明。

## 选择适合你的版本

| 产品 | 适合谁 | 开发状态 | 本仓库是否包含源码 |
| --- | --- | --- | --- |
| **newtype Workstation** | 希望使用原生内容工作台的Apple Silicon Mac用户 | 积极开发 | 否 |
| **newtype CLI** | 跨平台和终端优先的用户 | 积极开发 | 否 |
| **OpenCode插件** | 已经在使用OpenCode的用户 | 维护模式 | 是 |

你可以在Workstation的AI浮窗或独立CLI中让Chief处理任务和更新Wiki。如需在系统终端或其他AI工具中调用`nt`，请安装独立CLI。

## 安装

### newtype Workstation

Workstation提供原生Mac三栏写作界面和Markdown编辑与预览。AI浮窗和阅读器可同时打开。如果Chief的回答引用了阅读器收录的文章或笔记，点击来源就能核对原文。

[**下载newtype Workstation的0.3.67版（Apple Silicon版）**](https://github.com/newtype-01/newtype-os/releases/download/workstation-latest/newtype-workstation-mac-arm64.dmg)

需要Apple Silicon（M1或更新芯片）和macOS13或更高版本。

0.3.67预览版（Build82，2027-01-02）内置newtype CLI的0.2.3-workstation.1版。

- **初始化项目。** 在AI浮窗输入`/init`，可在本地生成项目指南，也可以让所选模型分析代表性文件的节选。展开“查看依据”，按编号核对原文。确认后，Workstation将项目指南写入`AGENTS.md`，保留已有手写约定。引文和路径单独存放在`.newtype/project-analysis/`。
- **选择方法。** 保持`auto`，或选择`think`、`research`、`write`。输入`/`显示常用操作，继续输入可查找更多命令。
- **查阅项目Wiki。** 输入`/wiki`可在本地搜索、查看表格、沿链接打开相关页面。更新Wiki前先预览变更。

本地写作无需登录。点击左下角“会员登录”并通过验证后，可在AI浮窗的“方法”中选择`newtype-thinking`，用黄益贺的思考框架分析问题。

只有你明确要求查阅newtype资料时，Chief才会检索会员知识库。Workstation会把简短的主题词发给newtype.pro，检索结果交给你选择的模型处理，无需逐次确认。

在AI浮窗中输入`/memory`可查看已保存的记忆和待确认的建议，当前为只读。在独立CLI中输入`/me`创建或关联《本命纸》。绑定后，主模型会收到核心资料。用`/memory review`审核记忆提议，用`/me update`提交个人偏好提案。主档不会被自动改写。

> 这是经过临时签名、尚未通过Apple公证的版本。首次尝试启动后，可能需要进入“系统设置 → 隐私与安全性”，点击“仍要打开”。请只从本GitHub仓库下载，并核对Release中发布的SHA-256。

DMG大小为71,472,631字节，SHA-256为`14a3792f1c1fc3f3a680eb98fd9e651d1bada7f8ee191e15a188b22744db87bd`

保存文档并退出旧版。打开DMG，将`newtype Workstation`拖入“应用程序”文件夹，按提示替换。预览版已关闭自动更新，需手动安装，无需单独安装CLI。

[查看Workstation历史版本](https://github.com/newtype-01/newtype-os/releases?q=workstation-v)

### newtype CLI

在终端里安装或升级独立版，进入你的项目目录后运行`nt`或`newtype`。

```bash
npm install -g @newtype-os/cli@0.2.2
nt --version
nt
```

从独立命令行版0.2.0起，启动交互界面会自动检查更新。发现新版本时，弹窗会显示当前版本、新版本和更新内容。包括补丁在内，只有选中“立即更新”并确认后才会安装，完成后请重新启动。默认选中“稍后提醒”，按回车或Esc会在下次启动时再次提醒。选择“跳过此版本”后，更高版本发布时才会再次提醒。

配置保存在`~/.config/newtype/`，项目数据保存在`.newtype/`。安装独立CLI不会替换Workstation内置的CLI。

### OpenCode插件

如果你已经在使用 [OpenCode](https://github.com/anomalyco/opencode)：

```bash
cd ~/.config/opencode
bun add @newtype-os/plugin
```

在 `~/.config/opencode/opencode.json` 中加入：

```json
{
  "plugin": ["newtype-profile"]
}
```

插件使用OpenCode的 `~/.config/opencode/` 和 `.opencode/` 命名空间。

配置与开发说明请查看[插件指南](./docs/plugin-guide.md)。提交大型插件功能之前，请先阅读[维护政策](./MAINTENANCE.md)。

## 第一次使用CLI0.2.2

1. **先查原文。**已有Wiki时，试试`/wiki search 知识库`。从结果进入详情，查看前后各5行，再打开全文。按Ctrl+G回到引用行，按Esc逐级返回。新项目从`/wiki setup`开始。
2. **再决定是否迁移。**首次检测到旧版双导航时，可以查看升级方案、暂时保留现状或了解新版。之后可用`/wiki migrate`重新预览。确认后才会写入。用`/wiki history`查看变更批次。
3. **说清楚交付要求。**可以直接告诉Chief“先找两段原文，标出分歧，等我确认再起草”。用`/runs`查看进度，`/pause`暂停，`/doc history`查看受控编辑记录。只有多个可见主Agent时才显示`/agents`，无需逐个配置模型。

## 让其他AI调用newtype OS

在项目目录执行以下命令。前两条返回机器可读的本地结果。最后一条预览给Codex安装配套Skill的位置。确认后去掉`--dry-run`即可安装。Claude Code使用`--agent claude-code`。

```bash
nt commands --json
nt wiki search "知识库" --json
nt init --project . --agent codex --dry-run
```

如果提示未检测到Codex，请确认项目已有`.agents/`或`.codex/`目录。也可以用`nt init --global --agent codex --dry-run`预览全局安装。

Skill说明了如何核对来源、跟踪任务、检查失败和请求写入授权。已有自定义文件默认跳过。核对差异后，才考虑用`--force`备份并替换。安装后重启对应工具。

## 维护与贡献

`@newtype-os/plugin` 已进入**维护模式**。我们欢迎范围明确的兼容性、安全性、文档和关键问题修复。新的产品开发主要集中在newtype Workstation和newtype CLI。

提交Pull Request前，请先阅读以下两份说明。

- [维护政策](./MAINTENANCE.md)
- [贡献指南](./CONTRIBUTING.md)

## 项目历史

newtype OS最初基于 [oh-my-opencode（现名oh-my-openagent）](https://github.com/code-yeongyu/oh-my-openagent)，随后围绕内容生产工作流进行了长期定制，并逐步发展出整合版CLI和原生Workstation。我们有意保留Fork关系和上游署名，以记录项目的开源谱系。

## 链接

- **官网：**[os.newtype.pro](https://os.newtype.pro/)
- **Workstation版本：**[GitHub Releases](https://github.com/newtype-01/newtype-os/releases?q=workstation-v)
- **YouTube：**[youtube.com/@huanyihe777](https://www.youtube.com/@huanyihe777)
- **X：**[x.com/huangyihe](https://x.com/huangyihe)
- **Substack：**[newtype.pro](https://newtype.pro/)

## 许可证

基于 [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)，按照 [SUL-1.0 License](./LICENSE.md) 发布。
