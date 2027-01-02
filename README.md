<p align="right">
  <strong>English</strong> | <a href="./README.zh-cn.md">简体中文</a>
</p>

# newtype OS

**Research, write, edit and verify claims against your own files.**

Created by [huangyihe](https://x.com/huangyihe).

<p>
  <a href="https://github.com/newtype-01/newtype-os/releases/download/workstation-latest/newtype-workstation-mac-arm64.dmg"><strong>Download newtype Workstation</strong></a>
  ·
  <a href="#newtype-cli"><strong>Install newtype CLI</strong></a>
  ·
  <a href="#opencode-plugin"><strong>Use the open-source plugin</strong></a>
</p>

<p>
  <a href="https://www.npmjs.com/package/@newtype-os/cli"><img src="https://img.shields.io/npm/v/@newtype-os/cli?label=%40newtype-os%2Fcli" alt="@newtype-os/cli version" /></a>
  <a href="https://www.npmjs.com/package/@newtype-os/plugin"><img src="https://img.shields.io/npm/v/@newtype-os/plugin?label=%40newtype-os%2Fplugin" alt="@newtype-os/plugin version" /></a>
  <img src="https://img.shields.io/badge/plugin-maintenance%20mode-6b7280" alt="Plugin maintenance mode" />
</p>

[![newtype Workstation — AI content team](./assets/social-preview.png)](https://os.newtype.pro/)

> **Which version should I use?**
>
> - **Apple Silicon Mac:** choose **newtype Workstation** for the complete native workspace.
> - **Windows, Linux, Intel Mac, or terminal-first workflows:** choose **newtype CLI**.
> - **Existing OpenCode users:** use the open-source **`@newtype-os/plugin`** compatibility edition.

> **Repository scope:** This repository contains the open-source `@newtype-os/plugin` code and hosts official newtype Workstation release binaries. The source code for newtype Workstation and the integrated CLI is not included here.

## What is newtype OS?

newtype OS helps you research, draft and check your work against your own files. For a year in review, ask Chief to find two articles where your opinion seems to have changed. Open the cited passages, compare them in context, then decide whether to draft the story.

In Workstation 0.3.67 and standalone newtype CLI 0.2.2, Chief handles small requests directly and breaks larger ones into tasks within your permissions and budget. Model selection favors quality while accounting for time and cost.

When research pauses, open `/runs` in the original conversation. Review usage and approve a new limit to continue, or use the available sources for an unverified draft while the task stays paused. New external research tasks start with 200,000 tokens. Reported cache reads are tracked separately. Existing tasks keep their original limits. Main chat usage may still incur charges.

## Work on a draft with Chief

- **Ask for a reading.** Type `你看看` (“Take a look”), then paste your draft. Chief explains which passages to keep and what a change might cost. Ask for just the opening if that is all you want revised.
- **Set the brief.** If you ask for a formal review and say “Keep the train ticket in the last scene,” the reviewer checks the current draft for that detail. A scene suggested by Chief remains optional. Chief explains significant editorial disagreements.
- **Choose a version.** In the original conversation, type `我最终决定用这一版。` on the first line and paste the full final text below it. A unique match closes the task without changing files or publishing. Open `/runs` to check the chosen version separately or correct a match.
- **Decide what carries over.** Creative learning is off by default. In the standalone CLI, type or paste `/memory` by itself in an empty prompt and press Enter. Select **创作学习** (Creative learning), check the project and choose **确认开启** (Confirm). You can also review pending preferences and past decisions here. Turning learning off keeps your records. For command help, type `/memory creative help`. Once you opt in, approve each suggested preference in `/memory review` before it can guide future drafts. Choose a scope for this project, this genre or your own work across projects.

## Choose your version

| Product | Best for | Development status | Source in this repository |
| --- | --- | --- | --- |
| **newtype Workstation** | Apple Silicon Mac users who want a native content workspace | Active development | No |
| **newtype CLI** | Cross-platform and terminal-first users | Active development | No |
| **OpenCode plugin** | Existing OpenCode users | Maintenance mode | Yes |

Ask Chief about tasks and the Wiki in Workstation’s AI chat or the standalone CLI. Install the standalone CLI to use the `nt` command from a system shell or another AI tool.

## Install

### newtype Workstation

Workstation combines a native Markdown editor, a floating AI chat with Chief and a reader for newtype articles and notes. Open cited articles and notes in the reader alongside your conversation.

[**Download newtype Workstation 0.3.67 for Apple Silicon**](https://github.com/newtype-01/newtype-os/releases/download/workstation-latest/newtype-workstation-mac-arm64.dmg)

This preview requires Apple Silicon (M1 or later) and macOS 13 or later.

Version 0.3.67 (Build 82, 2027-01-02) bundles newtype CLI 0.2.3-workstation.1.

- **Set up a project.** Enter `/init` in the AI panel. Preview a local guide or ask your selected model to analyze excerpts from representative files. Check the passages behind each numbered finding. Confirm to save the guide in `AGENTS.md` alongside your existing instructions. Workstation stores the supporting quotes and paths separately in `.newtype/project-analysis/`.
- **Choose a method.** Leave `auto` on or select `think`, `research` or `write`. Type `/` for common actions and keep typing to find more commands.
- **Explore the project Wiki.** Use `/wiki` to search locally, read tables and follow links between pages. Review changes before updating the Wiki.

Write locally without signing in. Members can sign in and choose `newtype-thinking` from the Methods menu to apply Huang Yihe’s thinking frameworks.

Chief searches the newtype member library only when you explicitly ask. Workstation sends short search terms to newtype.pro and passes the results to your selected model without prompting for each search.

In Workstation, /memory shows saved and pending entries in a read-only view. In the standalone CLI, use /me to create or connect a personal profile (本命纸). The main model receives the current core summary for the selected folder and its subfolders. Review suggested preferences with /memory review. Use /me update to submit a proposal without modifying the master profile.

> This build is ad-hoc signed and has not been notarized by Apple. macOS may require you to choose **Open Anyway** in **System Settings → Privacy & Security** after the first launch attempt. Download it only from this GitHub repository and verify the published SHA-256.

DMG · 71,472,631 bytes · SHA-256 `14a3792f1c1fc3f3a680eb98fd9e651d1bada7f8ee191e15a188b22744db87bd`

Save your work and quit the old app. Open the DMG, drag `newtype Workstation` into Applications and choose Replace if prompted. Automatic updates are disabled in this preview. Workstation needs no separate CLI installation.

[View Workstation release history](https://github.com/newtype-01/newtype-os/releases?q=workstation-v)

### newtype CLI

Install or upgrade the standalone CLI, then run `nt` or `newtype` from your project directory.

```bash
npm install -g @newtype-os/cli@0.2.2
nt --version
nt
```

Starting with the standalone CLI 0.2.0, each interactive launch checks for updates. Even a patch requires your approval. The dialog shows both versions and the release notes. Choose **立即更新** (Update now), **稍后提醒** (Remind me on the next launch, the default) or **跳过此版本** (Skip this version). Restart the CLI after installing. Workstation updates separately.

Global configuration lives in `~/.config/newtype/` and project data in `.newtype/`. Installing the standalone CLI leaves the copy bundled with Workstation unchanged.

### OpenCode plugin

If you already use [OpenCode](https://github.com/anomalyco/opencode):

```bash
cd ~/.config/opencode
bun add @newtype-os/plugin
```

Add the plugin to `~/.config/opencode/opencode.json`:

```json
{
  "plugin": ["newtype-profile"]
}
```

The plugin uses OpenCode's `~/.config/opencode/` and `.opencode/` namespaces.

See the [plugin guide](./docs/plugin-guide.md) for configuration and development details. Read the [maintenance policy](./MAINTENANCE.md) before proposing substantial plugin features.

## Try CLI 0.2.2

1. **Trace a claim.** With an existing Wiki, try `/wiki search research`. Select a result to see five lines on either side, then open the full text. Ctrl+G returns to the cited line. Esc goes back one level. Start a new Wiki with `/wiki setup`.
2. **Review any migration.** If two legacy navigation files are detected, preview the upgrade, keep the existing layout, or learn more. Reopen the preview with `/wiki migrate`. Changes require confirmation. Inspect batches with `/wiki history`.
3. **Define the deliverable.** Ask Chief to find two quotes, explain the disagreement and wait before drafting. Inspect progress with `/runs`, pause with `/pause` and review controlled edits with `/doc history`. The `/agents` switcher appears only for multiple visible primary agents. Per-agent model setup is optional.

## Use newtype OS from another AI tool

Run these in the project directory. The first two commands return local data as JSON. The last previews the bundled Skill installation for Codex. Remove `--dry-run` to install it, or use `--agent claude-code` for Claude Code.

```bash
nt commands --json
nt wiki search "research" --json
nt init --project . --agent codex --dry-run
```

If Codex is not detected, check for an existing `.agents/` or `.codex/` directory in your project. For a user-wide installation, preview `nt init --global --agent codex --dry-run`.

The Skill explains source verification, task tracking, errors and approvals for writes. Customized files are skipped by default. Review differences before using `--force` to back up and replace them. Restart the host tool after installation.

## Maintenance and contributions

`@newtype-os/plugin` is in **maintenance mode**. We welcome focused compatibility, security, documentation, and critical bug fixes. New product development is concentrated in newtype Workstation and newtype CLI.

Before opening a pull request, read:

- [Maintenance policy](./MAINTENANCE.md)
- [Contributing guide](./CONTRIBUTING.md)

## Project history

newtype OS began as a fork of [oh-my-opencode, now oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent), and evolved through extensive customization for content-production workflows. It later expanded into an integrated CLI and a native Workstation. The fork relationship and upstream attribution are intentionally preserved as part of the project's open-source lineage.

## Links

- **Website:** [os.newtype.pro](https://os.newtype.pro/)
- **Workstation releases:** [GitHub Releases](https://github.com/newtype-01/newtype-os/releases?q=workstation-v)
- **YouTube:** [youtube.com/@huanyihe777](https://www.youtube.com/@huanyihe777)
- **X:** [x.com/huangyihe](https://x.com/huangyihe)
- **Substack:** [newtype.pro](https://newtype.pro/)

## License

Based on [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) and distributed under the [SUL-1.0 License](./LICENSE.md).
