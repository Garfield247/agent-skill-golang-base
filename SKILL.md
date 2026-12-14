---
name: golang-base
description: >-
  地道 Go 1.20+ 核心开发规范技能（自适应 go.mod 版本）。当任务涉及任何 *.go 源码编写、重构、并发控制、错误处理或指针/切片操作时自动激活。
  涵盖版本与标准库 slices/maps 优先感知、pkg 三分区架构与 *x 工具箱 (slicex/mapx/stringx/jsonx/timex)、
  零值安全两分枚举 (二元 0/1 与多元 0=Unknown) 及 ParseInLocation 时区防坑、
  指针四大禁区、typed nil 防护与可选更新三态指针、容量预分配与防子切片内存驻留、
  子协程 GoSafe 防崩、errgroup.SetLimit 有界并发、Channel 所有权及零 _ 吞错 %w 因果链。
---

# 地道 Go 语言核心开发与基础层架构规范 (Idiomatic Go Mastery Skill)

本技能定义编写通用 Go 业务代码、高并发组件及公共 `pkg/` 基础设施时的内存语义、并发安全红线与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **版本自适应与标准库优先阶梯**：
   - 动工前读取 `go.mod` 锁定 Go 版本：Go 1.21+ 优先复用标准库 `slices`/`maps` 与 `context.WithoutCancel`；Go 1.22 以下在循环内启动 Goroutine **必须显式拷贝循环变量**（`item := item` 或函数传参）。
2. 🚨 **`pkg/` 三分区收紧、单向纯净依赖与 `*x` 工具箱命名**：
   - `pkg/` 严禁反向依赖 `internal/` 或 `app/` 业务层；按**核心契约层**（`enums`, `schema`, `errorx`, `xhttp`, `ctxdata`, `middleware`）、**基础设施门面层**（`dao`, `client`, `mq`, `storage`）与**纯函数工具层**（`util/*x`）正交收紧；
   - 通用实体强制用 `pkg/schema`（**严禁命名为 `pkg/types`、`pkg/common` 垃圾桶**）；扩展工具统一用 `*x` 命名（`slicex`, `mapx`, `stringx`, `jsonx`, `timex`）防遮蔽标准库；`any` JSON 反序列化强制走开启 `UseNumber()` 的 `jsonx` 防 64 位雪花 ID 截断。
3. 🚨 **零值安全两分枚举与 `ParseInLocation` 时区铁律**：
   - **二元开关**用 `0/1`（`0` 否/停用，`1` 是/启用）；**多元枚举/状态机**首行 `0` 强制预留 `Unknown`，有效值从 `1` 开始递增；
   - 解析无时区偏移的时间字符串**严禁裸调 `time.Parse`（默认 UTC 偏移 8 小时）**，强制使用 `time.ParseInLocation(..., loc)`。
4. 🚨 **指针四大禁区、`typed nil` 防护与预分配**：
   - 严禁对内置引用类型套指针（禁 `*[]T`, `*map`, `*chan`）及对 `time.Time` 套非空语义指针；返回 `error` 接口无错时**必须显式 `return nil`**（严禁返回具名 `typed nil` 指针）；持锁结构体所有方法统一用指针接收者；已知规模集合强制 `make` 容量预分配。
5. 🚨 **子协程 `recover` 防崩、有界并发与零 `_` 吞错因果链**：
   - 任何新启子协程首行必须挂载 `defer-recover`（未捕获子协程 Panic 会直接杀死整个进程）；批量并发强制用 `errgroup.WithContext` + `g.SetLimit(N)` 限流；严禁 `_` 静默吞错（受钩子拦截），跨层错误强制 `fmt.Errorf("%w")` 包装并用 `errors.Is/As` 判定。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **锁版本与查存量**：核对 `go.mod` 版本，优先复用标准库与仓内 `pkg/util/*x` 既有函数；
2. **建契约与小接口**：在 `pkg/schema/` 与 `pkg/enums/` 定义强类型模型，在消费方定义最小接口并附编译期断言 `var _ Iface = (*Impl)(nil)`；
3. **控内存与防越界**：落实切片预分配、UTF-8 多字节安全截断、Update 可选字段三态指针与 `jsonx.Unmarshal` 精度保护；
4. **保并发与跑静态门禁**：落实 `GoSafe`、Channel 生产者关闭、`defer resp.Body.Close()` / `ticker.Stop()`，执行 `go vet ./...` 与 `go test -race ./...` 获取零告警铁证。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据当前编码触及的语言特性，**按需查阅 `references/` 下对应的专项规约**，禁止一次性全量加载：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **版本基调、接口与配置封装** | [01_version_matrix_and_encapsulation.md](references/01_version_matrix_and_encapsulation.md) | • Go 1.20~1.23+ 自适应对照表与标准库优先准则<br>• 消费方小接口、编译期断言、Options 模式与 `${VAR:default}` 配置展开 |
| **`pkg/` 三分区与 `*x` 工具箱** | [02_pkg_architecture_and_x_utils.md](references/02_pkg_architecture_and_x_utils.md) | • `pkg/` 三分区目录拓扑与单向依赖红线<br>• `slicex`/`mapx`/`stringx` 及 `jsonx`（`UseNumber` 防雪花截断）标杆实现 |
| **时间时区防坑与枚举法则** | [03_time_formatting_and_iota_enums.md](references/03_time_formatting_and_iota_enums.md) | • `ParseInLocation` 时区防偏移、自然日起止与 DB 纪元零值判定<br>• 二元 `0/1` vs 多元 `0=Unknown` 枚举法则、位掩码与 `FlexUint64` |
| **指针、内存语义与预分配** | [04_pointers_and_memory_semantics.md](references/04_pointers_and_memory_semantics.md) | • 指针四大禁区、`typed nil` 陷阱、接收者一致性与 Update 三态指针<br>• 切片/Map 容量预分配、`strings.Builder` 与大数组子切片防驻留泄漏 |
| **有界并发、资源与错误包装** | [05_concurrency_and_error_wrapping.md](references/05_concurrency_and_error_wrapping.md) | • 子协程 `GoSafe`、`errgroup.SetLimit`、Channel 所有权与防 Map 并发崩溃<br>• 句柄/Ticker 关闭、零 `_` 吞错 `%w` 包装与 `context.WithoutCancel` |
