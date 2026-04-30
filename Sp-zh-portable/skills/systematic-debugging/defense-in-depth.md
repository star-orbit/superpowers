# Defense-in-Depth Validation

## 概述

因非法数据导致的 bug，若只在一处加校验，其他 code path、重构或 mocks 仍可能绕过。

**Core principle：** 在数据流经**每一层**都校验；让该类 bug **结构上难以发生**。

## 为何多层

单层：「修了这个 bug」  
多层：「让这类 bug 几乎不可能」

不同层抓到不同情形：
- Entry 拦住大部分无效输入  
- Business logic 抓边角  
- Environment guard 卡住上下文相关的危险操作  
- Debug logging 在其它层失效时仍可取证  

## 四层模型

### Layer 1：Entry Point Validation
在 API 边界拒绝明显无效输入。

### Layer 2：Business Logic Validation
确保数据对该操作语义成立。

### Layer 3：Environment Guards
在特定上下文阻止危险操作（如测试禁止在 tmp 外 `git init`）。

### Layer 4：Debug Instrumentation
记录 forensics 所需上下文。

（代码示例与原英文一致，保留在仓库中可复制使用。）

## 应用步骤

发现 bug 后：

1. **Trace data flow** — 坏值从哪来到哪去  
2. **列出所有关卡** — 数据经过哪些点  
3. **每层加校验** — entry、business、environment、debug  
4. **分层测** — 尝试绕过第一层，确认第二层仍能拦  

## 要点

测试中曾出现：**每一层都曾单独拦到其它层漏掉的问题**。不同 path 绕过 entry；mocks 绕过 business；跨平台边角需要 environment guard。

**不要在第一道门就停下。** 数据经过的每层都值得一道检查。
