---
name: ecc-python-patterns
description: Pythonic 惯用法、PEP 8 标准、类型提示和最佳实践，用于构建健壮、高效且可维护的 Python 应用程序
---

# Python 开发模式 (Python Development Patterns)

Idiomatic Python 模式与最佳实践，用于构建健壮、高效且可维护的应用程序。

## 何时激活 (When to Activate)

- 编写新的 Python 代码 (Writing new Python code)
- 审查 Python 代码 (Reviewing Python code)
- 重构现有 Python 代码 (Refactoring existing Python code)
- 设计 Python 包/模块 (Designing Python packages/modules)

## 核心原则 (Core Principles)

### 1. 可读性至上 (Readability Counts)

Python 重视可读性。代码应该显而易⻅且易于理解。

```python
# ✅ 清晰可读
def get_active_users(users: list[User]) -> list[User]:
    """Return only active users from the provided list."""
    return [user for user in users if user.is_active]


# ❌ 巧妙但令人困惑
def get_active_users(u):
    return [x for x in u if x.a]
```

### 2. 显式优于隐式 (Explicit is Better Than Implicit)

避免魔法；清楚表达代码的作用。

```python
# ✅ 显式配置
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# ❌ 隐藏的副作用
import some_module
some_module.setup()  # 这做了什么?
```

### 3. EAFP - 取得原谅比获得许可更容易 (EAFP - Easier to Ask Forgiveness Than Permission)

Python 更倾向于异常处理而非检查条件。

```python
# ✅ EAFP 风格
def get_value(dictionary: dict, key: str) -> Any:
    try:
        return dictionary[key]
    except KeyError:
        return default_value

# ❌ LBYL (先看后跳) 风格
def get_value(dictionary: dict, key: str) -> Any:
    if key in dictionary:
        return dictionary[key]
    else:
        return default_value
```

## 类型提示 (Type Hints)

### 基本类型注解 (Basic Type Annotations)

```python
from typing import Optional, List, Dict, Any

def process_user(
    user_id: str,
    data: Dict[str, Any],
    active: bool = True
) -> Optional[User]:
    """Process a user and return the updated User or None."""
    if not active:
        return None
    return User(user_id, data)
```

### 现代类型提示 (Python 3.9+) (Modern Type Hints)

```python
# Python 3.9+ - 使用内置类型
def process_items(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}

# Python 3.8 及更早版本 - 使用 typing 模块
from typing import List, Dict

def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}
```

### 类型别名和 TypeVar (Type Aliases and TypeVar)

```python
from typing import TypeVar, Union

# 复杂类型的类型别名
JSON = Union[dict[str, Any], list[Any], str, int, float, bool, None]

def parse_json(data: str) -> JSON:
    return json.loads(data)

# 泛型类型
T = TypeVar('T')

def first(items: list[T]) -> T | None:
    """Return the first item or None if list is empty."""
    return items[0] if items else None
```

### 基于 Protocol 的鸭子类型 (Protocol-Based Duck Typing)

```python
from typing import Protocol

class Renderable(Protocol):
    def render(self) -> str:
        """Render the object to a string."""

def render_all(items: list[Renderable]) -> str:
    """Render all items that implement the Renderable protocol."""
    return "\n".join(item.render() for item in items)
```

## 错误处理模式 (Error Handling Patterns)

### 特定异常处理 (Specific Exception Handling)

```python
# ✅ 捕获特定异常
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except FileNotFoundError as e:
        raise ConfigError(f"Config file not found: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in config: {path}") from e

# ❌ 裸 except
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except:
        return None  # 静默失败!
```

### 异常链 (Exception Chaining)

```python
def process_data(data: str) -> Result:
    try:
        parsed = json.loads(data)
    except json.JSONDecodeError as e:
        # 链式异常以保留 traceback
        raise ValueError(f"Failed to parse data: {data}") from e
```

### 自定义异常层次结构 (Custom Exception Hierarchy)

```python
class AppError(Exception):
    """Base exception for all application errors."""
    pass

class ValidationError(AppError):
    """Raised when input validation fails."""
    pass

class NotFoundError(AppError):
    """Raised when a requested resource is not found."""
    pass

# 使用
def get_user(user_id: str) -> User:
    user = db.find_user(user_id)
    if not user:
        raise NotFoundError(f"User not found: {user_id}")
    return user
```

