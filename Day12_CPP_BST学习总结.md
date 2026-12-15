# Day 12 学习总结：泛型二叉搜索树（BST）

## 一、学习进度与成绩

- 计划：14 天 C++ 速成 + 数据结构入门
- 编译标准：C++17
- 今日主题：二叉搜索树（Binary Search Tree，BST）
- 实战：一道综合 Boss，自主实现 `BinarySearchTree<T>`
- 验收状态：通过，100 分；无需继续返工
- 总体进度：11/14（78.57%）→ **12/14（85.71%）**，剩余 2 天

| 指标 | 结果 |
|---|---:|
| 首次得分（编译失败后的静态评分） | 72/100 |
| 最终得分 | 100/100 |
| 首次平均分 | 72.00 |
| 最终平均分 | 100.00 |
| 首次通过率（按 Boss 题目计） | 0%（0/1） |
| 最终通过率（按 Boss 题目计） | 100%（1/1） |
| 正式提交次数 | 2 |
| 返工次数 | 1 |
| 分数提升 | 28 |

## 二、知识讲解回顾

### 1. BST 的基本性质

普通二叉树没有固定的数据排列规则；BST 在二叉树结构上增加全局排序不变量。本课拒绝重复元素：任意节点左子树的所有数据严格小于该节点，右子树的所有数据严格大于该节点，左右子树也满足 BST 性质。空树合法。

仅比较直接父子节点不够，例如：

```text
    8
   / \\
  4   12
   \\
    10
```

10 大于 4，却违反祖先 8 的上界。BST 的中序遍历（左、根、右）天然严格递增，不需要额外排序。普通 BST 不自动平衡；插入顺序不同可能使树退化成链表。

泛型比较只依赖严格弱序的 `<`。若 `a < b` 和 `b < a` 均为 false，则两者在排序意义下等价，不必要求 `==`。

### 2. 查找与插入

- 查找：从根出发，目标小则向左，大则向右，等价则成功，到达空指针则失败。最终实现采用迭代查找和 `const Node*`。
- 插入：沿查找路径定位空子树，新建叶子节点；遇到等价元素返回 false，不改变树或 size。
- `Node*` 按值传递只能改变局部指针；`Node*&` 引用 root、left 或 right 等真实入口指针，能直接修改原连接。
- 讲解了三种插入方案：指针引用递归、递归返回新子树根、`Node**` 迭代。最终自主实现使用 `Node*&` 递归。
- 公共 insert 接口只在辅助函数返回 true 时增加一次 size。

### 3. 删除与所有权转移

| 情况 | 处理方式 |
|---|---|
| 叶子 | 入口置空后释放旧节点 |
| 只有左子节点 | 左子树接替入口，释放旧节点 |
| 只有右子节点 | 右子树接替入口，释放旧节点 |
| 有两个子节点 | 摘取中序后继（或前驱），接替目标节点并释放旧节点 |

中序后继是右子树最小节点，没有左子节点，但可能有右子节点；中序前驱是左子树最大节点。复制后继数据法需要 T 支持拷贝赋值，本题不允许此额外约束，因此最终采用移动实际节点的方法。

`detachMin(Node*& node)` 的职责是从非空子树中摘取最小节点：递归向左，找到后保存地址，让其右子树接替原入口，清除摘取节点原来的右连接并返回地址。它不 delete、不修改 size。

双子节点删除的关键顺序：先保存待删除节点，再摘取后继，随后将原左子树和摘取后的右子树连接给后继，更新当前入口，最后释放旧节点。先摘取才能同时处理后继是直接右子节点或深层节点的情况，避免自环和子树丢失。

```text
删除前：          删除 8 后：
    8                 10
   / \\               /  \\
  4   12            4    12
     /  \\                /  \\
    10  14              11  14
      \\
      11
```

`Node*&` 统一处理 root、left、right，根节点无须额外分支。公共 remove 只在成功时减少一次 size。

### 4. 全局不变量检查

最终采用递归上下界 + 引用计数方案：

