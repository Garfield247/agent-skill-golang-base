# pkg/ 基础层分层架构标准与 *x 工具包规范 (pkg Architecture & Utils)

## 1. pkg/ 一级收紧与二级按需嵌套

```text
pkg/                                           # 全局公共基础设施与契约底座
├── enums/                                     # 【一级收紧：领域枚举】(二级单层分文件，package enums)
├── schema/                                    # 【一级收紧：通用契约模型】(paging.go 分页实体, filter.go 过滤模型)
├── errorx/                                    # 【一级收紧：统一错误】(codes.go 强类型 BusinessError 与状态码字典)
├── xhttp/                                     # 【一级收紧：HTTP 响应门面】(response.go 统一信封 BaseResponse 与白名单脱敏)
├── ctxdata/                                   # 【一级收紧：上下文层】(私有 Context Key 与类型安全 Getter/Setter)
├── util/                                      # 【一级收紧：工具箱】(强制二级嵌套独立包，统一 *x 风格)
│   ├── slicex/                                #     切片扩展：Chunk, Unique, Diff, SafeSubSlice
│   ├── mapx/                                  #     字典扩展：KeyBy, GroupBy, Keys
│   ├── stringx/                               #     字符串扩展：SafeTruncate(UTF-8), MaskPhone
│   ├── timex/                                 #     时间扩展：StartOfDay, EndOfDay, 常量
│   └── convx/                                 #     类型转换：SafeParseInt
├── storage/                                   # 【一级收紧：存储连接池】(xdb, xredis)
└── middleware/                                # 【一级收紧：中间件】(jwt, trace, recovery)
```

> **命名决策黄金法则**：
> 1. **采用 `pkg/schema` 坚决弃用 `pkg/types`**：在微服务架构（如 go-zero）中，代码生成器生成的 HTTP/RPC DTO 默认位于 `internal/types`。若基础层命名为 `pkg/types`，在业务 Logic 中引入时将引发严重的**包名遮蔽与丑陋别名（Alias Hell）**；使用 `schema`（或跨服务消息流使用 `protocol`）能够实现职责泾渭分明且绝不冲突。
> 2. **采用 `*x` 风格的核心价值**：短促精炼、杜绝 `maputil` 挤压拼接、彻底规避与 Go 1.21+ 官方标准库 `slices`、`maps`、`strings`、`time` 产生命名遮蔽（Shadowing）。

---

## 2. 核心切片与字典工具标杆实现

### 2.1 `pkg/util/slicex` (分块防大 SQL)
```go
package slicex

func Chunk[T any](items []T, size int) [][]T {
    if size <= 0 || len(items) == 0 {
        return nil
    }
    chunks := make([][]T, 0, (len(items)+size-1)/size)
    for i := 0; i < len(items); i += size {
        end := i + size
        if end > len(items) {
            end = len(items)
        }
        chunks = append(chunks, items[i:end])
    }
    return chunks
}
```

### 2.2 `pkg/util/mapx` (切片转字典索引)
```go
package mapx

func KeyBy[K comparable, T any](items []T, keyFn func(T) K) map[K]T {
    res := make(map[K]T, len(items))
    for _, item := range items {
        res[keyFn(item)] = item
    }
    return res
}
```

### 2.3 `pkg/util/stringx` (多字节与 Emoji 安全截断)
- ❌ **直接按字节切片 `str[:30]`**：中文或 Emoji 码点会被从中间粗暴切断，产生乱码（）并导致 MySQL utf8mb4 插入异常；
- ❌ **直接切片 `[]rune(str)[:30]`**：字符串长度不足 30 时触发 `panic: runtime error: slice bounds out of range`！
- ✅ **标杆生产级实现**：
```go
package stringx

// SafeTruncate 安全截断多字节 UTF-8 与 Emoji 字符串，防越界 Panic、防乱码残缺
func SafeTruncate(s string, maxRunes int, suffix string) string {
    if maxRunes <= 0 {
        return ""
    }
    runes := []rune(s)
    if len(runes) <= maxRunes {
        return s
    }
    return string(runes[:maxRunes]) + suffix
}
```

