# Day 11 学习总结：递归与二叉树基础

> 14 天 C++ 速成 + 数据结构入门计划｜C++17｜2026-12-14

## 一、学习进度与成绩

- 今日主题：递归、二叉树基本结构、遍历与统计、泛型二叉树综合实现。
- 今日唯一 Boss：`BinaryTree<T>`。
- 正式验收通过，完成进度 **11/14（78.57%）**，剩余 3 天。

| 项目 | 结果 |
|---|---|
| 首次评分 | 82/100（编译失败，静态评分） |
| 第一次返工评分 | 94/100（完整接口编译失败，静态评分） |
| 最终评分 | 100/100 |
| 首次平均分 / 最终平均分 | 82.00 / 100.00 |
| 首次通过率 / 最终通过率 | 0% / 100%（按今日唯一 Boss 计） |
| 正式评分返工次数 | 2 次 |

说明：中间另有一份提交，三个私有 DFS 已改为 void，但公共接口仍写 `return preorder(root, pre)` 等；该提交没有形成正式评分，随后自行修正。故成绩沿用正式记录 82 → 94 → 100，而不把未评分提交计作额外一次正式返工。

## 二、递归基础

递归是函数直接或间接调用自身，将问题拆为规模更小的同类子问题。编写时明确函数职责、终止条件、规模缩小方式、如何利用子问题结果。

```cpp
long long factorial(int n) {
    if (n == 0) return 1;
    return n * factorial(n - 1);
}
```

假设 n 非负且结果可表示。以 factorial(3) 为例，调用顺序 3 → 2 → 1 → 0，返回顺序 0 → 1 → 2 → 3，结果为 6。每层调用通常有独立栈帧；引用可让多层操作同一对象。递归前处理与递归后处理具有不同执行顺序。线性递归深度可能为 O(n)，C++17 不保证尾递归优化。朴素 Fibonacci 存在重复计算，说明递归并不天然高效。

## 三、二叉树基本结构

二叉树的每个节点最多有两个子节点，并区分左、右子树。普通二叉树不同于 BST，不要求排序，允许重复值。

```text
        1
      /   \
     2     3
    / \     \
   4   5     6
```

- 根节点：1；叶子：4、5、6；内部节点：1、2、3。
- 父、子、兄弟节点；节点的度为子节点数量。
- 层数从 1 开始；深度按根到节点的边数计算（根深度 0）；高度按最长向下路径的节点数计算（空树 0，单节点 1）。上图高 3。
- 满二叉树（本课程采用 Perfect Binary Tree 定义）、完全二叉树、退化树；高度 h 的二叉树最多 2^h-1 个节点，n>0 时最小高度 ceil(log2(n+1))，最大高度 n。
- 空树用 nullptr 表示；非空树由根、左子树、右子树组成。
- 节点包含 T data、Node* left、Node* right，构造时子指针初始化为 nullptr。
- 叶子必须同时满足左右指针为空（&&）。先判断当前节点非空，再访问其成员。

## 四、四种遍历

以上图为例：

| 遍历 | 顺序 | 结果 |
|---|---|---|
| 前序 preorder | 根、左、右 | 1 2 4 5 3 6 |
| 中序 inorder | 左、根、右 | 4 2 5 1 3 6 |
| 后序 postorder | 左、右、根 | 4 5 2 6 3 1 |
| 层序 levelOrder | 自上而下、每层从左到右 | 1 2 3 4 5 6 |

前三种是 DFS，核心差别是当前节点处理的时机。层序使用 FIFO 队列：根入队 → 取队首并出队 → 保存数据 → 非空左、右子节点依次入队。`queue<const Node*>` 保存节点指针，`pop()` 不会释放指向的树节点。合法树没有环或共享子节点，无需额外 visited。

DFS 辅助函数应采用 `void` 和 `vector<T>&`，公共函数负责创建容器、调用辅助函数、返回结果：

```cpp
void preorder(const Node* node, vector<T>& pre) const {
    if (node == nullptr) return;
    pre.push_back(node->data);
    preorder(node->left, pre);
    preorder(node->right, pre);
}
vector<T> preorder() const {
    vector<T> pre;
    preorder(root, pre);
    return pre;
}
```

## 五、递归统计

| 操作 | 空树 | 非空树 |
|---|---|---|
| countNodes | 0 | 1 + 左节点数 + 右节点数 |
| countLeaves | 0 | 叶子返回 1；内部节点返回左右叶子数之和 |
| height | 0 | 1 + max(左高度, 右高度) |

上图节点数 6、叶子数 3、高度 3。统计函数返回的是以当前节点为根的整棵子树的结果，而不是当前单个节点的属性。

## 六、前序建树与资源管理