## 上下文管理器 (Context Managers)

### 资源管理 (Resource Management)

```python
# ✅ 使用上下文管理器
def process_file(path: str) -> str:
    with open(path, 'r') as f:
        return f.read()

# ❌ 手动资源管理
def process_file(path: str) -> str:
    f = open(path, 'r')
    try:
        return f.read()
    finally:
        f.close()
```

### 自定义上下文管理器 (Custom Context Managers)

```python
from contextlib import contextmanager

@contextmanager
def timer(name: str):
    """Context manager to time a block of code."""
    start = time.perf_counter()
    yield
    elapsed = time.perf_counter() - start
    print(f"{name} took {elapsed:.4f} seconds")

# 使用
with timer("data processing"):
    process_large_dataset()
```

### 上下文管理器类 (Context Manager Classes)

```python
class DatabaseTransaction:
    def __init__(self, connection):
        self.connection = connection

    def __enter__(self):
        self.connection.begin_transaction()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.connection.commit()
        else:
            self.connection.rollback()
        return False  # 不抑制异常

# 使用
with DatabaseTransaction(conn):
    user = conn.create_user(user_data)
    conn.create_profile(user.id, profile_data)
```

## 推导式和生成器 (Comprehensions and Generators)

### 列表推导式 (List Comprehensions)

```python
# ✅ 列表推导式用于简单转换
names = [user.name for user in users if user.is_active]

# ❌ 手动循环
names = []
for user in users:
    if user.is_active:
        names.append(user.name)

# 复杂的推导式应该展开
# ❌ 太复杂
result = [x * 2 for x in items if x > 0 if x % 2 == 0]

# ✅ 使用生成器函数
def filter_and_transform(items: Iterable[int]) -> list[int]:
    result = []
    for x in items:
        if x > 0 and x % 2 == 0:
            result.append(x * 2)
    return result
```

### 生成器表达式 (Generator Expressions)

```python
# ✅ 生成器用于惰性求值
total = sum(x * x for x in range(1_000_000))

# ❌ 创建大型中间列表
total = sum([x * x for x in range(1_000_000)])
```

### 生成器函数 (Generator Functions)

```python
def read_large_file(path: str) -> Iterator[str]:
    """Read a large file line by line."""
    with open(path) as f:
        for line in f:
            yield line.strip()

# 使用
for line in read_large_file("huge.txt"):
    process(line)
```

## Pydantic 模型 (Pydantic Models)

### 基础 Pydantic 模型 (Basic Pydantic Models)

```python
from pydantic import BaseModel, Field, field_validator
from datetime import datetime

class User(BaseModel):
    """User model with automatic validation and serialization."""
    id: str
    name: str
    email: str
    created_at: datetime = Field(default_factory=datetime.now)
    is_active: bool = True

# 使用
user = User(
    id="123",
    name="Alice",
    email="alice@example.com"
)

# JSON 序列化
user.model_dump_json()
# JSON 反序列化
User.model_validate_json('{"id": "123", ...}')
```

### 带验证的 Pydantic 模型 (Pydantic Models with Validation)

```python
class User(BaseModel):
    email: str
    age: int = Field(ge=0, le=150)  # 内置约束

    @field_validator('email')
    @classmethod
    def validate_email(cls, v: str) -> str:
        if "@" not in v:
            raise ValueError(f"Invalid email: {v}")
        return v
```

### Pydantic vs Dataclass 选择指南

```python
# ✅ 使用 Pydantic 当:
# - 需要数据验证
# - 需要 JSON 序列化/反序列化
# - 处理外部输入 (API, 配置文件)
# - 需要字段级约束

# ✅ 使用 dataclass 当:
# - 纯内部数据结构
# - 不需要验证
# - 追求最小依赖
```

## 数据类和命名元组 (Data Classes and Named Tuples)

### 简单数据类 (Simple Data Classes - 备选)

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class User:
    """User entity with automatic __init__, __repr__, and __eq__."""
    id: str
    name: str
    email: str
    created_at: datetime = field(default_factory=datetime.now)
    is_active: bool = True

