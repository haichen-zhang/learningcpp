# Day 5 学习总结：C++ 模板与泛型编程

> 14 天 C++ 速成 + 数据结构入门计划 | C++17 | Day 5 已完成

学习目标：在已掌握指针、动态内存、类与封装的基础上，将固定类型的数组工具和动态数组升级为泛型实现，为后续链表、栈、队列、树打基础。

## 1. 学习成果与成绩

| 练习 | 首次得分 | 修改过程 | 最终得分 |
|---|---:|---|---:|
| 通用数组工具函数 | 85 | 85 → 100 | 100 |
| 泛型数据管理器 Box | 56 | 56 → 90 → 88 → 100 | 100 |
| 泛型固定长度动态数组 Array | 73 | 73 → 98 → 100 | 100 |
| Boss：泛型可扩容动态数组 DynamicArray | 90 | 90 → 100 | 100 |
| 平均分 | 76 | — | 100 |

- 四道练习全部通过（以上为课程中的评分记录）。
- 新增的 `insert()` 算法首次提交即正确。
- 已能够独立实现支持 `int`、`double`、`char`、`string` 等常见类型的教学级泛型动态数组。
- 计划进度：5/14 天（35.7%）。

## 2. 函数模板

### 2.1 基本语法

```cpp
template <typename T>
T getMax(T a, T b)
{
    return a > b ? a : b;
}
```

`T` 是类型参数，不是普通变量。编译器在编译阶段进行模板实参推导，并按需实例化对应函数。

```cpp
getMax(10, 20);               // T = int，结果 20
getMax(3.14, 2.71);           // T = double，结果 3.14
getMax<double>(10, 3.14);     // 显式指定 T = double，结果 10.0
// getMax(10, 3.14);          // 推导冲突，不能编译
```

模板不是无条件支持所有类型：`getMax()` 要求元素能够使用 `>` 比较。

### 2.2 每个函数都要写 template 吗？

| 场景 | 是否需要单独声明 `template <typename T>` |
|---|---|
| 独立函数模板 | 需要 |
| 独立类模板 | 需要 |
| 类模板内部的普通成员函数 | 不需要 |
| 类模板普通成员函数的类外定义 | 需要 |

`template <class T>` 与 `template <typename T>` 在声明类型模板参数时等价；本课程统一使用 `typename`。

### 2.3 泛型参数与局部变量

| 写法 | 含义 |
|---|---|
| `T value` | 值传递 / T 类型变量 |
| `T& value` | 可修改的引用参数（可用于输出数据） |
| `const T& value` | 只读引用，避免参数传递时额外复制 |
| `T* data` | 指向 T 类型对象的指针 |
| `const T* arr` | 通过该指针只读访问元素 |

**泛型化不仅涉及参数和返回值，还涉及函数内部保存元素的局部变量。**

练习 1 最初将最大值声明为 `int max`，导致 `double` 精度丢失、`string` 无法编译。正确写法是 `T max = arr[0];`。

## 3. 类模板与泛型初始化

```cpp
template <typename T>
class Box
{
private:
    T data{};
    bool hasValue = false;
public:
    Box() = default;
    Box(const T& value) : data(value), hasValue(true) {}
    void set(const T& value)
    {
        data = value;
        hasValue = true;
    }
    bool get(T& value) const
    {
        if (isEmpty()) return false;
        value = data;
        return true;
    }
    bool isEmpty() const { return !hasValue; }
    void clear() { hasValue = false; }
    bool equals(const T& value) const
    {
        return !isEmpty() && data == value;
    }
    void print() const
    {
        if (isEmpty()) std::cout << "Empty\n";
        else std::cout << data << '\n';
    }
};
```

上面是与最终通过版本功能等价的简化示例（需要包含 `<iostream>`，使用字符串时包含 `<string>`）。

- `Box<int>` 与 `Box<double>` 是不同的类类型；两个 `Box<int>` 对象属于同一个类类型。
- `T data{};` 对 `int`、`double`、`bool`、`char` 分别初始化为 `0`、`0.0`、`false`、`'\0'`，对 `std::string` 初始化为空字符串。其他类类型的行为取决于自身的初始化规则。
- `T{}` 可以用来产生相应类型的值初始化对象；不能假设任意 T 都能使用 `data = 0`。
- 多个类型参数：`template <typename T1, typename T2>`，已了解，不要求熟练掌握。