使用 C++17 `std::optional<T>` 表达真实数据与空子树，`std::nullopt` 不会与 -1、0、空字符串、字符串 "#" 等合法数据冲突。读取每个位置时消耗一个元素，非空则创建节点并依次构建左、右子树。合法 n 节点树的完整编码长度为 2n+1。

示例（# 表示 nullopt）：`[1, 2, 4, #, #, 5, #, #, 3, #, 6, #, #]`。

合法性规则：`[#]` 是合法空树；`[]`、缺少空标记或存在多余元素均非法。构建成功时替换旧树，失败时释放临时树并保留旧树。

本人的实现采用 `bool buildHelper(Node*& node, const vector<optional<T>>& values, size_t& index)`：节点指针引用使新节点立即挂接在临时树上；下标引用保证所有递归层共享读取位置；`&&` 短路保证一侧失败即停止；外层检查下标等于序列长度，再决定提交新树或释放临时树。

资源释放使用后序递归：先释放左子树和右子树，再 delete 当前节点。`Node*&` 使调用者指针被置空。析构函数调用 clear；禁用拷贝构造及拷贝赋值，避免默认浅拷贝导致重复释放。

## 七、Boss 要求与最终实现

- 公共接口：构造、析构、`buildFromPreorder`、`preorder`、`inorder`、`postorder`、`levelOrder`、`countNodes`、`countLeaves`、`height`、`empty`、`clear`；禁用拷贝。
- 使用原始指针与 new/delete；递归建树、DFS、统计与清空；BFS 使用标准库队列；不要求重复实现队列。
- T 可拷贝构造、可析构，不要求默认构造、比较、流输出或拷贝赋值。重复值合法。
- 无全局树状态；只读公共接口及辅助函数 const 正确。高级异常安全（分配失败或 T 拷贝抛异常）不在本题要求内。

### 设计思路

用 root 管理整棵树；构建时先独立申请临时树，递归返回成功状态，检查输入是否完整后再释放旧树并转移所有权。遍历时共享结果 vector 或用 BFS 队列；统计通过返回子树结果实现；释放采用后序递归和指针引用恢复空树状态。

### 本人最终提交代码（未改动算法，测试 main 由导师补充）

```cpp
#include <iostream>
#include <vector>
#include <optional>
#include <queue>
#include <algorithm>
#include <string>
#include <cstddef>
using namespace std;
template <typename T>
class BinaryTree
{
private:
    struct Node
    {
        T data;
        Node *left;
        Node *right;
        explicit Node(const T &value) : data(value), left(nullptr), right(nullptr) {}
    };
    Node *root;
    bool buildHelper(
    Node*& node,
    const vector<optional<T>>& values,
    size_t& index
    )
    {
        if(index>=values.size())
        {
            return false;
        }
        if(values[index]==nullopt)
        {
            node=nullptr;
            index++;
            return true;
        }
        node=new Node(values[index].value());
        index++;
        return buildHelper(node->left,values,index)
             &&buildHelper(node->right,values,index);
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
    void preorder(const Node* node,vector<T>& pre) const
    {
        if(node==nullptr)
        {
            return;
        }
        pre.push_back(node->data);
        preorder(node->left,pre);
        preorder(node->right,pre);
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
    void postorder(const Node* node,vector<T>& post) const
    {
        if(node==nullptr)
        {
            return;
        }
        postorder(node->left,post);
        postorder(node->right,post);
        post.push_back(node->data);
    }
    size_t countNodes(const Node* node) const
    {
        if(node==nullptr)
        {
            return 0;
        }
        return 1+countNodes(node->left)+countNodes(node->right);
    }
    size_t countLeaves(const Node* node) const
    {
        if(node==nullptr)
        {
            return 0;
        }
        if(node->left==nullptr&&node->right==nullptr)
        {
            return 1;
        }
        return countLeaves(node->left)+countLeaves(node->right);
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
    public:
    BinaryTree()
    {
        root=nullptr;
    }

    ~BinaryTree()
    {
        clear();
    }

    BinaryTree(const BinaryTree&) = delete;

    BinaryTree& operator=(const BinaryTree&) = delete;

    bool buildFromPreorder(
        const vector<optional<T>>& values
    )
    {
        if(values.empty())
        {
            return false;
        }
        size_t index = 0;
        Node* newroot=nullptr;
        if(buildHelper(newroot,values,index)&&index==values.size())
        {
            clear();
            root=newroot;
            return true;
        }
        destroy(newroot);
        return false;
    }

    vector<T> preorder() const
    {
        vector<T> pre;
        preorder(root,pre);
        return pre;
    }

    vector<T> inorder() const
    {
        vector<T> in;
        inorder(root,in);
        return in;
    }

    vector<T> postorder() const
    {
        vector<T> post;
        postorder(root,post);
        return post;
    }

    vector<T> levelOrder() const
    {
        vector<T> level;
        if(root==nullptr)
        {
            return level;
        }
        queue<const Node*> q;
        q.push(root);
        while(!q.empty())
        {
            const Node* current=q.front();
            q.pop();
            level.push_back(current->data);
            if(current->left!=nullptr)
            {
                q.push(current->left);
            }
            if(current->right!=nullptr)
            {
                q.push(current->right);
            }
        }
        return level;
    }

    size_t countNodes() const
    {
        return countNodes(root);
    }

    size_t countLeaves() const
    {
        return countLeaves(root);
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
    }
};
```

