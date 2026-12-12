# Day 10 学习总结：队列（Queue）

## 一、学习进度与成绩

- 学习计划：14 天 C++ 速成 + 数据结构入门，C++17。
- 今日状态：已结课，综合 Boss 验收通过。
- 总体进度：10/14（71.43%），剩余 4 天。

| 项目 | 记录 |
|---|---:|
| Boss 数量 | 1 |
| 首次得分／平均分 | 91（静态暂定评分） |
| 最终得分／平均分 | 100 |
| 首次通过率 | 0% |
| 最终通过率 | 100% |
| 返工次数 | 1 |

## 二、知识总结

### 1. 队列 ADT

- FIFO（先进先出），队尾入队、队头出队；与 LIFO 栈不同。
- enqueue/dequeue 修改状态；front/back 只读取，empty/getSize 等查询应为 const。
- bool + 引用输出参数：空队列读取或出队失败时返回 false，保持输出参数不变。
- 合理实现下基本操作为 O(1)。

### 2. 顺序队列与循环队列

普通数组队列若不断递增下标，可能出现前部有空位但尾部无法写入的假溢出。循环队列通过取模回绕复用空间，物理存储仍为连续数组。

本课统一使用 size 计数法，不浪费一个数组位置。frontIndex 指向队头，rearIndex 指向下一次写入的位置，而非实际队尾。

| 操作 | 公式（数学意义） |
|---|---|
| 队空 | size == 0 |
| 队满 | size == capacity |
| 入队位置 | rearIndex |
| 入队后下标 | (rearIndex + 1) % capacity |
| 出队位置 | frontIndex |
| 出队后下标 | (frontIndex + 1) % capacity |
| 非空时实际队尾 | (rearIndex - 1 + capacity) % capacity |
| 第 i 个逻辑元素 | (frontIndex + i) % capacity |
| 结构位置关系 | rearIndex == (frontIndex + size) % capacity |

注意：含加法的公式在 C++ 中应防止 int 溢出，先将操作数提升至 long long；capacity 必须大于 0。容量为 1 时两个下标始终为 0，仍能凭 size 正确区分空满。

动态循环队列扩容（仅讲解）：按逻辑顺序复制有效元素，取模使用旧容量，再更新容量、frontIndex=0、rearIndex=size（新容量大于 size）。倍增扩容的入队均摊 O(1)。

### 3. 链式队列（仅讲解）

- 单链表尾插、头删，维护 head/tail/size；首个节点同时为 head 与 tail。
- 最后一个节点删除后 head、tail 均须置空，size 为 0。
- 非空时 tail->next == nullptr；可达节点数等于 size，最后可达节点为 tail，无环。
- 入队与出队 O(1)，清空 O(n)；没有单独提交链式队列代码。

### 4. std::queue 与 BFS 初步认识

- std::queue 是容器适配器，默认底层为 std::deque；也可使用满足接口要求的 std::list。
- push、pop、front、back、empty、size；pop 不返回值，无直接 clear 或迭代器接口。
- 先判空再 front/pop；取出所有元素会清空原队列。
- BFS 使用 FIFO 队列逐层访问节点；一般图应在发现节点时记录，防止重复入队。仅了解基本思想，尚未实现树或图 BFS。

### 5. FCFS 单窗口任务调度

- 非抢占：同一时刻只执行一个任务；正在执行的任务不占等待队列容量。
- 窗口忙且等待队列满时拒绝新任务；相同到达时间保持输入顺序。
- 同时完成和到达：先完成当前任务，再让原有等待队头开始，最后处理新到达任务。
- 全部输入处理后，继续完成当前及剩余等待任务。
- finishTime = startTime + duration；waitingTime = startTime - arrivalTime；turnaroundTime = finishTime - arrivalTime。
- 平均等待/周转时间仅统计完成任务；无完成任务返回 0.0。
- 按事件推进而非逐单位时间循环。无任务时可直接跳至下一到达时间。

## 三、综合 Boss：泛型循环队列与限容量任务调度系统

### 1. 实现范围

- CircularQueue<T>：固定容量动态数组 new T[] / delete[]，禁止拷贝，非法容量抛出 std::invalid_argument。
- 公共接口：构造、析构、enqueue、dequeue、front、back、empty、full、getSize、getCapacity、clear、checkInvariant。
- clear 只重置三个状态变量，保留原数组和容量。失败操作不改变状态或输出。
- checkInvariant 检查 data 非空、capacity 正数、size 范围、两个下标范围和位置关系；先检查合法性再取模。
- 独立 simulateFCFS(const vector<Task>&, int)：实际使用 CircularQueue<Task>，返回 SimulationResult（completed、rejected、两个平均值）。TaskResult 的四个时间字段均为 long long。
- 输入任务最多 100000，等待容量 1～100000，到达时间 0～10^9，耗时 1～10^9，任务 id 唯一且为正整数，按到达时间非递减排列。

