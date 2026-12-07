# Day 7｜C++17 单链表学习笔记与个人代码归档

> 14 天 C++ 速成 + 数据结构入门计划。已完成 Day 1–7，整体进度 50%。本笔记以知识复习、算法推导和本人提交代码为主，成绩与后续安排放在末尾。

## 目录

- 1. 单链表的基本结构与内存模型
- 2. 指针、引用、const 与遍历
- 3. 创建、访问、查找与清空
- 4. 三种插入操作
- 5. 五种删除操作与连续删除
- 6. 泛型单链表封装和类不变量
- 7. 原地反转：本人独立实现
- 8. 时间、空间复杂度与动态数组比较
- 9. Boss 错误复盘与个人检查习惯
- 10. 四道练习完整代码（本人最终提交）
- 11. 本轮实际测试记录与成绩
- 12. Day 8 衔接提示词

---

## 1. 单链表的基本结构与内存模型

### 1.1 为什么需要链表

动态数组依赖一段连续内存，能直接根据首地址和元素大小计算下标对应的地址，但在头部或中间插入、删除时需要搬移元素；容量不足时还需重新分配内存。单链表则将数据分别存放在节点中，通过指针建立逻辑顺序。节点不要求物理地址相邻，也不需要 `capacity` 或整体扩容。

```text
动态数组（连续存储）：
下标       0       1       2       3
        [ 10 ] [ 20 ] [ 30 ] [ 40 ]

单链表（示意地址不连续）：
head
 ↓
[10 | next] → [20 | next] → [30 | next] → nullptr
 0x1000        0x3500        0x1800
```

本日使用不带虚拟头节点的单链表，`head` 直接指向首个存储有效数据的节点。空链表 `head == nullptr`；单节点链表 `head != nullptr && head->next == nullptr`。数据为 0、负数或重复值都是合法情况，不能通过数据内容判断节点是否存在。

### 1.2 节点的定义

```cpp
struct Node {
    int data;
    Node* next;
    Node(int value):data(value),next(nullptr){};
};
```

- `data` 保存数据，`next` 保存后继节点地址。
- 必须用 `Node* next` 而不是 `Node next`：后者要求在一个节点内部再包含一个完整节点，导致无法确定有限对象大小。
- 初始化列表直接初始化成员；新节点的 `next` 初始为空。
- `new Node(10)` 动态创建一个节点并调用构造函数，对应释放方式为 `delete`，不是 `delete[]`。

```cpp
Node* p1 = new Node(10);
Node* p2 = new Node(20);
p1->next = p2;
Node* head = p1;
```

`Node* p;` 只是声明指针，不创建节点，也不能直接解引用未初始化指针。`head = p1` 只是复制地址，不复制节点。`delete p1` 也不会自动递归释放 `p2`；因此管理整条链表的代码必须逐个释放节点。

## 2. 指针、引用、const 与遍历

| 表达式 | 含义 |
|---|---|
| `head` | 首节点的地址 |
| `*head` | 首节点对象，前提是 head 有效 |
| `head->data` | 首节点的数据 |
| `head->next` | 后继节点的地址 |
| `cur = cur->next` | 将遍历指针移动到后继节点 |
| `Node*& head` | 对调用者头指针的引用，能直接更新调用者的入口 |
| `const Node* cur` | 通过 cur 不可修改节点，但 cur 可以移动 |
| `Node* const cur` | cur 不能重新指向其他地址，但可修改其节点 |

在 C 中，修改调用者指针常用 `Node**`；C++ 中可以用 `Node*&`。仅仅读取链表时传入 `const Node*` 即可；头插、头删、清空等可能改变调用者的头指针，需使用 `Node*&`。封装成类之后，成员函数可直接修改成员 `head`，不需要额外引用形参。

### 2.1 遍历的基本模式

```cpp
const Node* cur = head;
while (cur != nullptr) {
    cout << cur->data << ' ';
    cur = cur->next;
}
```

遍历时保留 `head`，通过临时指针移动。链表节点不保证连续，不能用 `cur++` 来寻找后继。

`while(cur != nullptr)` 用于访问所有节点；`while(cur->next != nullptr)` 用于寻找尾节点，且必须先保证 `cur` 有效。两者不能机械互换，后者在空链表中可能解引用空指针，在普通遍历中还会漏掉最后一项。

### 2.2 短路求值

```cpp
while (cur->next != nullptr && cur->next->data != value)
```

`&&` 从左向右求值，前项为 false 时不会访问后项。此处仍需保证 `cur` 本身有效。类似地，`if (head == nullptr || head->next == nullptr)` 可以安全处理空链表及单节点链表。

## 3. 创建、访问、查找与清空

### 3.1 O(n) 创建链表

本人练习 1 中使用 `save` 保存当前尾节点，避免每次创建新节点都重新寻找尾部。

```cpp
Node* head = new Node(arr[0]);
Node* save = head;
for(int i=1;i<n;i++) {
    Node* newnode = new Node(arr[i]);
    save->next = newnode;
    save = newnode;
}
```

调用前应检查 `n <= 0 || arr == nullptr`；调用者负责保证数组有效长度。循环执行 n-1 次，时间 O(n)，新建链表占 O(n) 空间，除输出节点之外的辅助空间 O(1)。如果每次重新从 head 寻找尾部，累计遍历移动次数为 `(n-1)(n-2)/2`（n ≥ 2），总成本 O(n²)。

### 3.2 获取长度与按下标访问

仅维护 head 的链表需遍历统计长度，时间 O(n)。类中直接维护 size 后，查询长度为 O(1)。

本人实现的 `get()` 利用按值传递的 index 作为剩余移动次数，无需额外下标计数器：

```cpp
while(cur!=nullptr&&index>0) {
    cur=cur->next;
    index--;
}
```

初始 index 为 2 时，依次移动两次，最终到达下标 2；若提前到达 nullptr，返回 false。只有确认成功后才给引用输出参数 `value` 赋值，因此失败时保留原值。类中可先用 size 判断合法下标，再直接移动，不必额外遍历长度。

### 3.3 查找首次匹配与统计次数

本人 `find()` 每次调用首先 `count=0`，每次比较前 `count++`，匹配时返回 `count-1`，全部查找失败才返回 -1。比较次数与当前下标存在关系：下标 = 比较次数 - 1。

| 链表 10,20,0,20,30 的查找目标 | 返回下标 | count |
|---|---:|---:|
| 10 | 0 | 1 |
| 20 | 1 | 2 |
| 0 | 2 | 3 |
| 30 | 4 | 5 |
| 99 | -1 | 5 |
| 空链表中的任意值 | -1 | 0 |

