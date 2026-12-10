# Day 9 学习总结：栈（Stack）与表达式计算器

## 一、学习档案

| 项目 | 记录 |
|---|---|
| 学习计划 | 14 天 C++ 速成 + 数据结构入门 |
| 编译标准 | C++17 |
| 当日主题 | 栈、括号匹配、中缀转后缀、后缀求值 |
| 综合 Boss | Boss 09：泛型栈与表达式计算器 |
| 首次得分 | 85/100 |
| 最终得分 | 100/100 |
| 首次通过率 | 0%（一道 Boss 未通过） |
| 最终通过率 | 100%（1/1） |
| 返工次数 | 1 次 |
| 总体已验收进度 | 9/14（64.29%），剩余 5 天 |
| 结课状态 | 已通过，无需继续返工 |

## 二、知识点总结

### 1. 栈的基础知识

- 栈是操作受限的线性数据结构，只允许在栈顶插入、删除和访问元素。
- LIFO（Last In, First Out）：后进先出。
- 基本操作：push、pop、top、empty、size/getSize。
- top 不删除元素；pop 删除元素。空栈必须先判断再访问。
- 栈是抽象数据类型（ADT），可以由动态数组或链表实现，与程序调用栈不是同一个概念；存储空间可以位于堆区。

### 2. 顺序栈、链式栈与 std::stack

| 对比项 | 顺序栈 | 链式栈 |
|---|---|---|
| 底层结构 | 动态数组 | 单链表 |
| 栈顶 | data[size - 1] | head |
| 入栈 | 尾部插入，倍增扩容时均摊 O(1) | 头部插入，O(1) |
| 出栈 | 减少有效元素数量，O(1) | 头部删除，O(1) |
| 栈顶访问 | O(1) | O(1) |
| 资源管理 | new[] / delete[] | new / delete |
| 特点 | 连续内存、可能预留容量 | 不需要 tail，每个节点有 next 开销 |

顺序栈使用 new T[] 时，减少 size 只是逻辑删除，不一定立即释放被移除对象持有的资源。链式栈只需要 head 和 size，无需维护 tail。

`std::stack` 是容器适配器，默认使用 `std::deque`，也可选择满足尾部操作要求的 vector、list 等。标准库的 pop() 返回 void，top() 返回引用；在 C++17 中对空栈调用这两个接口会导致未定义行为。今天的 Boss 规定不得使用标准库栈替代自主实现。

### 3. 泛型链式栈实现

```cpp
template <typename T>
class LinkedStack {
    // 私有成员：Node、Node* head、int size
public:
    LinkedStack();
    ~LinkedStack();
    LinkedStack(const LinkedStack&) = delete;
    LinkedStack& operator=(const LinkedStack&) = delete;
    void push(const T& value);
    bool pop();
    bool top(T& value) const;
    bool empty() const;
    int getSize() const;
    void clear();
    bool checkInvariant() const;
};
```

- push：新节点连接旧 head，再更新 head 和 size。
- pop：保存待删除节点，先移动 head，再 delete，最后减少 size。
- top：空栈返回 false，不修改输出参数；非空栈将栈顶元素复制给输出参数。
- clear 与析构：迭代释放节点，恢复空栈；禁用浅拷贝以防重复释放。
- checkInvariant：size 非负；size 为零与 head 为空等价；实际节点数量等于 size；不存在环。

本次使用计数上界检测环，不需要额外存储或快慢指针：

```cpp
const Node* cur = head;
int count = 0;
while (cur != nullptr) {
    if (count >= size) return false;
    cur = cur->next;
    ++count;
}
return count == size;
```

上面是检查函数中的核心片段，完整实现还包含前置状态检查。

### 4. 括号匹配

接口：`bool isBalanced(const string& text);`

使用 LinkedStack<char> 保存尚未匹配的左括号，忽略非括号字符；遇到右括号时检查栈非空及类型匹配，匹配则弹栈，否则失败。扫描结束时必须为空栈。