### 2. 自主实现的设计思路

用 currenttask.id == 0 表示窗口空闲（利用题目正整数 id 约束）。每次处理新任务前，用 while 连续完成结束时间不晚于该任务到达时间的当前任务，并及时从等待队列取出下一任务。窗口空闲时直接启动新任务，否则尝试入队或拒绝。输入结束后再通过 while 清理剩余任务。队列与业务逻辑分离。

### 3. 核心测试样例

等待容量为 2，任务依次为 {1,0,4}、{2,1,3}、{3,2,2}、{4,3,5}、{5,4,1}、{6,4,2}（id, arrivalTime, duration）。

| id | start | finish | waiting | turnaround |
|---:|---:|---:|---:|---:|
| 1 | 0 | 4 | 0 | 4 |
| 2 | 4 | 7 | 3 | 6 |
| 3 | 7 | 9 | 5 | 7 |
| 5 | 9 | 10 | 5 | 6 |

拒绝顺序：4、6；平均等待 3.25；平均周转 5.75。

### 4. 复杂度

队列各公共查询与操作（含 clear/checkInvariant）为 O(1)，存储 O(capacity)，按元素操作常数成本计。FCFS 中每个任务至多入队、出队、完成各一次，故调度 O(n)，含数组初始化为 O(n + queueCapacity)，辅助空间 O(queueCapacity)，不含结果向量。

## 四、首次错误与返工

| 问题 | 修复 |
|---|---|
| clear 三个赋值缺少分号 | 补齐分号 |
| checkInvariant 的 int 加法可能溢出 | 先将 rearIndex 保存为 long long m，再计算 (m-frontIndex+capacity)%capacity |
| back 同类溢出风险 | 使用 long long m 计算实际队尾 |
| int i 与 tasks.size() 比较警告 | 改为 size_t i |
| 缺少 main() | 按本人要求由导师补充，核心实现未修改 |

首次扣分：clear 4 分、checkInvariant 4 分、代码结构及质量 1 分。首次 FCFS 核心逻辑静态检查正确，返工未改动调度算法。首次编译失败，未运行完整功能测试；独立算术测试复现了溢出。

重要经验：long long n = a + b 并不能保证右侧 int 加法安全；需要在运算之前提升操作数类型。提交前先本地编译检查分号和警告。

## 五、最终验收记录

最终代码：Day10_Boss.cpp（main 由导师补充，其他核心实现由本人完成）。C++17 编译启用 -Wall -Wextra -Wpedantic -Werror，无警告无错误。以下测试在原结课验收中通过，整理本总结时亦重新运行了现存普通测试和 ASan/UBSan 测试程序，均输出 ALL PASSED。

| 项目 | 结果 |
|---|---|
| 公开测试 | 10/10 |
| 隐藏边界与非法容量 | 通过 |
| 泛型 | int / double / char / string / Task |
| const 与禁用拷贝 | 通过 |
| 人为非法结构 | 11/11 |
| 极大容量合法元数据 | 2/2 |
| 随机队列对照 std::queue | 20000 次 |
| 随机 FCFS 对照独立预约模型 | 5000 组 |
| 循环队列压力 | 100000 容量 |
| 调度压力 | 3 组各 100000 任务 |
| ASan / UBSan / 内存泄漏检测 | 通过 |

极大容量测试仅修改元数据，不实际分配数十亿个元素；浮点平均值使用 1e-12 相对误差容限（绝对误差下限为 1e-12）。不要求高级对象生命周期管理或高级异常安全。仍可优化：用 long long 累计时间后转换 double；提取重复的任务完成逻辑。这两项不扣分、不再返工。

## 六、近期成绩趋势

| 日期 | Boss 首次 | 最终 | 返工 |
|---|---:|---:|---:|
| Day 7 | 80 | 100 | 2 |
| Day 8 | 89 | 100 | 1 |
| Day 9 | 85 | 100 | 1 |
| Day 10 | 91 | 100 | 1 |

近四天 Boss 首次平均 86.25，最终平均 100.00（仅统计 Boss，不包含 Day 7 分级练习）。

## 七、Day 11 预告

递归与二叉树基础：递归终止条件、调用栈、二叉树术语与泛型节点、前序/中序/后序遍历、队列实现层序遍历、高度、节点数量、递归释放。具体 Boss 范围下一课确定。继续只安排一道综合编程 Boss，无独立理论题。
