# 时间格式化规范与 iota 枚举设计铁律 (Time Formatting & iota Enum)

## 1. 时间基准与格式化常量化

Go 语言时间格式化基于基准时间 `2006-01-02 15:04:05 MST`：
- **完整标准时间**：优先内置 `time.DateTime`（Go 1.20+）；
- **纯日期**：`time.DateOnly`；
- **网络传输协议**：`time.RFC3339`；
- **禁止硬编码占位符**：严禁在代码中写散装字符串或 Java/C# 占位符（如 `%Y-%m-%d`、`yyyy-MM-dd`），自定义格式统一在 `timex/constants.go` 维护。

---

## 2. iota 枚举设计工程铁律

### 🚨 铁律：必须预留首行 `0` 值为 `Unknown` (防零值歧义)
Go 语言结构体未显式赋值时，所有整数字段默认均为零值 `0`。如果将某个有效状态（如 Active）设为 `0`，未赋值结构体会被静默误识别为有效状态引发严重事故：

```go
// ✅ 正确：首行显式定义 Unknown 占用 0 值
type AccountStatus uint8

const (
    AccountStatusUnknown  AccountStatus = iota // 0 (预留未初始化状态)
    AccountStatusActive                        // 1
    AccountStatusDisabled                      // 2
)

// 复合权限开关使用位掩码位移
type Permission uint32

const (
    PermRead   Permission = 1 << iota // 1 << 0 = 1
    PermWrite                         // 1 << 1 = 2
    PermDelete                        // 1 << 2 = 4
)
```
