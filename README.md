# Public Skills

可单独安装的中文 [Agent Skills](https://agentskills.io/specification)。下文以 Codex 为例。

## [update-mac-apps](skills/update-mac-apps/SKILL.md) · 更新 Mac 应用

让 AI 对照本机已安装的应用和 GitHub Releases，解释可升级版本、适用架构与选包理由。默认只预览。支持内含完整应用的 DMG 和 ZIP，跳过 PKG、源码包、App Store 应用和系统更新。不会首次安装或卸载应用。

### 安装

准备好 macOS、Git、Codex 和 Xcode 命令行工具。Codex 需要访问本机应用信息和 GitHub。先读一遍[技能说明](skills/update-mac-apps/SKILL.md)，再在终端运行以下命令。若已有同名技能，先检查旧路径，避免重复安装。

```sh
git clone https://github.com/Rakers1024/public-skills.git "$HOME/public-skills"
mkdir -p "$HOME/.agents/skills" "$HOME/.config/update-mac-apps"
ln -s "$HOME/public-skills/skills/update-mac-apps" "$HOME/.agents/skills/update-mac-apps"
touch "$HOME/.config/update-mac-apps/github.txt"
```

在 Codex 新会话输入 `$update-mac-apps`。若没有出现，重启 Codex，检查软链接指向的目录里是否有 `SKILL.md`。

### 第一次预览

1. 在 Codex 输入 `$update-mac-apps 扫描本机开源应用，列出官方仓库和证据，先不要写入。`
2. 核对项目后输入 `$update-mac-apps 把刚才确认的项目补全到清单，保留已有备注，不更新应用。`
3. 输入 `$update-mac-apps 预览清单，列出本机版本、目标版本和选包理由。` 预览不会下载。若同时有稳定版和 Beta 等渠道，按返回的编号选择，例如「只继续预览第 2 项」。选择仅本次生效。

也可用 `open -e ~/.config/update-mac-apps/github.txt` 手动编辑。每行填写一个真实的 GitHub 仓库主页，以下地址仅示范格式。

```text
https://github.com/owner/app # 工作常用
https://github.com/owner/another # 暂停更新，保留当前版
```

暂停项连发布页也不会查询。移除暂停文字即可恢复。删行可停止管理，主动补全时可能再次收录。清单在仓库外，更新技能时会保留。

### 验包与更新

将下方的「应用名」替换为预览结果中的名称，按需分别发送。

- `$update-mac-apps 只下载并核验「应用名」的稳定版，不安装。`
- `$update-mac-apps 更新「应用名」到刚才核验的稳定版，其他应用不动。`

更新前请保存工作并退出目标应用。技能会核对校验和、Bundle ID、架构、系统要求和签名。应用仍在运行或验证失败时会跳过。替换时保留备份，复查失败尝试回滚。新旧应用均无开发者签名时，可能移除新应用根目录的隔离标记，详见[验包与安装规则](skills/update-mac-apps/SKILL.md#逐个验包和安装)。

### 更新或停用技能

运行 `git -C "$HOME/public-skills" pull --ff-only` 获取新版。若按上文安装，可运行 `unlink "$HOME/.agents/skills/update-mac-apps"` 停用技能。仓库、个人清单和已安装应用均会保留。

## 许可

本仓库采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)，属于附带使用限制的源码公开许可。第 2 条排除 Anthropic 及相关主体的授权，并保留独立用户为自身非 Anthropic 目的选择工具的自由。再分发时请保留版权声明、许可和排除条款。