查找最好 O(1)，最坏 O(n)，辅助空间 O(1)。有序单链表不能像数组那样 O(1) 访问中间元素，因此普通二分查找无法获得数组的 O(log n) 随机访问优势。

### 3.4 清空链表的安全顺序

```cpp
while(head!=nullptr) {
    Node* cur=head;
    head=head->next;
    delete cur;
}
```

先保留待删除节点，再让 head 指向下一个节点，最后释放原节点。不能先 delete 再读取原节点的 next。循环结束时 head 自然为 nullptr；`Node*&` 使调用者的指针同步更新。类版本还要将 tail 置空、size 置零。支持重复 clear、清空后重建以及析构时自动清理。

## 4. 三种插入操作

### 4.1 头插法 pushFront

```text
原来：head → A → B → nullptr
第一步：newnode->next = head
第二步：head = newnode
结果：head → X → A → B → nullptr
```

顺序不能颠倒：若先 `head = newnode`，再 `newnode->next = head`，新节点指向自身，旧链表入口丢失。仅有 head 时头插无须单独判断空表；维护 tail 时必须额外处理首次插入，让 tail 同时指向新节点。

### 4.2 尾插法 pushBack

仅维护 head 的版本先处理空表，然后用 `while(cur->next != nullptr)` 找尾部，将尾节点的 next 指向新节点，最坏 O(n)。带 tail 的版本直接连接 `tail->next = newnode`，再移动 tail，最坏 O(1)。但空表没有有效尾节点，必须先处理，不能解引用空 tail。

### 4.3 指定下标 insert

合法范围为 `0 <= index <= n`。index 为 0 时复用头插；其余情况寻找下标 index-1 的前驱。仅有 head 的版本通过指针是否为空判断越界；类版本可先检查 size，并在 index 等于 size 时复用 O(1) 尾插。

```text
原链表：10 → 20 → 30 → nullptr
插入下标 2，数据 99：
前驱 cur 为 20，原后继为 30。
newnode->next = cur->next
cur->next = newnode
结果：10 → 20 → 99 → 30 → nullptr
```

先定位并验证位置，再申请节点。非法插入返回 false，原链表不变，且无需额外释放未连接节点。本人使用 `index--` 控制移动次数，合法非零 index 恰好需要移动 index-1 次。`index-1>0` 与已排除负数后的 `index>1` 等价。

## 5. 五种删除操作与连续删除

### 5.1 删除首节点 popFront

先检查空表，保存 target=head，更新 head，再 delete target。带 tail 的版本删除唯一节点后还要将 tail 置空，并将 size 减一。时间 O(1)。

### 5.2 删除尾节点 popBack

单链表的 tail 只能直接找到尾节点，不能直接找到它的前驱。因此即使维护 tail，尾删仍需最坏 O(n) 时间。

本人先排除空表和单节点，之后使用 `while(cur->next->next!=nullptr)` 寻找倒数第二个节点。这一写法在前置条件成立时安全：进入循环时 cur->next 有效，每次移动都保证新的 cur 还有后继。然后保存尾节点、断开前驱的 next、释放尾节点。类版本需将 tail 更新为 cur。

### 5.3 删除指定位置 removeAt / remove

合法范围是 `0 <= index < n`，与插入的区别在于不能等于 n。

```cpp
Node* target=cur->next;
cur->next=target->next;
delete target;
```

仅有 head 的版本通过 `cur->next` 是否存在判断待删除节点是否有效；带 size 的版本可先校验下标。头删、尾删可复用已有成员函数，避免多次修改 size。删除中间节点时 head 和 tail 不变。

### 5.4 删除第一次匹配 removeValue

先检查 head 的数据。如果不匹配，保持 cur 为前驱，检查 `cur->next->data`。找到后直接删除，不必先调用 find 再按下标删除。未找到返回 false，找到返回 true。类版本若 target==tail，更新 tail=cur。

### 5.5 删除全部匹配 removeAll（本人独立解决的重点）

本人实现采用两阶段算法：首先不断删除匹配的首节点；如果清空，直接返回 count；否则保留第一个不匹配节点为 cur，再扫描它的后继。

```text
目标：20
初始：20 → 20 → 10 → 20 → 20 → 30 → 20
删首：10 → 20 → 20 → 30 → 20          count=2
cur=10，删除后继：10 → 20 → 30 → 20   count=3（cur 不移动）
再次删除后继：10 → 30 → 20            count=4（cur 不移动）
后继 30 不匹配，cur 移到 30
删除最后的 20：10 → 30                count=5
```

核心是：删除后继时 cur 不移动，因为新的后继还没检查；只有保留后继时才移动 cur。否则相邻两个匹配节点会漏删第二个。每轮删除一个节点或移动到下一个保留节点，因此两个阶段合计 O(n)，而不是 O(n²)。辅助空间 O(1)。

泛型类中，头部删除通过 popFront() 同步 size/tail，中后部删除手动 size--；如果 target 是尾节点则 tail=cur。count 仅统计本次删除数量，不能代替链表剩余 size。

## 6. 泛型单链表封装和类不变量

### 6.1 类设计

```cpp
template <typename T>
class SinglyLinkedList {
private:
    struct Node {
        T data;
        Node* next;
        Node(const T& value):data(value),next(nullptr){};
    };
    Node* head;
    Node* tail;
    int size;
    // public: 各成员函数，完整实现见第 10 节
};
```

嵌套 Node 可以使用外层模板参数 T。Node 和所有状态成员放在 private 区域，外部只能通过公开接口操作结构。`const T& value` 避免不必要的参数复制，保护输入；节点自身保存一份 T 数据。当前实现适用于满足所调用操作要求的类型，例如 int、double、string；调用查找/删除需要相等比较，removeValue 还使用 `!=`，print 需要流输出，set/get 需要赋值。暂不深入完整异常安全、移动语义和迭代器。

### 6.2 类不变量（任何公开修改操作结束后都应成立）

| 状态 | head | tail | size |
|---|---|---|---:|
| 空表 | nullptr | nullptr | 0 |
| 单节点 | 唯一节点 | 同一个节点 | 1 |
| 多节点 | 首节点 | 最末节点 | 实际节点数 |

此外 size 非负，非空 tail->next==nullptr；从 head 能恰好访问 size 个互不相同的节点，并终止于 nullptr，最后一个节点就是 tail。没有环、节点丢失或悬空的内部入口。

