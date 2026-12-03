# pybind11 快速上手模板

> 用途：把 C++ 函数/类暴露给 Python 调用。改代码只动 `mod.cpp`，编译只跑 `./build.sh`。

## 一、C++ 代码模板（mod.cpp）

```cpp
#include <pybind11/pybind11.h>
namespace py = pybind11;

// 1. 写你的 C++ 函数
int add(int a, int b) {
    return a + b;
}

// 2. 暴露给 Python
PYBIND11_MODULE(quantum, m) {
    m.doc() = "quantum module";             // 模块说明（可选）
    m.def("add", &add, "add two numbers");  // 暴露函数
}

```

**新增函数只需两步：**

1. 在 `PYBIND11_MODULE` 上方写 C++ 函数
2. 花括号里加一行：`m.def("Python里的名字", &C++函数名, "说明");`

## 二、编译脚本（build.sh）

```bash
#!/bin/bash
# pybind11 编译脚本

# 清理旧的 .so 文件
rm -f quantum*.so

# 编译
g++ -O3 -Wall -shared -std=c++14 -fPIC \
     $ (python3 -m pybind11 --includes) \
    mod.cpp -o quantum $ (python3-config --extension-suffix)

# 检查结果
if [  $ ? -eq 0 ]; then
    echo "✅ 编译成功"
    ls -lh quantum*.so
else
    echo "❌ 编译失败"
fi

```

首次使用需赋权：

```bash
chmod +x build.sh
./build.sh

```

### 编译参数速记

| 参数 | 作用 |
|---|---|
| `-shared` | 生成共享库 .so，不是可执行文件（所以不需要 main） |
| `-fPIC` | 位置无关代码，共享库必需 |
| `-O3` | 最高优化级别，不加会慢 |
| `-std=c++14` | pybind11 最低要求 C++14 |
| `$(python3 -m pybind11 --includes)` | 自动带上 pybind11 + Python.h 的头文件路径 |
| `$(python3-config --extension-suffix)` | 自动生成 `.cpython-311-x86_64-linux-gnu.so` 后缀 |

## 三、Python 调用（test.py）

```python
import quantum

print(quantum.add(3, 4))   # 7
help(quantum)              # 查看模块帮助

```

## 四、暴露 C++ 类

```cpp
#include <pybind11/pybind11.h>
namespace py = pybind11;

class Calculator {
public:
    Calculator() {}
    int add(int a, int b) { return a + b; }
    int sub(int a, int b) { return a - b; }
};

PYBIND11_MODULE(quantum, m) {
    py::class_<Calculator>(m, "Calculator")
        .def(py::init<>())              // 构造函数
        .def("add", &Calculator::add)   // 方法
        .def("sub", &Calculator::sub);
}

```

```python
import quantum
calc = quantum.Calculator()
print(calc.add(3, 4))   # 7

```

## 五、常用命令

| 操作 | 命令 |
|---|---|
| 编译 | `./build.sh` |
| 清理 | `rm -f quantum*.so` |
| 测试 | `python3 -c "import quantum; print(quantum.add(3,4))"` |
| 查帮助 | `python3 -c "import quantum; help(quantum)"` |
| 找 Python.h | `find / -name "Python.h" 2>/dev/null` |

## 六、关键概念

- **没有 main 函数**：编译产物是 `.so` 共享库，入口在 Python 解释器那边，`PYBIND11_MODULE` 宏会自动生成 `PyInit_quantum()`。
- **`m` vs `"add"`**：`m` 是 C++ 侧的注册工具（可任意改名）；`"add"` 是 Python 侧看到的名字（改名后 Python 调用要同步改）。
- **模块名必须一致**：`PYBIND11_MODULE(quantum, m)` 的第一个参数，必须和 `.so` 文件名开头一致，否则 `import` 失败。
