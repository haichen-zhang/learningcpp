# Day 4 学习总结：结构体、类与动态数组封装

- 学习计划：14 天 C++ 速成 + 数据结构入门
- 标准：C++17
- Day 4 状态：已完成，4/4 道编程练习通过课程复查
- 总进度：4/14（28.6%）
- 核心成果：独立实现具有自动扩容、封装和自动内存释放能力的 `DynamicArray` 类。

## 1. 今日知识地图

| 部分 | 内容 | 状态 |
|---|---|---|
| 1 | `struct`、成员变量、成员函数、对象、`.` 与 `->` | 已完成 |
| 2 | `class`、`public`、`private`、封装、类不变量 | 已完成 |
| 3 | 构造函数、析构函数、`this`、初始化列表、RAII、禁止复制 | 已完成 |
| 4 | 综合实现可扩容动态整数数组类 | 已完成 |

## 2. struct 与 class

C 的结构体主要用于组合数据，通常由外部函数操作；C++ 的结构体和类都可以组合数据和成员函数。

| 对比 | C 的 struct | C++ 的 struct | C++ 的 class |
|---|---|---|---|
| 成员变量 | 支持 | 支持 | 支持 |
| 成员函数 | 不支持 | 支持 | 支持 |
| 成员默认初始化 | 不支持 | 支持 | 支持 |
| 访问控制 | 不支持 | 支持 | 支持 |
| 构造和析构 | 不支持 | 支持 | 支持 |
| 默认成员访问权限 | 无语言级访问控制 | public | private |

C++ 中 `struct` 与 `class` 还有默认继承权限的区别，当前不要求学习。

```cpp
#include <iostream>
using namespace std;

struct Point
{
    int x = 0;
    int y = 0;

    void move(int dx, int dy)
    {
        x += dx;
        y += dy;
    }

    void print() const
    {
        cout << x << " " << y << endl;
    }
};

int main()
{
    Point a, b;
    a.move(3, 4);
    Point* p = &a;
    p->move(2, -1);
    a.print();
    b.print();
}
```

预期输出：

```text
5 3
0 0
```

- `Point` 是类型，`a`、`b` 是对象；普通非静态成员变量各自独立。
- `a.move()` 通过对象调用；`p->move()` 通过指针调用，等价于 `(*p).move()`。
- `p` 指向已有局部对象，并未通过 `new` 分配内存，不应 `delete p`。
- `->` 只能用于指向有效对象的指针。

## 3. 封装与类不变量

`private` 限制外部直接访问，`public` 提供操作接口。私有成员函数适合隐藏内部算法，例如扩容。Getter 用于查询数据，Setter 用于受控修改；不必为每个成员提供 Setter。

类不变量：对象在成功构造后、正常公开操作前后应满足的约束。

| Player | DynamicArray |
|---|---|
| `0 <= hp <= maxHp` | `0 <= size <= capacity` |
| 外部不能任意设置生命值 | 外部不能任意设置长度与容量 |
| 非法操作保持状态不变 | 非法下标操作保持状态不变 |

角色死亡不能通过 `heal()` 复活，是额外的操作规则。对于动态数组，`capacity >= 1`，`data` 指向对象独立拥有的有效存储空间，只有 `[0, size)` 是有效元素范围。

### const 成员函数

```cpp
int getSize() const
{
    return size;
}

bool isEmpty() const
{
    return size == 0;
}
```

后置 `const` 限制通过当前对象修改普通非静态成员。对于指针成员 `int* data`，它并不会自动保护指向的数组元素，因此只读函数仍需遵守不修改元素的约定。

`return size;` 会把整数转换为布尔值：0 为 false，非 0 为 true，与 `isEmpty()` 的含义相反。

### bool 返回值与引用输出参数

```cpp
bool get(int index, int& value) const
{
    if (index < 0 || index >= size)
        return false;

    value = data[index];
    return true;
}
```

这是动态数组类中的成员函数片段。`bool` 表示成功与否，`value` 传出实际元素。失败时不修改 `value`。后置 `const` 不妨碍修改外部引用参数。不能简单使用 -1 表示获取失败，因为数组可能实际存储 -1。

