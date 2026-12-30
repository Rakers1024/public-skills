# Public Skills

可单独安装的中文 [Agent Skills](https://agentskills.io/specification)。下文以 Codex 为例。

## [update-mac-apps](skills/update-mac-apps/SKILL.md) · 更新 Mac 应用

让 AI 对照本机已安装的应用和 GitHub Releases，解释可升级版本、适用架构与选包理由。默认只预览。支持内含完整应用的 DMG 和 ZIP，跳过 PKG、源码包、App Store 应用和系统更新。不会首次安装或卸载应用。

### 单独安装 update-mac-apps

只需公开仓库。准备好 macOS、Codex、Xcode 命令行工具和 GitHub 网络访问权限。先阅读[技能说明](skills/update-mac-apps/SKILL.md)，以下两种方式任选一种。

**方式一 · 直接发给 Codex**

```text
请用 $skill-installer 只安装 https://github.com/Rakers1024/public-skills/tree/main/skills/update-mac-apps ，保留已有配置，不扫描或更新应用。
```

**方式二 · 在终端用 Git 单独安装**

以下命令只检出这个技能和仓库顶层文件。若已安装同名技能，请先检查已有路径，避免重复安装。

```sh
(
  set -e
  dest="$HOME/.agents/skills/update-mac-apps"
  if [ -e "$dest" ] || [ -L "$dest" ]; then
    echo "已存在 $dest，停止安装。"
    exit 1
  fi
  repo="$HOME/.local/share/update-mac-apps"
  mkdir -p "$HOME/.agents/skills" "$HOME/.local/share"
  git clone --filter=blob:none --sparse https://github.com/Rakers1024/public-skills.git "$repo"
  git -C "$repo" sparse-checkout set skills/update-mac-apps
  ln -s "$repo/skills/update-mac-apps" "$dest"
)
```

重启 Codex，在新会话输入 `$update-mac-apps 查看清单`。首次使用没有清单时会按空清单处理。可按下面的步骤让 Codex 补全，或在终端创建文件后手动填写。

```sh
mkdir -p "$HOME/.config/update-mac-apps"
touch "$HOME/.config/update-mac-apps/github.txt"
```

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

- 通过 Codex 安装时，请让 Codex 检查安装位置，再按需更新或移除该技能。
- 通过上面的 Git 命令安装时，运行 `git -C "$HOME/.local/share/update-mac-apps" pull --ff-only` 获取新版。运行 `unlink "$HOME/.agents/skills/update-mac-apps"` 停用，个人清单和应用均会保留。

## 许可

本仓库采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)，属于附带使用限制的源码公开许可。第 2 条排除 Anthropic 及相关主体的授权，并保留独立用户为自身非 Anthropic 目的选择工具的自由。再分发时请保留版权声明、许可和排除条款。