## 八、返工与易错点

| 轮次 | 问题 | 修复 |
|---|---|---|
| 首次 | countLeaves() 定义前多余分号 | 删除分号 |
| 首次 | levelOrder() 非空路径遗漏返回 | 循环结束后 return level |
| 首次 | DFS 终止条件判断 root 而非 node | 改为判断当前递归参数 |
| 首次 | 每层创建独立 vector，丢弃子树返回值 | 改为公共接口创建共享容器 |
| 首次 | 六个 DFS/统计辅助函数遗漏 const Node* | 补充只读指针限定 |
| 第一次返工 | 三个 DFS 的六次递归调用遗漏容器参数 | 完整传递引用 |
| 第一次返工 | 引用容器按值返回，导致 O(n²) 复制成本 | 私有 DFS 改为 void |
| 未评分中间提交 | 公共接口尝试 return void 表达式 | 先调用辅助函数，再返回局部 vector |

建树、旧树保护、非法输入清理、统计及资源释放的核心算法首次静态检查正确，最终运行验收通过。

递归状态传递的三种典型设计：建树用引用与 bool；遍历用共享容器引用与 void；统计用返回值汇总。修改函数签名后，应检查所有调用点以及 return 语句。提交前用 main 实例化所有模板接口，避免仅编译未使用的类模板而漏检。

## 九、复杂度验收

n 为真实节点数，h 为树高，w 为最大层宽。元素操作视为常数时间，不计树和输出容器本身的存储。

| 操作 | 时间 | 辅助空间 |
|---|---|---|
| 建树（合法序列） | O(n) | O(h) |
| 前、中、后序遍历 | O(n) | O(h) |
| 层序遍历 | O(n) | O(w) |
| 节点数、叶子数、高度 | O(n) | O(h) |
| clear | O(n) | O(h) |
| empty | O(1) | O(1) |

建树替换旧树时另计旧树释放开销；非法序列按实际消耗位置和临时树规模计算。vector 的 push_back 为均摊 O(1)。

## 十、最终验收记录（已重新实际执行）

GCC 14.2.0，C++17，测试入口由导师补充，最终类代码不变。

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic -Werror -O2 test.cpp -o test
./test
g++ -std=c++17 -Wall -Wextra -Wpedantic -Werror -O1 -g \
    -fsanitize=address,undefined -fno-omit-frame-pointer -fno-pie -no-pie test.cpp -o test_san
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1 UBSAN_OPTIONS=halt_on_error=1 ./test_san
```

| 测试 | 结果 |
|---|---|
| 严格编译（警告视为错误） | 通过，无警告 |
| 10 组公开测试 | 10/10 |
| 7 种公开非法输入及旧树保护 | 全部通过 |
| 长度为 10 的全部 1024 种空/非空组合 | 全部正确拒绝 |
| 1000 层不完整序列、INT_MIN/INT_MAX | 通过 |
| int、double、char、string、自定义 OnlyCopy 类型 | 通过 |
| const 查询、禁用拷贝、对象生命周期计数 | 通过 |
| 5000 棵合法随机树 + 5000 个非法随机序列 | 10000/10000 |
| 65535 节点满二叉树（高 16） | 通过 |
| 100000 节点完全二叉树（高 17） | 通过 |
| 1000 层全左、全右、交错退化树 | 全部通过 |
| ASan、UBSan、泄漏检测 | 全套测试通过，无诊断 |

随机种子 20261214，合法树规模 0～179；独立下标式参考树与非递归 DFS/BFS 计算预期结果。非法输入用截断或追加元素生成，并通过独立空位计数法确认非法，检查旧树所有公开查询结果不变。两种构建的测试程序均正常退出，输出 `ALL PASS`。

正式评分各项为 10/10、20/20、15/15、15/15、10/10、15/15、10/10、5/5，合计 100/100。

## 十一、下一课建议

现有新版 C++ 计划未能可靠确认 Day 12 的原定安排。考虑已经学完普通二叉树，建议 Day 12 学习二叉搜索树（BST）：排序性质、查找、插入、删除（零/一/二子节点）、中序有序性及结构不变量。保持每天只做一道综合 Boss，不布置独立理论题。暂不强制 AVL、红黑树或高级移动语义。
