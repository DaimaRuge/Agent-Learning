# 🤖 Agent Learning 课程体系

> 基于 learn.shareai.run 的完整课程材料
> 来源: https://learn.shareai.run/zh/layers/ | https://learn.shareai.run/zh/timeline/
> 生成日期: 2026-03-17

---

## 📋 课程大纲

本课程共 **12 个模块**，分为 **5 个层次**，循序渐进地从基础工具使用到多 Agent 协作。

### 层次概览

| 层次 | 名称 | 模块数 | 核心能力 |
|------|------|--------|----------|
| L1 | Tools & Execution (工具与执行) | 2 | Agent 基础能力 |
| L2 | Planning & Coordination (规划与协调) | 4 | 任务组织与分解 |
| L3 | Memory Management (内存管理) | 1 | 上下文压缩与持久化 |
| L4 | Concurrency (并发) | 1 | 后台任务处理 |
| L5 | Collaboration (协作) | 4 | 多 Agent 团队协作 |

### 模块详细列表

| 模块 | 层次 | 主题 | 代码量 | 工具数 |
|------|------|------|--------|--------|
| s01 | L1 | The Agent Loop - 最小 Agent 内核 | 84 LOC | 1 tool |
| s02 | L1 | One Handler Per Tool - 工具注册与分发 | 120 LOC | 4 tools |
| s03 | L2 | WritePlan Before You Act - 规划先行 | 176 LOC | 5 tools |
| s04 | L2 | Subagents - 子 Agent 隔离 | 151 LOC | 5 tools |
| s05 | L2 | Skills - 按需加载知识 | 187 LOC | 5 tools |
| s06 | L3 | Three-Layer Compression - 三层压缩 | 205 LOC | 5 tools |
| s07 | L2 | Task Graph + Dependencies - 任务图谱 | 207 LOC | 8 tools |
| s08 | L4 | Background Tasks - 后台任务 | 198 LOC | 6 tools |
| s09 | L5 | Agent Teams - Agent 团队 | 348 LOC | 10 tools |
| s10 | L5 | Team Protocols - 团队通信协议 | 419 LOC | 12 tools |
| s11 | L5 | Autonomous Agents - 自主 Agent | 499 LOC | 14 tools |
| s12 | L5 | Worktree + Task Isolation - 任务隔离 | 694 LOC | 16 tools |

---

## 📅 学习计划（学习路径）

### 🚀 推荐路线

#### 入门路径（1-4周）
**目标**: 掌握 Agent 基础能力

| 周次 | 模块 | 主题 | 预计时长 |
|------|------|------|----------|
| 第1周 | s01 | The Agent Loop | 2小时 |
| 第1周 | s02 | One Handler Per Tool | 3小时 |
| 第2周 | s03 | WritePlan Before You Act | 3小时 |
| 第3周 | s04 | Subagents | 3小时 |
| 第4周 | s05 | Skills | 3小时 |

#### 进阶路径（5-8周）
**目标**: 掌握任务规划与内存管理

| 周次 | 模块 | 主题 | 预计时长 |
|------|------|------|----------|
| 第5周 | s06 | Three-Layer Compression | 4小时 |
| 第6周 | s07 | Task Graph + Dependencies | 4小时 |
| 第7周 | s08 | Background Tasks | 3小时 |
| 第8周 | 复习与项目 | 综合练习 | 4小时 |

#### 高级路径（9-12周）
**目标**: 掌握多 Agent 协作

| 周次 | 模块 | 主题 | 预计时长 |
|------|------|------|----------|
| 第9周 | s09 | Agent Teams | 4小时 |
| 第10周 | s10 | Team Protocols | 5小时 |
| 第11周 | s11 | Autonomous Agents | 5小时 |
| 第12周 | s12 | Worktree + Isolation | 6小时 |

### 🎯 里程碑

- **入门完成**: 完成 s01-s05，能够构建基础 Agent
- **进阶完成**: 完成 s06-s08，能够处理复杂任务
- **高级完成**: 完成 s09-s12，能够构建多 Agent 系统

---

## 📖 课程讲义

### L1: Tools & Execution（工具与执行）

#### s01: The Agent Loop - 最小 Agent 内核

