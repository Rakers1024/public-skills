# 本机开源项目识别流程

## 1. 从本机取证

- 扫描 /Applications、~/Applications 及其分类子目录，遇到 .app 就停止向内枚举，避免把 Helper、插件和嵌套应用当成独立产品。仅检查实际存在的应用。排除系统组件和 App Store 收据对应的安装。若用户只点名一个应用，限制在该应用。
- 用 plutil 读取 Contents/Info.plist 的 CFBundleIdentifier、CFBundleDisplayName、CFBundleName、CFBundleExecutable、CFBundleShortVersionString、CFBundleVersion 和 SUFeedURL。用 codesign -dv 查看签名团队。不要启动应用。
- 优先查 Sparkle 更新源、Electron 的 Contents/Resources/app-update.yml 里的 owner 和 repo、应用自带的项目主页和关于信息。还可用 mdls -name kMDItemWhereFroms 查看该应用或对应 DMG 或 ZIP 的下载来源。Homebrew 安装的应用可查对应 cask 的 homepage 和 url，注明包管理器来源。
- 只用必要的公开产品标识检索，不向外部提交完整安装清单、本机路径、带签名的下载链接或私人配置。二进制中的 GitHub 链接可能属于依赖，不能单独作为依据。

## 2. 交叉核实官方仓库

1. 用官网的源码链接、开发者主页或 GitHub 搜索定位候选。仓库名可能和应用名不同。核查官网与仓库是否互相指向，对照源码中 Info.plist、Tauri 或 Electron 构建配置的 Bundle ID、产品名及发布渠道。至少要有一条可靠来源线索和一条独立的产品身份依据。排除同名项目、非官方分支、镜像和仅提供下载的仓库。
2. 确认仓库公开、包含对应应用源码且有可核实的开源许可证。许可证不明、只有部分组件开源或身份冲突时列为待确认，不自动写入。
3. 核对 GitHub Releases 与官方安装说明，收录通过 DMG 或 ZIP 分发完整 macOS .app 的项目。无平台后缀的 ZIP 可依据作者说明确认用途。排除 GitHub 自动生成的 Source code (zip)、其他平台包、补丁、符号文件和仅封装 PKG 的 ZIP。仅有 PKG、商店链接或无可用应用包时列出原因，不自动加入。无需下载或决定更新渠道。已识别为暂停项时直接保留，跳过发布查询。

## 3. 合并与报告

- 分开列出应用名、当前版本、官方仓库、识别证据和处理结果。区分已收录、暂停、新发现、来源迁移、已卸载、格式不支持和待确认。只扫描时给出建议变更，不改文件。
- 用户要求加入或补全时，仅追加已确认的缺失项。明确要求刷新地址时，核实官方迁移证据（例如旧址重定向且项目身份一致）后只替换原行 URL。无法确认的迁移不要新增另一行绕过暂停。
- 写入前重读 github.txt，按规范化地址和同一产品身份核对重复项，保留手动编辑、大小写、原顺序、空行、说明行和所有暂停备注。不要自动删除已卸载或暂时失效的项目。原先删掉的仓库只有在用户主动要求重新补全时才可能重新加入。
- 写后核对差异，报告新增、更正、暂停和未写入的原因。相同输入再次补全不应产生变更。
