# Go 版本自适应矩阵、接口设计与封装规范 (Version Matrix & Encapsulation)

## 1. `go.mod` 版本自适应决策矩阵

动工前优先读取 `go.mod` 中的 `go 1.xx` 声明，在兼容宿主版本的前提下优先采用标准库原生能力（不重复造轮子）：

| 语法 / 标准库维度 | Go >= 1.22 (现代主力基线) | Go 1.21 | Go 1.18 ~ 1.20 |
| :--- | :--- | :--- | :--- |
| **循环变量闭包捕获** | 原生每次迭代独立变量实例 | **协程/闭包内强制拷贝**：`item := item` | **协程/闭包内强制拷贝**：`item := item` |
| **切片与字典通用操作** | 优先标准库 `slices.*`、`maps.*`、`cmp.Or` | 优先标准库 `slices.*`、`maps.*` | 无内置 `slices/maps`，使用 `pkg/util/slicex` |
| **异步 Context 脱钩** | 标准库 `context.WithoutCancel(ctx)` | 标准库 `context.WithoutCancel(ctx)` | 手动提取 TraceID 注入新 `context.Background()` |
| **内置极值与清空** | 内置 `min()`、`max()`、`clear()` | 内置 `min()`、`max()`、`clear()` | 手写比较分支与重新 `make` |
| **内置时间格式常量** | `time.DateTime`、`time.DateOnly` | `time.DateTime`、`time.DateOnly` | 1.20 可用；1.18/1.19 引用 `timex` 常量 |

---

## 2. 地道接口设计与编译期契约断言 (Idiomatic Interfaces)

1. **消费方定义最小接口（Accept Interfaces, Return Structs）**：
   - 严禁像 Java 一样在实现包预先为每个 Struct 造一个包含十几个方法的大 Interface（YAGNI）；
   - 接口应当由**调用方按实际依赖的 1~3 个方法按需定义**，构造函数统一返回具体结构体指针 `*MyService`（避免过早暴露抽象并方便扩展）。
2. **编译期接口实现静态断言**：
   - 当某个结构体需要显式满足接口契约（如 `sql.Scanner`、`encoding.BinaryMarshaler`、自定义 `Store`）时，在文件顶部追加零内存开销的编译期断言，防止签名漂移到运行时才暴露：
   ```go
   var _ UserReader = (*UserDAO)(nil)
   ```

---

## 3. 选项模式封装 (Functional Options Pattern)

当组件构造函数参数超过 3 个，或存在超时、连接池大小、钩子函数等可选配置时，严禁堆叠 `NewWithTimeoutAndPool(...)` 多构造函数或传裸布尔开关，统一采用选项模式并内置安全默认值：

```go
type Client struct {
	baseURL string
	timeout time.Duration
	maxConn int
}

type Option func(*Client)

func WithTimeout(d time.Duration) Option {
	return func(c *Client) {
		if d > 0 { c.timeout = d } // 防御零值或负数覆写默认安全超时
	}
}

func WithMaxConn(n int) Option {
	return func(c *Client) {
		if n > 0 { c.maxConn = n }
	}
}

func NewClient(baseURL string, opts ...Option) *Client {
	c := &Client{baseURL: baseURL, timeout: 5 * time.Second, maxConn: 100}
	for _, opt := range opts {
		if opt != nil { opt(c) }
	}
	return c
}
```

---

## 4. 配置加载与 `${VAR:default}` 环境变量安全展开 (`pkg/util/configx`)

多环境容器化部署（Local / Test / Stage / Prod 共用同一套 YAML 模板）时，配置加载器统一在 `conf.LoadFromYamlBytes` 前支持 `${ENV_VAR:default_val}` 嵌套展开：
- **禁止在代码中散落 `os.Getenv`**：所有外部环境差异收敛于 YAML 配置模板与启动期 `Config` 结构体强类型校验；
- **启动期 Fast-Fail 校验**：核心必填配置（DSN、密钥、关键下游 Endpoint）缺失时必须在 `main.go` 启动阶段直接报错退出，严禁带病启动后在运行期触发空指针崩溃。