**核心概念**
- Agent = while 循环 + 工具
- 循环不变：获取输入 → 选择工具 → 执行 → 获取结果 → 判断是否继续

**代码结构**
```javascript
// 最简 Agent 内核 (~84 LOC)
while (true) {
  const input = await getInput();
  const result = await execute(input);
  if (shouldStop(result)) break;
}
```

**关键要点**
1. 工具是 Agent 与世界交互的桥梁
2. 循环模式是所有 Agent 的基础
3. 单一工具也能构建有效 Agent

---

#### s02: One Handler Per Tool - 工具注册与分发

**核心概念**
- 工具处理器一一对应
- 分发映射表（dispatch map）
- 新工具不影响循环结构

**代码结构**
```javascript
// 工具分发映射
const handlers = {
  'bash': bashHandler,
  'read': readHandler,
  'write': writeHandler,
  'edit': editHandler
};

function dispatch(toolName, args) {
  return handlers[toolName]?.(args);
}
```

**关键要点**
1. 统一的工具接口设计
2. 可扩展的工具注册机制
3. 关注点分离：循环逻辑 vs 工具实现

---

### L2: Planning & Coordination（规划与协调）

#### s03: WritePlan Before You Act - 规划先行

**核心概念**
- 无计划 = 漂移（drift）
- 先列出步骤，再执行
- 待办列表（Todo List）模式

**代码结构**
```javascript
// 规划先行模式
const plan = [
  { step: 1, task: '分析需求', status: 'pending' },
  { step: 2, task: '编写代码', status: 'pending' },
  { step: 3, task: '测试验证', status: 'pending' }
];
```

**关键要点**
1. 明确的任务分解
2. 状态跟踪与进度可视化
3. 失败恢复与回溯

---

#### s04: Subagents - 子 Agent 隔离

**核心概念**
- 子 Agent 使用独立的 messages[]
- 保持主对话清洁
- 任务委托模式

**代码结构**
```javascript
// 子 Agent 隔离
const subAgent = {
  messages: [],  // 独立的消息历史
  execute: async (task) => {
    // 在独立上下文中执行
  }
};
```

**关键要点**
1. 上下文隔离避免污染
2. 清晰的主从职责划分
3. 结果聚合与汇总

---

#### s05: Skills - 按需加载知识

**核心概念**
- 知识注入时机：使用时而非预加载
- tool_result 传递知识
- 动态技能加载

**代码结构**
```javascript
// 按需加载技能
async function loadSkill(skillName) {
  const skill = await fetchSkill(skillName);
  return tool_result(skill.content);
}
```

**关键要点**
1. 减少上下文长度
2. 按需获取专业知识
3. 技能可复用与共享

---

#### s07: Task Graph + Dependencies - 任务图谱

**核心概念**
- 基于文件的任务图
- 排序、并行与依赖管理
- 多 Agent 协作的协调骨架

**代码结构**
```javascript
// 任务图结构
const taskGraph = {
  nodes: ['task1', 'task2', 'task3'],
  edges: [
    { from: 'task1', to: 'task2' },  // task1 → task2
    { from: 'task2', to: 'task3' }   // task2 → task3
  ],
  parallel: ['taskA', 'taskB']       // 可并行任务
};
```

**关键要点**
1. 可视化任务依赖关系
2. 智能调度与并行优化
3. 循环检测与死锁预防

---

### L3: Memory Management（内存管理）

#### s06: Three-Layer Compression - 三层压缩

**核心概念**
- 上下文会满
- 三层压缩策略实现无限会话
- HOT → WARM → COLD 记忆层次

**压缩层次**
1. **HOT (热层)**: 当前会话核心信息
2. **WARM (温层)**: 近期重要上下文摘要
3. **COLD (冷层)**: 历史信息向量化存储

**代码结构**
```javascript
// 三层压缩策略
const memory = {
  hot: { maxTokens: 4000, compress: summary },
  warm: { maxTokens: 12000, compress: extract },
  cold: { store: vectorDB, recall: semanticSearch }
};
```

**关键要点**
1. 主动压缩而非被动溢出
2. 语义保留与检索
3. 长期记忆的向量化

---

### L4: Concurrency（并发）

#### s08: Background Tasks - 后台任务

