# 工作流组件扩展指南

本文档说明如何为工作流设计器添加新的组件类型。

## 架构设计

工作流系统采用**插件化架构**，基于以下设计模式：

- **策略模式**: 每种节点类型有独立的执行器
- **工厂模式**: 自动注册和获取执行器
- **开闭原则**: 添加新组件无需修改核心代码

## 核心组件

```
NodeExecutor (接口)
    ├── StartNodeExecutor (开始节点)
    ├── EndNodeExecutor (结束节点)
    ├── AgentNodeExecutor (Agent节点，调用LLM)
    └── TransformNodeExecutor (转换节点，示例)

NodeExecutorFactory (工厂)
    └── 自动注册所有 NodeExecutor 实现
```

## 添加新组件的步骤

### 步骤 1: 创建执行器类

在 `src/main/java/com/example/demo/workflow/executor/` 目录下创建新的执行器类：

```java
package com.example.demo.workflow.executor;

import com.example.demo.workflow.WorkflowConfig;
import com.example.demo.workflow.WorkflowState;
import org.springframework.stereotype.Component;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * 你的新组件执行器
 */
@Component  // 重要：添加此注解，Spring会自动注册
public class YourNewNodeExecutor implements NodeExecutor {

    // 如果需要依赖其他服务，通过构造函数注入
    // private final SomeService someService;
    // public YourNewNodeExecutor(SomeService someService) {
    //     this.someService = someService;
    // }

    @Override
    public Map<String, Object> execute(WorkflowConfig.WorkflowNode node, WorkflowState state) {
        Map<String, Object> updates = new HashMap<>();
        updates.put(WorkflowState.CURRENT_NODE, node.id());

        try {
            // 1. 获取节点配置
            String someConfig = (String) node.config().getOrDefault("someConfig", "defaultValue");
            
            // 2. 获取输入数据
            String input = state.input();
            String previousOutput = state.output();
            
            // 3. 执行你的业务逻辑
            String result = doYourWork(input, previousOutput, someConfig);
            
            // 4. 更新状态
            updates.put(WorkflowState.OUTPUT, result);
            updates.put(WorkflowState.EXECUTION_LOG, List.of(
                    "执行节点: " + node.label() + " - 处理完成"
            ));
        } catch (Exception e) {
            updates.put(WorkflowState.OUTPUT, "执行失败: " + e.getMessage());
            updates.put(WorkflowState.EXECUTION_LOG, List.of(
                    "执行节点: " + node.label() + " - 错误: " + e.getMessage()
            ));
        }

        return updates;
    }

    @Override
    public String getSupportedType() {
        return "your_new_type";  // 节点类型标识，前端会用到
    }
    
    private String doYourWork(String input, String output, String config) {
        // 实现你的业务逻辑
        return "处理结果";
    }
}
```

### 步骤 2: 更新前端组件库

在 `workflow.html` 中添加新组件按钮：

```html
<div class="toolbar">
    <span class="toolbar-title">组件：</span>
    <button class="component-btn start" data-type="start">➕ 开始</button>
    <button class="component-btn agent" data-type="agent">🤖 Agent</button>
    <button class="component-btn end" data-type="end">🏁 结束</button>
    
    <!-- 添加新组件按钮 -->
    <button class="component-btn your-new" data-type="your_new_type">🔧 你的新组件</button>
</div>
```

### 步骤 3: 添加组件样式

在 `workflow.html` 的 `<style>` 中添加：

```css
.component-btn.your-new {
    border-color: #f59e0b;  /* 橙色边框 */
    color: #f59e0b;
}

.component-btn.your-new:hover {
    background: #f59e0b;
    color: white;
}

.workflow-node.your_new_type {
    background: #f59e0b;
    border-color: #d97706;
    color: white;
}
```

### 步骤 4: 更新 JavaScript 配置逻辑

在 `workflow.js` 的 `createNode` 函数中添加默认配置：

```javascript
function createNode(type, x, y) {
    const node = {
        id: `node_${nodeIdCounter++}`,
        type: type,
        x: x,
        y: y,
        label: getDefaultLabel(type),
        config: getDefaultConfig(type)
    };
    nodes.push(node);
    renderNodes();
    selectNode(node);
}

function getDefaultLabel(type) {
    switch(type) {
        case 'start': return '开始';
        case 'end': return '结束';
        case 'agent': return `Agent ${nodeIdCounter}`;
        case 'your_new_type': return `新组件 ${nodeIdCounter}`;
        default: return `节点 ${nodeIdCounter}`;
    }
}

function getDefaultConfig(type) {
    switch(type) {
        case 'agent':
            return {
                systemPrompt: '你是一个AI助手',
                userPrompt: '请回答问题: {input}'
            };
        case 'your_new_type':
            return {
                someConfig: 'defaultValue'
            };
        default:
            return {};
    }
}
```

### 步骤 5: 添加配置面板

在 `workflow.js` 的 `renderNodeConfig` 函数中添加配置UI：

```javascript
function renderNodeConfig(node) {
    if (node.type === 'agent') {
        // Agent 配置...
    } else if (node.type === 'your_new_type') {
        nodeConfig.innerHTML = `
            <label>
                节点名称：
                <input type="text" value="${node.label}" 
                       onchange="updateNodeLabel('${node.id}', this.value)">
            </label>
            <label>
                配置项：
                <input type="text" value="${node.config.someConfig || ''}" 
                       onchange="updateNodeConfig('${node.id}', 'someConfig', this.value)">
            </label>
        `;
    } else {
        // 其他节点配置...
    }
}
```

## 完成！

新组件已自动集成到系统中，无需修改核心代码。

**工厂会自动发现**：由于使用了 `@Component` 注解和构造函数注入，Spring 会自动找到所有 `NodeExecutor` 实现并注册到工厂中。

## 已有组件示例

### 1. StartNodeExecutor (开始节点)
- 类型: `start`
- 功能: 初始化工作流
- 配置: 无

### 2. AgentNodeExecutor (Agent节点)
- 类型: `agent`
- 功能: 调用LLM处理数据
- 配置: 
  - `systemPrompt`: 系统提示词
  - `userPrompt`: 用户提示词模板（支持 `{input}`, `{output}` 占位符）

### 3. EndNodeExecutor (结束节点)
- 类型: `end`
- 功能: 输出最终结果
- 配置: 无

### 4. TransformNodeExecutor (转换节点，示例)
- 类型: `transform`
- 功能: 文本转换（大写、小写、反转、计算长度）
- 配置:
  - `transformType`: 转换类型（uppercase/lowercase/reverse/length）

## 未来可添加的组件示例

- **ConditionNode**: 条件判断节点（if-else分支）
- **HttpNode**: HTTP 请求节点（调用外部API）
- **DatabaseNode**: 数据库查询节点
- **ScriptNode**: 执行自定义脚本
- **DelayNode**: 延迟节点
- **MergeNode**: 合并多个输入
- **SplitNode**: 分割数据流

添加这些组件时，只需创建对应的 Executor 类即可！

