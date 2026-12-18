# Python 装饰器、描述符与元类

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [19 Python 后端开发](../../CATALOG.md#unit-19) · 第 02 课

> **学习目标**　分别判断函数包装、属性访问和类创建发生在哪一步。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · 装饰器深度](#s02)
- [03 · 描述符协议](#s03)
- [04 · `__new__` vs `__init__`](#s04)
- [05 · 元类](#s05)
- [06 · MRO 与多继承](#s06)
- [07 · 关键魔术方法速查](#s07)
- [08 · `dataclasses` 与 `attrs`](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Python 对象模型与内存管理](Day01-Python语言内核.md)、[Python 迭代器、生成器与协程](Day03-迭代器生成器与协程.md)、[Python 线程、进程与 asyncio](Day04-并发编程.md)、[Python 设计模式与异步任务](Day10-设计模式与系统设计.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    ROOT["Python OOP 体系"]
    ROOT --> DEC["装饰器<br/>闭包 + 高阶函数"]
    ROOT --> DESC["描述符协议<br/>__get__ / __set__ / __delete__"]
    ROOT --> META["元类<br/>type() / metaclass"]
    ROOT --> MRO["MRO<br/>C3 线性化"]
    ROOT --> MAGIC["魔术方法<br/>__str__ / __eq__ / __call__ ..."]
    ROOT --> ABC_NODE["ABC<br/>抽象基类"]

    DEC --> DEC1["无参 / 带参 / 类装饰器"]
    DEC --> DEC2["内置装饰器<br/>property / staticmethod / classmethod"]
    DESC --> DESC1["数据描述符 vs 非数据描述符"]
    DESC --> DESC2["属性查找链"]
    META --> META1["type(name, bases, ns)"]
    META --> META2["__init_subclass__"]
    MRO --> MRO1["C3 算法 / super()"]
    MRO --> MRO2["菱形继承 / Mixin"]

    style ROOT fill:#1a1a2e,stroke:#e94560,color:#fff
    style DEC fill:#16213e,stroke:#0f3460,color:#fff
    style DESC fill:#16213e,stroke:#0f3460,color:#fff
    style META fill:#16213e,stroke:#0f3460,color:#fff
    style MRO fill:#16213e,stroke:#0f3460,color:#fff
    style MAGIC fill:#16213e,stroke:#0f3460,color:#fff
    style ABC_NODE fill:#16213e,stroke:#0f3460,color:#fff
```

---

<a id="s02"></a>

## 02 · 装饰器深度

### 装饰器本质：闭包 + 高阶函数

`@decorator` 只是语法糖，等价于 `func = decorator(func)`。核心前置知识——**闭包**：

```python
def outer(x):
    def inner(y):
        return x + y   # x 被闭包捕获，outer 返回后仍存活
    return inner

add5 = outer(5)
print(add5(3))  # 8
print(add5.__closure__[0].cell_contents)  # 5
```

### 无参装饰器：经典两层结构

```python
import functools

def log(func):
    @functools.wraps(func)           # 保留 __name__, __doc__, __module__
    def wrapper(*args, **kwargs):
        print(f"[LOG] 调用 {func.__name__}，参数: {args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"[LOG] {func.__name__} 返回: {result}")
        return result
    return wrapper

@log
def add(a, b):
    """两数相加"""
    return a + b

print(add.__name__)  # "add" —— @functools.wraps 的功劳
```

### 带参装饰器：三层嵌套

```python
def retry(max_retries=3, exceptions=(Exception,)):
    """带参装饰器：最外层接收参数，中间层接收函数，最内层是 wrapper"""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exc = None
            for attempt in range(1, max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    last_exc = e
                    print(f"[RETRY] {func.__name__} 第 {attempt} 次失败: {e}")
            raise last_exc
        return wrapper
    return decorator

@retry(max_retries=5, exceptions=(ConnectionError,))
def fetch_data(url): ...
# @retry(...) 先调用 retry(...) → decorator，再 decorator(fetch_data) → wrapper
```

### `functools.wraps` 的必要性

| 属性 | 说明 |
|------|------|
| `__name__` | 函数名（不加 wraps 会变成 "wrapper"） |
| `__doc__` | 文档字符串 |
| `__module__` | 所在模块 |
| `__qualname__` | 限定名（含类名前缀） |
| `__wrapped__` | 指向原始函数的引用 |

### 类装饰器与装饰器堆叠

```python
class CountCalls:
    """类装饰器：利用 __call__ 使实例可调用"""
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func = func
        self.call_count = 0

    def __call__(self, *args, **kwargs):
        self.call_count += 1
        return self.func(*args, **kwargs)

@CountCalls
def say_hello(name):
    return f"Hello, {name}"
```

**堆叠顺序**——`@a @b @c def f` 等价于 `f = a(b(c(f)))`：

- **装饰阶段**：从下到上（先 c → b → a）
- **执行阶段**：从上到下（先进 a 的 wrapper → b → c → 原函数）

### 实战手写：计时 / 缓存 / 权限

```python
# 计时装饰器
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"[TIMER] {func.__name__} 耗时 {time.perf_counter()-start:.4f}s")
        return result
    return wrapper

# 手写缓存装饰器
def simple_cache(func):
    cache = {}
    @functools.wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    wrapper.cache_clear = cache.clear
    return wrapper

# 生产环境用：@functools.lru_cache(maxsize=128)

# 权限校验装饰器（三层嵌套：带参）
def require_role(*roles):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(request, *args, **kwargs):
            if request.user.role not in roles:
                raise PermissionError(f"需要角色 {roles}")
            return func(request, *args, **kwargs)
        return wrapper
    return decorator
```

### 内置装饰器的底层：它们其实是描述符

```python
# @property 简化等价实现——数据描述符
class Property:
    def __init__(self, fget=None, fset=None):
        self.fget, self.fset = fget, fset
    def __get__(self, obj, objtype=None):
        if obj is None: return self
        return self.fget(obj)
    def __set__(self, obj, value):
        if self.fset is None: raise AttributeError("不可写")
        self.fset(obj, value)
    def setter(self, fset):
        return type(self)(self.fget, fset)

# @staticmethod 简化等价——非数据描述符
class StaticMethod:
    def __init__(self, func): self.func = func
    def __get__(self, obj, objtype=None): return self.func  # 不绑定任何对象
```

---

<a id="s03"></a>

## 03 · 描述符协议

### 描述符定义与分类

实现了 `__get__`、`__set__`、`__delete__` 中**任意一个**的类就是描述符。

| 类型 | 定义 | 优先级 | 示例 |
|------|------|--------|------|
| **数据描述符** | 有 `__get__` **+** `__set__`/`__delete__` | 最高（高于 `obj.__dict__`） | `property`、字段验证器 |
| **非数据描述符** | 只有 `__get__` | 低于 `obj.__dict__` | 普通方法 `function`、`staticmethod` |

```python
class DataDesc:
    def __get__(self, obj, objtype=None): return obj.__dict__.get('_val', '默认')
    def __set__(self, obj, value):        obj.__dict__['_val'] = value

class NonDataDesc:
    def __get__(self, obj, objtype=None): return "来自非数据描述符"

class MyClass:
    data_attr = DataDesc()
    non_data_attr = NonDataDesc()

obj = MyClass()
obj.__dict__['data_attr'] = '实例值'
print(obj.data_attr)       # "默认" ← 数据描述符胜出！
obj.__dict__['non_data_attr'] = '实例值'
print(obj.non_data_attr)   # "实例值" ← 实例 __dict__ 胜出！
```

### 属性查找链

```mermaid
graph LR
    A["obj.attr"] --> B{"MRO 中找到<br/>数据描述符？"}
    B -- 是 --> C["调用 __get__"]
    B -- 否 --> D{"obj.__dict__<br/>中有？"}
    D -- 是 --> E["返回实例值"]
    D -- 否 --> F{"MRO 中找到<br/>非数据描述符？"}
    F -- 是 --> G["调用 __get__"]
    F -- 否 --> H{"有 __getattr__？"}
    H -- 是 --> I["调用 __getattr__"]
    H -- 否 --> J["AttributeError"]

    style C fill:#d5f5e3,stroke:#27ae60
    style E fill:#d6eaf8,stroke:#2980b9
    style G fill:#fdebd0,stroke:#e67e22
    style J fill:#fadbd8,stroke:#e74c3c
```

### 实战：描述符实现字段验证器

```python
class Validator:
    def __set_name__(self, owner, name):    # Python 3.6+：自动获取属性名
        self.name = name
        self.private = f'_{name}'
    def __get__(self, obj, objtype=None):
        return getattr(obj, self.private, None) if obj else self
    def __set__(self, obj, value):
        self.validate(value)
        setattr(obj, self.private, value)
    def validate(self, value): pass

class TypeChecked(Validator):
    def __init__(self, expected): self.expected = expected
    def validate(self, value):
        if not isinstance(value, self.expected):
            raise TypeError(f"{self.name} 期望 {self.expected.__name__}")

class RangeChecked(Validator):
    def __init__(self, lo=None, hi=None): self.lo, self.hi = lo, hi
    def validate(self, value):
        if self.lo is not None and value < self.lo: raise ValueError(f"{self.name} < {self.lo}")
        if self.hi is not None and value > self.hi: raise ValueError(f"{self.name} > {self.hi}")

class Employee:
    name   = TypeChecked(str)
    age    = RangeChecked(lo=18, hi=65)
    salary = RangeChecked(lo=0)
    def __init__(self, name, age, salary):
        self.name = name; self.age = age; self.salary = salary

Employee("Alice", 30, 50000)    # OK
# Employee("Alice", 15, 50000)  # ValueError: age < 18
```

---

<a id="s04"></a>

## 04 · `__new__` vs `__init__`

| 维度 | `__new__` | `__init__` |
|------|-----------|------------|
| **职责** | **创建**实例 | **初始化**实例 |
| **调用时机** | 在 `__init__` **之前** | 在 `__new__` **之后** |
| **第一个参数** | `cls` | `self` |
| **返回值** | 必须返回实例 | 无返回值 |
| **典型用途** | 单例、不可变类型自定义 | 设置实例属性 |

```python
# 单例模式
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    def __init__(self, value=None):
        self.value = value    # 每次都会被调用！

a, b = Singleton(1), Singleton(2)
print(a is b)     # True
print(a.value)    # 2 —— 被第二次 __init__ 覆盖

# 不可变类型必须用 __new__（值在创建时就确定）
class UpperStr(str):
    def __new__(cls, value):
        return super().__new__(cls, value.upper())

print(UpperStr("hello"))  # "HELLO"
```

> 线程安全单例需加锁——详见 [Python 设计模式与异步任务](Day10-设计模式与系统设计.md)。

---

<a id="s05"></a>

## 05 · 元类

### 类的创建过程

Python 中**类也是对象**——由 `type` 创建。`class Foo(Base): x=1` 等价于 `type('Foo', (Base,), {'x':1})`。

```mermaid
graph TB
    A["class MyClass(metaclass=Meta):"] --> B["1. 收集类体 → namespace"]
    B --> C["2. 确定 metaclass"]
    C --> D["3. Meta.__new__ → 创建类对象"]
    D --> E["4. Meta.__init__ → 初始化类对象"]
    E --> F["5. 绑定变量名"]

    style D fill:#d5f5e3,stroke:#27ae60
    style E fill:#fdebd0,stroke:#e67e22
```

### 自定义元类

```python
class MyMeta(type):
    def __new__(mcs, name, bases, namespace):
        print(f"[META] 创建类: {name}")
        return super().__new__(mcs, name, bases, namespace)

    def __call__(cls, *args, **kwargs):
        """控制实例化过程：cls.__new__ → instance.__init__"""
        instance = cls.__new__(cls, *args, **kwargs)
        if isinstance(instance, cls):
            instance.__init__(*args, **kwargs)
        return instance

class MyClass(metaclass=MyMeta): pass   # 触发 __new__
obj = MyClass()                         # 触发 __call__
```

### 实战：自动注册（插件系统）

```python
class PluginRegistry(type):
    registry = {}
    def __init__(cls, name, bases, ns):
        super().__init__(name, bases, ns)
        if bases:   # 跳过基类
            PluginRegistry.registry[name] = cls

class PluginBase(metaclass=PluginRegistry): pass
class JSONPlugin(PluginBase): ...    # 自动注册
class XMLPlugin(PluginBase):  ...    # 自动注册

print(PluginRegistry.registry)  # {'JSONPlugin': ..., 'XMLPlugin': ...}
```

### 实战：ORM 字段收集

```python
class Field:
    def __init__(self, col_type): self.col_type = col_type
    def __set_name__(self, owner, name): self.name = name

class ModelMeta(type):
    def __new__(mcs, name, bases, ns):
        ns['_fields'] = {k: v for k, v in ns.items() if isinstance(v, Field)}
        return super().__new__(mcs, name, bases, ns)

class Model(metaclass=ModelMeta):
    def create_sql(self):
        cols = ', '.join(f"{n} {f.col_type}" for n, f in self._fields.items())
        return f"CREATE TABLE {type(self).__name__} ({cols});"

class User(Model):
    name  = Field('VARCHAR(100)')
    age   = Field('INTEGER')
    email = Field('VARCHAR(255)')

print(User().create_sql())
# CREATE TABLE User (name VARCHAR(100), age INTEGER, email VARCHAR(255));
```

### `__init_subclass__`：轻量级替代元类（Python 3.6+）

```python
class PluginBase:
    _registry = {}
    def __init_subclass__(cls, plugin_name=None, **kw):
        super().__init_subclass__(**kw)
        PluginBase._registry[plugin_name or cls.__name__] = cls

class CSVPlugin(PluginBase, plugin_name="csv"):   pass
class ExcelPlugin(PluginBase, plugin_name="excel"): pass
# PluginBase._registry → {'csv': CSVPlugin, 'excel': ExcelPlugin}
```

### ABC 与选型对比

```python
from abc import ABC, abstractmethod

class Serializer(ABC):
    @abstractmethod
    def serialize(self, data: dict) -> str: ...
    @abstractmethod
    def deserialize(self, raw: str) -> dict: ...
# Serializer()  → TypeError: Can't instantiate abstract class
```

| 维度 | 装饰器 | 描述符 | 元类 | `__init_subclass__` |
|------|--------|--------|------|---------------------|
| **作用对象** | 函数/类 | 类属性 | 类本身 | 子类 |
| **复杂度** | 低 | 中 | 高 | 低 |
| **典型场景** | 日志/缓存/权限 | 字段验证 | ORM/插件注册 | 简单注册 |
| **推荐度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |

---

<a id="s06"></a>

## 06 · MRO 与多继承

### C3 线性化算法

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.__mro__)  # (D, B, C, A, object)
```

规则：子类先于父类 → 多父类按声明顺序 → 保持一致性。

### 菱形继承与 `super()` 的真正含义

```mermaid
graph TB
    A["A"] --> B["B(A)"]
    A --> C["C(A)"]
    B --> D["D(B, C)"]
    C --> D
    style A fill:#fdebd0,stroke:#e67e22
    style D fill:#fadbd8,stroke:#e74c3c
```

`super()` **不是"调用父类"**，是"调用 **MRO 链的下一个**"：

```python
class A:
    def method(self): print("A")
class B(A):
    def method(self): print("B"); super().method()
class C(A):
    def method(self): print("C"); super().method()
class D(B, C):
    def method(self): print("D"); super().method()

D().method()  # D → B → C → A（B 的 super 是 C，不是 A！）
```

### 复杂 MRO 手算

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B): pass
class E(C, D): pass
print(E.__mro__)  # (E, C, D, B, A, object)

# C3 合并：L[E] = [E] + merge(L[C], L[D], [C,D])
# = [E] + merge([C,A,obj], [D,B,A,obj], [C,D])
# = [E,C,D,B,A,object]
```

### Mixin 最佳实践

```python
class LogMixin:
    def log(self, msg): print(f"[{type(self).__name__}] {msg}")

class SerializeMixin:
    def to_dict(self):
        return {k: v for k, v in self.__dict__.items() if not k.startswith('_')}

class User(LogMixin, SerializeMixin):  # Mixin 在左，主基类在右
    def __init__(self, name, age):
        self.name, self.age = name, age

user = User("Alice", 30)
user.log("created")         # [User] created
print(user.to_dict())       # {'name': 'Alice', 'age': 30}
```

设计原则：Mixin 不定义 `__init__`、只提供方法、命名以 `Mixin` 结尾。

---

<a id="s07"></a>

## 07 · 关键魔术方法速查

| 类别 | 方法 | 触发时机 | 备注 |
|------|------|----------|------|
| **字符串** | `__repr__` / `__str__` | `repr()` / `print()` | `__str__` 未定义时回退到 `__repr__` |
| **比较** | `__eq__` | `==` | 自定义后 `__hash__` 自动变 `None`！ |
| | `__hash__` | `hash()`、字典键 | 要求 `a==b → hash(a)==hash(b)` |
| | `__lt__` 等 | `<` `<=` `>` `>=` | 配合 `@total_ordering` 只需 `__eq__` + 一个 |
| **容器** | `__getitem__` / `__setitem__` | `obj[k]` / `obj[k]=v` | 实现 `__getitem__` 即支持 for 循环 |
| | `__len__` / `__contains__` | `len()` / `in` | `__contains__` 未定义回退到 `__iter__` |
| **数值** | `__add__` / `__radd__` / `__iadd__` | `+` / 反向 / `+=` | `__iadd__` 未定义回退到 `__add__` |
| **属性** | `__getattr__` | 常规查找**失败后**兜底 | 代理/延迟加载常用 |
| | `__getattribute__` | **所有**属性访问 | 慎用！须调 `super()` 防无限递归 |
| **可调用** | `__call__` | `obj()` | 使实例可调用 |
| **上下文** | `__enter__` / `__exit__` | `with` | `__exit__` 返回 True 可抑制异常 |

```python
# __eq__ / __hash__ 陷阱
class Point:
    def __init__(self, x, y): self.x, self.y = x, y
    def __eq__(self, other):
        return isinstance(other, Point) and (self.x, self.y) == (other.x, other.y)
    # 不定义 __hash__ → hash(Point(1,2)) 报 TypeError!
    def __hash__(self): return hash((self.x, self.y))  # 必须显式定义
```

---

<a id="s08"></a>

## 08 · `dataclasses` 与 `attrs`

```python
from dataclasses import dataclass, field

@dataclass
class User:
    name: str
    age: int
    tags: list = field(default_factory=list)  # 可变默认值必须用 field

@dataclass
class Order:
    item: str
    quantity: int
    unit_price: float
    total: float = field(init=False)
    def __post_init__(self):          # __init__ 结束后自动调用
        self.total = self.quantity * self.unit_price

@dataclass(frozen=True)               # 不可变 → 自动生成 __hash__
class Point:
    x: float
    y: float
```

**Pydantic vs dataclass vs attrs 对比**：

| 维度 | `dataclasses` | `attrs` | `Pydantic v2` |
|------|---------------|---------|---------------|
| **标准库** | 是（3.7+） | 否 | 否 |
| **类型验证** | 无（仅注解） | 有 | **强验证**（运行时） |
| **序列化** | `asdict()` | `attr.asdict()` | 内置 `.model_dump()` / `.model_dump_json()` |
| **JSON Schema** | 无 | 无 | 内置 |
| **适用场景** | 内部数据容器 | 内部 + 验证 | **API 输入输出**（FastAPI 标配） |

```python
from pydantic import BaseModel, field_validator

class UserIn(BaseModel):
    name: str
    age: int
    @field_validator('age')
    @classmethod
    def check_age(cls, v):
        if not 0 < v < 150: raise ValueError('年龄不合法')
        return v
```

---

<a id="s09"></a>

## 09 · 知识地图

```
Python 高级 OOP 与元编程
├── 装饰器 ─────────────── 高级OOP与元编程
│   ├── 闭包原理 ─────── Python语言内核（LEGB 作用域）
│   ├── functools.wraps
│   ├── 类装饰器 ─────── __call__ → 描述符
│   └── 内置装饰器 ───── property / staticmethod / classmethod
├── 描述符协议 ─────────── 高级OOP与元编程
│   ├── 数据 vs 非数据描述符
│   ├── 属性查找链 ───── __getattribute__ 底层
│   └── ORM 字段验证 ── ORM与数据库交互
├── __new__ vs __init__ ── 高级OOP与元编程
│   ├── 单例模式 ─────── 设计模式与系统设计
│   └── 不可变类型 ───── str / int / tuple
├── 元类 ───────────────── 高级OOP与元编程
│   ├── type(name, bases, ns)
│   ├── __init_subclass__
│   └── ABC / ABCMeta
├── MRO ────────────────── 高级OOP与元编程
│   ├── C3 线性化
│   ├── super() ── MRO 链下一个
│   └── Mixin 模式
├── 魔术方法 ───────────── 高级OOP与元编程
│   ├── 容器协议 ─────── 迭代器生成器与协程
│   └── 上下文管理 ───── 迭代器生成器与协程
└── dataclass / Pydantic ─ Web框架深度（FastAPI）
```

---

> **19.02 学习检查清单**：
> - [ ] 能手写无参 / 带参 / 类装饰器，说明三层嵌套原理
> - [ ] 能画出属性查找链：数据描述符 → `__dict__` → 非数据描述符 → `__getattr__`
> - [ ] 能区分 `__new__` 和 `__init__`，用 `__new__` 实现单例
> - [ ] 能解释元类创建流程，写一个插件注册元类
> - [ ] 能手算 C3 MRO，解释 `super()` 在多继承中的行为
> - [ ] 能说出 `__eq__` 与 `__hash__` 的关系陷阱
> - [ ] 能对比 dataclass / attrs / Pydantic 的选型依据

---

[← 上一篇 · Python 对象模型与内存管理](Day01-Python语言内核.md) · [本单元目录](../../CATALOG.md#unit-19) · [下一篇 · Python 迭代器、生成器与协程 →](Day03-迭代器生成器与协程.md)
