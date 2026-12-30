# Public Skills

[update-mac-apps](skills/update-mac-apps/SKILL.md) 让 Codex 批量更新 Mac 上通过 GitHub 发布的开源应用。

## 单独安装 update-mac-apps

把下面这句话发给 Codex，安装后重启 Codex。

```
请用 $skill-installer 安装 https://github.com/Rakers1024/public-skills/tree/main/skills/update-mac-apps
```

## 首次使用

依次发给 Codex。把「应用名」换成你想跳过的应用，没有就省略第 2 步。

1. `$update-mac-apps 扫描这台 Mac 上的开源应用，把确认的官方仓库写入清单并列给我看。`
2. `$update-mac-apps 给「应用名」加上“不更新”的备注。`
3. `$update-mac-apps 更新清单里所有未暂停的应用。`

## 后续使用

平时直接说 `$update-mac-apps 更新清单里的应用。` 之前暂停的应用会继续跳过。

- 装了新应用时说 `$update-mac-apps 重新扫描并补全清单，保留原有备注。`
- 想恢复更新时说 `$update-mac-apps 恢复「应用名」的更新。`

[MIT + NO CLAUDE 许可](LICENSE)