**核心概念**
- 后台线程 + 通知总线
- 非阻塞执行
- Agent 持续思考

**代码结构**
```javascript
// 后台任务模式
const backgroundTask = {
  run: async () => {
    // 后台执行
    notify('task:complete', result);
  }
};
```

**关键要点**
1. 慢操作后台执行
2. 事件驱动通知
3. 并行处理提高效率

---

### L5: Collaboration（协作）

#### s09: Agent Teams - Agent 团队

**核心概念**
- 团队 + 消息传递 + 邮箱
- 异步委托模式
- 持久化队友

**代码结构**
```javascript
// Agent 团队模式
const team = {
  leader: agent1,
  teammates: [agent2, agent3, agent4],
  mailboxes: {
    agent2: [],
    agent3: [],
    agent4: []
  }
};
```

**关键要点**
1. 单一 Agent 无法完成复杂任务
2. 异步消息传递
3. 职责分工与协作

---

#### s10: Team Protocols - 团队通信协议

**核心概念**
- 请求-响应模式驱动所有团队协商
- 统一通信规范
- 协议即接口

**协议结构**
```javascript
// 团队通信协议
const protocol = {
  request: { type, payload, sender, timestamp },
  response: { status, data, error },
  negotiate: { proposal, counter, accept }
};
```

**关键要点**
1. 标准化通信格式
2. 明确的协议状态机
3. 可扩展的协议设计

---

#### s11: Autonomous Agents - 自主 Agent

**核心概念**
- 队友自主扫描任务板并认领任务
- 无需领导分配
- 主动式协作

**代码结构**
```javascript
// 自主 Agent 模式
class AutonomousAgent {
  async scanBoard(taskBoard) {
    const availableTasks = taskBoard.filter(t => t.status === 'open');
    const claimed = await this.claimTask(availableTasks[0]);
    return claimed;
  }
}
```

**关键要点**
1. 任务公开池
2. 自主任务认领
3. 负载均衡与效率优化

---

#### s12: Worktree + Task Isolation - 任务隔离

**核心概念**
- 每个 Agent 工作在独立目录
- 任务管理目标，worktree 管理目录
- ID 绑定隔离

**代码结构**
```javascript
// 任务隔离模式
const worktree = {
  'agent-1': { dir: '/workspace/agent1', taskId: 'task-001' },
  'agent-2': { dir: '/workspace/agent2', taskId: 'task-002' },
  'agent-3': { dir: '/workspace/agent3', taskId: 'task-003' }
};
```

**关键要点**
1. 目录级隔离
2. 文件系统冲突避免
3. 并行开发的物理基础

---

## 📝 练习材料

### 练习 1: 构建最小 Agent（对应 s01）

**目标**: 使用 while 循环和一个工具构建简单 Agent

**任务**:
1. 实现一个读取用户输入的循环
2. 添加一个工具（如 echo）
3. 实现基本的执行-判断循环

**进阶**: 添加错误处理和退出条件

---

###练习 2: 工具注册系统（对应 s02）

**目标**: 实现可扩展的工具分发机制

**任务**:
1. 创建至少 4 个工具处理器
2. 实现 dispatch 函数
3. 添加新工具而不修改循环代码

**进阶**: 实现工具参数验证

---

### 练习 3: 任务规划器（对应 s03）

**目标**: 实现规划先行的任务执行

**任务**:
1. 创建待办列表数据结构
2. 实现任务状态跟踪
3. 添加完成/失败状态更新

**进阶**: 实现任务依赖排序

---

### 练习 4: 子 Agent 实现（对应 s04）

**目标**: 实现上下文隔离的子 Agent

**任务**:
1. 创建独立的 messages 数组
2. 实现子 Agent 执行函数
3. 实现结果汇总机制

**进阶**: 实现多级子 Agent 嵌套

---

### 练习 5: 技能按需加载（对应 s05）

**目标**: 实现动态技能加载

**任务**:
1. 创建技能存储（模拟数据库）
2. 实现 fetchSkill 函数
3. 实现 tool_result 格式输出

**进阶**: 实现技能版本管理和缓存

---

### 练习 6: 记忆压缩（对应 s06）

**目标**: 实现三层记忆压缩