### 6.3 各操作状态维护速查

| 操作 | head | tail | size |
|---|---|---|---|
| 空表首次插入 | 新节点 | 同一新节点 | +1 |
| 非空头插 | 新节点 | 不变 | +1 |
| 非空尾插 | 不变 | 新节点 | +1 |
| 中间插入 | 不变 | 不变 | +1 |
| 删除首节点（剩余非空） | 原后继 | 不变 | -1 |
| 删除唯一节点 | nullptr | nullptr | 归零 |
| 删除尾节点（剩余非空） | 不变 | 原尾节点前驱 | -1 |
| 删除中间节点 | 不变 | 不变 | -1 |
| removeAll | 必要时更新 | 必要时更新 | 减实际删除数 |
| reverse | 原尾节点 | 原首节点 | 不变 |
| set | 不变 | 不变 | 不变 |
| clear | nullptr | nullptr | 0 |
| 失败操作 | 不变 | 不变 | 不变 |

### 6.4 RAII 与禁用拷贝

构造函数用初始化列表建立空状态；析构函数调用 clear 自动释放节点。默认拷贝只复制指针，会造成多个对象管理同一批节点，析构时可能重复释放。当前阶段先禁止拷贝：

```cpp
SinglyLinkedList(const SinglyLinkedList&) = delete;
SinglyLinkedList& operator=(const SinglyLinkedList&) = delete;
```

只读接口 getSize、empty、get、find、print 都加尾部 const，遍历用 `const Node*`。修改节点的 set 使用 `Node*`；参数 `const T&` 仍应保留。const 成员函数不会自动让指针指向的动态节点成为 const，因此只读遍历的指针类型仍然重要。

## 7. 原地反转：本人独立实现

这是 Boss 的新增挑战。限制：不申请或释放节点、不交换 data、不使用辅助容器，仅修改 next，保持 size，时间 O(n)、辅助空间 O(1)。

本人算法先交换 head/tail，再从原首节点开始断开旧连接，逐个反转后续节点。变量含义：front 为已反转部分的首节点，target 为当前待处理节点，back 为保存的后继。

```cpp
void reverse()
{
    if(head==nullptr||head->next==nullptr)
    {
        return;
    }
    Node* temp=tail;
    tail=head;
    head=temp;
    Node* target=tail->next;
    Node* front=tail;
    tail->next=nullptr;
    while(target!=nullptr)
    {
        Node* back=target->next;
        target->next=front;
        front=target;
        target=back;
    }
}
```

以 10→20→30→40 为例：

| 步骤 | 已反转部分（front 出发） | target | 尚待处理部分 |
|---|---|---|---|
| 初始化 | 10→nullptr | 20 | 20→30→40 |
| 反转 20 | 20→10→nullptr | 30 | 30→40 |
| 反转 30 | 30→20→10→nullptr | 40 | 40 |
| 反转 40 | 40→30→20→10→nullptr | nullptr | 空 |

最终 head 已指向原尾节点 40，tail 已指向原首节点 10。每次先保存后继 back，才能在改变 next 后继续遍历剩余节点。旧首节点的 next 置空，保证新尾部正确终止。反转期间暂时拆开原结构，公开函数结束后恢复全部不变量。空表和单节点直接返回，不改变状态。连续反转两次恢复原节点顺序。该算法前提是调用前链表状态正确。

## 8. 时间、空间复杂度与动态数组比较

设 n 为有效元素数量，单个元素的复制、比较、销毁等视为常数成本，以下为最坏时间（注明均摊除外）。辅助空间不含新建节点或输出结构。

| 操作 | 仅 head 的链表 | head/tail/size 链表 | 动态数组 |
|---|---|---|---|
| 获取长度 | O(n) | O(1) | O(1) |
| 判断是否为空 | O(1) | O(1) | O(1) |
| 访问首元素 | O(1) | O(1) | O(1) |
| 访问尾元素 | O(n) | O(1) | O(1) |
| 下标访问/修改 | O(n) | O(n) | O(1) |
| 线性查找 | O(n) | O(n) | O(n) |
| 头插 | O(1) | O(1) | O(n) |
| 尾插 | O(n) | O(1) | O(n)，倍增时均摊 O(1) |
| 中间插入 | O(n) | O(n) | O(n) |
| 头删 | O(1) | O(1) | O(n) |
| 尾删 | O(n) | O(n) | O(1)，不自动缩容 |
| 中间删除 | O(n) | O(n) | O(n) |
| 批量删除 | O(n)，本日算法 | O(n)，本日算法 | 取决于实现 |
| 原地反转 | O(n) | O(n) | O(n) |
| 遍历 | O(n) | O(n) | O(n) |
| clear | O(n)，释放每个节点 | O(n)，释放每个节点 | 取决于实现及元素销毁方式 |

本日链表基本操作辅助空间均为 O(1)。createList 新建的节点总空间 O(n)，链表整体存储 O(n)，数组整体存储 O(capacity)。动态数组的中间插入是定位快、移动慢；链表是定位慢、连接快。**已知有效前驱节点**时，链表插入或删除其后继的局部操作是 O(1)，但寻找前驱的成本不能忽略。

在典型 64 位环境下，`int` 4 字节，指针 8 字节，Node 可能由于对齐占 16 字节（以 sizeof 实测为准）。10000 个 int 若数组容量恰为 10000，元素区约 40000 字节；链表节点约 160000 字节，尚未计入分配器开销和容器对象本身。动态数组连续存储，通常缓存局部性更好。不能仅凭大 O 判断实际速度或内存占用。

选型：频繁随机访问、有序数组二分查找、尾删通常选择动态数组；频繁头插头删、已知前驱的插删或避免整体扩容搬移时，可考虑单链表。没有一种结构所有操作都最优。

## 9. Boss 错误复盘与个人检查习惯

### 9.1 首次提交（80 分）

- `empty()` 的 return 缺分号；`popFront()` 的 size-- 缺分号。语法错误会阻止完整编译。
- `set()` 使用 const Node*，导致赋值给 data 时试图修改只读节点。改为 Node*，不改变 const T& 参数。
- 空表头插遗漏 tail 更新。第一次 pushFront(10) 后 head 有效但 tail 仍为空。
- 空表尾插直接执行 tail->next，产生空指针访问。需要先处理空表。

### 9.2 第一次返工（96 分）

已经修复以上问题，但新尾插空表分支遗漏 return：

```cpp
if(head==nullptr)
{
    pushFront(value);
    // 本轮错误：忘记 return;
}
// 继续向下申请节点，导致插入两次
```