### 3.1 类外定义（已了解）

```cpp
template <typename T>
class BoxExample
{
private:
    T data{};
public:
    T get() const;
};

template <typename T>
T BoxExample<T>::get() const
{
    return data;
}
```

模板的完整定义通常放在头文件中，供编译器实例化；暂不深入分文件编译。

### 3.2 数据与有效状态必须分离

`data` 负责保存数据，`hasValue` 决定数据是否有效。

| 操作 | hasValue |
|---|---|
| 默认构造 | false |
| 有参构造 / set() | true |
| clear() | false |
| get() / equals() / isEmpty() / print() | 不改变 |

整数 `0` 和空字符串都是合法数据，不能用它们判断盒子是否为空。动态数组同理：是否为空由 `size` 决定，而不是由元素值决定。

### 3.3 短路求值

```cpp
return !isEmpty() && data == value;
```

内置逻辑与 `&&` 先判断左边，如果左边为 false，右边不会执行。先检查合法性，再读取数据。

后续链表中的典型应用：

```cpp
if (p != nullptr && p->data == value)
{
    // p 不为空，才访问节点
}
```

布尔表达式可直接作为返回值，不必写 `condition ? true : false`。

## 4. 泛型动态内存与资源管理

```cpp
T* data = new T[n]{};
delete[] data;
```

`new T[n]{}` 返回 `T*`，并初始化数组元素。`new T[n]` 对类类型会构造对象，但对基本类型不保证数值初始化。

| 成员或参数 | 正确类型 |
|---|---|
| 数据指针 | `T*` |
| 交换临时变量 | `T` |
| 添加、插入、修改、查找的值参数 | `const T&` |
| 获取元素的输出参数 | `T&` |
| size、capacity、index、循环计数器 | `int`（本课程设计） |
| 操作是否成功 | `bool` |

管理原始动态数组的类必须保证资源所有权安全。现阶段禁止拷贝，而不是实现深拷贝：

```cpp
DynamicArray(const DynamicArray&) = delete;
DynamicArray& operator=(const DynamicArray&) = delete;
```

否则默认浅拷贝可能使两个对象共享同一块内存，导致重复释放。`delete[] nullptr` 是安全的。

## 5. 四道练习的核心设计思路

### 练习 1：通用数组工具函数

- `findMax()`：以首元素作为初始最大值，使用 T 类型的局部变量。前提是长度大于 0。
- `find()`：从左向右查找，第一次匹配立即返回下标，失败返回 -1。
- `reverse()`：双指针从首尾向中间移动，使用 `T temp` 原地交换，空数组与单元素数组无需特殊处理。
- `print()`：使用只读指针遍历元素。

### 练习 2：Box<T>

- 使用 `data` 和 `hasValue` 管理单个元素及有效状态。
- `get()` 失败时不修改输出参数，成功时返回 true。
- `equals()` 先判断非空，再比较元素。
- `clear()` 只修改有效状态，不要求立即销毁内部对象。

### 练习 3：Array<T>

- 固定长度动态数组，`n > 0` 时分配并初始化 n 个元素，否则 `size = 0`、`data = nullptr`。
- 实现 set、get、find、fill、reverse、getSize、isEmpty、print。
- 析构函数只释放内存；禁止拷贝构造与拷贝赋值。
- 空数组不应发生非法访问，输出 `Empty`。

### Boss：DynamicArray<T>

- `size` 表示有效元素数量，`capacity` 表示已分配容量，初始 size 为 0。
- 初始容量默认 4，非法容量也回退为 4。
- 类不变量：`0 <= size && size <= capacity`、`capacity > 0`、`data != nullptr`（成功构造且正常使用期间）。
- 满容量时扩容至两倍：申请、复制有效元素、释放旧数组、更新指针和容量，size 保持不变。
- 插入从后向前移动；删除从前向后移动；反转只处理有效元素。
- `clear()` 仅设置 size 为 0，不缩减容量。

### 插入与删除的下标区别

| 操作 | 合法范围 |
|---|---|
| get / set / remove | `0 <= index && index < size` |
| insert | `0 <= index && index <= size` |

插入时，index 等于 size 代表尾部插入；空数组也允许在下标 0 插入。

```cpp
// 插入：先保证有剩余容量，再从后向前移动
for (int i = size - 1; i >= index; i--)
    data[i + 1] = data[i];

// 删除：先验证下标，再从前向后移动
for (int i = index; i < size - 1; i++)
    data[i] = data[i + 1];
```

