---
name: golang-base
description: >-
  地道 Go 1.20+ 核心开发规范技能（自适应 go.mod 版本）。当任务涉及任何 *.go 源码编写、重构、并发控制、错误处理或指针/切片操作时自动激活。
  涵盖时间格式化标准与常量定义规范、常量与 iota 枚举设计铁律 (防零值歧义、杜绝魔法值)、
  代码封装原则、pkg 一级分类收紧与二级嵌套标准、核心工具包规范 (slicex/mapx/stringx/timex)、
  Channel 所有权原则、Goroutine 泄漏防范、errgroup 并发协同、错误包装 (fmt.Errorf %w)、
  Context 生命周期传递铁律、指针使用与内存语义黄金规范 (Uber Go 接收者一致性、禁止切片/Map/接口指针、
  typed nil 陷阱防护、不可变值对象) 及切片容量预分配。
---

# 地道 Go 语言核心开发规范 (Idiomatic Go Mastery Skill)

本技能定义了编写通用 Go 语言基础库、并发组件、底层工具包及公共 `pkg/` 设施时的核心规范、内存语义红线与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **版本自适应感知先行**：
   - 动工前优先检查 `go.mod` 声明的 Go 版本；Go 1.22 以下环境启动 Goroutine 前必须显式进行循环变量拷贝（`item := item`）。
2. 🚨 **pkg/ 一级收紧与二级嵌套 `*x` 扩展命名法**：
   - `pkg/` 一级目录严格收敛为 8 大类（`enums`, `schema`, `errorx`, `xhttp`, `ctxdata`, `util`, `storage`, `middleware`）；通用契约与模型使用 `schema`（坚决规避易与微服务框架内部 DTO 命名遮蔽的 `types` 反模式）；
   - 工具箱强制采用 `*x` 风格命名（`slicex`, `mapx`, `stringx`, `timex`, `convx`），规避单词挤压拼接，彻底杜绝与标准库同名遮蔽。
3. 🚨 **iota 枚举预留首行 `0` 为 `Unknown`**：
   - 必须将枚举第 0 位声明为 `Unknown`，严禁将有效业务状态设为 `0`（防止未赋值结构体零值歧义）。
4. 🚨 **指针四大禁区与 typed nil 陷阱**：
   - 严禁对切片、字典、通道套指针（禁 `*[]T`, `*map`, `*chan`）；
   - 函数返回 `error` 接口时无错**必须显式 `return nil`**，严禁返回 typed nil 指针；
   - 结构体方法接收者保持 Uber Go 一致性，持锁结构体所有方法一律使用指针接收者。
5. 🚨 **并发安全与错误因果链包装**：
   - 严格遵循 Channel 生产者关闭原则；使用 `errgroup.WithContext` 防协程泄漏；
   - 错误传递向上返回必须使用 `fmt.Errorf("%w")` 包装，严禁丢失根因调用链。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **版本锁定**：感知 `go.mod` 对齐泛型与循环作用域；
2. **结构建模**：在 `pkg/schema/` 或领域包中确立强类型通用契约与值对象，并配置选项模式；
3. **安全编码**：纯计算沉淀至 `pkg/util/*x/`，防越界、防 UTF-8 中文截断乱码；
4. **并发与错误**：`ctx` 作为第一参数透传，`%w` 包装错误，指针接收者全量对齐；
5. **静态门禁**：运行 `go vet ./...`、`golangci-lint run` 确保零告警。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，严禁将全量子文档一次性无脑全部展开：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **版本基调与选项模式** | [01_version_matrix_and_encapsulation.md](references/01_version_matrix_and_encapsulation.md) | • Go 1.20+/1.22+ 演进基调与自适应对照表<br>• Functional Options 选项模式代码范式 |
| **pkg/ 架构与 *x 工具箱**| [02_pkg_architecture_and_x_utils.md](references/02_pkg_architecture_and_x_utils.md) | • 一级收紧二级按需嵌套目录全景图<br>• `slicex`/`mapx`/`stringx` 标杆实现代码 |
| **时间格式与 iota 枚举** | [03_time_formatting_and_iota_enums.md](references/03_time_formatting_and_iota_enums.md) | • `2006-01-02 15:04:05` 格式化常量规约<br>• `iota` 首行预留 `0` 为 `Unknown` 防零值歧义 |
| **指针使用与内存语义** | [04_pointers_and_memory_semantics.md](references/04_pointers_and_memory_semantics.md) | • 栈分配与堆逃逸分析性能箴言<br>• typed nil 陷阱剖析与 Uber 接收者一致性 |
| **并发协同与错误包装** | [05_concurrency_and_error_wrapping.md](references/05_concurrency_and_error_wrapping.md) | • Channel 所有权与 errgroup 协程防泄漏<br>• `fmt.Errorf %w` 因果链与 Context 传递规则 |
