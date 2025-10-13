# AgentScope Copilot Instructions

## Project Overview

AgentScope is an **Agent-Oriented Programming (AOP)** framework for building LLM-empowered applications. It provides a transparent, modular, and LEGO-style approach to developing multi-agent systems with a focus on developer control and flexibility.

### Core Principles
- **Transparency First**: All prompts, API calls, and workflows are visible and controllable
- **Model Agnostic**: Write once, run with any LLM provider
- **Async-First**: Full asynchronous execution support throughout v1.0+
- **Modular Design**: All components are independent and composable
- **Multi-Agent Oriented**: Explicit message passing and workflow orchestration

## Repository Structure

```
/src/agentscope/          # Main library source code
├── agent/                # Agent implementations (ReActAgent, UserAgent, etc.)
├── model/                # Model wrappers (OpenAI, Anthropic, DashScope, etc.)
├── tool/                 # Tool/function calling infrastructure
├── memory/               # Memory systems (short-term and long-term)
├── formatter/            # Prompt formatting and construction
├── message/              # Message types and structures
├── mcp/                  # Model Context Protocol (MCP) support
├── rag/                  # RAG (Retrieval-Augmented Generation) module
├── plan/                 # Planning and task decomposition
├── session/              # Session and state management
├── tracing/              # OpenTelemetry-based tracing
├── evaluate/             # Evaluation and benchmarking
└── ...

/examples/                # Usage examples and demonstrations
├── agent/                # Various agent examples
├── agent_deep_research/  # Deep research agent implementation
├── meta_planner_agent/   # Meta planner agent example
├── functionality/        # Feature demonstrations
└── ...

/docs/                    # Documentation
└── tutorial/             # Tutorials in English and Chinese
```

## Architecture & Key Concepts

### 1. Agents
- **Base Classes**: `AgentBase` → `ReActAgentBase` → `ReActAgent`
- **ReAct Pattern**: Agents follow Reasoning-Acting cycles with hooks
- **Async Execution**: All agents support async operations via `async def reply()`
- **Hook System**: Pre/post hooks for reasoning, acting, reply, observe, and print
- **Metaclass Magic**: `_AgentMeta` and `_ReActAgentMeta` wrap methods with hooks

**Agent Development Pattern**:
```python
class CustomAgent(ReActAgent):
    def __init__(self, name: str, model: ChatModelBase, ...):
        super().__init__(name=name, model=model, ...)
        # Register custom tools
        self.toolkit.register_tool_function(my_tool)
    
    async def _reasoning(self) -> Msg:
        # Custom reasoning logic
        pass
    
    async def _acting(self, tool_call: ToolUseBlock) -> Msg:
        # Custom acting logic
        pass
```

### 2. Tools & MCP
- **Toolkit**: Manages tool registration and execution
- **Tool Registration**: `toolkit.register_tool_function(func, group_name="default")`
- **MCP Support**: Both stateful and stateless MCP clients
- **Async Tools**: Support both sync and async tool functions
- **Tool Groups**: Organize tools into groups for selective activation
- **Streaming**: Tools can return streaming responses

### 3. Memory Systems
- **Short-term**: `MemoryBase` → `InMemoryMemory` (conversation history)
- **Long-term**: `LongTermMemoryBase` → `Mem0LongTermMemory`
- **Memory Modes**: `agent_control`, `static_control`, or `both`
- **Async Operations**: All memory operations are async

### 4. Models
- **Base**: `ChatModelBase` (abstract)
- **Implementations**: OpenAI, Anthropic, DashScope, Gemini, Ollama
- **Async Invocation**: `await model(prompt, tools=...)`
- **Streaming**: Models support streaming responses
- **Reasoning Models**: Support for models with built-in reasoning

### 5. Messages
- **Msg Class**: Core message type with `name`, `content`, `role`
- **Content Blocks**: Support for text, tool_use, and tool_result blocks
- **Block Filtering**: `msg.get_content_blocks(block_type)` for extracting specific blocks

## Coding Conventions

### Style Guidelines
- **Line Length**: 79 characters (enforced by black)
- **Docstrings**: Google-style docstrings with type annotations
- **Type Hints**: Full type hints required (mypy enforced)
- **Async/Await**: Use async/await consistently for I/O operations
- **Private Methods**: Prefix with `_` for internal methods
- **Encoding**: UTF-8 with `# -*- coding: utf-8 -*-` header

### Code Quality Tools
- **black**: Code formatter (line-length=79)
- **flake8**: Linting (extends ignore E203)
- **pylint**: Additional linting with specific disables
- **mypy**: Static type checking (--disallow-untyped-defs)
- **pre-commit**: All checks run automatically

### Naming Conventions
- **Classes**: PascalCase (e.g., `ReActAgent`, `ChatModelBase`)
- **Functions**: snake_case (e.g., `register_tool_function`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `TOOL_RESULTS_MAX_WORDS`)
- **Private**: Prefix with `_` (e.g., `_reasoning`, `_acting`)

## Common Patterns

### 1. Agent Creation Pattern
```python
from agentscope.agent import ReActAgent
from agentscope.model import OpenAIChatModel
from agentscope.formatter import OpenAIChatFormatter
from agentscope.memory import InMemoryMemory
from agentscope.message import Msg

agent = ReActAgent(
    name="assistant",
    sys_prompt="You are a helpful assistant.",
    model=OpenAIChatModel(api_key="...", model_name="gpt-4"),
    formatter=OpenAIChatFormatter(),
    memory=InMemoryMemory(),
)

response = await agent(Msg("user", "Hello!", "user"))
```

