# SHANHAI macOS 构建交接

总档案与产品约束： [Android 主仓库 HANDOFF.md](https://github.com/caper62985/shanhai-build/blob/main/HANDOFF.md)

- 仓库：`caper62985/shanhai-mac`，main 分支。
- 目标：单一 Universal 2 DMG，Intel x86_64 + Apple Silicon arm64。
- 最低系统：macOS 13。
- workflow：`.github/workflows/shanhai-macos-universal.yaml`。
- 已知 Run 3 失败：https://github.com/caper62985/shanhai-mac/actions/runs/52228844918
- 失败根因：Flutter 3.50.3 不识别 `--no-codesign`。
- 已提交修复：`ba3167b942595bc3ba425765828ba90f877d2949`，删除该参数。必须查询修复提交后的最新 Actions Run，不可假设成功。
- 预期产物：`Shanhai-macOS-Universal-2026.12.28.dmg`。
- 验收：DMG 存在；App 及相关 Mach-O 检查 Intel + ARM64；最低系统版本不高于 13.0。不能只交单架构包。
- 共享定制来源：Android 主仓库 `overlay/`。
- Tailscale 保留。不要为了构建通过而删功能。
- 每次工作前先读主仓库 HANDOFF，再查本仓库最新 commit / run / job / artifact。结束前更新本文件和主档案。
- 绝不将 CI 编译成功描述为实机通过；用户 Mac 实测结果单独记录。