一次 pushBack(20) 会得到两个 20、size=2，虽然链表连接结构合法、析构也可能正常，但功能错误。sanitizer 无报错不代表结果正确。

### 9.3 第二次返工（100 分）

最终空表分支调用 pushFront(value) 后立即 return；非空分支继续直接连接尾节点。每次调用只插一个节点，保持 O(1)。头插新增判断 `if(head->next==nullptr) tail=newnode;`，在原链表为空时正确同步首尾指针。

### 9.4 个人长期检查清单（含前几天）

- [ ] 构造函数初始化成员，而不是重新声明同名局部变量；参数遮蔽成员时注意 this->。
- [ ] 泛型临时数据使用 T，指针类型正确；分清声明与赋值、`=` 与 `==`。
- [ ] 只读成员函数加 const，写操作不误用 const Node*；拥有资源的类禁用默认拷贝。
- [ ] `new`/`delete`、`new[]`/`delete[]` 配对；申请后每个成功或失败路径有清晰所有权。
- [ ] 区分插入与访问、删除的下标范围；检查 `<` 与 `<=`、`&&` 与 `||`、短路顺序。
- [ ] 检查空、单节点、多节点和连续删除；数据 0 不是非法状态。
- [ ] 插入先保存旧后继再连接，删除先保存地址并改连接再释放，释放后不解引用。
- [ ] 每次修改后 head、tail、size 同步；尤其首次插入、最后一次删除、尾删、clear、reverse。
- [ ] 复用函数后确认是否需要 return，既防止过早退出，也防止操作重复；bool 返回值准确。
- [ ] 统计引用参数每次重置；查找失败返回放在循环外；get 失败不覆盖输出参数。
- [ ] 检查复制粘贴变量名、分号、循环范围、附加功能及调试输出；不要遗漏额外的初始化成本。
- [ ] 不为定位节点反复从头遍历；检查完整测试输出，而不只看是否编译、是否崩溃。

---

## 10. 四道练习完整代码归档

下面保存本人实际提交的实现，而不是导师另写的标准答案。前三题按聊天中的代码重建，仅将测试 main 的部分空行和换行合并；Boss 从最初上传的源文件合并本人后续两次修改，保留原 main。四份代码均可单独编译，不能将它们直接拼成一个源文件（会有多个 main）。

### 10.1 练习 1：节点创建、遍历与查找

六个函数；尾指针 save 优化创建、get 失败保持输出值、find 比较次数统计。

文件名：`01_create_traverse.cpp`

```cpp
#include <iostream>
using namespace std;
struct Node {
    int data;
    Node* next;
    Node(int value):data(value),next(nullptr){};
};
Node* createList(const int* arr, int n)
{
    if(n<=0||arr==nullptr)
    {
        return nullptr;
    }
    Node* head=new Node(arr[0]);
    Node* save=head;
    for(int i=1;i<n;i++)
    {
        Node* newnode=new Node(arr[i]);
        save->next=newnode;
        save=newnode;
    }
    return head;
}
void printList(const Node* head)
{
    if(head==nullptr)
    {
        cout<<"Empty"<<endl;
    }
    else
    {
        const Node* cur=head;
        while(cur!=nullptr)
        {
            cout<<cur->data<<" ";
            cur=cur->next;
        }
        cout<<endl;
    }
}
int getLength(const Node* head)
{
    int size=0;
    const Node* cur=head;
    while(cur!=nullptr)
    {
        size++;
        cur=cur->next;
    }
    return size;
}
bool get(const Node* head, int index, int& value)
{
    if(index<0)
    {
        return false;
    }
    const Node* cur=head;
    while(cur!=nullptr&&index>0)
    {
        cur=cur->next;
        index--;
    }
    if(cur==nullptr)
    {
        return false;
    }
    value=cur->data;
    return true;
}
int find(const Node* head, int value, int& count)
{
    count=0;
    const Node* cur=head;
    while(cur!=nullptr)
    {
        count++;
        if(cur->data==value)
        {
            return count-1;
        }
        cur=cur->next;
    }
    return -1;
}
void clear(Node*& head)
{
    while(head!=nullptr)
    {
        Node* cur=head;
        head=head->next;
        delete cur;
    }
}
int main() {
    cout << boolalpha;
    int arr[] = {10, 20, 0, 20, 30};
    Node* head = createList(arr, 5);
    cout << "[Test 1] Create and print\n";
    printList(head);
    cout << "[Test 2] Length\n";
    cout << getLength(head) << '\n';
    cout << "[Test 3] Get\n";
    int value = -999;
    cout << get(head, 0, value) << ' '; cout << value << '\n';
    cout << get(head, 2, value) << ' '; cout << value << '\n';
    cout << get(head, 4, value) << ' '; cout << value << '\n';
    cout << get(head, 5, value) << ' '; cout << value << '\n';
    cout << get(head, -1, value) << ' '; cout << value << '\n';
    cout << "[Test 4] Find\n";
    int count = 999;
    cout << find(head, 10, count) << ' '; cout << count << '\n';
    cout << find(head, 20, count) << ' '; cout << count << '\n';
    cout << find(head, 0, count) << ' '; cout << count << '\n';
    cout << find(head, 30, count) << ' '; cout << count << '\n';
    cout << find(head, 99, count) << ' '; cout << count << '\n';
    cout << "[Test 5] Clear\n";
    clear(head); cout << (head == nullptr) << '\n';
    cout << getLength(head) << '\n'; printList(head);
    cout << "[Test 6] Empty list\n";
    value = 100; count = 999;
    cout << get(head, 0, value) << ' '; cout << value << '\n';
    cout << find(head, 10, count) << ' '; cout << count << '\n';
    clear(head); cout << (head == nullptr) << '\n';
    cout << "[Test 7] Single node\n";
    int single[] = {42}; head = createList(single, 1);
    printList(head); cout << getLength(head) << '\n'; clear(head);
    cout << "[Test 8] Invalid input\n";
    cout << (createList(nullptr, 5) == nullptr) << '\n';
    cout << (createList(arr, 0) == nullptr) << '\n';
    cout << (createList(arr, -1) == nullptr) << '\n';
    return 0;
}
```

### 10.2 练习 2：单链表插入

在练习 1 基础上新增 pushFront、pushBack、insert；重点是前驱定位和合法下标。

文件名：`02_insert.cpp`

