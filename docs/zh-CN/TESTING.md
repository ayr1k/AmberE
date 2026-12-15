# 1.8.3 验证

[PR #52](https://github.com/ayr1k/amber-launcher/pull/52) 在同一台 Windows 电脑上使用三套已安装 Fabric 实例的文件，验证了启动准备耗时。启动测试 JVM 的中位耗时分别为：1.20.1 从 2.59 秒降至 0.80 秒，1.21.4 从 2.66 秒降至 0.72 秒，26.3 从 3.26 秒降至 0.88 秒。计时截至 Java 进程创建，进入 Minecraft 主菜单的耗时另计。

回归检查覆盖文件缺失、同大小文件损坏、取消启动和外部实例库。[发行页](https://github.com/ayr1k/AmberE/releases/tag/v1.8.3-windows-linux)附有正式安装包的受保护验收记录。

# 1.8.2 验证

[PR #50](https://github.com/ayr1k/amber-launcher/pull/50) 在 Windows 验证了真实文件锁解除后的写入恢复，并用回归测试覆盖持续写入失败时的启动状态与原配置保留。该测试使用隔离实例数据与测试子进程。[发行页](https://github.com/ayr1k/AmberE/releases/tag/v1.8.2-windows-linux)链接到正式安装包的受保护验收。

# 测试

[English](../TESTING.md)

参见 [版本验证说明](../../prototype/RELEASE-ACCEPTANCE.md)。在此仓库运行 `pnpm test`、`pnpm build`、`pnpm test:sites`、`pnpm release:check` 及 `pnpm desktop:smoke`。微软流程只作为共用核心的模拟回归存在，AmberE 产品不暴露微软登录。第三方真实服务需分别验收。

## 1.8.1 发布验证

同一批受保护构建中的两版启动器通过了 Windows x64 和 Ubuntu 24.04 x64 原生验收。AMBER 服务不可用时，无需用户填写 Key，即可在 CurseForge 搜索、下载、校验并安装 NeoForge 1.21.1 的官方 AppleSkin 文件，重启后仍保持启用。Ubuntu 还通过首次安装、启动、系统密钥库和升级测试数据保留检查。升级夹具保留已校验的 1.7.12 程序及包元数据，重新封装以供 dpkg 安装。本次验收覆盖上述环境和流程。

[正式构建与验收记录](https://github.com/ayr1k/amber-launcher/actions/runs/47609065261)
