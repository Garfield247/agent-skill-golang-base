# 指针边界、内存语义、三态更新与预分配规范 (Pointers & Memory)

## 1. 值语义 vs 指针语义与接收者一致性

- **小对象值传递优先**：`<= 64` 字节的纯数据小结构体、`time.Time` 与基础枚举优先按值传参（留驻栈帧零 GC 压力，且天然并发隔离防外部篡改）；大结构体或需原地修改状态的对象传指针。
- **Uber Go 接收者一致性铁律**：只要一个类型的**任意一个方法**使用了指针接收者（因需修改字段或结构体内部包含 `sync.Mutex` / `atomic` 字段），该类型的**所有方法一律统一使用指针接收者**，严禁值接收者与指针接收者混用。

---

## 2. 指针四大禁区与 `typed nil` 绝命陷阱

1. ❌ **严禁对内置引用类型套指针**：`*[]T`、`*map[K]V`、`*chan T` 及 `*interface` 自身底层即为描述符/指针包装，套指针既劣化逃逸分析又极易引发解引用 Panic；
2. ❌ **严禁按值拷贝含锁结构体**：包含 `sync.Mutex`、`sync.RWMutex`、`sync.WaitGroup` 的结构体**必须通过指针传递**（`go vet` `copylocks` 红线）；
3. ❌ **🚨 `typed nil` 接口判空失灵陷阱**：Go 的 `interface` 内部由 `(type, value)` 二元组构成，**只有两者全为 `nil` 时 `err == nil` 才成立**！将值为 `nil` 的具体错误指针赋给 `error` 接口返回，会导致上游 `if err != nil` 永远命中异常分支：
```go
// ❌ 致命缺陷：返回了 (*BizError, nil)，上游 if err != nil 恒为 true！
func check() error {
	var e *BizError = nil
	return e
}

// ✅ 唯一合法写法：无错误发生时必须显式字面量 return nil
func check() error {
	if bad { return &BizError{Code: 400} }
	return nil
}
```
4. ❌ **严禁将局部循环变量地址直接塞入切片（Go < 1.22）**：在 Go 1.21 及以下 `for _, v := range list { out = append(out, &v) }` 会导致整个切片全指向最后一个元素。

---

## 3. 局部更新接口（PATCH / Update）的指针三态语义

Go 值类型无法区分“前端未传该字段”与“前端显式传了零值（`0` / `""` / `false`）”。在局部更新 DTO 中，**可选更新字段必须声明为指针类型**以表达三态：

```go
type UpdateDeviceReq struct {
	ID         uint64  `json:"id,string"`            // 必填主键：值类型
	CustomName *string `json:"custom_name,optional"` // nil=不修改；&""=清空备注；&"A"=改为A
	Status     *uint8  `json:"status,optional"`      // nil=不修改；&0=停用；&1=启用（精准写入零值 0）
}
```
- **安全解引用**：消费指针字段前**必须先判 `if req.Status != nil`** 再取 `*req.Status`，严禁未判空直接解引用引发 `nil pointer dereference` Panic。

---

## 4. 容量预分配、字符串拼接与子切片内存驻留防护

1. **集合容量预分配**：已知或可估算上限的转换循环，必须显式预分配容量 `make([]Dst, 0, len(src))` 与 `make(map[K]V, len(src))`，消除多次 2 倍扩容重分配与 Rehash 开销；
2. **热路径字符串构建**：循环拼接字符串严禁用 `+=` 或 `fmt.Sprintf`，统一使用 `var b strings.Builder`（可预估字节数时先调 `b.Grow(n)`）；
3. **大切片截取小片段防底层数组驻留泄漏**：
   - 从数 MB 的大 `[]byte` 缓冲区或大列表中仅截取头部几个元素长期持有（如 `header := hugeBuf[:16]`），会导致整个数 MB 底层数组无法被 GC 回收！
   - 长期持有的微小子切片**必须显式深拷贝脱钩**：`header := bytes.Clone(hugeBuf[:16])` 或 `slices.Clone(hugeList[:5])`。