例如 `[10,20,30,40]` 插入下标 1、值 99，结果 `[10,99,20,30,40]`。如果插入时从前往后复制，将覆盖尚未移动的数据。

## 6. Boss 题最终通过版本（完整类代码）

以下保留用户最终提交的实现逻辑，仅统一部分排版。可以保存为 C++ 源文件，并附上后面的测试 main 编译运行。

```cpp
#include <iostream>
#include <string>
using namespace std;

template <typename T>
class DynamicArray
{
private:
    T* data;
    int size;
    int capacity;

    void expand()
    {
        int newcapacity = 2 * capacity;
        T* newdata = new T[newcapacity];
        for (int i = 0; i < size; i++)
        {
            newdata[i] = data[i];
        }
        delete[] data;
        data = newdata;
        capacity = newcapacity;
    }

public:
    DynamicArray(const DynamicArray&) = delete;
    DynamicArray& operator=(const DynamicArray&) = delete;

    DynamicArray()
    {
        data = new T[4]{};
        size = 0;
        capacity = 4;
    }

    DynamicArray(int n)
    {
        if (n <= 0)
        {
            data = new T[4]{};
            size = 0;
            capacity = 4;
        }
        else
        {
            data = new T[n]{};
            size = 0;
            capacity = n;
        }
    }

    ~DynamicArray()
    {
        delete[] data;
    }

    void add(const T& value)
    {
        if (size == capacity)
        {
            expand();
        }
        data[size] = value;
        size++;
    }

    bool insert(int index, const T& value)
    {
        if (index < 0 || index > size)
        {
            return false;
        }
        if (size == capacity)
        {
            expand();
        }
        for (int i = size - 1; i >= index; i--)
        {
            data[i + 1] = data[i];
        }
        data[index] = value;
        size++;
        return true;
    }

    bool remove(int index)
    {
        if (index < 0 || index >= size)
        {
            return false;
        }
        for (int i = index; i < size - 1; i++)
        {
            data[i] = data[i + 1];
        }
        size--;
        return true;
    }

    bool set(int index, const T& value)
    {
        if (index < 0 || index >= size)
        {
            return false;
        }
        data[index] = value;
        return true;
    }

    bool get(int index, T& value) const
    {
        if (index < 0 || index >= size)
        {
            return false;
        }
        value = data[index];
        return true;
    }

    int find(const T& value) const
    {
        for (int i = 0; i < size; i++)
        {
            if (data[i] == value)
            {
                return i;
            }
        }
        return -1;
    }

    void reverse()
    {
        int left = 0;
        int right = size - 1;
        while (left < right)
        {
            T temp = data[left];
            data[left] = data[right];
            data[right] = temp;
            left++;
            right--;
        }
    }

    int getSize() const { return size; }
    int getCapacity() const { return capacity; }
    bool isEmpty() const { return size == 0; }
    void clear() { size = 0; }

    void print() const
    {
        if (isEmpty())
        {
            cout << "Empty" << endl;
        }
        else
        {
            for (int i = 0; i < size; i++)
            {
                cout << data[i] << " ";
            }
            cout << endl;
        }
    }
};
```

### 简短复习测试

```cpp
int main()
{
    cout << boolalpha;
    DynamicArray<int> a(2);
    a.add(10);
    a.add(20);
    a.insert(1, 99); // 扩容到 4
    a.print();
    cout << a.getCapacity() << endl;
    a.remove(0);
    a.reverse();
    a.print();
    int value = -1;
    cout << a.get(0, value) << ' ' << value << endl;
    a.clear();
    a.print();
    cout << a.getCapacity() << endl;

    DynamicArray<string> b(1);
    b.add("Apple");
    b.insert(0, "Banana");
    b.print();

    DynamicArray<int> c(0), d(-5);
    cout << c.getCapacity() << ' ' << d.getCapacity() << endl;
    return 0;
}
```

预期结果（忽略行末空格）：

```text
10 99 20
4
20 99
true 20
Empty
4
Banana Apple
4 4
```

### 6.1 可选优化（已了解，不要求修改）

```cpp
DynamicArray(int n)
{
    capacity = n > 0 ? n : 4;
    size = 0;
    data = new T[capacity]{};
}
DynamicArray() : DynamicArray(4) {}
```

第二个是委托构造函数，可以减少重复初始化代码。