## 4. 构造函数、this 与初始化

构造函数名称与类名一致，没有返回类型，创建对象时自动调用，可通过不同参数列表重载。

```cpp
class Student
{
private:
    int score = 0;

public:
    Student() {}

    Student(int score)
    {
        this->score = score;
    }
};
```

`this` 是指向当前对象的指针，`this->score` 是成员，右侧 `score` 是参数。同名参数遮蔽成员时，需要明确区分。

也可以将有参构造函数写成 `Student(int score) : score(score) {}`，即成员初始化列表。初始化列表在函数体之前初始化成员，顺序由成员声明顺序决定，而不是列表书写顺序。

`Student s;` 或 `Student s{};` 创建对象；`Student s();` 是函数声明。

私有成员并不会因 `private` 自动得到初始值。可以在声明处提供默认成员初始化，也可以在构造函数初始化列表中初始化，或在构造函数体中先赋值再使用。普通指针、整数不能在未初始化时读取。

## 5. 析构函数、生命周期与 RAII

析构函数名为 `~类名()`，无返回类型、无参数；在 C++17 中一个类只有一个析构函数。它在对象销毁时执行，常用于释放资源。

| 申请 | 释放 |
|---|---|
| `new int` | `delete` |
| `new int[n]` | `delete[]` |

`new int[n]` 不初始化普通整数元素；`new int[n]{}` 或 `new int[n]()` 将元素初始化为 0。固定长度数组需要初始元素全部为 0；可扩容数组初始 `size=0`，无需初始化未使用的空间，但绝不能读取未赋值的元素。

RAII（资源获取即初始化）：对象在构造时取得资源，正常销毁时自动释放。局部对象在正常离开作用域时自动销毁，同一作用域内按构造的逆序析构。通过 `new` 创建的对象仍需要对应的 `delete` 才能触发销毁（这里讨论手动管理的对象）。不要手动调用普通局部对象的析构函数。

### 禁止复制，避免浅拷贝

```cpp
DynamicArray(const DynamicArray&) = delete;
DynamicArray& operator=(const DynamicArray&) = delete;
```

| 表达式 | 含义 |
|---|---|
| `DynamicArray b(a);` | 拷贝构造，新建对象 |
| `DynamicArray b = a;` | 拷贝构造，新建对象 |
| `b = a;` | 拷贝赋值，两个对象已存在 |

`const DynamicArray&` 是原对象的常量引用，参数名可以省略。`operator=` 是赋值运算符函数名，返回引用通常用于支持连续赋值。`= delete` 是禁止使用函数，而不是释放内存。

默认复制会复制指针的地址，而不是数组内容。拥有同一地址的两个对象可能产生悬空指针、重复释放；拷贝赋值还可能导致旧内存泄漏。目前用禁止复制保证安全，不要求实现深拷贝和移动语义。C++17 下 `DynamicArray b = DynamicArray(3);` 不需要实际复制；更直观的写法是 `DynamicArray b(3);`。

## 6. 代码精简技巧

```cpp
cout << (a.set(0, 10) ? "设置成功" : "设置失败") << endl;
```

三目运算符适用于简单二选一，函数只调用一次。重复提示可以封装为普通函数 `void printResult(bool ok)`。如果成功分支还需输出结果、失败分支逻辑不同，保留 `if-else` 更清晰。不要为了减少行数而牺牲可读性。

## 7. 四道练习及复盘

| 练习 | 主要考查 | 已修正的问题 |
|---|---|---|
| 1. 矩形管理器 | struct、成员函数、结构体指针 | 面积和周长函数缺少 const；重复 print |
| 2. 游戏角色生命值管理器 | class、封装、bool、边界 | `hp < 0` 无法拦截 hp=0 的死亡角色；遗漏操作结果和初始状态 |
| 3. 固定长度动态整数数组 IntArray | 构造析构、this、引用、动态数组 | `new[]` 错配 `delete`；get 缺少 const；未禁止复制；测试不完整 |
| 4. Boss：DynamicArray | 可扩容数组与自动资源管理 | 参数遮蔽 capacity；remove 成功路径缺少 return；未禁止复制；查找测试参数错误；状态测试不完整 |