- `const T* lower/upper` 表示可选的严格上下界，nullptr 表示无约束，避免依赖整数哨兵值或 T 的默认构造。
- 检查下界：`lower && !(*lower < node->data)` 则非法。
- 检查上界：`upper && !(node->data < *upper)` 则非法。
- 向左更新上界为当前数据地址，保留下界；向右更新下界，保留上界。
- `size_t& count` 在递归中共享，合法访问完成后检查 `count == size`，同时覆盖空树与非空树的计数一致性。
- 严格全局上下界在比较满足严格弱序且节点地址有效时，可识别重复值、环形连接和共享节点，无须额外使用 unordered_set。
- 另外讲解了中序序列检查、共享 previous 指针的中序检查和 visited 地址集合方案；它们不是最终提交采用的算法。

不要求检查任意悬空指针，不要求析构函数修复人为破坏后的非法结构。非法结构测试在退出前恢复合法连接。

### 5. 遍历、统计、资源管理

复用 Day 11 的递归思想：中序辅助函数使用 `void` + `vector<T>&`，避免每层创建或复制容器；height 返回左右高度最大值加一；高度按节点数定义，空树为 0，单节点为 1。

`destroy(Node*& node)` 按后序释放，释放后将入口置空。clear 同时清零 size，可重复调用和重建；析构调用 clear；禁用拷贝构造与赋值以避免浅拷贝和重复释放。

## 三、Boss 实现范围与复杂度

采用原始指针、new/delete、root 与 size；泛型要求为拷贝构造、正常析构和严格弱序 `<`，不额外要求默认构造、拷贝赋值、移动构造、相等比较或流输出。不使用 set/map 替代实现，不要求自平衡、高级异常安全或极深递归支持。

| 公共接口 | 时间复杂度 | 实现说明 |
|---|---|---|
| 构造 | O(1) | root=nullptr，size=0 |
| insert | O(h) | 递归修改入口 |
| remove | O(h) | 递归查找并摘取后继 |
| contains | O(h) | 迭代查找，额外空间 O(1) |
| inorder | O(n) | 中序递归，共享 vector |
| getSize | O(1) | 返回计数成员 |
| height | O(n) | 递归统计 |
| empty | O(1) | 判断 root |
| clear / 析构 | O(n) | 后序释放 |
| checkInvariant | O(n) | 严格上下界与实际计数 |

n 为节点数，h 为树高；递归辅助函数使用 O(h) 调用栈，中序结果另占 O(n) 空间。平衡形态 h=O(log n)，最坏退化 h=n；不应把普通 BST 的查找、插入、删除一律写为 O(log n)。复杂度按单次元素比较、复制等基本操作计。

## 四、首次提交问题与返工结果

首次提交未通过编译，因此 72 分为静态评分，不能视为公开测试已通过。首次报告中的八项问题如下：

| 问题 | 首次错误 | 最终修复 |
|---|---|---|
| 1 | 构造函数未初始化 size | root 与 size 同时初始化 |
| 2 | clear 未将 size 归零 | destroy 后 size=0 |
| 3 | `nulllptr` 拼写错误 | 重写双子节点分支后消除 |
| 4 | insert/remove/contains/checkInvariant 四处依赖 `>` | 交换操作数，仅使用 `<` |
| 5 | 双子节点删除给 T 数据赋值 | 使用 detachMin 摘取并移动实际后继节点 |
| 6 | 复制后继后仍递归删除原目标 value，导致重复值、错误返回且树被改变 | 同一节点移动分支修复，只释放原目标并返回 true |
| 7 | 公共 checkInvariant 遗漏上下界参数，递归误传 data 而非地址 | 从 nullptr 上下界开始，递归传递 `&node->data` 与 count |
| 8 | 未检查实际节点数量 | 共享 count，检查结果与 size 一致 |

八项问题经一次返工全部修复。最终代码未发现原题范围内的其他必修问题。

本次明显改善：Day 11 曾出错的递归终止条件、共享 vector、递归参数、void 返回及 const 节点指针，本次首次提交已正确处理；零/一子节点删除的入口更新及释放顺序也正确。

