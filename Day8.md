# Day 8 学习总结：泛型双向链表

> 14 天 C++ 速成 + 数据结构入门计划 | C++17 | 已结课

## 1. 学习档案

- 学习背景：有 C 语言基础，每天学习约 1.5～2 小时。
- 今日主题：双向链表（Doubly Linked List）。
- 总体进度：8/14（57.14%）。
- 今日仅完成一道综合 Boss 大题，无分级小练习、无独立理论题。
- 下一课：Day 9 栈（Stack），为上一轮课程预告的安排。

## 2. 成绩记录

| 项目 | 首次提交 | 第一次返工 |
|---|---:|---:|
| 综合 Boss | 89 | 100 |
| 验收结果 | 未通过 | 通过 |

| 指标 | 结果 |
|---|---:|
| 首次平均分 | 89.00 |
| 最终平均分 | 100.00 |
| 首次通过率（按题目数） | 0% |
| 最终通过率（按题目数） | 100% |
| 返工次数 | 1 |
| 提交次数 | 2 |
| 完成题目数 | 1/1 |

### 分项评分

| 项目 | 首次 | 最终 | 满分 |
|---|---:|---:|---:|
| 类模板、构造与资源管理 | 8 | 10 | 10 |
| 头插、尾插、指定位置插入 | 15 | 15 | 15 |
| 双向定位与 const 重载 | 10 | 10 | 10 |
| 统一删除及按位置删除 | 15 | 15 | 15 |
| 按值删除与批量删除 | 15 | 15 | 15 |
| 查询、修改及双向遍历 | 4 | 10 | 10 |
| 原地反转 | 10 | 10 | 10 |
| 结构不变量检查 | 5 | 5 | 5 |
| 边界、泛型及内存安全 | 7 | 10 | 10 |
| 合计 | 89 | 100 | 100 |

## 3. 核心知识点

### 3.1 双向链表结构与不变量

每个节点保存 `data`、`prev`、`next`；链表维护 `head`、`tail`、`size`。双向链表增加一个前驱指针，以额外空间换取双向遍历和 O(1) 尾删。

- 空链表：`head == nullptr && tail == nullptr && size == 0`。
- 单节点：`head == tail`，且两个链接指针均为空，`size == 1`。
- 非空：`head->prev == nullptr`，`tail->next == nullptr`。
- 对每个有效节点 p，若其 next 存在，则 `p->next->prev == p`；若其 prev 存在，则 `p->prev->next == p`。
- 无环，实际节点数等于 size，正反遍历覆盖同一批节点。

### 3.2 插入与双向定位

头插、尾插需同时维护两个方向的连接；空链表首次插入同时设置 head 和 tail。中间插入先定位前驱 pre 和当前节点 cur，再连接：

```cpp
node->prev = pre;
node->next = cur;
pre->next = node;
cur->prev = node;
++size;
```

`insert` 合法索引为 `[0, size]`；`get`、`set`、`removeAt` 为 `[0, size)`。边界插入复用 pushFront/pushBack，不能重复更新 size。

`getNode` 使用 `index < size / 2` 选择较近的一端；从头部移动 index 次，从尾部移动 size - 1 - index 次。最坏移动次数为 floor((n-1)/2)，仍为 O(n)。提供两个重载：

```cpp
Node* getNode(int index);
const Node* getNode(int index) const;
```

### 3.3 统一删除与批量删除

`deleteNode` 的前置条件：cur 是当前链表中的有效节点。

```cpp
Node* pre = cur->prev;
Node* next = cur->next;
if (pre != nullptr) pre->next = next;
else head = next;
if (next != nullptr) next->prev = pre;
else tail = pre;
delete cur;
--size;
```

两个独立的 if 即可统一处理头节点、尾节点、中间节点及唯一节点。所有单节点删除复用此函数。

`remove` 删除首次匹配；`removeAll` 返回实际删除数量。批量删除必须先保存 `cur->next`，删除后只能使用保存的地址继续遍历，不能再访问 cur。一次遍历 O(n)，避免重复查找引起 O(n²)。

### 3.4 原地反转

交换每个节点的 prev 和 next，最后交换 head、tail。不能在交换后仍沿新的 next 访问原来的后继。最终代码先保存原 next 再交换，size 保持不变，不新建或释放节点，不交换数据域。

```cpp
Node* cur = head;
while (cur != nullptr) {
    Node* next = cur->next;
    cur->next = cur->prev;
    cur->prev = next;
    cur = next;
}
Node* temp = head;
head = tail;
tail = temp;
```

### 3.5 结构检查与资源管理

`checkInvariant()` 检查 size 非负、空链表状态、首尾边界、逐节点 prev 一致性、实际节点数与最后节点。遍历计数达到 size 时仍未结束即返回 false，避免环导致无限遍历。该检查以节点地址有效为前提，不能独立证明不存在悬空指针。