```cpp
#include <iostream>
using namespace std;
struct Node {
    int data;
    Node* next;
    Node(int value):data(value),next(nullptr){};
};
Node* createList(const int* arr, int n)
{
    if(n<=0||arr==nullptr)
    {
        return nullptr;
    }
    Node* head=new Node(arr[0]);
    Node* save=head;
    for(int i=1;i<n;i++)
    {
        Node* newnode=new Node(arr[i]);
        save->next=newnode;
        save=newnode;
    }
    return head;
}
void printList(const Node* head)
{
    if(head==nullptr)
    {
        cout<<"Empty"<<endl;
    }
    else
    {
        const Node* cur=head;
        while(cur!=nullptr)
        {
            cout<<cur->data<<" ";
            cur=cur->next;
        }
        cout<<endl;
    }
}
int getLength(const Node* head)
{
    int size=0;
    const Node* cur=head;
    while(cur!=nullptr)
    {
        size++;
        cur=cur->next;
    }
    return size;
}
bool get(const Node* head, int index, int& value)
{
    if(index<0)
    {
        return false;
    }
    const Node* cur=head;
    while(cur!=nullptr&&index>0)
    {
        cur=cur->next;
        index--;
    }
    if(cur==nullptr)
    {
        return false;
    }
    value=cur->data;
    return true;
}
int find(const Node* head, int value, int& count)
{
    count=0;
    const Node* cur=head;
    while(cur!=nullptr)
    {
        count++;
        if(cur->data==value)
        {
            return count-1;
        }
        cur=cur->next;
    }
    return -1;
}
void clear(Node*& head)
{
    while(head!=nullptr)
    {
        Node* cur=head;
        head=head->next;
        delete cur;
    }
}
void pushFront(Node*& head, int value)
{
    Node* newnode=new Node(value);
    newnode->next=head;
    head=newnode;
}
void pushBack(Node*& head, int value)
{
    Node* newnode=new Node(value);
    if(head==nullptr)
    {
        head=newnode;
        return;
    }
    Node* cur=head;
    while(cur->next!=nullptr)
    {
        cur=cur->next;
    }
    cur->next=newnode;
}
bool insert(Node*& head, int index, int value)
{
    if(index==0)
    {
        pushFront(head,value);
        return true;
    }
    if(index<0)
    {
        return false;
    }
    Node* cur=head;
    while(cur!=nullptr&&index-1>0)
    {
        cur=cur->next;
        index--;
    }
    if(cur==nullptr)
    {
        return false;
    }
    Node* newnode=new Node(value);
    newnode->next=cur->next;
    cur->next=newnode;
    return true;
}
int main() {
    cout << boolalpha;
    Node* head = nullptr;
    cout << "[Test 1] Empty list\n"; printList(head);
    cout << "[Test 2] Push front\n";
    pushFront(head, 20); pushFront(head, 10); pushFront(head, 0); printList(head);
    cout << "[Test 3] Push back\n";
    pushBack(head, 30); pushBack(head, 40); printList(head);
    cout << "[Test 4] Insert at front\n";
    cout << insert(head, 0, -10) << '\n'; printList(head);
    cout << "[Test 5] Insert in middle\n";
    cout << insert(head, 3, 15) << '\n'; printList(head);
    cout << "[Test 6] Insert at back\n";
    cout << insert(head, getLength(head), 50) << '\n'; printList(head);
    cout << "[Test 7] Invalid index\n";
    cout << insert(head, -1, 999) << '\n';
    cout << insert(head, 100, 999) << '\n';
    cout << insert(head, getLength(head) + 1, 999) << '\n';
    printList(head); cout << getLength(head) << '\n';
    cout << "[Test 8] Clear\n"; clear(head); printList(head);
    cout << "[Test 9] Insert into empty list\n";
    cout << insert(head, 1, 100) << '\n';
    cout << insert(head, -1, 100) << '\n';
    cout << insert(head, 0, 100) << '\n'; printList(head);
    cout << "[Test 10] Single node insert\n";
    cout << insert(head, 1, 200) << '\n'; printList(head); clear(head);
    cout << "[Test 11] Push back into empty list\n";
    pushBack(head, 999); printList(head); cout << getLength(head) << '\n';
    cout << "[Test 12] Final clear\n";
    clear(head); cout << (head == nullptr) << '\n';
    return 0;
}
```

### 10.3 练习 3：单链表删除与内存管理

在练习 2 基础上新增五个删除函数，removeAll 采用两阶段算法。

文件名：`03_remove.cpp`