- 合法：空字符串、`abc`、`()[]{}`、`{[()]}`、`a+(b*[c-d])`。
- 非法：`([)]`、`((()`、`())`、`]`。
- 仅检查括号数量不够，必须检查嵌套顺序。

### 5. 中缀表达式转换为后缀表达式

接口：`bool infixToPostfix(const string& infix, string& postfix);`

后缀表达式（逆波兰表达式，RPN）把运算符放在操作数之后，无需在求值阶段重新判断优先级。

| 中缀 | 后缀 |
|---|---|
| 3+4*2 | 3 4 2 * + |
| (3+4)*2 | 3 4 + 2 * |
| 8-3-2 | 8 3 - 2 - |
| 24/4/2 | 24 4 / 2 / |
| 001+2 | 001 2 + |

算法使用 LinkedStack<char> 保存运算符：

1. 数字直接输出，连续数字作为一个完整记号。
2. 左括号入栈；右括号弹出运算符直至匹配的左括号，再删除左括号。
3. 遇到普通运算符，连续弹出优先级高于或等于当前运算符的栈顶运算符，遇到左括号停止，再压入当前运算符。
4. 扫描结束后弹出剩余运算符；若仍存在左括号则失败。

`needOperand` 状态变量用于语法检查：

| 当前状态 | 允许出现 | 下一状态 |
|---|---|---|
| true：等待操作数 | 数字 | false |
| true：等待操作数 | 左括号 | true |
| false：等待运算符或右括号 | 四则运算符 | true |
| false：等待运算符或右括号 | 合法右括号 | false |

忽略空白字符，不改变状态；扫描结束时必须为 false。其他不符合状态的记号均拒绝，并结合运算符栈检查括号是否匹配。

输出约定：记号之间恰好一个空格，首尾无多余空格，保留数字原始书写形式；失败时 postfix 必须为空。先用局部字符串 str 暂存，再在成功时删除末尾空格并赋值给 postfix。

### 6. 后缀表达式求值

接口：`bool evaluatePostfix(const string& postfix, int& result);`

- 使用 istringstream 按空白字符分割记号。
- 用 `token.find_first_not_of("0123456789") == string::npos` 判断数字记号，再使用 stoi 转换。
- 使用 LinkedStack<int> 保存操作数和中间结果。
- 运算符需要两个操作数：第一次弹出 right，第二次弹出 left，计算 left op right，再入栈。
- 除法前判断除数是否为零；整数除法向零截断。
- 结束时必须恰好剩一个操作数，只有成功才修改 result。

```cpp
return st.getSize() == 1 && st.top(result);
```

### 7. 整合计算器

```cpp
bool calculate(const string& infix, int& result) {
    string postfix;
    return infixToPostfix(infix, postfix)
        && evaluatePostfix(postfix, result);
}
```

数据结构负责通用栈操作，算法函数独立放在类外。calculate 通过短路求值整合转换和求值，不直接调用 isBalanced；转换自身负责检查括号与语法。

示例：`(12+3)*4-8/2` → `12 3 + 4 * 8 2 / -` → `56`。

## 三、Boss 评分与返工记录

| 模块 | 首次 | 最终 |
|---|---:|---:|
| A. 泛型链式栈 | 30/30 | 30/30 |
| B. 括号匹配 | 12/15 | 15/15 |
| C. 中缀转后缀 | 17/25 | 25/25 |
| D. 后缀求值 | 22/25 | 25/25 |
| E. 整合计算器 | 4/5 | 5/5 |
| 总分 | 85/100 | 100/100 |

首次提交存在三个编译/接口问题与三个功能约定问题；核心栈和表达式算法基本正确。首次评分为历史批改记录；最终代码经实际运行测试验证。

