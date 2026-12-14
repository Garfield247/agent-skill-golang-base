# `pkg/` 三分区基础层架构与 `*x` 工具箱规范 (pkg Architecture & Utils)

## 1. `pkg/` 三分区拓扑与单向依赖红线

> 🚨 **单向纯净依赖铁律**：`pkg/` 属于全仓可复用的基础设施与契约底座，**严禁反向 import `internal/` 或 `app/` 下的任何业务包**；严禁创建 `pkg/types`（与框架 `internal/types` 冲突引发别名地狱）及 `pkg/common`、`pkg/misc` 等职责模糊的大杂烩包。

```text
pkg/                                         # 全局共享底座（严格按三大正交职责分区）
├── [分区 A：核心契约与横切面层]
│   ├── enums/                               # 领域强类型枚举（二元 0/1 与多元 1..N 七件套）
│   ├── schema/                              # 跨服务/WS/MQ/Redis Hash 通用实体与分页模型（禁叫 types）
│   ├── errorx/                              # 强类型 BusinessError 与全局状态码常量字典
│   ├── xhttp/                               # HTTP 统一泛型信封 BaseResponse[T] 与白名单脱敏门面
│   ├── ctxdata/                             # 私有 Context Key 与多源安全萃取器 (RequestID/TenantID/UserID)
│   └── middleware/                          # 通用认证、链路追踪、防伪验签与限流中间件
├── [分区 B：基础设施边界门面层]
│   ├── dao/                                 # 数据库唯一持久化与事务门面（内部封装 query/GORM）
│   ├── client/                              # 内部 inner-api 与三方平台强类型 SDK（共享连接池与超时）
│   └── mq/ (或 storage/)                    # 消息队列连接复用/可靠投递与底层存储适配
└── [分区 C：无状态纯函数工具箱（强制二级 *x 命名，防遮蔽标准库 slices/maps/strings/time/json）]
    └── util/
        ├── slicex/                          # 标准库 slices 未覆盖的分块 Chunk、保序去重 Unique、安全截取
        ├── mapx/                            # 切片转索引字典 KeyBy、分组聚合 GroupBy
        ├── stringx/                         # UTF-8/Emoji 多字节安全截断 SafeTruncate、敏感信息掩码
        ├── jsonx/                           # 强制开启 UseNumber() 防 64 位雪花 ID float64 精度截断
        ├── timex/                           # ParseInLocation 时区安全解析、自然日起止、DB 纪元哨兵判定
        ├── redisx/                          # 环境感知具名 Key 注册中心、强类型 HashStore 与 Lua 锁
        └── configx/                         # YAML ${VAR:default} 环境变量嵌套展开器
```

---

## 2. 四大高频防坑 `*x` 工具标杆实现

### 2.1 `pkg/util/jsonx`（🚨 防 `any` 反序列化截断 64 位雪花 ID）
标准库 `encoding/json.Unmarshal` 在反序列化到 `any` / `map[string]any` 时**默认将大整数转为 `float64`（仅 53 位尾数精度）**，导致雪花 ID 低位全部归零！凡涉及动态载荷反序列化，必须统一走开启 `UseNumber()` 的 `jsonx`：
```go
package jsonx

func Unmarshal(data []byte, v any) error {
	if len(data) == 0 { return io.EOF }
	dec := json.NewDecoder(bytes.NewReader(data))
	dec.UseNumber() // 核心防线：数值保留为 json.Number，杜绝 float64 精度丢失
	return dec.Decode(v)
}
```

### 2.2 `pkg/util/slicex`（分块防大 SQL、`Unique` 保序去重与安全子切片）
Go 1.21+ 的排序与包含检查直接使用标准库 `slices.Sort` / `slices.Contains`；`slicex` 聚焦沉淀批量工程防崩原语：
```go
package slicex

// Chunk 按指定批大小切分（防 WHERE IN 超数千参数慢查或单次批量 INSERT 超 max_allowed_packet）
func Chunk[T any](items []T, size int) [][]T {
	if size <= 0 || len(items) == 0 { return nil }
	chunks := make([][]T, 0, (len(items)+size-1)/size)
	for i := 0; i < len(items); i += size {
		chunks = append(chunks, items[i:min(i+size, len(items))])
	}
	return chunks
}

// Unique 保持原切片顺序去重（预分配容量，杜绝循环内 N+1 查库前重复 ID）
func Unique[T comparable](items []T) []T {
	seen := make(map[T]struct{}, len(items))
	res := make([]T, 0, len(items))
	for _, item := range items {
		if _, ok := seen[item]; !ok {
			seen[item] = struct{}{}
			res = append(res, item)
		}
	}
	return res
}
```

### 2.3 `pkg/util/mapx`（批量回填内存索引 `KeyBy` 与分组 `GroupBy`）
```go
package mapx

func KeyBy[K comparable, T any](items []T, keyFn func(T) K) map[K]T {
	res := make(map[K]T, len(items))
	for _, item := range items { res[keyFn(item)] = item }
	return res
}

func GroupBy[K comparable, T any](items []T, keyFn func(T) K) map[K][]T {
	res := make(map[K][]T)
	for _, item := range items { k := keyFn(item); res[k] = append(res[k], item) }
	return res
}
```

### 2.4 `pkg/util/stringx`（UTF-8 中文与 Emoji 码点安全截断）
- ❌ 严禁直接按字节切 `s[:30]`（劈裂中文/4字节 Emoji 导致乱码与 MySQL `1366 Incorrect string value` 报错）；
- ❌ 严禁裸切 `[]rune(s)[:30]`（长度不足 30 时直接 `slice bounds out of range` Panic）：
```go
package stringx

func SafeTruncate(s string, maxRunes int, suffix string) string {
	if maxRunes <= 0 { return "" }
	runes := []rune(s)
	if len(runes) <= maxRunes { return s }
	return string(runes[:maxRunes]) + suffix
}
```
