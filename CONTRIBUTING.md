# 参与贡献

欢迎修正文档、改善错误提示、补充可复现的故障案例和实现小范围改进。先阅读 [README](README.md)、[兼容性边界](docs/compatibility.md)和相关代码；添加能力见[开发指南](docs/development.md)。使用过程中遇到问题见 [SUPPORT](SUPPORT.md)，安全漏洞走[私密报告](SECURITY.md)。

## 第一次贡献

1. 搜索现有 issue/PR，避免重复工作。可以从文档错误、命令示例和明确的缺陷开始，不必等待某个标签。
2. Fork 仓库并创建主题分支。开发需要 Go 1.26+，具体以 `go.mod` 为准；Python 3 用于 skill 校验与打包。
3. 用最小改动解决明确问题，补充适当验证，提交 PR。较大的功能、公开 CLI、认证、平台支持或架构改动，先通过 issue 说明场景、预期行为与替代方案。

## 定位改动

- 进程入口在 `cmd/shellpier/main.go`。命令分发与帮助见 `internal/cli/cli.go`，公开参数同步检查 `internal/cli/schema.go`、补全和[命令手册](docs/commands.md)。
- 修改共享权限时，可从 `internal/cli/root_share_test.go` 查看目录模式用例。检查允许的文件操作和应被拒绝的命令，PR 中说明默认权限是否改变。
- 入门流程有[简体中文](README.md)、[繁體中文](README.zh-TW.md)、[English](README.en.md)、[日本語](README.ja.md)和[Русский](README.ru.md)五个版本。`README.zh-CN.md` 保留为旧链接入口。发行包收录所有 `README*.md`，本地链接应指向包内文件。

## 按改动选择验证

| 改动 | 最小验证 |
|---|---|
| 文档、社区模板 | `python3 scripts/validate_docs.py`，检查格式、命令与实际 `--help` 是否一致 |
| Agent skill | `python3 scripts/validate_skills.py`，确认 Agent 能发现和使用 skill |
| Go 逻辑 | `gofmt` 修改文件，`go vet ./...`、受影响包的 `go test`，构建 `go build ./cmd/shellpier`；逻辑/安全修复补有意义的回归测试 |
| 并发、连接、取消、TTL | 受影响包运行 `go test -race`，按需 `go test -count=10`；覆盖活动和等待连接 |
| 平台代码 | 对应 OS 的实际 smoke test；无法实测时在 PR 中注明 |
| Legacy PowerShell | parser 与 `legacy/tests/core-contract.ps1`、`legacy/tests/bitvise-contract.ps1`；涉及服务、任务或防火墙时还须对应 Windows 验收 |
| 安装/打包/CI | 校验相关脚本、产物与实际工作流结果 |

CI 会执行更广的检查。PR 列出你实际运行的命令和结果，说明失败、未执行检查和平台缺口。

## 提交与评审

提交按独立主题拆分，标题直接描述变化；可以使用 `fix:`、`feat:`、`docs:`，不强制。提交前检查 `git diff --cached`，不要包含凭据、登录态、访问票据、真实用户标识、内部协作文档或无关改动。

PR 应说明具体问题、修改后行为、验证和兼容性影响。默认使用中文交流；代码注释和 docstring 使用英文。文档示例使用占位地址，公开日志先脱敏。

当前由 [Boulea7](https://github.com/Boulea7)维护、评审和发布。

贡献按仓库 [MIT 许可](LICENSE)分发。涉及依赖更新时核对[第三方声明](THIRD_PARTY_NOTICES.md)。参与讨论与评审须遵守[社区行为准则](CODE_OF_CONDUCT.md)。
