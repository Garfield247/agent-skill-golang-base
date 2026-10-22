# Go 版本自适应矩阵与封装设计原则 (Version Matrix & Encapsulation)

## 1. go.mod 版本自适应决策表

进入工程后优先读取 `go.mod` 声明的 Go 版本：

| 语法 / 特性维度 | 推荐现代基调 (Go >= 1.22) | 历史版本自适应兼容 (Go 1.18 ~ 1.21) | 早期版本兼容 (Go < 1.18) |
| :--- | :--- | :--- | :--- |
| **空接口类型** | 统一采用 `any` | 统一采用 `any` | 降级为 `interface{}` |
| **泛型与类型约束** | 完整支持泛型与 `comparable` | 完整支持泛型 | 严禁使用泛型，改用接口或具体类型 |
| **循环变量作用域** | 原生每个迭代产生独立实例，可直接在 Goroutine 引用 | **强制显式局部变量拷贝**：`item := item` 避免竞态覆盖 | **强制显式局部变量拷贝**：`item := item` |
| **整型 Range 语法** | 支持 `for i := range 10` | 必须使用传统 `for i := 0; i < 10; i++` | 必须使用传统循环形式 |
| **内置时间格式常量** | 原生 `time.DateTime`, `time.DateOnly` (1.20+) | 1.18/1.19 无内置，必须从项目自定义常量引入 | 必须从项目自定义常量引入 |

---

## 2. 选项模式 (Functional Options Pattern)

当构造函数参数超过 3 个或包含可选扩展配置时，强制使用选项模式，确保向前兼容零破坏：

```go
type Server struct {
    addr string
    port int
    timeout time.Duration
}

type Option func(*Server)

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}

func WithTimeout(d time.Duration) Option {
    return func(s *Server) { s.timeout = d }
}

func NewServer(addr string, opts ...Option) *Server {
    s := &Server{addr: addr, port: 8080, timeout: 30 * time.Second}
    for _, opt := range opts {
        opt(s)
    }
    return s
}
```