RAII：构造函数初始化成员；析构函数调用 clear；每个 new Node 对应一次 delete；禁用拷贝构造和拷贝赋值，避免浅拷贝导致重复释放。clear 后链表可重新使用。

## 4. Boss 接口与复杂度

| 接口 | 最坏时间复杂度 |
|---|---|
| pushFront / pushBack | O(1) |
| popFront / popBack | O(1) |
| deleteNode | O(1) |
| getNode / insert / removeAt | O(n) |
| get / set / find / contains | O(n) |
| remove / removeAll | O(n) |
| printForward / printBackward | O(n) |
| reverse / clear / checkInvariant | O(n) |
| getSize / empty | O(1) |

上述操作的辅助空间复杂度均为 O(1)，链表总空间 O(n)。假设单次节点分配、数据复制、比较等操作为常数成本。

## 5. 首次失分与返工复盘

首次 89 分，主要为语言细节问题；静态检查未发现核心链表算法逻辑错误。第一次返工修复以下全部问题：

| 问题 | 正确做法 |
|---|---|
| 重复声明禁用拷贝构造函数 | 只保留一处 `= delete` |
| 重复声明禁用拷贝赋值运算符 | 只保留一处 `= delete` |
| find 中 `count++:` | 使用分号 `count++;` |
| get 为 const 成员函数，却用 Node* 接收 const getNode 的返回值 | 使用 `const Node* cur = getNode(index);` |
| find、contains、printForward、printBackward 使用可修改节点的指针 | 使用 `const Node*` 加强只读保护 |

共四处编译阻碍及四处只读指针规范问题。后四处本身不一定导致编译失败，因为 const 成员函数不会自动将成员指针所指对象变为 const。

非扣分优化：`contains(value)` 可以直接返回 `find(value) != -1`，减少重复逻辑。

建议：分阶段编译，测试程序主动实例化模板成员函数；修改操作使用可修改节点指针，只读操作使用指向 const 节点的指针。

## 6. 实际验收记录

本次整理时重新运行了已有测试程序，并使用 GCC 14.2.0 对最终代码重新进行 C++17 编译（`-Wall -Wextra -Wpedantic -O2`），无警告，全部功能测试通过。

| 项目 | 结果 |
|---|---|
| 8 组原题测试（插入、查询、删除、批量删除、反转、空链表、string、double） | 8/8 通过 |
| 隐藏边界测试 | 5 组通过，包含单节点五种删除方式、全部匹配删除、重复 clear、重复值、二次反转、极端非法索引及双向索引 |
| 泛型测试 | int / double / string 通过 |
| const 只读接口与编译期禁用拷贝检查 | 通过 |
| 随机操作对照 std::vector | 20,000 次通过 |
| 大规模节点测试 | 100,000 节点通过 |
| 人为破坏结构检查 | 8/8 通过 |
| ASan / UBSan / 内存泄漏检测 | 已有检测版程序重新运行，未报告错误 |
| 复杂度静态检查 | 符合题目要求 |

随机测试逐操作检查返回值、正反向输出、节点数据、size、empty 和结构不变量。结构异常测试人为破坏 prev、首尾链接、内部环、size 及 tail，随后恢复结构以安全释放。测试结果不保证任意输入或恶意破坏下的绝对安全。

## 7. 累计课程进度

| Day | 内容 | 状态 |
|---|---|---|
| 1 | 基础语法、输入输出、string、函数、bool | 完成 |
| 2 | 引用、const、const 引用、vector | 完成 |
| 3 | 指针、nullptr、栈堆、new/delete、动态数组、扩容 | 完成 |
| 4 | 类、封装、构造析构、this、初始化列表、RAII、禁用拷贝 | 完成 |
| 5 | 函数模板、类模板、DynamicArray<T> | 完成 |
| 6 | 复杂度、线性与二分查找、均摊复杂度、倍增扩容 | 完成 |
| 7 | 泛型单链表、批量删除、原地反转 | 完成 |
| 8 | 泛型双向链表、双向定位、统一删除、结构检查 | 完成 |
| 9 | 栈（Stack） | 待开始 |
| 10～14 | 后续课程 | 待学习 |

Day 7 成绩：练习 1～3 均 100；Boss 80 → 96 → 100；首次平均 95，最终平均 100，首次通过率 75%，最终通过率 100%，返工 2 次。Day 8 起改为每天一道 Boss，不再安排分级练习。

## 8. 最终通过代码（排版整理版）

以下保留最终提交的实现逻辑，来自实际验收使用的源文件。

