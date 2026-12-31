<p align="center">
  <img src="Assets/AppIcon.svg" width="200" alt="SkillDeck App Icon" />
</p>

<h1 align="center">SkillDeck</h1>

<p align="center">
  <em>macOS 桌面端 AI 代码代理技能管理工具</em>
</p>

<p align="center">
  <a href="https://github.com/crossoverJie/SkillDeck/actions/workflows/ci.yml"><img src="https://github.com/crossoverJie/SkillDeck/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/crossoverJie/SkillDeck/releases/latest"><img src="https://img.shields.io/github/v/release/crossoverJie/SkillDeck?include_prereleases" alt="Release" /></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-blue" alt="macOS" />
  <img src="https://img.shields.io/badge/Swift-5.9%2B-orange" alt="Swift" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License" />
</p>

<p align="center">
  <a href="README.md">English</a> | 中文
</p>

---

**SkillDeck** 是首个用于管理多个 AI 代码代理技能的桌面 GUI 工具，支持 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)、[Codex](https://github.com/openai/codex)、[Gemini CLI](https://github.com/google-gemini/gemini-cli)、[Copilot CLI](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line)、[OpenCode](https://opencode.ai)、[Antigravity](https://antigravity.google)、[Cursor](https://cursor.com)、[Kiro](https://kiro.dev)、[CodeBuddy](https://www.codebuddy.ai)、[OpenClaw](https://openclaw.ai)、[Trae](https://www.trae.ai) 和 [Qoder](https://qoder.ai)。告别手动编辑文件、管理符号链接和手工解析 YAML。

## 截图

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/imagesdashboard.png" alt="仪表盘概览" width="800" />
  <img src="https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/imagesregistry.png" alt="技能市场" width="800" />
</p>

## 功能特性

- **多代理支持** — Claude Code、Codex、Copilot CLI、OpenCode、Pi、Cursor、Kiro、CodeBuddy、Trae、Qoder、QClaw、WorkBuddy、Gemini CLI、Antigravity、OpenClaw、Rovo CLI
- **技能市场浏览** — 浏览 [skills.sh](https://skills.sh) 排行榜，并针对 OpenClaw 浏览 ClawHub 市场，支持搜索、排序和筛选
- **统一仪表盘** — 所有技能集中在一个 macOS 原生三栏视图中
- **技能使用统计** — 统计每个技能在 Codex、Claude Code 和 Copilot CLI 中的调用次数，并支持按使用量排序，快速找出并清理长期不用的技能
- **灵活导入** — 支持从 GitHub 安装或从本地文件夹导入，并自动创建符号链接、更新锁文件
- **更新检测** — 检测远程更改，一键拉取更新
- **SKILL.md 编辑器** — 分栏式表单 + Markdown 编辑器，支持实时预览
- **代理分配** — 通过符号链接管理，切换技能安装到指定代理
- **全局禁用 / 启用** — 一个开关即可让全部 16 个 Agent 同时看不到某个技能（把 `SKILL.md` 重命名为 `.SKILL.md.disabled`），保留已有分配便于快速 A/B 对比，重新启用后自动恢复。v1 限制：仅支持 `~/.agents/skills/<id>` 内的规范全局技能（外部软链目标、Agent 目录内技能、存在真实副本的技能会被拒绝并给出替代方案）；隐藏标记是内容的唯一副本，切勿删除；禁用期间请勿运行 `npx skills update`。详见 [docs/FEATURES.md](docs/FEATURES.md#global-disable--enable--v1-limitations)。
- **应用设置** — 支持全局字体设置和代理网络配置（HTTPS / SOCKS5、Keychain 凭证、绕过列表）
- **国际化** — 完整支持英文和简体中文界面，可在应用内切换语言
- **中文翻译** — 界面语言设为中文时，技能文档段落自动翻译为中文（需要 macOS 26+）
- **自动刷新** — 文件系统监控，即时响应 CLI 端的变更

- **内置 `skilldeck` 技能** — 通过自然语言在任何 AI 代理中管理技能。无需离开终端即可安装、更新、删除技能，或将技能分配给指定代理。详见 [`skills/skilldeck/SKILL.md`](skills/skilldeck/SKILL.md)。

> 完整功能列表和路线图请参阅 [docs/FEATURES.md](docs/FEATURES.md)。

## 安装

### 下载安装（推荐）

从 [GitHub Releases](https://github.com/crossoverJie/SkillDeck/releases) 下载最新的通用二进制包：

1. 下载 `SkillDeck-vX.Y.Z-universal.zip`
2. 解压并将 `SkillDeck.app` 移动到 `/Applications/`
3. 首次启动时，macOS 会阻止未签名的应用。请执行以下命令：
   ```bash
   xattr -cr /Applications/SkillDeck.app
   ```
   或者：右键点击 → 打开 → 在弹出对话框中点击"打开"

### Homebrew

```bash
brew tap crossoverJie/skilldeck && brew install --cask skilldeck
```

### 从源码构建

需要 macOS 14.0+（Sonoma）、Xcode 15.0+、Swift 5.9+。

```bash
git clone https://github.com/crossoverJie/SkillDeck.git
cd SkillDeck
swift run SkillDeck

# 或在 Xcode 中打开
open Package.swift    # 然后按 Cmd+R
```

运行测试：

```bash
swift test
```

## 支持的代理

| 代理 | 技能目录 | 检测方式 | 技能读取优先级 |
|------|---------|---------|---------------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `~/.claude/skills/` | `claude` 二进制文件 + `~/.claude/` 目录 | 仅自身目录 |
| [Codex](https://github.com/openai/codex) | `~/.codex/skills/` | `codex` 二进制文件 | 自身 → `~/.agents/skills/`（共享全局） |
| [Copilot CLI](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line) | `~/.copilot/skills/` | `gh` 二进制文件 | 自身 → `~/.claude/skills/` |
| [OpenCode](https://opencode.ai) | `~/.config/opencode/skills/` | `opencode` 二进制文件 | 自身 → `~/.claude/skills/` → `~/.agents/skills/` |
| [Pi](https://pi.dev) | `~/.pi/agent/skills/` | `pi` 二进制文件 | 自身 → `~/.agents/skills/`（Agent Skills 共享位置） |
| [Cursor](https://cursor.com) | `~/.cursor/skills/` | `cursor` 二进制文件 | 自身 → `~/.claude/skills/` |
| [Kiro](https://kiro.dev) | `~/.kiro/skills/` | `kiro` 二进制文件 | 仅自身目录 |
| [CodeBuddy](https://www.codebuddy.ai) | `~/.codebuddy/skills/` | `codebuddy` 二进制文件 | 仅自身目录 |
| [Trae](https://www.trae.ai) | `~/.trae/skills/` | `trae` 二进制文件 | 仅自身目录 |
| [Qoder](https://qoder.ai) | `~/.qoder/skills/` | `qoder` 二进制文件 | 自身 → `~/.agents/skills/`（历史兼容） |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | `~/.gemini/skills/` | `gemini` 二进制文件 + `~/.gemini/` 目录 | 仅自身目录 |
| [Antigravity](https://antigravity.google) | `~/.gemini/antigravity/skills/` | `antigravity` 二进制文件 | 仅自身目录 |
| [OpenClaw](https://openclaw.ai) | `~/.openclaw/skills/` | `openclaw` 二进制文件 | 仅自身目录 |
| [Rovo CLI](https://community.atlassian.com/forums/discussion/3315222/introducing-rovo-cli-beta) | `~/.rovo/skills/` | `rovo` 二进制文件 | 仅自身目录 |

## 架构

基于 `@Observable`（macOS 14+）的 MVVM 架构。文件系统即数据库 — 技能以包含 `SKILL.md` 文件的目录形式存在。服务层使用 Swift `actor` 确保线程安全的文件系统访问。

```
Views → ViewModels (@Observable) → SkillManager → Services (actor)
```

详细的架构指南、设计决策和开发环境配置请参阅 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。

## 贡献

1. Fork 本仓库
2. 创建功能分支（`git checkout -b feat/my-feature`）
3. 运行测试（`swift test`）
4. 提交 Pull Request

环境配置和编码规范请参阅 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。

## 许可证

[MIT](LICENSE)