关键错误复盘：

- `hp < 0` 不包含 0，可复用 `!isAlive()` 判断死亡。
- 有参构造函数中 `capacity = 2` 可能修改的是同名参数，实际成员仍为 0；应明确访问 `this->capacity`。
- 非 void 函数（如 bool remove）成功路径不能缺少返回值，否则产生未定义行为。
- 合法下标必须依据 `size`，而不是 `capacity`。
- `get(2, n)` 成功得到 99 后，`get(5, n)` 失败时 `n` 应仍为 99。
- 清空整数动态数组只需设置 `size = 0`，不必循环清零；删除后也无需清零旧末尾。
- 查找成功时可保存返回下标，避免重复调用 `find()`。

## 8. Boss 最终代码（类实现保留，main 为整理后的简短复习测试）

下面保留最终通过版的类逻辑，测试主函数为本笔记重新整理的精简版本，并非原始提交的完整 main。可直接复制到 C++17 编译器中运行。


```cpp
#include <iostream>
using namespace std;

class DynamicArray
{
private:
    int* data = nullptr;
    int size = 0;
    int capacity = 0;

    void expand()
    {
        int newcapacity = 2 * capacity;
        int* newdata = new int[newcapacity];
        for (int i = 0; i < size; i++)
            newdata[i] = data[i];
        delete[] data;
        data = newdata;
        cout << "扩容：" << capacity << " -> " << newcapacity << endl;
        capacity = newcapacity;
    }

public:
    DynamicArray(const DynamicArray&) = delete;
    DynamicArray& operator=(const DynamicArray&) = delete;

    DynamicArray()
    {
        data = new int[2];
        capacity = 2;
    }

    DynamicArray(int capacity)
    {
        if (capacity > 0)
        {
            data = new int[capacity];
            this->capacity = capacity;
        }
        else
        {
            data = new int[2];
            this->capacity = 2;
        }
    }

    ~DynamicArray()
    {
        delete[] data;
        cout << "数组已销毁" << endl;
    }

    void add(int value)
    {
        if (size == capacity)
            expand();
        data[size] = value;
        size++;
    }

    bool remove(int index)
    {
        if (index < 0 || index >= size)
            return false;
        for (int i = index; i < size - 1; i++)
            data[i] = data[i + 1];
        size--;
        return true;
    }

    bool set(int index, int value)
    {
        if (index < 0 || index >= size)
            return false;
        data[index] = value;
        return true;
    }

    bool get(int index, int& value) const
    {
        if (index < 0 || index >= size)
            return false;
        value = data[index];
        return true;
    }

    int find(int value) const
    {
        for (int i = 0; i < size; i++)
        {
            if (data[i] == value)
                return i;
        }
        return -1;
    }

    int getSize() const { return size; }
    int getCapacity() const { return capacity; }
    bool isEmpty() const { return size == 0; }
    void clear() { size = 0; }

    void print() const
    {
        if (isEmpty())
            cout << "数组为空" << endl;
        else
        {
            for (int i = 0; i < size; i++)
                cout << data[i] << " ";
            cout << endl;
        }
    }
};

int main()
{
    DynamicArray a;
    a.print();
    for (int i = 1; i <= 5; i++)
        a.add(i * 10);
    a.print();
    cout << "Size: " << a.getSize() << endl;
    cout << "Capacity: " << a.getCapacity() << endl;
    cout << (a.set(2, 99) ? "设置成功" : "设置失败") << endl;
    int n = 0;
    if (a.get(2, n))
        cout << "获取成功：" << n << endl;
    if (!a.get(5, n))
        cout << "获取失败后n的值：" << n << endl;
    cout << "查找99：" << a.find(99) << endl;
    cout << (a.remove(1) ? "删除成功" : "删除失败") << endl;
    a.print();
    a.clear();
    a.print();
    cout << "Capacity: " << a.getCapacity() << endl;
    a.add(100);
    a.add(200);
    DynamicArray b(0);
    b.add(7);
    a.print();
    b.print();
    return 0;
}
```
