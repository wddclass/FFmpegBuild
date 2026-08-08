# FFmpegBuild 2.4.0-embyhub.1 发布证据

本目录记录基于上游 `2.4.0 / 87a5655979b9d6fa9f4b8db69e0a7e8df9075639`
完整重建的发布证据。实际二进制继续位于 `Sources/*.xcframework`，SwiftPM 保持
`binaryTarget(path:)` 布局。

## 构建合同

- 从 clean checkout 执行 `./build.sh clean` 与 `./build.sh dynamic`；
- iOS device：arm64；iOS Simulator：arm64 + x86_64；
- 9 个 XCFramework、18 个 iOS framework bundle、27 个 Mach-O architecture slice；
- 所有 iOS plist `MinimumOSVersion=17.0`；
- 所有 iOS slice：`minos=17.0`、`sdk=26.5`、`tool LD 1267.0`；
- 不使用 `package` 模式、plist-only 修改或 `vtool` 后处理。

## 哈希算法

`XCFRAMEWORK_TREE_SHA256.txt` 使用规范目录清单计算：按相对路径字典序遍历；普通文件记录
`file<TAB>mode<TAB>path<TAB>file-sha256`，符号链接记录
`link<TAB>path<TAB>target`；所有记录以 LF 结尾，再对完整 UTF-8 清单计算 SHA-256。
该算法忽略文件时间戳，但覆盖文件内容、执行权限、路径和符号链接目标。

`PROVENANCE.json` 记录构建命令、材料 revision、环境、构建日志哈希与验证合同；
`SBOM.spdx.json` 记录实际聚合组件与许可证。完整构建日志作为 GitHub Release asset 发布，
不写入仓库历史。
