# Changelog

本文件记录了项目的所有重要变更。每个版本的变更都应在发布时记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/),
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/).

---

## [Unreleased]

### Changed

- 测试框架从 xunit v2 迁移到 xunit.v3 v3.2.2, 启用 Microsoft.Testing.Platform 支持, 移除 Microsoft.NET.Test.Sdk 依赖, 测试项目设置 OutputType=Exe
- 测试代码中 `CancellationTokenSource` 替换为 `TestContext.Current.CancellationToken`, `Task.Run` 调用添加 CancellationToken 参数
- SelfContained 发布配置从 Directory.Build.props 移至 release-publish 工作流的 `dotnet publish --self-contained true` 命令参数
- 优化 CodeQL 分析、Dependabot 自动合并等 workflow 的步骤注释和可读性

---

## [1.0.0] - 2026-07-25

### Added

- 完整的电梯模拟系统, 基于 .NET 10 和 Windows Forms, 采用 Client-Server 架构通过 TCP Socket 通信
- **服务端 (ElevatorSimulator.Server)**: 基于 Look 算法的智能电梯调度引擎, 支持 3 台电梯协同运行(-2F~33F), 空闲电梯优先分配策略(忙碌电梯预测时间 ×2 惩罚)
- **客户端 (ElevatorSimulator.Client)**: 三面板界面(欢迎/楼层等待/电梯内部), 支持外部呼叫、内部呼叫、手动开关门、电梯门 GDI+ 动画, 断线自动重连
- **共享库 (ElevatorSimulator.Share)**: 消息序列化/反序列化系统(JSON + Stream 帧协议), 日志框架(文件+UI 输出), 共享枚举和接口定义
- MVVM 架构, 严格依赖方向 View→ViewModel→Service→Model, Service 层不引用任何 UI 命名空间
- 基于 `Microsoft.Extensions.Logging` 的现代日志系统, 使用 `[LoggerMessage]` 源生成器实现零分配高性能日志
- 反射驱动的消息多态序列化, 新增消息类型无需修改序列化配置, 遵循开闭原则(OCP)
- 单实例保护(Mutex)、心跳检测(4s 间隔/12s 超时)、黑名单机制(5s)
- 可配置连接地址, 修改后 800ms 防抖自动连接, 支持本机/局域网/ZeroTier/SakuraFrp 远程连接
- 中央包管理(Central Package Management), 统一依赖版本控制
- GitHub Actions CI/CD 流水线: 自动构建、测试、覆盖率报告、CodeQL 安全扫描、Dependabot 依赖更新与自动合并、依赖审查(含增量提交快照)、Release 发布与清理工作流
- Issue/PR 模板: Bug 报告模板、功能建议模板、PR 模板(含 9 类改动类型和 4 项测试清单)
- **测试**: 208 个 xUnit + Moq 单元测试, 覆盖电梯状态机全生命周期、Look 调度算法(多场景预测/2× 惩罚)、并发安全、消息多态序列化往返、连接生命周期、ClientState 进出电梯边界条件
- MIT 许可证

[Unreleased]: https://github.com/xiting910/ElevatorSimulator/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/xiting910/ElevatorSimulator/releases/tag/v1.0.0
