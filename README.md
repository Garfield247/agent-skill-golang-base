# agent-skill-golang-base

> 🐹 地道 Go 1.20+ 核心开发规范、Uber Go 内存与指针语义、有界并发协同、`pkg/` 三分区基础层架构与 `*x` 防坑工具箱 Agent Skill。

## 🌟 核心特性 (Features)

- **版本自适应与标准库优先**：自动识别 `go.mod` 版本，优先复用 Go 1.21+ 标准库 `slices`/`maps`/`context.WithoutCancel`，在低版本自动补齐循环变量闭包隔离；遵循消费端定义最小接口与编译期契约断言 `var _ Iface = (*Impl)(nil)`。
- **`pkg/` 三分区底座与防坑 `*x` 工具箱**：确立核心契约层、基础设施门面层与纯函数 `util/*x` 三分区单向依赖红线（禁 `pkg/types` 包名遮蔽）；内置 `jsonx`（`UseNumber()` 防 64 位雪花 ID `float64` 精度截断）、`slicex`（`Chunk`/`Unique`）、`mapx`、`stringx`（UTF-8/Emoji 码点安全截断）标杆实现。
- **时区安全与零值安全两分枚举**：强制 `time.ParseInLocation` 杜绝裸 `time.Parse` 默认 UTC 8 小时偏移，覆盖 DB 非空纪元零值判定；统一二元开关（`0/1`）与多元状态机（`0=Unknown`，有效值 `1..N`）两分枚举法则及 `FlexUint64` 跨端长整型序列化。
- **指针边界、三态更新与内存预分配**：严防 `typed nil` 接口判空失灵、引用类型套指针与含锁结构体值拷贝；规范 PATCH/Update 可选字段指针三态语义、集合容量预分配与大切片截取 `Clone` 防底层数组驻留泄漏。
- **有界并发与零吞错因果链**：子协程强制 `GoSafe` `defer-recover` 防单协程 Panic 杀进程、`errgroup.SetLimit` 有界并发限流、Channel 生产者关闭原则、异步旁路 `context.WithoutCancel` 防连带取消及 `%w` / `errors.Is` / `errors.As` 完整错误闭环。

## 📦 安装与多 Agent 使用指南 (Installation & Multi-Agent Usage)

### 1. Google Antigravity / Gemini Code Assist
- **全局安装（推荐）**：
  ```bash
  git clone git@github.com:Garfield247/agent-skill-golang-base.git ~/.gemini/config/skills/golang-base
  ```
- **项目工作区局部引入**：
  ```bash
  mkdir -p .agents/skills
  git clone git@github.com:Garfield247/agent-skill-golang-base.git .agents/skills/golang-base
  ```

### 2. Anthropic Claude (Claude Code / Claude Projects)
- **Claude Code (CLI 终端智能体)**：
  ```bash
  mkdir -p ~/.claude/skills
  git clone git@github.com:Garfield247/agent-skill-golang-base.git ~/.claude/skills/golang-base
  ```
- **Claude Projects (Web / 桌面端)**：
  直接将仓库中的 `SKILL.md` 及 `references/` 内容添加至 Project 的 **Project Knowledge**。

### 3. Cursor / GitHub Copilot / OpenAI Codex
- **Cursor (现代 MDC 规则体系)**：
  ```bash
  mkdir -p .cursor/rules
  git clone git@github.com:Garfield247/agent-skill-golang-base.git .cursor/rules/golang-base
  ```
- **GitHub Copilot / Codex**：
  将本技能规范注入项目的 `.github/copilot-instructions.md`。

## 📄 开源协议 (License)
本项目采用 [MIT License](LICENSE) 授权。
