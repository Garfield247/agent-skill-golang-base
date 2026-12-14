# 有界并发协同、资源生命周期与错误包装规范 (Concurrency & Errors)

## 1. Goroutine 防崩、有界并发与同步原语红线

1. **🚨 子协程未捕获 Panic 直接杀进程铁律**：
   - 在 Go 运行时中，主协程的 `recover()` **完全无法拦截任何子 Goroutine 的 Panic**——任意野生协程发生未捕获 Panic 会直接导致整个服务进程崩溃退出！
   - 所有异步 Goroutine 必须经统一 `GoSafe` 包装（或在首行挂载 `defer-recover` 打印完整 `debug.Stack()`）：
```go
func GoSafe(fn func()) {
	go func() {
		defer func() {
			if r := recover(); r != nil {
				log.Printf("[PANIC RECOVERED] err=%v\nstack=%s", r, debug.Stack())
			}
		}()
		fn()
	}()
}
```
2. **有界并发协同（`errgroup` + `SetLimit`）**：
   - 批量并发调用下游 RPC/DB 时，严禁对未知长度切片无限制 `go func()`（瞬时暴涨数万协程打崩连接池与内存）；
   - 统一使用 `golang.org/x/sync/errgroup`，配合 **`g.SetLimit(N)`** 控制并发度，且闭包内子函数同样需防 Panic：
```go
g, gCtx := errgroup.WithContext(ctx)
g.SetLimit(10) // 硬限最大并发度为 10
for _, id := range ids {
	id := id // 兼容 Go < 1.22 循环变量隔离
	g.Go(func() error { return fetchOne(gCtx, id) })
}
if err := g.Wait(); err != nil { return fmt.Errorf("batch fetch: %w", err) }
```
3. **Channel 所有权与 Map 并发写 Fatal 禁令**：
   - **Channel 生产者关闭原则**：仅由负责写入的生产者关闭 Channel（多生产者由 `sync.WaitGroup.Wait()` 收束协程负责关闭），**严禁消费端调用 `close(ch)`**（防向已关闭通道写入触发 Panic）；无消费方的协程退出前勿向无缓冲 Channel 阻塞写防协程永久泄漏；
   - **Map 并发裸写不可恢复**：原生 `map` 并发读写会触发运行时 `fatal error: concurrent map read and map write`（**连 `recover()` 都无法捕获**！），并发场景必须加 `sync.RWMutex`（读多写少且 Key 集合稳定可考虑 `sync.Map`）。

---

## 2. 句柄与计时器资源防泄漏铁律

- **HTTP 响应体必关且读尽**：执行 `resp, err := client.Do(req)` 时，**必须在判完 `if err != nil` 之后立即写 `defer resp.Body.Close()`**（判错前 `defer` 会触发空指针 Panic；不 `Close` 或未读完 Body 会导致底层 TCP 连接无法归还连接池复用，`TIME_WAIT` / `CLOSE_WAIT` 耗尽文件描述符）；
- **Ticker 显式停止**：函数内创建的 `ticker := time.NewTicker(d)` 必须紧跟 `defer ticker.Stop()`，严禁在循环内高频调用 `time.After(d)`（在计时器触发前底层对象无法被 GC 回收）。

---

## 3. 零 `_` 吞错、错误因果链与 Context 生命周期

1. **零空白标识符吞错（受 `check_go_swallow.sh` 刚性拦截）**：
   - 严禁使用 `_ :=` 或 `_, _ =` 静默丢弃 `error` 或重要返回值；确属无需消费的返回值必须在行尾显式标注 `// NOTE: 忽略原因...`；
   - 跨函数向上返回错误必须用 `fmt.Errorf("action [id=%d]: %w", id, err)` 包装上下文；错误断言强制用 **`errors.Is(err, target)` / `errors.As(err, &bizErr)`**，严禁用 `err == sql.ErrNoRows` 直接判等（无法穿透 `%w` 包装链）。
2. **Context 传递与异步脱钩防断流**：
   - `ctx context.Context` 始终作为函数**首参数**显式透传，严禁存入业务 Struct 字段长期持有；派生 `WithTimeout` / `WithCancel` 必须紧跟 `defer cancel()`；
   - **🚨 异步后台任务防连带取消陷阱**：在 HTTP/RPC 请求返回前启动异步旁路协程（如异步发通知、写审计日志）时，**严禁直接把上游请求的 `ctx` 传给后台协程**（主请求一结束返回，框架会立即 `cancel` 该 `ctx`，导致后台协程的 DB/HTTP 操作瞬间报 `context canceled` 失败！）——Go 1.21+ 必须使用 **`bgCtx := context.WithoutCancel(ctx)`**（保留 TraceID 等上下文值，同时剥离父级取消信号），并根据需要套一层独立的 `context.WithTimeout(bgCtx, 5*time.Second)`。