```cpp
#include <iostream>
using namespace std;
template <typename T>
class DoublyLinkedList
{
private:
    struct Node
    {
        T data;
        Node *prev;
        Node *next;
        Node(const T &value) : data(value), prev(nullptr), next(nullptr) {}
    };
    Node *head;
    Node *tail;
    int size;
    Node *getNode(int index)
    {
        if (index < 0 || index >= size) { return nullptr; }
        if (index < size / 2) {
            Node *cur = head;
            for (int i = 0; i < index; ++i) { cur = cur->next; }
            return cur;
        } else {
            Node *cur = tail;
            for (int i = size - 1; i > index; --i) { cur = cur->prev; }
            return cur;
        }
    }
    const Node* getNode(int index) const
    {
        if (index < 0 || index >= size) { return nullptr; }
        if (index < size / 2) {
            const Node *cur = head;
            for (int i = 0; i < index; ++i) { cur = cur->next; }
            return cur;
        } else {
            const Node *cur = tail;
            for (int i = size - 1; i > index; --i) { cur = cur->prev; }
            return cur;
        }
    }
    void deleteNode(Node *cur)
    {
        Node *pre = cur->prev;
        Node *next = cur->next;
        if (pre != nullptr) { pre->next = next; } else { head = next; }
        if (next != nullptr) { next->prev = pre; } else { tail = pre; }
        delete cur;
        --size;
    }
public:
    DoublyLinkedList() : head(nullptr), tail(nullptr), size(0) {}
    DoublyLinkedList(const DoublyLinkedList &) = delete;
    DoublyLinkedList &operator=(const DoublyLinkedList &) = delete;
    ~DoublyLinkedList() { clear(); }
    void clear() {
        while (head != nullptr) { Node *temp = head; head = head->next; delete temp; }
        tail = nullptr;
        size = 0;
    }
    int getSize() const { return size; }
    bool empty() const { return size == 0; }
    void pushFront(const T &value) {
        Node *node = new Node(value);
        if (head == nullptr) { head = node; tail = node; }
        else { node->next = head; head->prev = node; head = node; }
        ++size;
    }
    void pushBack(const T &value) {
        Node *node = new Node(value);
        if (tail == nullptr) { head = node; tail = node; }
        else { node->prev = tail; tail->next = node; tail = node; }
        ++size;
    }
    bool insert(int index, const T &value) {
        if (index < 0 || index > size) { return false; }
        if (index == 0) { pushFront(value); return true; }
        if (index == size) { pushBack(value); return true; }
        Node *cur = getNode(index);
        Node *pre = cur->prev;
        Node *node = new Node(value);
        node->prev = pre;
        node->next = cur;
        pre->next = node;
        cur->prev = node;
        ++size;
        return true;
    }
    bool popFront() { if (head == nullptr) { return false; } deleteNode(head); return true; }
    bool popBack() { if (tail == nullptr) { return false; } deleteNode(tail); return true; }
    bool removeAt(int index) {
        if (index < 0 || index >= size) { return false; }
        Node *cur = getNode(index); deleteNode(cur); return true;
    }
    bool remove(const T &value) {
        Node *cur = head;
        while (cur != nullptr) { if (cur->data == value) { deleteNode(cur); return true; } cur = cur->next; }
        return false;
    }
    int removeAll(const T &value) {
        int count = 0; Node *cur = head;
        while (cur != nullptr) { Node *next = cur->next; if (cur->data == value) { deleteNode(cur); ++count; } cur = next; }
        return count;
    }
    void reverse() {
        Node *cur = head;
        while (cur != nullptr) { Node *next = cur->next; cur->next = cur->prev; cur->prev = next; cur = next; }
        Node *temp = head; head = tail; tail = temp;
    }
    bool checkInvariant() const {
        if (size < 0) { return false; }
        if (size == 0) { return head == nullptr && tail == nullptr; }
        if (head == nullptr || tail == nullptr) { return false; }
        if (head->prev != nullptr || tail->next != nullptr) { return false; }
        const Node *cur = head; const Node *pre = nullptr; int count = 0;
        while (cur != nullptr) { if (count >= size) { return false; } if (cur->prev != pre) { return false; } pre = cur; cur = cur->next; ++count; }
        return count == size && pre == tail;
    }
    bool get(int index, T& value) const {
        const Node* cur=getNode(index);
        if(cur==nullptr) { return false; }
        value=cur->data; return true;
    }
    bool set(int index, const T& value) {
        Node* cur=getNode(index); if(cur==nullptr) { return false; } cur->data=value; return true;
    }
    int find(const T& value) const {
        const Node *cur = head; int count=0;
        while (cur != nullptr) { if (cur->data == value) { return count; } cur = cur->next; count++; }
        return -1;
    }
    bool contains(const T& value) const {
        const Node *cur = head;
        while (cur != nullptr) { if (cur->data == value) { return true; } cur = cur->next; }
        return false;
    }
    void printForward() const {
        const Node* cur=head; while(cur!=nullptr) { cout<<cur->data<<" "; cur=cur->next; } cout<<endl;
    }
    void printBackward() const {
        const Node* cur=tail; while(cur!=nullptr) { cout<<cur->data<<" "; cur=cur->prev; } cout<<endl;
    }
};

```