### 6.2 当前实现的范围与限制

这是教学级容器，不等同于工业级 `std::vector`。

- `new T[capacity]` 要求元素能够默认初始化并正常销毁；复制元素要求支持相应赋值；`find()` 要求支持 `==`；`print()` 要求支持流输出 `<<`。
- `remove()` 与 `clear()` 属于逻辑删除；所有 capacity 个已构造元素仍然存在，直到相应数组被释放，不保证立即释放被删除元素持有的资源。
- 尚未实现深拷贝、移动语义、迭代器、下标运算符重载、精细对象生命周期管理。
- 未处理极端容量导致的整数溢出，也未完善元素复制抛出异常时的资源管理。属于后续进阶内容，不影响本阶段正常使用。

## 7. 时间复杂度预习（Day 6 将系统学习）

设 n 为有效元素数量；暂将单次元素赋值、比较和交换等视为常数开销。

| 操作 | 时间复杂度 |
|---|---|
| get / set / getSize / getCapacity / isEmpty / clear | O(1) |
| add（无需扩容） | O(1) |
| add（触发扩容） | O(n) |
| add（容量每次翻倍，连续添加的均摊） | O(1) |
| expand（满容量触发） | O(n) |
| insert / remove（最坏情况） | O(n) |
| find（最坏情况） | O(n) |
| reverse / print | O(n) |

当前数组的存储空间为 O(capacity)，扩容时需要额外分配新数组。reverse 使用一个临时元素，按元素操作模型额外空间为 O(1)。如果 T 是字符串等复杂对象，其赋值和比较的实际成本还与元素自身大小有关。

尚未系统学习大 O 分析、对数复杂度、空间复杂度和均摊分析的推导，这些是 Day 6 的重点。

## 8. 个人易错点与修正方法

| 易错点 | 修正方法 |
|---|---|
| 泛型局部变量仍用 int | 保存元素的变量使用 T；计数、下标仍使用 int |
| 在构造函数里再次声明 `T data{}` 或 `T* data` | 直接给已有成员赋值，或使用成员初始化列表 |
| 将 `new T[n]` 的结果当作 T | 它返回 T* |
| `data == 0` 判断空盒子 | 用 hasValue 判断有效状态 |
| 默认构造错误地令 hasValue 为 true | 空盒子的初始状态为 false |
| 混淆 `=` 与 `==` | 前者赋值，后者比较 |
| bool 函数成功路径返回 false 或遗漏返回值 | 分别检查成功、失败路径 |
| equals 先读数据，再检查有效性 | 先检查非空，利用短路求值 |
| 复用算法时残留旧变量名 arr | 检查与当前成员名 data 是否一致 |
| 忘记处理零或负初始容量 | 在申请内存前统一校验，非法容量回退到 4 |
| 忘记禁止浅拷贝 | 原始指针所有者显式删除拷贝构造与拷贝赋值 |
| 析构、扩容时留下调试 cout | 正式提交前删除未要求的输出 |
| 遗漏 const、边界检查、delete[] | 本日明显改善，继续保持自查 |

### 提交代码前自查

- [ ] 类型参数、指针与局部变量类型是否正确？
- [ ] 是否重复声明了同名成员，造成变量遮蔽？
- [ ] 构造函数是否初始化全部成员并维护类不变量？
- [ ] 所有下标是否合法，插入与删除的边界是否区分？
- [ ] 所有 bool 返回路径、const 声明是否正确？
- [ ] new[] / delete[] 是否配对，原始指针所有者是否禁止浅拷贝？
- [ ] 是否残留旧变量名或调试输出？
- [ ] 是否测试空、单元素、重复值、非法输入、扩容及不同元素类型？

## 9. Day 6 学习衔接

下一课：时间复杂度与空间复杂度，先掌握分析方法，再正式学习链表等数据结构。

| 内容 | 预计时间 |
|---|---:|
| 时间复杂度基本概念 | 20 分钟 |
| 常见复杂度及计算方法（包含循环与二分查找） | 25 分钟 |
| 空间复杂度 | 15 分钟 |
| 动态数组均摊复杂度 | 15 分钟 |
| 分析与编程练习 | 35 分钟 |
| 合计 | 110 分钟 |

教学方式：分部分讲解，完成一部分后暂停；练习逐题发布、独立编写、提交代码、批改评分、修改通过后再进入下一题。不提前公布完整答案。
