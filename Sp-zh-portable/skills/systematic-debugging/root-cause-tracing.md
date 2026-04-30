# Root Cause Tracing（根因追溯）

## 概述

Bug 常深埋在 call stack 里（例如在错误目录执行 `git init`、文件生成路径错、`database` 用错路径）。本能是在报错处补丁，那只是治 **symptom**。

**核心原则：** 沿调用链反向追溯到**原始触发点**，在源头修复。

## 何时使用

```dot
digraph when_to_use {
    "Bug 出在 stack 深层？" [shape=diamond];
    "能往回追？" [shape=diamond];
    "在报错点糊弄" [shape=box];
    "追到原始触发" [shape=box];
    "更好：再加 defense-in-depth" [shape=box];

    "Bug 出在 stack 深层？" -> "能往回追？" [label="是"];
    "能往回追？" -> "追到原始触发" [label="是"];
    "能往回追？" -> "在报错点糊弄" [label="否，死胡同"];
    "追到原始触发" -> "更好：再加 defense-in-depth";
}
```

**适用于：**
- 执行较深才出错（非入口）
- Stack trace 调用链很长
- 说不清无效数据从何而来
- 要定位是哪个 test/代码触发

## 追溯过程

### 1. 观察症状
```
Error: git init failed in /Users/jesse/project/packages/core
```

### 2. 找直接原因
**哪段代码直接导致？**
```typescript
await execFileAsync('git', ['init'], { cwd: projectDir });
```

### 3. 问：谁调用的？
```typescript
WorktreeManager.createSessionWorktree(projectDir, sessionId)
  → Session.initializeWorkspace()
  → Session.create()
  → Project.create() 中的 test
```

### 4. 继续向上
**传入了什么值？**
- `projectDir = ''`（空字符串）
- 空字符串作 `cwd` 会落成 `process.cwd()`
- 即源码目录！

### 5. 找原始触发
**空串从哪来的？**
```typescript
const context = setupCoreTest(); // 返回 { tempDir: '' }
Project.create('name', context.tempDir); // 在 beforeEach 之前访问！
```

## 加 Stack Trace

手工追不动时加 instrumentation：

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    stack,
  });

  await execFileAsync('git', ['init'], { cwd: directory });
}
```

**要点：** 测试里用 `console.error()`（logger 可能被吞）

**抓取：**
```bash
npm test 2>&1 | grep 'DEBUG git init'
```

**分析：** 找 test 文件名与行号、是否同一参数模式。

## 找「污染」用例

若测试跑着跑着状态坏了但不知哪条：

用本目录 `find-polluter.sh`：
```bash
./find-polluter.sh '.git' 'src/**/*.test.ts'
```

逐条跑测，停在第一条污染者。

## 关键原则

```dot
digraph principle {
    "找到直接原因" [shape=ellipse];
    "能再上一级？" [shape=diamond];
    "继续往回追" [shape=box];
    "这是源头？" [shape=diamond];
    "在源头修复" [shape=box];
    "每层加校验" [shape=box];
    "结构上难以再犯" [shape=doublecircle];
    "切勿只补丁症状处" [shape=octagon, style=filled, fillcolor=red, fontcolor=white];

    "找到直接原因" -> "能再上一级？";
    "能再上一级？" -> "继续往回追" [label="是"];
    "能再上一级？" -> "切勿只补丁症状处" [label="否"];
    "继续往回追" -> "这是源头？";
    "这是源头？" -> "继续往回追" [label="否"];
    "这是源头？" -> "在源头修复" [label="是"];
    "在源头修复" -> "每层加校验";
    "每层加校验" -> "结构上难以再犯";
}
```

**永远不要只在报错点画句号。** 反向追到原始触发再修。

## Stack trace 技巧

- **测试：** 优先 `console.error()`，慎用被抑制的 logger  
- **时机：** 在危险操作**之前**打日志  
- **上下文：** directory、cwd、环境变量  
- **抓 stack：** `new Error().stack`  

## 实际案例（节选）

2025-10-03：**空 projectDir → 源码目录里出现 `.git`**  
通过 5 层 trace 定在源头 getter；加 4 层 defense；1847 tests 全过、无污染。
