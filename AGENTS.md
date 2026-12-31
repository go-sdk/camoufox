# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 修改原则

- 这是个人 Camoufox 远程 SDK，公共 API 集中在根包 `camoufox`，保持 API 简洁、协议明确和向后兼容。
- 仅支持 `linux/amd64` 和 `linux/arm64`，不维护其他平台的兼容分支；检查与编译需指定目标 Linux 平台。
- 相邻 SDK 和浏览器镜像属于独立仓库。
- 复用 `core/errx` 和 `core/codec/json`，不引入无明确收益的依赖、helper 或兼容层。
- 集合依赖保持 `golang-set/v2`，排除引入 MongoDB 驱动的 `v2.9.0`，不跨主版本替换源码；更新时重新检查依赖图。
- 默认值、Client、New 和 Options 集中在 `client.go`，会话和快照按职责分文件；页面操作使用原生 Playwright API。
- 遵循 `qbot` 等相邻 SDK 的代码布局；函数声明和调用参数列表保持一行，复杂结构体字面量按层级展开，选项闭包展开书写。
- 哨兵错误集中对齐声明；注释只说明设计、业务含义和关键约束，不逐条复述错误名称。
- 注释和维护文档使用简体中文，错误文本使用英文。使用流程、配置和支持边界由 [README](README.md) 统一定义。

## 生命周期与快照

- `New` 不执行外部操作；`Connect` 只使用预先安装的驱动，不自动下载安装。
- 固定 Go 包与本地驱动版本；远程 Playwright 主、次版本需一致。
- 只使用 Firefox Connect，完整传递 ws/wss 地址和代理子路径。
- 代理属于上下文配置，由远程浏览器连接；不改变浏览器启动阶段的指纹。
- 关闭只清理本客户端资源，不隐式保存快照、不自动重放业务操作。
- 快照必须保留原始 JSON；恢复使用 `SetStorageState`，避免上游 Go 类型丢失 IndexedDB。
- 快照采用受限临时文件和同目录替换；恢复失败不静默降级，创建失败清理已取得资源。
- 不将端点凭证、认证 Header、代理密码、快照正文或上游原始错误写入日志、错误或文档示例。
- 状态锁内不执行远程调用；注意创建、重连、关闭和上下文事件之间的资源归属。
- 驱动的独立进程查询与释放统一通过 `clientDriver` 的私有方法同步，不在进程锁内执行远程清理或等待子进程退出。

## 验证边界

- 确认可离线执行后，按目标 Linux 平台用 `golangci-lint run --timeout 5m --build-tags integration` 和 `go build -mod=readonly ./...` 检查。测试源码仅编译可用 `go test -c -tags=integration -o /dev/null ./tests`。`make fmt` 覆盖根目录和 `tests/`，局部修改仅格式化改动文件。
- `make lint` 和 `make test` 都先执行 `go mod tidy`。仅在获准整理依赖时使用，运行测试还须明确授权。
- `make test` 只运行普通单元测试，不需要浏览器。浏览器集成测试同时要求 `integration` 构建标签和 `CAMOUFOX_INTEGRATION_TESTS=1`，通过 `make test-compose` 编排执行。
- 普通单元测试与根包源码放在一起，浏览器集成测试、Dockerfile 和 Compose 放在 `tests/`；集成测试只通过 SDK 及原生 Playwright 的公开 API 操作。
- Compose 测试只使用隔离容器和路由拦截的测试页面，不访问真实网站、不挂载已有快照、不发布宿主机端口；临时桌面密码只在容器内生成。
- 未经明确授权，不运行任何测试、目标程序、示例、驱动、浏览器、容器或真实网站操作。
- 不将 lint 或编译成功表述为真实连接、登录恢复或故障恢复已通过。