# 使用
user = User(
    id="123",
    name="Alice",
    email="alice@example.com"
)
```

### 命名元组 (Named Tuples)

```python
from typing import NamedTuple

class Point(NamedTuple):
    """Immutable 2D point."""
    x: float
    y: float

    def distance(self, other: 'Point') -> float:
        return ((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5

# 使用
p1 = Point(0, 0)
p2 = Point(3, 4)
print(p1.distance(p2))  # 5.0
```

## 装饰器 (Decorators)

### 函数装饰器 (Function Decorators)

```python
import functools
import time

def timer(func: Callable) -> Callable:
    """Decorator to time function execution."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)

# slow_function() 输出: slow_function took 1.0012s
```

### 参数化装饰器 (Parameterized Decorators)

```python
def repeat(times: int):
    """Decorator to repeat a function multiple times."""
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            results = []
            for _ in range(times):
                results.append(func(*args, **kwargs))
            return results
        return wrapper
    return decorator

@repeat(times=3)
def greet(name: str) -> str:
    return f"Hello, {name}!"

# greet("Alice") 返回 ["Hello, Alice!", "Hello, Alice!", "Hello, Alice!"]
```

### 基于类的装饰器 (Class-Based Decorators)

```python
class CountCalls:
    """Decorator that counts how many times a function is called."""
    def __init__(self, func: Callable):
        functools.update_wrapper(self, func)
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"{self.func.__name__} has been called {self.count} times")
        return self.func(*args, **kwargs)

@CountCalls
def process():
    pass

# 每次调用 process() 都会打印调用计数
```

## 并发模式 (Concurrency Patterns)

### I/O 密集型任务的线程 (Threading for I/O-Bound Tasks)

```python
import concurrent.futures
import threading

def fetch_url(url: str) -> str:
    """Fetch a URL (I/O-bound operation)."""
    import urllib.request
    with urllib.request.urlopen(url) as response:
        return response.read().decode()

def fetch_all_urls(urls: list[str]) -> dict[str, str]:
    """Fetch multiple URLs concurrently using threads."""
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
        future_to_url = {executor.submit(fetch_url, url): url for url in urls}
        results = {}
        for future in concurrent.futures.as_completed(future_to_url):
            url = future_to_url[future]
            try:
                results[url] = future.result()
            except Exception as e:
                results[url] = f"Error: {e}"
    return results
```

### CPU 密集型任务的多进程 (Multiprocessing for CPU-Bound Tasks)

```python
def process_data(data: list[int]) -> int:
    """CPU-intensive computation."""
    return sum(x ** 2 for x in data)

def process_all(datasets: list[list[int]]) -> list[int]:
    """Process multiple datasets using multiple processes."""
    with concurrent.futures.ProcessPoolExecutor() as executor:
        results = list(executor.map(process_data, datasets))
    return results
```

### 异步 I/O 的 Async/Await (Async/Await for Concurrent I/O)

```python
import asyncio

async def fetch_async(url: str) -> str:
    """Fetch a URL asynchronously."""
    import aiohttp
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()

async def fetch_all(urls: list[str]) -> dict[str, str]:
    """Fetch multiple URLs concurrently."""
    tasks = [fetch_async(url) for url in urls]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return dict(zip(urls, results))
```

## 包组织 (Package Organization)

### 标准项目布局 (Standard Project Layout)

```
myproject/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       │   ├── __init__.py
│       │   └── routes.py
│       ├── models/
│       │   ├── __init__.py
│       │   └── user.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api.py
│   └── test_models.py
├── pyproject.toml
├── README.md
└── .gitignore
```

### 导入约定 (Import Conventions)

```python
# ✅ 导入顺序 - stdlib, 第三方, 本地
import os
import sys
from pathlib import Path

import requests
from fastapi import FastAPI

from mypackage.models import User
from mypackage.utils import format_name

# ✅ 使用 ruff 自动排序导入 (规则 I)
# ruff check --fix --select I .
```

### __init__.py 用于包导出 (__init__.py for Package Exports)

```python
# mypackage/__init__.py
"""mypackage - A sample Python package."""

__version__ = "1.0.0"

# 在包级别导出主要类/函数
from mypackage.models import User, Post
from mypackage.utils import format_name

__all__ = ["User", "Post", "format_name"]
```

## 内存与性能 (Memory and Performance)

### 使用 __slots__ 提高内存效率 (Using __slots__ for Memory Efficiency)

```python
# ❌ 普通类使用 __dict__ (更多内存)
class Point:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

# ✅ __slots__ 减少内存使用
class Point:
    __slots__ = ['x', 'y']

    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y
```

### 大数据使用生成器 (Generator for Large Data)

```python
# ❌ 在内存中返回完整列表
def read_lines(path: str) -> list[str]:
    with open(path) as f:
        return [line.strip() for line in f]

# ✅ 逐行 yield
def read_lines(path: str) -> Iterator[str]:
    with open(path) as f:
        for line in f:
            yield line.strip()
```

### 循环中避免字符串拼接 (Avoid String Concatenation in Loops)

```python
# ❌ 由于字符串不可变性 O(n²)
result = ""
for item in items:
    result += str(item)

# ✅ 使用 join O(n)
result = "".join(str(item) for item in items)

# ✅ 使用 StringIO 构建
from io import StringIO

buffer = StringIO()
for item in items:
    buffer.write(str(item))
result = buffer.getvalue()
```

## Python 工具集成 (Python Tooling Integration)

### 常用命令 (Essential Commands)

```bash
# 代码格式化和 linting (ruff 统一处理)
ruff format .           # 格式化
ruff check .            # linting
ruff check --fix .      # 自动修复
pylint mypackage/

# 类型检查
mypy .

# 测试
pytest --cov=mypackage --cov-report=html

# 安全扫描
bandit -r .

# 依赖管理
pip-audit
safety check
```

### pyproject.toml 配置 (pyproject.toml Configuration)

```toml
[project]
name = "mypackage"
version = "1.0.0"
requires-python = ">=3.9"
dependencies = [
    "requests>=2.31.0",
    "pydantic>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-cov>=4.1.0",
    "ruff>=0.4.0",
    "mypy>=1.5.0",
]

[tool.ruff]
line-length = 88
target-version = "py39"

[tool.ruff.lint]
select = ["E", "F", "I"]  # 默认规则 + import 排序

[tool.ruff.format]
quote-style = "double"
indent-style = "space"

[tool.mypy]
python_version = "3.9"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--cov=mypackage --cov-report=term-missing"
```

## 快速参考：Python 惯用法 (Quick Reference: Python Idioms)

| 惯用法 | 描述 |
|--------|------|
| EAFP | Easier to Ask Forgiveness than Permission (取得原谅比获得许可更容易) |
| Context managers | 使用 `with` 管理资源 |
| List comprehensions | 用于简单转换 |
| Generators | 用于惰性求值和大数据集 |
| Type hints | 为函数签名添加注解 |
| Pydantic | 数据验证和序列化 (首选) |
| Dataclasses | 简单数据容器 (备选) |
| `__slots__` | 用于内存优化 |
| f-strings | 用于字符串格式化 (Python 3.6+) |
| `pathlib.Path` | 用于路径操作 (Python 3.4+) |
| `enumerate` | 用于循环中的索引-元素对 |

## 反模式 (Anti-Patterns to Avoid)

```python
# ❌ 可变默认参数
def append_to(item, items=[]):
    items.append(item)
    return items

# ✅ 使用 None 并创建新列表
def append_to(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

# ❌ 使用 type() 检查类型
if type(obj) == list:
    process(obj)

# ✅ 使用 isinstance
if isinstance(obj, list):
    process(obj)

# ❌ 使用 == 与 None 比较
if value == None:
    process()

# ✅ 使用 is
if value is None:
    process()

# ❌ from module import *
from os.path import *

# ✅ 显式导入
from os.path import join, exists

# ❌ 裸 except
try:
    risky_operation()
except:
    pass

# ✅ 特定异常
try:
    risky_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}")
```

**记住**：Python 代码应该可读、显式，并遵循最小惊讶原则。不确定时，优先清晰而非巧妙。

(End of file - total 749 lines)