```cpp
#include <iostream>
using namespace std;
struct Node {
    int data;
    Node* next;
    Node(int value):data(value),next(nullptr){};
};
Node* createList(const int* arr, int n)
{
    if(n<=0||arr==nullptr)
    {
        return nullptr;
    }
    Node* head=new Node(arr[0]);
    Node* save=head;
    for(int i=1;i<n;i++)
    {
        Node* newnode=new Node(arr[i]);
        save->next=newnode;
        save=newnode;
    }
    return head;
}
void printList(const Node* head)
{
    if(head==nullptr)
    {
        cout<<"Empty"<<endl;
    }
    else
    {
        const Node* cur=head;
        while(cur!=nullptr)
        {
            cout<<cur->data<<" ";
            cur=cur->next;
        }
        cout<<endl;
    }
}
int getLength(const Node* head)
{
    int size=0;
    const Node* cur=head;
    while(cur!=nullptr)
    {
        size++;
        cur=cur->next;
    }
    return size;
}
bool get(const Node* head, int index, int& value)
{
    if(index<0)
    {
        return false;
    }
    const Node* cur=head;
    while(cur!=nullptr&&index>0)
    {
        cur=cur->next;
        index--;
    }
    if(cur==nullptr)
    {
        return false;
    }
    value=cur->data;
    return true;
}
int find(const Node* head, int value, int& count)
{
    count=0;
    const Node* cur=head;
    while(cur!=nullptr)
    {
        count++;
        if(cur->data==value)
        {
            return count-1;
        }
        cur=cur->next;
    }
    return -1;
}
void clear(Node*& head)
{
    while(head!=nullptr)
    {
        Node* cur=head;
        head=head->next;
        delete cur;
    }
}
void pushFront(Node*& head, int value)
{
    Node* newnode=new Node(value);
    newnode->next=head;
    head=newnode;
}
void pushBack(Node*& head, int value)
{
    Node* newnode=new Node(value);
    if(head==nullptr)
    {
        head=newnode;
        return;
    }
    Node* cur=head;
    while(cur->next!=nullptr)
    {
        cur=cur->next;
    }
    cur->next=newnode;
}
bool insert(Node*& head, int index, int value)
{
    if(index==0)
    {
        pushFront(head,value);
        return true;
    }
    if(index<0)
    {
        return false;
    }
    Node* cur=head;
    while(cur!=nullptr&&index-1>0)
    {
        cur=cur->next;
        index--;
    }
    if(cur==nullptr)
    {
        return false;
    }
    Node* newnode=new Node(value);
    newnode->next=cur->next;
    cur->next=newnode;
    return true;
}
bool popFront(Node*& head)
{
    if(head==nullptr)
    {
        return false;
    }
    Node* target=head;
    head=head->next;
    delete target;
    return true;
}
bool popBack(Node*& head)
{
    if(head==nullptr)
    {
        return false;
    }
    Node* cur=head;
    if(head->next==nullptr)
    {
        popFront(head);
        return true;
    }
    while(cur->next->next!=nullptr)
    {
        cur=cur->next;
    }
    Node* target=cur->next;
    cur->next=nullptr;
    delete target;
    return true;
}
bool removeAt(Node*& head, int index)
{
    if(index<0||head==nullptr)
    {
        return false;
    }   
    if(index==0)
    {
        return popFront(head);
    }
    Node* cur=head;
    while(cur->next!=nullptr&&index>1)
    {
        cur=cur->next;
        index--;
    }
    if(cur->next==nullptr)
    {
        return false;
    }
    Node* target=cur->next;
    cur->next=target->next;
    delete target;
    return true;
}
bool removeValue(Node*& head, int value)
{
    if(head==nullptr)
    {
        return false;
    }
    if(head->data == value)
    {
        return popFront(head);
    }
    Node* cur=head;
    while(cur->next!=nullptr&&cur->next->data!=value)
    {
        cur=cur->next;
    }
    if(cur->next==nullptr)
    {
        return false;
    }
    Node* target=cur->next;
    cur->next=target->next;
    delete target;
    return true;
}
int removeAll(Node*& head, int value)
{
    int count=0;
    if(head==nullptr)
    {
        return 0;
    }
    while(head!=nullptr&&head->data == value)
    {
        popFront(head);
        count++;
    }
    if(head==nullptr)
    {
        return count;
    }
    Node* cur=head;
    while(cur->next!=nullptr)
    {
        if(cur->next->data==value)
        {
            Node* target=cur->next;
            cur->next=target->next;
            delete target;
            count++;
        }
        else
        {
            cur=cur->next;
        }        
    }
    return count;
}
int main() {
    cout << boolalpha;
    int arr[] = {10, 20, 30, 40, 50}; Node* head = createList(arr, 5);
    cout << "[Test 1] Pop front\n"; cout << popFront(head) << '\n'; printList(head);
    cout << "[Test 2] Pop back\n"; cout << popBack(head) << '\n'; printList(head);
    cout << "[Test 3] Remove middle\n"; cout << removeAt(head, 1) << '\n'; printList(head);
    cout << "[Test 4] Invalid index\n";
    cout << removeAt(head, -1) << '\n'; cout << removeAt(head, 2) << '\n';
    cout << removeAt(head, 100) << '\n'; printList(head);
    cout << "[Test 5] Remove at front and back\n";
    cout << removeAt(head, 0) << '\n'; printList(head);
    cout << removeAt(head, 0) << '\n'; printList(head);
    cout << "[Test 6] Empty list\n";
    cout << popFront(head) << '\n'; cout << popBack(head) << '\n';
    cout << removeAt(head, 0) << '\n'; cout << removeValue(head, 10) << '\n';
    cout << removeAll(head, 10) << '\n';
    cout << "[Test 7] Single node\n";
    pushBack(head, 99); cout << popBack(head) << '\n'; cout << (head == nullptr) << '\n';
    pushBack(head, 88); cout << popFront(head) << '\n'; cout << (head == nullptr) << '\n';
    cout << "[Test 8] Remove first match\n";
    int arr2[] = {20, 10, 20, 30, 20}; head = createList(arr2, 5);
    cout << removeValue(head, 20) << '\n'; printList(head);
    cout << removeValue(head, 20) << '\n'; printList(head);
    cout << removeValue(head, 20) << '\n'; printList(head);
    cout << removeValue(head, 99) << '\n'; printList(head); clear(head);
    cout << "[Test 9] Remove all matches\n";
    int arr3[] = {20, 20, 10, 20, 20, 30, 20}; head = createList(arr3, 7);
    cout << removeAll(head, 20) << '\n'; printList(head); cout << getLength(head) << '\n';
    cout << "[Test 10] No matching value\n";
    cout << removeAll(head, 99) << '\n'; printList(head); clear(head);
    cout << "[Test 11] Remove every node\n";
    int arr4[] = {0, 0, 0, 0}; head = createList(arr4, 4);
    cout << removeAll(head, 0) << '\n'; cout << (head == nullptr) << '\n'; printList(head);
    cout << "[Test 12] Rebuild after removal\n";
    pushBack(head, 100); pushBack(head, 200); printList(head);
    cout << "[Test 13] Final clear\n";
    clear(head); clear(head); cout << (head == nullptr) << '\n';
    return 0;
}
```

### 10.4 综合 Boss：泛型单链表最终版

完整模板类及原题 19 组测试，包含本人独立完成的 reverse 和最终修复的 pushBack。

文件名：`04_boss.cpp`

