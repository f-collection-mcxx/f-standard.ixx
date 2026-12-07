# F-Lib 代码规范

## 1. 通用布局

- 使用 `#pragma once` 作为头文件 include guard。
- `.ixx`（当编译器不支持模块时为`.h`） 放声明，`.cpp` 放实现；配套文件使用相同基础名：
- 当头文件为header-only时采用后缀名 `.hpp` 
- 头文件按依赖范围分组：
  1. 标准库头文件
  2. 项目公共头文件
  3. 模块或本目录内部头文件
- 不使用行尾注释描述简单字段，复杂语义使用 `///` 注释。

示例：

```cpp
#pragma once
#include <variant>
#include <f/memory.hpp>

#include <tongci-compile/common/field.h>
#include <tongci-compile/sema/kernel/forward.hpp>
```

## 2. 命名规范

- 类和结构体使用普通小写名：
  - `object`
  - `type`
  - `root_guard`
  - `user_type_info`
- 私有成员以 `_` 结尾：
  - `gc_`
  - `ref_`
  - `roots_`
  - `allocated_`
  - `pool_`
- 公共成员和普通局部变量使用小写蛇形：
  - `register_root`
  - `mark_and_sweep`
  - `qualified_name`
  - `elem_type`
  - `runtime_size`
- 枚举值使用大写蛇形：
  - `PRIVATE`
  - `PROTECTED`
  - `PUBLIC`
- 泛型和模板参数优先使用描述性短名称或项目领域术语，采用大驼峰命名：
  - `T`
  - `P`
  - `Container`
  - `Proto`
- 告知类型角色的字段名使用后缀：
  - `_variant`
  - `_info`
  - `_count`
  - `_table`
  - `_index`

## 3. 命名空间与模块边界

- 所有项目核心代码位于项目命名空间：

```cpp
namespace project {
    // ...
}
```

- 模块职责通过目录和头文件划分：
  - `sema/kernel`：对象、类型、重载、模块、GC 等语义核心
  - `common`：反射、字段、枚举等公共工具
- 实现文件的限定名应与声明一致：

## 4. 函数声明风格

- 优先使用 `auto` 尾置返回类型：

```cpp
auto allocate() -> object*;
auto qualified_name() const noexcept -> std::string_view;
auto foreach_subobject(...) const noexcept;
```

- 无返回值时使用 `void`：

```cpp
void register_root(object* ptr);
void unregister_root(object* ptr);
```

- 构造函数参数的类型和名称在相邻时保持紧凑：

```cpp
root_guard(gc_t* const gc, object* const ref) noexcept
```

- `noexcept` 应标注在保证不抛出的公共或底层操作上。
- 函数参数与成员之间不使用冗余空行。

## 5. 现代 C++ 与语言特性

仓库以 C++20/现代 C++ 为基础，使用：

- 放置式 `new`：

```cpp
new (_pool.allocate(...)) object {};
```

- 范围式构造：

```cpp
std::unordered_set<const object*> seen;
std::deque<object*> queue{std::from_range, _roots};
```

- 结构化回调和标准高阶函数：

```cpp
p->foreach_subobject([&](const object* o) {
    // ...
});
```

- `nullptr_t`、`string_view`、`u8string_view` 等类型安全标准类型。

CMake 已禁用编译器扩展：

```cmake
set(CMAKE_CXX_EXTENSIONS OFF)
```

应避免 GCC/Clang/MSVC 特有语法，除第三方兼容代码外不依赖编译器扩展。

## 6. 构造、移动与资源管理

- 默认构造可定义为显式的 `=default`，按需增加 `noexcept`：

```cpp
gc_t() = default;
```

- RAII 用于需要成对调用的资源：

```cpp
class root_guard {
public:
    root_guard(gc_t* gc, object* ref) noexcept {
        gc->register_root(ref);
    }

    ~root_guard() noexcept {
        _gc->unregister_root(_ref);
    }
};
```

## 7. 类与结构体组织

成员按可见性分组：

```cpp
class gc_t {
public:
    // public API

private:
    // 内部状态
};
```

公共嵌套类型也放在 `public` 区域：

```cpp
class gc_t {
public:
    class root_guard {
    // ...
    };
};
```

私有状态通常集中在类末尾。

一组相同类型和角色的字段可按行对齐：

```cpp
std::vector<object*>
    _roots;
std::unordered_set<object*>
    _allocated;
```

## 8. 注释规范

- 保持注释简短，说明不可从代码直接推断的语义。
- 使用 `///` 标记字段或结构语义：

```cpp
/// nullable
/// maybe type, module or function
/// lazy
/// vtable for method (stores ff)
```

- 临时实现或待优化处使用 `todo`：

```cpp
// todo scan fast
```

- 分区注释使用成对标记：

```cpp
// region consider as type
// endregion
```

- 不对显而易见的构造、赋值或 getter 重复注释。
- 
## 9. 内存与生命周期规范

- 源码中应避免裸 `delete`，优先使用unique_ptr, 分配池、GC 或类型系统统一管理内存。


## 10. CMake 与构建规范

- 顶层使用最低 CMake 版本约束：

```cmake
cmake_minimum_required(VERSION 3.28)
```

- 顶层只负责组织依赖和模块：

```cmake
add_subdirectory(modules/tcrt)
add_subdirectory(modules/tongci)
add_subdirectory(modules/test)
```

- 每个模块在自己的目录设置其目标：

```cmake
project(TongCi CXX)
add_library(tongci STATIC)
configure_target(tongci)
```

- 第三方静态库优先显式链接：

```cmake
target_link_libraries(tongci PUBLIC llvm f-hpp antlr4_static)
```

- 项目内部公共构建设置通过 `configure_target(...)` 统一应用。
- 第三方依赖放在 `3rdparty/`，每个依赖保持独立 CMake 配置。

## 11. 格式与空白习惯

- 缩进使用 4 个空格。
- 类、函数和命名空间使用空行分隔逻辑区域。
- 大括号多采用行首或同行混合风格，保持局部一致：
  - 类、命名空间、函数通常使用行尾的 `{`
  - 构造函数初始化列表使用冒号后换行初始化：

```cpp
root_guard(...) noexcept:
_gc{gc}, _ref{ref} {
```

- 初始化优先使用花括号：

```cpp
gc_t* _gc;
object* _ref;
auto seen = std::pmr::unordered_set<const object*>{};
```

- 一行只包含一个主要声明或语句。
- 成员声明与实现通常不强制按单行分隔，可按类型和名称分行对齐。