### 2. Tool Registration Pattern
```python
from agentscope.tool import ToolResponse
from agentscope.message import TextBlock

async def my_tool(param: str) -> ToolResponse:
    """Tool description for LLM."""
    result = await some_operation(param)
    return ToolResponse(
        content=[
            TextBlock(
                type="text",
                text=str(result),
            ),
        ],
    )

agent.toolkit.register_tool_function(my_tool)
```

### 3. Hook Registration Pattern
```python
@agent.register_pre_reasoning_hook(instance_level=True)
async def my_pre_reasoning_hook(agent_self, kwargs):
    # Modify kwargs before reasoning
    return kwargs

@agent.register_post_acting_hook(instance_level=True)
async def my_post_acting_hook(agent_self, kwargs, output):
    # Process output after acting
    return output
```

### 4. Memory Usage Pattern
```python
# Add to memory
await agent.memory.add(msg)

# Retrieve memory
messages = await agent.memory.get_memory()

# Clear memory
await agent.memory.clear()
```

### 5. Session Management Pattern
```python
import agentscope

agentscope.init(
    project="my_project",
    name="run_001",
    logging_level="INFO",
    tracing_url="http://localhost:6006",  # Optional: for tracing
)

# Session automatically manages state
# All operations within this session are tracked
```

## Development Workflow

### 1. Adding a New Agent
1. Inherit from `ReActAgent` or `ReActAgentBase`
2. Implement `__init__` with proper super().__init__()
3. Override `_reasoning()` and/or `_acting()` if needed
4. Register custom tools in `__init__`
5. Add docstrings with usage examples
6. Use async/await consistently

### 2. Adding a New Tool
1. Create async function with proper type hints
2. Return `ToolResponse` with content blocks (TextBlock, ImageBlock, AudioBlock)
3. Add comprehensive docstring (used by LLM)
4. Handle errors gracefully by returning appropriate error messages in content
5. Register via `toolkit.register_tool_function()`

### 3. Adding a New Model
1. Inherit from `ChatModelBase`
2. Implement `__call__` method (async)
3. Handle streaming and non-streaming modes
4. Support tools API if applicable
5. Return `ModelResponse` object
6. Add to `src/agentscope/model/__init__.py`

### 4. Testing
- Place tests in `/tests` directory (note: currently minimal test infrastructure)
- Use async test frameworks (e.g., pytest-asyncio)
- Test both sync and async paths
- Mock external API calls

## Important Notes

### Version-Specific Information
- **v1.0.0+**: Fully async, tools API throughout
- **Breaking Changes**: Deprecated `DialogAgent`, config-based model init
- **Migration**: Use explicit object instantiation instead of configs

### Error Handling
- Use `agentscope.exception` module for custom exceptions
- Wrap external API calls in try-except blocks
- Return error messages in `ToolResponse` content blocks
- Log errors using `agentscope.logger`

### Performance Considerations
- Use async/await for all I/O operations
- Enable parallel tool calls when appropriate (`parallel_tool_calls=True`)
- Consider memory truncation for long conversations
- Use streaming for long-running operations

### MCP Integration
- Prefer `StdIOStatefulClient` for persistent MCP connections
- Use `StatelessClient` for one-off operations
- Register MCP clients with `toolkit.register_mcp_client()`
- Handle client lifecycle (connect/close) properly

## Examples to Reference

### Best Examples for Learning
1. **Deep Research Agent** (`examples/agent_deep_research/`): Complex multi-step research agent
2. **Meta Planner Agent** (`examples/meta_planner_agent/`): Task planning and execution
3. **ReAct Agent** (`examples/react_agent/`): Basic ReAct pattern usage
4. **Functionality Examples** (`examples/functionality/`): Feature demonstrations

### Example Structure
- Each example includes main entry point (e.g., `main.py`)
- Helper utilities in separate files (e.g., `utils.py`)
- Built-in prompts in subdirectories (e.g., `built_in_prompt/`)
- README with setup and usage instructions

## Keywords for Context

When working on AgentScope code, keep these concepts in mind:
- **Agent-Oriented Programming (AOP)**
- **ReAct** (Reasoning + Acting)
- **Hooks** (pre/post function execution)
- **Toolkit** (tool management)
- **MCP** (Model Context Protocol)
- **Formatter** (prompt construction)
- **Memory** (conversation history)
- **Session** (state management)
- **Tracing** (OpenTelemetry)
- **Async-first** (all I/O operations)

## Common Pitfalls to Avoid

1. **Forgetting async/await**: All I/O operations must be async in v1.0+
2. **Not calling super().__init__()**: Always call parent class initializer
3. **Hardcoding model configs**: Use explicit instantiation, not configs
4. **Ignoring tool response format**: Always return `ToolResponse` with proper content blocks (TextBlock, ImageBlock, AudioBlock)
5. **Missing type hints**: Required by mypy, necessary for maintainability
6. **Wrong line length**: Must be ≤79 characters (black enforced)
7. **Not handling MCP lifecycle**: Always connect/close MCP clients properly
8. **Mixing sync and async**: Be consistent with async patterns

## Contributing Guidelines

1. Run pre-commit hooks before committing
2. Ensure all type hints are present and correct
3. Add comprehensive docstrings
4. Follow existing code patterns
5. Keep changes modular and focused
6. Update documentation if changing public APIs
7. Test with multiple model providers when applicable

## Resources

- **Documentation**: https://doc.agentscope.io/
- **Tutorial**: https://doc.agentscope.io/tutorial/
- **GitHub**: https://github.com/agentscope-ai/agentscope
- **ArXiv Paper**: https://arxiv.org/abs/2402.14034
- **Discord**: https://discord.gg/eYMpfnkG8h

---

This configuration helps GitHub Copilot understand the AgentScope codebase architecture, patterns, and conventions to provide more accurate and contextually appropriate suggestions.