```cpp
#include <iostream>
#include <string>
using namespace std;
template <typename T>
class SinglyLinkedList {
private:
    struct Node {
        T data;
        Node* next;

        Node(const T& value):data(value),next(nullptr){};
    };

    Node* head;
    Node* tail;
    int size;

public:
    SinglyLinkedList(const SinglyLinkedList&) = delete;
    SinglyLinkedList& operator=(const SinglyLinkedList&) = delete;
    SinglyLinkedList():head(nullptr),tail(nullptr),size(0){};
    void clear()
    {
        while(head != nullptr)
        {
            Node* target = head;
            head = head->next;
            delete target;
        }
        tail = nullptr;
        size = 0;
    }
    ~SinglyLinkedList()
    {
        clear();
    }
    int getSize() const
    {
        return size;
    }
    bool empty() const
    {
        return (head==nullptr);
    }
    void pushFront(const T& value)
    {
        Node* newnode=new Node(value);
        newnode->next=head;
        head=newnode;
        if(head->next==nullptr)
        {
            tail=newnode;
        }
        size++;
    }
    void pushBack(const T& value)
    {
        if(head==nullptr)
        {
            pushFront(value);
            return;
        }
        Node* newnode=new Node(value);
        tail->next=newnode;
        tail=newnode;
        size++;
    }
    bool insert(int index, const T& value)
    {
        if(index<0||index>size)
        {
            return false;
        }
        if(index==0)
        {
            pushFront(value);
            return true;
        }
        if(index==size)
        {
            pushBack(value);
            return true;
        }
        Node* cur=head;
        while(index>1)
        {
            cur=cur->next;
            index--;
        }
        Node* newnode=new Node(value);
        newnode->next=cur->next;
        cur->next=newnode;
        size++;
        return true;
    }
    bool popFront()
    {
        if(head==nullptr)
        {
            return false;
        }
        Node* target=head;
        head=head->next;
        delete target;
        if(head==nullptr)
        {
            tail=nullptr;
        }
        size--;
        return true;
    }
    bool popBack()
    {
        if(head==nullptr)
        {
            return false;
        }
        Node* cur=head;
        if(head->next==nullptr)
        {
            popFront();
            return true;
        }
        while(cur->next->next!=nullptr)
        {
            cur=cur->next;
        }
        Node* target=cur->next;
        cur->next=nullptr;
        delete target;
        tail=cur;
        size--;
        return true;
    }
    bool remove(int index)
    {
        if(index<0||index>=size||head==nullptr)
        {
            return false;
        }   
        if(index==0)
        {
            return popFront();
        }
        if(index==size-1)
        {
            return popBack();
        }
        Node* cur=head;
        while(index>1)
        {
            cur=cur->next;
            index--;
        }
        Node* target=cur->next;
        cur->next=target->next;
        delete target;
        size--;
        return true;
    }
    bool removeValue(const T& value)
    {
        if(head==nullptr)
        {
            return false;
        }
        if(head->data == value)
        {
            return popFront();
        }
        Node* cur=head;
        while(cur->next!=nullptr&&cur->next->data!=value)
        {
            cur=cur->next;
        }
        if(cur->next==nullptr)
        {
            return false;
        }
        Node* target=cur->next;
        if(target==tail)
        {
            tail=cur;
        }
        cur->next=target->next;
        delete target;
        size--;
        return true;
    }
    int removeAll(const T& value)
    {
        int count=0;
        if(head==nullptr)
        {
            return 0;
        }
        while(head!=nullptr&&head->data == value)
        {
            popFront();
            count++;
        }
        if(head==nullptr)
        {
            return count;
        }
        Node* cur=head;
        while(cur->next!=nullptr)
        {
            if(cur->next->data==value)
            {
                Node* target=cur->next;
                if(target==tail)
                {
                    tail=cur;
                }
                cur->next=target->next;
                delete target;
                size--;
                count++;
            }
            else
            {
                cur=cur->next;
            }        
        }
        return count;
    }
    bool get(int index, T& value) const
    {
        if(index<0||index>=size)
        {
            return false;
        }
        const Node* cur=head;
        while(index>0)
        {
            cur=cur->next;
            index--;
        }
        value=cur->data;
        return true;
    }
    bool set(int index, const T& value)
    {
        if(index<0||index>=size)
        {
            return false;
        }
        Node* cur=head;
        while(index>0)
        {
            cur=cur->next;
            index--;
        }
        cur->data=value;
        return true;
    }
    int find(const T& value) const
    {
        int count=0;
        const Node* cur=head;
        while(cur!=nullptr)
        {
            count++;
            if(cur->data==value)
            {
                return count-1;
            }
            cur=cur->next;
        }
        return -1;
    }
    void print() const
    {
        if(head==nullptr)
        {
            cout<<"Empty"<<endl;
        }
        else
        {
            const Node* cur=head;
            while(cur!=nullptr)
            {
                cout<<cur->data<<" ";
                cur=cur->next;
            }
            cout<<endl;
        }
    }
    void reverse()
    {
        if(head==nullptr||head->next==nullptr)
        {
            return;
        }
        Node* temp=tail;
        tail=head;
        head=temp;
        Node* target=tail->next;
        Node* front=tail;
        tail->next=nullptr;
        while(target!=nullptr)
        {
            Node* back=target->next;
            target->next=front;
            front=target;
            target=back;
        }
    }
};
int main() {
    cout << boolalpha;

    SinglyLinkedList<int> list;

    cout << "[Test 1] Initial state\n";
    cout << list.empty() << ' '
         << list.getSize() << '\n';
    list.print();

    cout << "[Test 2] Push front and back\n";
    list.pushBack(20);
    list.pushFront(10);
    list.pushBack(30);
    list.pushFront(0);
    list.print();
    cout << list.getSize() << '\n';

    cout << "[Test 3] Insert\n";
    cout << list.insert(0, -10) << '\n';
    cout << list.insert(3, 15) << '\n';
    cout << list.insert(list.getSize(), 40) << '\n';
    list.print();

    cout << "[Test 4] Invalid insert\n";
    cout << list.insert(-1, 999) << '\n';
    cout << list.insert(100, 999) << '\n';
    list.print();
    cout << list.getSize() << '\n';

    cout << "[Test 5] Get and set\n";
    int value = -999;

    cout << list.get(0, value) << ' ';
    cout << value << '\n';

    cout << list.get(3, value) << ' ';
    cout << value << '\n';

    cout << list.get(7, value) << ' ';
    cout << value << '\n';

    cout << list.set(3, 99) << '\n';
    cout << list.set(-1, 100) << '\n';
    cout << list.set(list.getSize(), 100) << '\n';
    list.print();

    cout << "[Test 6] Find\n";
    cout << list.find(99) << '\n';
    cout << list.find(40) << '\n';
    cout << list.find(999) << '\n';

    cout << "[Test 7] Remove nodes\n";
    cout << list.popFront() << '\n';
    cout << list.popBack() << '\n';
    cout << list.remove(2) << '\n';
    list.print();
    cout << list.getSize() << '\n';

    cout << "[Test 8] Invalid remove\n";
    cout << list.remove(-1) << '\n';
    cout << list.remove(list.getSize()) << '\n';
    list.print();

    cout << "[Test 9] Remove first match\n";
    list.pushFront(20);
    list.pushBack(20);
    list.print();

    cout << list.removeValue(20) << '\n';
    list.print();
    cout << list.removeValue(999) << '\n';

    cout << "[Test 10] Remove all matches\n";
    list.pushFront(20);
    list.pushFront(20);
    list.pushBack(20);
    list.pushBack(20);
    list.print();

    cout << list.removeAll(20) << '\n';
    list.print();
    cout << list.getSize() << '\n';

    cout << "[Test 11] Tail after removal\n";
    list.pushBack(50);
    list.print();

    cout << "[Test 12] Reverse\n";
    list.reverse();
    list.print();
    cout << list.getSize() << '\n';

    list.pushBack(99);
    list.print();

    list.reverse();
    list.print();

    cout << "[Test 13] Clear and empty state\n";
    list.clear();
    list.clear();

    cout << list.empty() << ' '
         << list.getSize() << '\n';

    cout << list.popFront() << '\n';
    cout << list.popBack() << '\n';
    cout << list.remove(0) << '\n';
    cout << list.removeValue(10) << '\n';
    cout << list.removeAll(10) << '\n';

    list.reverse();
    list.print();

    cout << "[Test 14] Single node\n";
    list.pushBack(42);
    list.reverse();
    list.print();

    cout << list.popBack() << '\n';
    cout << list.empty() << '\n';

    list.pushFront(88);
    cout << list.popFront() << '\n';
    cout << list.empty() << '\n';

    cout << "[Test 15] Remove every node\n";
    list.pushBack(7);
    list.pushBack(7);
    list.pushBack(7);

    cout << list.removeAll(7) << '\n';
    cout << list.empty() << ' '
         << list.getSize() << '\n';

    list.pushBack(100);
    list.print();

    cout << "[Test 16] String list\n";
    SinglyLinkedList<string> words;

    words.pushBack("apple");
    words.pushBack("banana");
    words.pushBack("apple");
    words.pushFront("orange");
    words.print();

    cout << words.find("apple") << '\n';
    cout << words.removeAll("apple") << '\n';
    words.print();

    words.set(1, "pear");
    words.reverse();
    words.print();

    string word;
    cout << words.get(0, word) << ' ';
    cout << word << '\n';

    cout << "[Test 17] Double list\n";
    SinglyLinkedList<double> nums;

    nums.pushBack(1.5);
    nums.pushBack(2.5);
    nums.insert(1, 3.5);
    nums.print();

    nums.reverse();
    nums.print();

    cout << "[Test 18] Const interface\n";
    const SinglyLinkedList<int>& ref = list;

    cout << ref.getSize() << '\n';
    cout << ref.empty() << '\n';
    cout << ref.find(100) << '\n';

    cout << ref.get(0, value) << ' ';
    cout << value << '\n';

    ref.print();

    cout << "[Test 19] Destructor\n";
    {
        SinglyLinkedList<int> temp;
        temp.pushBack(1);
        temp.pushBack(2);
        temp.pushBack(3);
    }
    cout << "Finished\n";

    return 0;
}
```

