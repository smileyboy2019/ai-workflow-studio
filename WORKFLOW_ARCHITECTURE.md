# 工作流系统架构说明

## 系统架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      前端 (workflow.html)                     │
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  开始    │  │  Agent   │  │  结束    │  │  转换    │    │
│  │  按钮    │  │  按钮    │  │  按钮    │  │  按钮    │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│         │          │            │            │               │
│         └──────────┴────────────┴────────────┘               │
│                     │                                         │
│              拖拽添加到画布                                    │
│                     ↓                                         │
│  ┌─────────────────────────────────────────────────────┐    │
│  │            可视化画布 (拖拽、连线)                    │    │
│  │  ┌────┐   ┌────┐   ┌────┐   ┌────┐                 │    │
│  │  │开始│──→│Agent│──→│转换│──→│结束│                 │    │
│  │  └────┘   └────┘   └────┘   └────┘                 │    │
│  └─────────────────────────────────────────────────────┘    │
│                     │                                         │
│                保存为 JSON                                    │
└─────────────────────┼───────────────────────────────────────┘
                      │
                      ↓
              ┌───────────────┐
              │  LocalStorage │
              │  工作流配置    │
              └───────────────┘
                      │
                      ↓
┌─────────────────────────────────────────────────────────────┐
│                    聊天页面 (chat.html)                       │
│                                                               │
│  1. 选择工作流  2. 输入消息  3. 发送请求                      │
│     ↓              ↓            ↓                             │
│  "翻译助手"    "Hello"    POST /api/workflow/execute          │
└─────────────────────┼───────────────────────────────────────┘
                      │
                      ↓
┌─────────────────────────────────────────────────────────────┐
│                   后端 Spring Boot                            │
│                                                               │
│  WorkflowController                                          │
│         │                                                     │
│         ↓                                                     │
│  WorkflowExecutionService (核心服务)                         │
│         │                                                     │
│         ├─→ validateWorkflow() - 验证工作流                  │
│         │                                                     │
│         ├─→ buildGraph() - 动态构建 LangGraph               │
│         │   ┌────────────────────────────────────┐           │
│         │   │  StateGraph<WorkflowState>         │           │
│         │   │  ┌──────┐  ┌──────┐  ┌──────┐     │           │
│         │   │  │node_1│→ │node_2│→ │node_3│     │           │
│         │   │  └──────┘  └──────┘  └──────┘     │           │
│         │   └────────────────────────────────────┘           │
│         │                                                     │
│         ├─→ createNodeAction() - 创建节点动作                │
│         │         │                                           │
│         │         ↓                                           │
│         │   NodeExecutorFactory.getExecutor(type)            │
│         │         │                                           │
│         │         ↓                                           │
│         │   ┌─────────────────────────┐                      │
│         │   │  NodeExecutor (接口)    │                      │
│         │   ├─────────────────────────┤                      │
│         │   │ • StartNodeExecutor     │                      │
│         │   │ • AgentNodeExecutor     │◄─ 调用 LLMService   │
│         │   │ • EndNodeExecutor       │                      │
│         │   │ • TransformNodeExecutor │                      │
│         │   │ • [你的新执行器...]     │                      │
│         │   └─────────────────────────┘                      │
│         │                                                     │
│         └─→ compiledGraph.invoke() - 执行工作流              │
│                     │                                         │
│                     ↓                                         │
│            LangGraph4j 执行引擎                               │
│            按照定义的流程依次执行节点                          │
│                     │                                         │
│                     ↓                                         │
│            WorkflowState (最终状态)                           │
│            { input, output, logs }                            │
└─────────────────────┼───────────────────────────────────────┘
                      │
                      ↓
              返回执行结果给前端
```

## 核心类说明

### 1. NodeExecutor (接口)

```java
public interface NodeExecutor {
    Map<String, Object> execute(WorkflowConfig.WorkflowNode node, WorkflowState state);
    String getSupportedType();
}
```

**职责**: 定义节点执行器规范
**特点**: 
- 简单明了，只有两个方法
- 每个实现类处理一种节点类型
- 返回状态更新 Map

### 2. NodeExecutorFactory (工厂)

```java
@Component
public class NodeExecutorFactory {
    private final Map<String, NodeExecutor> executors = new HashMap<>();

    public NodeExecutorFactory(List<NodeExecutor> executorList) {
        // Spring 自动注入所有 NodeExecutor 实现
        for (NodeExecutor executor : executorList) {
            executors.put(executor.getSupportedType(), executor);
        }
    }
    
    public NodeExecutor getExecutor(String nodeType) {
        return executors.get(nodeType);
    }
}
```

**职责**: 管理所有节点执行器
**特点**:
- Spring 自动注入所有 `@Component` 标注的执行器
- 无需手动注册
- 添加新执行器后自动可用

### 3. WorkflowExecutionService (核心服务)

```java
@Service
public class WorkflowExecutionService {
    private final NodeExecutorFactory executorFactory;
    
    public WorkflowExecutionResponse execute(WorkflowConfig workflow, String input) {
        // 1. 验证工作流
        validateWorkflow(workflow);
        
        // 2. 动态构建 LangGraph
        StateGraph<WorkflowState> graph = buildGraph(workflow);
        
        // 3. 编译并执行
        CompiledGraph<WorkflowState> compiled = graph.compile();
        WorkflowState finalState = compiled.invoke(initialState);
        
        // 4. 返回结果
        return WorkflowExecutionResponse.success(finalState);
    }
    
    private NodeAction<WorkflowState> createNodeAction(WorkflowConfig.WorkflowNode node) {
        return state -> {
            // 使用工厂获取执行器
            var executor = executorFactory.getExecutor(node.type());
            return executor.execute(node, state);
        };
    }
}
```

**职责**: 协调工作流执行
**特点**:
- 不关心具体节点类型
- 通过工厂委托给具体执行器
- 添加新组件无需修改此类

## 数据流详解

### 状态传递

```
初始状态:
{ input: "用户输入", output: "", logs: [] }
    ↓
开始节点:
{ input: "用户输入", output: "", logs: ["执行节点: 开始"] }
    ↓
Agent节点:
{ input: "用户输入", output: "LLM输出", logs: ["执行节点: 开始", "执行节点: Agent - LLM返回..."] }
    ↓
转换节点:
{ input: "用户输入", output: "转换后的结果", logs: [..., "执行节点: 转换 - 转换类型: uppercase"] }
    ↓
结束节点:
{ input: "用户输入", output: "最终结果", logs: [..., "执行节点: 结束"] }
```

### 配置传递

```
前端配置:
{
  id: "node_2",
  type: "agent",
  label: "翻译Agent",
  config: {
    systemPrompt: "你是翻译助手",
    userPrompt: "翻译: {input}"
  }
}
    ↓
WorkflowConfig.WorkflowNode
    ↓
AgentNodeExecutor.execute()
    ↓
node.config().get("systemPrompt") → "你是翻译助手"
node.config().get("userPrompt") → "翻译: {input}"
    ↓
替换占位符 → "翻译: Hello"
    ↓
llmService.callLLM(systemPrompt, userPrompt)
```

## 扩展性优势

✅ **添加新组件只需 3 步**:
1. 创建 Executor 类（实现接口 + @Component）
2. 添加前端按钮和样式
3. 添加配置面板（可选）

✅ **核心代码无需修改**:
- WorkflowExecutionService 保持不变
- NodeExecutorFactory 自动注册
- LangGraph4j 动态构建

✅ **类型安全**:
- 编译时检查接口实现
- 运行时自动发现组件

✅ **低耦合高内聚**:
- 每个执行器独立
- 互不影响
- 可单独测试