| 首次问题 | 最终修改 |
|---|---|
| 将算法函数写在 LinkedStack 类内部 | 在 checkInvariant 后结束类定义，算法函数移到类外 |
| LinkedStack<char> st = LinkedStack(); | 改为 LinkedStack<char> st; |
| st.size() 与自定义接口不一致 | 改为 st.getSize() |
| 后缀字符串末尾多余空格 | 成功返回前 str.pop_back() |
| 提前失败时 postfix 保留部分结果 | 局部字符串 str 暂存，成功后赋值 |
| 只识别普通空格 | 使用 isspace(static_cast<unsigned char>(infix[i])) |

以上六项均已修复；返工 1 次。

## 四、最终测试验收

编译器：GCC 14.2.0，C++17。提交本身未包含 main，验收时添加独立测试程序，不修改功能实现；结构异常测试单独开放私有成员访问，测试后恢复正常结构。

| 测试项目 | 最终结果 |
|---|---|
| C++17 编译（-Wall -Wextra -Wpedantic） | 通过，提交代码无警告（历史记录） |
| 公开测试 | 10/10 |
| 原题剩余用例及隐藏边界 | 通过 |
| int / double / char / string 泛型、const、禁用拷贝 | 通过 |
| 人为结构异常（负 size、head/size 不一致、节点数异常、多节点环、自环） | 7/7 |
| 随机栈操作与 std::stack 对照 | 20,000 次 |
| 随机括号与独立参考实现对照 | 5,000 组 |
| 随机合法表达式（参考后缀和计算结果） | 2,000 组 |
| 随机非法表达式变体 | 4,000 组 |
| 100,000 节点 push/pop/clear/析构 | 通过 |
| 100,000 层括号与表达式嵌套 | 通过 |
| 100,000 次加法长表达式 | 通过 |
| ASan、UBSan、内存泄漏检测 | 在执行范围内无异常 |

生成本总结时已重新运行保留的普通测试、带 sanitizer 的测试和结构异常测试，全部成功退出。随机操作及用例合计 31,000（不同测试类别的数量相加，不是单一用例通过率）。

## 五、复杂度

| 操作 | 时间 | 辅助空间 |
|---|---|---|
| push / pop / top / empty / getSize | O(1) | O(1) |
| clear / checkInvariant | O(n) | O(1) |
| isBalanced | O(n) | O(n) |
| infixToPostfix | 均摊 O(n) | O(n) |
| evaluatePostfix | O(n) | O(n) |
| calculate | 均摊 O(n) | O(n) |

按节点操作次数和常规字符串操作成本分析，不额外计入泛型元素自身复制或析构的成本。

## 六、非扣分优化与适用范围

- isBalanced 中使用 size_t 或范围 for 替代 int 接收 string::size()。
- postfix = str 可以改用 postfix.swap(str) 减少复制。
- 统一类外函数缩进。
- 原题不要求超范围数字及算术溢出检测，生产级实现仍需要处理 stoi 异常、整数溢出（含 INT_MIN / -1）。
- 输入与输出字符串若引用同一个对象，开头 postfix.clear() 会同时清空输入；本题未要求原地转换。
- 仅支持非负整数字面量、二元四则运算和圆括号；不支持一元正负号、浮点数、隐式乘法、函数表达式等。

以上不属于本次返工要求。

## 七、近期成绩与下一课

| 学习日 | 首次平均 | 最终平均 | 首次通过率 | 最终通过率 | 返工 |
|---|---:|---:|---:|---:|---:|
| Day 7 | 95.00 | 100.00 | 75% | 100% | 2 |
| Day 8 | 89.00 | 100.00 | 0% | 100% | 1 |
| Day 9 | 85.00 | 100.00 | 0% | 100% | 1 |

Day 7 包含三道小练习和一道 Boss；Day 8、Day 9 各仅一道 Boss，首次平均分不宜直接比较。

下一课：Day 10 队列（Queue），学习 FIFO、链式队列、循环队列及实际应用，继续每天一道综合 Boss，不增加独立理论题或分级小练习。总体进度 9/14（64.29%）。