---

## 11. 本轮实际测试记录与成绩

本次整理笔记时，重新从四份归档源码编译并运行原题 main。使用 GCC 14.2.0，编译参数：

```bash
g++ -std=c++17 -Wall -Wextra -pedantic -g \
    -fsanitize=address,undefined -fno-omit-frame-pointer -no-pie \
    04_boss.cpp -o boss
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1 UBSAN_OPTIONS=halt_on_error=1 ./boss
```

| 源码 | 原题测试组数 | 编译 | 正常退出 | ASan/UBSan/泄漏报告 |
|---|---:|---|---|---|
| 01_create_traverse.cpp | 8 | 通过 | 0 | 无 |
| 02_insert.cpp | 12 | 通过 | 0 | 无 |
| 03_remove.cpp | 13 | 通过 | 0 | 无 |
| 04_boss.cpp | 19 | 通过 | 0 | 无 |

四份输出与原题预期一致（允许行末空格）。本轮验证范围是这些原题测试；此前课程中提及的随机、穷举或大规模测试数量并非本轮重新执行的项目，不将它们作为本轮测试结果。未模拟 new 分配失败或无效外部指针，未证明对任意自定义类型均正确。

### 11.1 成绩记录（沿用课堂记录）

| 练习 | 首次 | 最终 | 返工次数 |
|---|---:|---:|---:|
| 节点创建、遍历与查找 | 100 | 100 | 0 |
| 单链表插入 | 100 | 100 | 0 |
| 单链表删除与内存管理 | 100 | 100 | 0 |
| 泛型单链表 Boss | 80 | 100 | 2 |
| 平均 | 95.00 | 100.00 | 2（合计） |

Boss 轨迹：80 → 96 → 100。首次通过率 75%，最终通过率 100%。练习 1 原代码 85/85，取消理论题后折算为 100。Day 6 首次/最终均分为 64.50/82.25，评分规则不同，不能完全等价比较。

## 12. Day 8 衔接提示词

当前尚未确认原始 Day 8 的具体安排。若无法恢复原计划，建议学习栈与队列：栈的 LIFO 原理、顺序栈与链式栈、队列的 FIFO 原理、链式队列与循环队列，再进行分级代码练习和 Boss。

可复制到下一次聊天：

> 我正在进行 14 天 C++17 速成 + 数据结构入门计划，有 C 语言基础，每天约 1.5–2 小时。已完成 Day 1–7（50%）。Day 1–5 学过 C++ 基础、引用/const/vector、指针与动态内存、类和 RAII、模板和泛型动态数组；Day 6 学过复杂度、线性/二分查找、倍增扩容；Day 7 完成单链表创建、遍历、访问、查找、插入、删除、removeAll、泛型封装、head/tail/size 不变量与原地反转。四题最终均为 100 分，Boss 80→96→100，首次平均 95。我的 Day 7 完整源码已归档。优先沿用能确认的 Day 8 原计划；若无法确认，建议栈与队列，并明确是建议。
>
> 中文教学、C++17，每次只讲一个部分并等待我回复继续，概念结合代码和指针图，不重复已经掌握的内容。每次只发一道编程练习，明确接口、功能、边界、测试、预期输出、百分制代码评分。不要布置单独理论题或随堂理论测验；复杂度在代码批改时简述。实际编译、边界测试、ASan/UBSan/泄漏检测，无法运行则说明。先给错误定位、原因、反例和提示，不直接给完整解答；当前题通过再进入下一题。记录首次、返工、最终成绩。重点检查空结构状态维护、遗漏 return 导致重复执行、分号、const、泛型、下标、短路和内存所有权。尚未系统学习深拷贝、移动语义、迭代器及完整异常安全，不提前深入。每日 Markdown 总结以详细知识笔记、实现原理、易错点和本人实际提交的完整最终代码为主，同时附成绩及次日提示词。