**任务**:
1. 实现 HOT 层（当前会话）
2. 实现 WARM 层（摘要提取）
3. 实现 COLD 层（向量存储+检索）

**进阶**: 实现语义相似度检索

---

### 练习 7: 任务图谱（对应 s07）

**目标**: 实现任务依赖图

**任务**:
1. 定义任务节点和边
2. 实现拓扑排序
3. 实现并行任务识别

**进阶**: 实现循环检测和动态调度

---

### 练习 8: 后台任务（对应 s08）

**目标**: 实现非阻塞后台执行

**任务**:
1. 实现后台任务队列
2. 实现通知回调机制
3. 实现任务状态轮询

**进阶**: 实现优先级队列

---

### 练习 9: Agent 团队（对应 s09）

**目标**: 实现多 Agent 协作

**任务**:
1. 创建多个 Agent 实例
2. 实现邮箱消息队列
3. 实现任务委托和结果返回

**进阶**: 实现超时处理和重试

---

### 练习 10: 通信协议（对应 s10）

**目标**: 实现团队通信协议

**任务**:
1. 定义协议消息格式
2. 实现请求-响应处理
3. 实现协商状态机

**进阶**: 支持多轮协商

---

### 练习 11: 自主 Agent（对应 s11）

**目标**: 实现任务自驱动

**任务**:
1. 创建公共任务板
2. 实现任务扫描功能
3. 实现任务认领机制

**进阶**: 实现任务竞拍和分配优化

---

### 练习 12: 任务隔离（对应 s12）

**目标**: 实现目录级隔离

**任务**:
1. 创建 worktree 管理器
2. 实现基于任务 ID 的目录分配
3. 实现跨目录文件引用

**进阶**: 实现资源限制和配额管理

---

## 📊 测试题目

### 选择题（每题 5 分，共 30 分）

**1. Agent 循环的核心组件是？**
- A) 工具 + 知识库
- B) while 循环 + 工具
- C) 规划器 + 执行器
- D) 内存 + 消息

**2. 工具分发映射的主要目的是？**
- A) 增加代码复杂度
- B) 解耦工具与循环逻辑
- C) 减少内存使用
- D) 加快执行速度

**3. 子 Agent 隔离的关键是？**
- A) 独立的文件系统
- B) 独立的 messages[]
- C) 独立的网络连接
- D) 独立的工具集

**4. 三层压缩中，COLD 层使用什么技术？**
- A) Token 计数
- B) 向量数据库
- C) JSON 压缩
- D) Base64 编码

**5. 自主 Agent 的核心特征是？**
- A) 等待领导分配任务
- B) 主动扫描并认领任务
- C) 独立完成所有任务
- D) 不与其他 Agent 通信

**6. Worktree 隔离的单位是？**
- A) 文件
- B) 进程
- C) 目录
- D) 线程

---

### 判断题（每题 3 分，共 15 分）

**1. 规划应该发生在执行之前。** ( )

**2. Skills 应该在系统提示中预加载。** ( )

**3. 后台任务会阻塞 Agent 的主线程。** ( )

**4. 任务图谱可以支持并行任务优化。** ( )

**5. 自主 Agent 需要领导来分配任务。** ( )

---

### 简答题（每题 10 分，共 30 分）

**1. 解释"无计划 = 漂移"的概念，并说明如何避免？**

**2. 描述三层压缩策略的工作原理及其优势？**

**3. 说明 Agent 团队中邮箱（mailbox）的作用是什么？**

---

### 编程题（共 25 分）

**题目**: 实现一个简单的任务规划器

**要求**:
1. 创建任务结构（包含 id、描述、状态）
2. 实现添加任务功能
3. 实现任务状态更新
4. 实现任务列表显示

**示例输入**:
```
add "完成代码审查"
add "编写测试用例"
update 1 done
list
```

**预期输出**:
```
[ ] 1. 完成代码审查
[x] 2. 编写测试用例
```

---

## 📎 参考资源

- 课程网站: https://learn.shareai.run/zh/
- Layers: https://learn.shareai.run/zh/layers/
- Timeline: https://learn.shareai.run/zh/timeline/

---

*本课程材料由 AI 生成，仅供学习参考*
