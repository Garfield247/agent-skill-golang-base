# 并发协同、错误包装与 Context 生命周期 (Concurrency & Errors)

## 1. 并发原语与 Channel 所有权原则

- **Channel 所有权**：谁创建 Channel，谁负责写入与关闭；消费端只读，严禁在消费端执行 `close(ch)`；
- **防 Goroutine 泄漏**：子协程内部必须监听 `ctx.Done()`，调度一组并发任务统一使用 `errgroup.WithContext(ctx)`；
- **锁拷贝禁令**：带有 `sync.Mutex` 的结构体严禁按值传参，必须以指针形式传递。

---

## 2. 错误因果链包装 (`fmt.Errorf %w`)

- 向上层传递错误并补充业务上下文时，**必须使用 `%w` 动词**保留底层因果链：
  ```go
  if err != nil {
      return fmt.Errorf("query user info failed: %w", err)
  }
  ```
- 错误类型判断必须使用 `errors.Is` 或 `errors.As`，严禁使用 `err == sql.ErrNoRows` 进行脆弱的字面值匹配。

---

## 3. Context 生命周期传递铁律

- `ctx context.Context` 必须始终作为函数**第一个参数**显式传递；
- 严禁将 Context 存入结构体内部字段；
- 派生上下文紧随 `defer cancel()`，杜绝上下文计时器泄漏。