## 五、评分明细

| 项目 | 首次 | 最终 | 满分 |
|---|---:|---:|---:|
| 基础结构、构造与拷贝控制 | 6 | 8 | 8 |
| insert | 12 | 12 | 12 |
| contains | 8 | 8 | 8 |
| remove | 14 | 25 | 25 |
| inorder | 8 | 8 | 8 |
| size、height、empty | 8 | 8 | 8 |
| clear 与析构 | 8 | 10 | 10 |
| checkInvariant | 6 | 15 | 15 |
| 泛型、const 与代码质量 | 2 | 6 | 6 |
| 合计 | 72 | 100 | 100 |

首次各项分数为静态评分，最终以实际验收为准。删除专项最终 25/25：空树与不存在 3、叶子 3、单子节点 4、双子节点 9、根更新 3、计数与返回值 3。

## 六、实际测试与验收记录

最终提交的原代码保存在测试目录的 submission.hpp，main 和测试程序由导师补充。本次整理总结时重新以 GCC 14.2.0 严格编译并运行正常测试、非法结构测试，随后运行已有 sanitizer 测试程序，均成功退出。

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic -Werror -O2 test.cpp -o test
g++ -std=c++17 -Wall -Wextra -Wpedantic -Werror -O2 invariant.cpp -o invariant
```

| 测试 | 实际规模及结果 |
|---|---|
| C++17 严格编译 | 无警告，通过 |
| 公开测试 | 10/10 组 |
| 隐藏边界 | 8/8 组，含 100 次清空重建 |
| 泛型 | int、double、char、string、Item、Equiv，共 6 种 |
| const、禁用拷贝、生命周期 | 通过；Item 无默认构造、拷贝赋值、移动构造；Equiv 验证排序等价不依赖数据完全相等 |
| 非法结构 | 13/13 项，覆盖空树计数、计数过小/过大/极值、祖先上下界冲突、重复、自环、祖先环、共享节点；均恢复结构 |
| 随机对照 | 20 轮 × 1000 次，共 20000 次，与 std::set 对照插入、删除、查找、清空和状态 |
| 大规模压力 | 100000 节点、高度 17，查找全部、分批删除至空、重建清空 |
| 退化树压力 | 左、右、交错退化各 1000 节点 |
| ASan、UBSan、内存泄漏 | 既有 sanitizer 测试程序复跑通过，启用 detect_leaks=1、halt_on_error=1 |

实际输出（普通测试及 sanitizer 复跑相同）：

```text
PASS public 10/10
PASS hidden 8 groups (100 clear/rebuild cycles)
PASS 6 types, const, copy-control, lifetime, ordering equivalence
PASS randomized 20000 operations vs std::set
PASS 100000-node balanced tree (delete all, rebuild, clear), three 1000-node degenerate trees
PASS 13 malformed structure/metadata cases (all restored)
```

验收仅覆盖原题约束与上述测试范围，不宣称证明任意异常或无限规模输入下均正确。

## 七、后续防错清单

- 初始化、清空、最后一个元素删除时同步维护所有状态成员，尤其是 size。
- 泛型比较先明确题目要求，不随意增加运算符或赋值要求。
- 区分节点地址、节点数据、指向数据的指针；修改辅助函数签名后检查全部调用点。
- 所有权转移遵循先保存、摘取、重连，再释放；后继是直接右子节点时重点防止自环。
- 操作失败不得改变结构；成功只更新一次计数。
- checkInvariant 同时检查排序、结构、实际计数，不能只检查局部关系。
- 提交前编译，检查 nullptr 拼写、const、返回值和边界条件。

## 八、结课与下一课

Day 12 已完成，进度 85.71%。继续每天一道综合 Boss，不安排独立理论题，不要求另写复杂度分析。未能可靠确认调整版计划的原定 Day 13 主题，因此建议 Day 13 学习二叉堆与优先队列（Binary Heap & Priority Queue），衔接完全二叉树、vector 和树高知识；该安排是建议，不是已确认的原计划。

## 附录：最终自主提交代码（验收版本）

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstddef>

using namespace std;

template <typename T>
class BinarySearchTree
{
private:
    struct Node
    {
        T data;
        Node *left;
        Node *right;

        explicit Node(const T &value)
            : data(value),
              left(nullptr),
              right(nullptr) {}
    };

    Node *root;
    size_t size;
    bool insert(const T& value,Node*& node)
    {
        if(node==nullptr)
        {
            node=new Node(value);
            return true;
        }
        if(node->data<value)
        {
            return insert(value,node->right);
        }
        if(value<node->data)
        {
            return insert(value,node->left);
        }
        return false;
    }
    Node* detachMin(Node*& node)
    {
        if(node->left!=nullptr)
        {
            return detachMin(node->left);
        }
        Node* minnode=node;
        node=node->right;
        minnode->right=nullptr;
        return minnode;
    }
    bool remove(const T& value,Node*& node)
    {
        if(node==nullptr)
        {
            return false;
        }
        if(value<node->data)
        {
            return remove(value,node->left);
        }
        if(node->data<value)
        {
            return remove(value,node->right);
        }
        if(node->left==nullptr)
        {
            Node* old=node;
            node=node->right;
            delete old;
            return true;
        }
        if(node->right==nullptr)
        {
            Node* old=node;
            node=node->left;
            delete old;
            return true;
        }
        Node* old=node;
        Node* successor=detachMin(old->right);
        successor->left=old->left;
        successor->right=old->right;
        node=successor;
        delete old;
        return true;
    }
    void inorder(const Node* node,vector<T>& in) const
    {
        if(node==nullptr)
        {
            return;
        }
        inorder(node->left,in);
        in.push_back(node->data);
        inorder(node->right,in);
    }
    size_t height(const Node* node) const
    {
        if(node==nullptr)
        {
            return 0;
        }
        size_t leftheight=height(node->left);
        size_t rightheight=height(node->right);
        return 1+max(leftheight,rightheight);
    }
    void destroy(Node*& node)
    {
        if(node==nullptr)
        {
            return;
        }
        destroy(node->left);
        destroy(node->right);
        delete node;
        node=nullptr;
    }
    bool checkInvariant(
    const Node* node,
    const T* lower,
    const T* upper,
    size_t& count) const
    {
        if(node==nullptr)
        {
            return true;
        }
        count++;
        if(lower!=nullptr&&!(*lower<node->data))
        {
            return false;
        }
        if(upper!=nullptr&&!(node->data<*upper))
        {
            return false;
        }
        return checkInvariant(node->left,lower,&node->data,count)
        &&checkInvariant(node->right,&node->data,upper,count);
    }
public:
    BinarySearchTree()
    {
        root=nullptr;
        size=0;
    }

    ~BinarySearchTree()
    {
        clear();
    }

    BinarySearchTree(const BinarySearchTree&) = delete;

    BinarySearchTree& operator=(const BinarySearchTree&) = delete;

    bool insert(const T& value)
    {
        if(insert(value,root))
        {
            size++;
            return true;
        }
        return false;
    }

    bool remove(const T& value)
    {
        if(remove(value,root))
        {
            size--;
            return true;
        }
        return false;
    }

    bool contains(const T& value) const
    {
        const Node* node=root;
        if(node==nullptr)
        {
            return false;
        }
        while(node!=nullptr)
        {
            if(value<node->data)
            {
                node=node->left;
            }
            else if(node->data<value)
            {
                node=node->right;
            }
            else
            {
                return true;
            }
        }
        return false;
    }
    vector<T> inorder() const
    {
        vector<T> in;
        inorder(root,in);
        return in;
    }

    size_t getSize() const
    {
        return size;
    }

    size_t height() const
    {
        return height(root);
    }

    bool empty() const
    {
        return root==nullptr;
    }

    void clear()
    {
        destroy(root);
        size=0;
    }

    bool checkInvariant() const
    {
        size_t count=0;
        return checkInvariant(root,nullptr,nullptr,count)&&count==size;
    }

};

```
