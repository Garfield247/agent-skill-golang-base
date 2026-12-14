# 时间时区防坑、零值安全枚举与柔性长整型规范 (Time, Enums & FlexID)

## 1. 时间格式化与时区三大防坑铁律 (`pkg/util/timex`)

1. **🚨 严禁裸调 `time.Parse` 解析本地业务时间**：
   - 标准库 `time.Parse(time.DateTime, "2026-12-14 00:30:00")` **默认按 UTC 时区解析**，在东八区（CST）比较或存库时会静默产生 **8 小时偏移**！
   - 凡解析不带时区偏移后缀的时间字符串，**强制使用 `time.ParseInLocation(layout, str, loc)`**（默认传 `time.Local` 或显式 `Asia/Shanghai` `Location`）；带时区传输统一用 `time.RFC3339`。
2. **禁止散落魔法格式串**：优先使用 Go 1.20+ 内置 `time.DateTime`（`"2006-01-02 15:04:05"`）、`time.DateOnly`、`time.TimeOnly`；紧凑格式（如 `"20060102"`、`"200601"` 分表后缀）统一收敛至 `timex` 常量。
3. **自然日边界与数据库纪元零值哨兵判定**：
   - 当 MySQL 列声明为 `NOT NULL DEFAULT '1970-01-01 00:00:00'` 时，受 UTC/CST 时区转换影响读出年份可能落在 `1970-01-01` 或 `< 1970`（`'0000-00-00'`），绝不可仅凭 `t.IsZero()` 判空：
```go
package timex

func StartOfDay(t time.Time) time.Time {
	y, m, d := t.Date()
	return time.Date(y, m, d, 0, 0, 0, 0, t.Location())
}

func EndOfDay(t time.Time) time.Time {
	y, m, d := t.Date()
	return time.Date(y, m, d, 23, 59, 59, 0, t.Location())
}

// IsUnsetDBTime 判断数据库非空时间列是否处于未赋值零值或 1970-01-01 纪元哨兵态
func IsUnsetDBTime(t time.Time) bool {
	if t.IsZero() { return true }
	y, m, d := t.Date()
	return y < 1970 || (y == 1970 && m == time.January && d == 1)
}
```

---

## 2. `iota` 枚举零值安全两分法则 (`pkg/enums/`)

Go 结构体未显式赋值时整数字段默认为 `0`。为兼顾布尔直觉与状态机防腐，严格实行**两分法则**（严禁在业务代码中写 `status == 2` 魔法数字）：

| 枚举类型 | 适用场景 | 零值与取值规约 | 防御动机 |
| :--- | :--- | :--- | :--- |
| **二元布尔/启停开关** | `IsDeleted`, `SwitchEnabled` | **`0`（否/关/停用）与 `1`（是/开/启用）** | 对齐 Go 结构体默认零值安全（新建未赋值时默认未删除、未开启） |
| **多元枚举/状态机** | `OrderStatus`, `RoleType`, `MsgType` | **`0` 强制预留为 `Unknown`**；有效业务值**从 `1` 开始递增** | **防零值击穿**：阻止入参漏传或结构体漏赋值的 `0` 误落入首个有效业务态 |
| **复合权限位掩码** | `Permission`, `FeatureFlag` | `1 << iota`（`1, 2, 4, 8...`） | 支持按位或 `|` 组合与 `perm&PermWrite != 0` 原子校验 |

```go
package enums

type TaskStatus uint8

const (
	TaskStatusUnknown   TaskStatus = iota // 0: 预留未初始化哨兵，严禁绑定真实业务态
	TaskStatusPending                     // 1: 待执行
	TaskStatusRunning                     // 2: 执行中
	TaskStatusCompleted                   // 3: 已完成
)

func (s TaskStatus) IsTerminal() bool { return s == TaskStatusCompleted } // 高内聚业务谓词
```
> 若枚举需同时跨越 JSON、MySQL 与 `go-redis` Hash 传输，按微服务枚举七件套补齐 `MarshalJSON/UnmarshalJSON`、`Value/Scan` 与 `MarshalBinary/UnmarshalBinary`。

---

## 3. 64 位长整型跨端柔性序列化 (`pkg/schema/flex_id.go`)

前端 JavaScript `Number` 最大安全整数仅为 $2^{53}-1$（`9007199254740991`），64 位雪花 ID 直接输出 JSON 数字必被截断低位。
- 纯输出或严格字符串契约字段：使用标准标签 `` `json:"id,string"` ``；
- 入参兼容数字（`123`）、字符串（`"123"`）、空串（`""`）与 `null` 的柔性类型：使用 `FlexUint64`：
```go
type FlexUint64 uint64

func (f FlexUint64) MarshalJSON() ([]byte, error) {
	return []byte(`"` + strconv.FormatUint(uint64(f), 10) + `"`), nil
}
func (f *FlexUint64) UnmarshalJSON(b []byte) error {
	s := strings.Trim(string(b), `" `)
	if s == "" || s == "null" { *f = 0; return nil }
	v, err := strconv.ParseUint(s, 10, 64)
	if err != nil { return err }
	*f = FlexUint64(v)
	return nil
}
```
