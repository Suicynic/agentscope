# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AgentScope is an **Agent-Oriented Programming (AOP)** framework for building LLM-empowered multi-agent applications. The core principle is **transparency** - all prompts, API calls, agent logic, and workflows are visible and controllable to developers. The framework is **async-first** (v1.0+) and **model-agnostic** (works with OpenAI, Anthropic, DashScope, Gemini, Ollama, etc.).

## Development Setup

### Installation

```bash
# Install in editable mode with all dependencies
pip install -e .[dev]

# Or minimal install
pip install -e .

# Full install with all optional dependencies
pip install -e .[full]
```

### Pre-commit Hooks

**CRITICAL**: This project uses extensive pre-commit hooks. Set up before making changes:

```bash
pre-commit install
```

Hooks enforce:
- **black** formatter (line length: 79 characters)
- **flake8** linting
- **pylint** with project-specific rules
- **mypy** type checking (--disallow-untyped-defs)
- YAML/JSON/TOML validation
- Trailing commas, encoding pragmas

### Running Tests

```bash
# Run all tests
pytest tests

# Run specific test file
pytest tests/tool_test.py

# Run with coverage
coverage run -m pytest tests
coverage report -m
```

### Code Quality

Before committing, ensure:
1. **Line length ≤79 characters** (black enforced)
2. **Full type hints** on all functions (mypy enforced)
3. **Google-style docstrings** with type annotations
4. **UTF-8 encoding** with `# -*- coding: utf-8 -*-` header
5. **async/await** for all I/O operations

## Architecture Overview

### Core Components

```
src/agentscope/
├── agent/           # Agent implementations (ReActAgent, UserAgent, etc.)
├── model/           # Model wrappers for different LLM providers
├── tool/            # Tool/function calling infrastructure & Toolkit
├── memory/          # Short-term (InMemoryMemory) and long-term memory
├── formatter/       # Prompt construction and formatting
├── message/         # Message types (Msg, content blocks)
├── mcp/             # Model Context Protocol clients
├── rag/             # Retrieval-Augmented Generation
├── plan/            # Planning and task decomposition
├── pipeline/        # Multi-agent orchestration (MsgHub, pipelines)
├── session/         # State and session management
├── tracing/         # OpenTelemetry-based tracing
└── evaluate/        # Evaluation and benchmarking
```

### Agent Architecture

**Inheritance hierarchy**: `AgentBase` → `ReActAgentBase` → `ReActAgent`

Agents follow the **ReAct pattern** (Reasoning + Acting):
- `_reasoning()`: LLM decides what to do
- `_acting()`: Execute tool calls
- **Hook system**: Pre/post hooks for reasoning, acting, reply, observe, print
- **Metaclass magic**: `_AgentMeta` and `_ReActAgentMeta` wrap methods with hooks

### Key Patterns

#### 1. Async-First Design (v1.0+)
All I/O operations MUST be async:
```python
async def reply(self, x: Optional[Msg] = None) -> Msg:
    await self.model(...)
    await self.toolkit.execute_tool(...)
    await self.memory.add(msg)
```

#### 2. Tool Registration
Tools return `ToolResponse` with content blocks:
```python
from agentscope.tool import ToolResponse
from agentscope.message import TextBlock

async def my_tool(param: str) -> ToolResponse:
    """Tool description for LLM."""
    result = await some_operation(param)
    return ToolResponse(
        content=[TextBlock(type="text", text=str(result))],
    )

# Register to toolkit
agent.toolkit.register_tool_function(my_tool)
```

#### 3. Message Structure
Messages use content blocks:
```python
from agentscope.message import Msg, TextBlock

msg = Msg(
    name="agent_name",
    content=[TextBlock(type="text", text="Hello")],
    role="assistant",
)
```

#### 4. Memory Operations
```python
# Add to memory
await agent.memory.add(msg)

# Retrieve memory
messages = await agent.memory.get_memory()

# Clear memory
await agent.memory.clear()
```

#### 5. MCP Integration
```python
from agentscope.mcp import HttpStatelessClient

client = HttpStatelessClient(
    name="mcp_name",
    transport="streamable_http",
    url="https://...",
)

# Get MCP tool as local function
func = await client.get_callable_function(func_name="tool_name")

# Use anywhere: call directly, pass to agent, wrap in complex tool
await func(param="value")
```

## Important Concepts

### Agent-Oriented Programming (AOP)
- **Explicit message passing**: Agents communicate via `Msg` objects
- **Observable workflows**: Use pipelines (`sequential_pipeline`, `MsgHub`) for multi-agent orchestration
- **No deep encapsulation**: All logic is visible and controllable

### Hooks System
Register hooks to intercept agent execution:
```python
@agent.register_pre_reasoning_hook(instance_level=True)
async def my_hook(agent_self, kwargs):
    # Modify kwargs before reasoning
    return kwargs
```

Hook types: `pre_reasoning`, `post_reasoning`, `pre_acting`, `post_acting`, `pre_reply`, `post_reply`, `pre_observe`, `post_observe`, `pre_print`, `post_print`

### Toolkit Groups
Organize tools into groups for selective activation:
```python
toolkit.register_tool_function(func1, group_name="web_tools")
toolkit.register_tool_function(func2, group_name="file_tools")

# Activate specific groups
agent.toolkit.activate_group("web_tools")
```

### Session Management
Session tracks all operations for tracing/replay:
```python
import agentscope

agentscope.init(
    project="my_project",
    name="run_001",
    logging_level="INFO",
    tracing_url="http://localhost:6006",  # Optional
)
```

## Common Pitfalls

1. **Forgetting async/await**: All I/O operations must be async in v1.0+
2. **Not calling super().__init__()**: Always call parent initializer in custom agents
3. **Wrong tool return type**: Tools must return `ToolResponse`, not plain strings
4. **Line length**: Must be ≤79 characters (black enforced)
5. **Missing type hints**: Required for all function signatures
6. **Hardcoding model configs**: Use explicit object instantiation (deprecated config-based init)
7. **MCP lifecycle**: Always connect/close MCP clients properly
8. **Mixing sync/async**: Be consistent with async patterns

## Development Workflow

### Adding a New Agent
1. Inherit from `ReActAgent` or `ReActAgentBase`
2. Call `super().__init__()` with all required params
3. Override `_reasoning()` and/or `_acting()` if custom logic needed
4. Register tools in `__init__`
5. Add comprehensive docstrings
6. Use async/await consistently

### Adding a New Model Provider
1. Inherit from `ChatModelBase`
2. Implement async `__call__` method
3. Handle streaming and non-streaming modes
4. Support tools API if applicable
5. Return `ModelResponse` object
6. Add to `src/agentscope/model/__init__.py`

### Adding a New Tool
1. Create async function with type hints
2. Return `ToolResponse` with content blocks
3. Add docstring (used by LLM to understand tool purpose)
4. Handle errors gracefully in content blocks
5. Register via `toolkit.register_tool_function()`

## Version-Specific Notes

- **v1.0.0+**: Fully async, tools API throughout
- **Breaking changes from v0.x**: Deprecated `DialogAgent`, config-based model initialization
- **Migration**: Use explicit object instantiation instead of JSON configs

## Examples Directory

Key examples for learning:
- `examples/react_agent/`: Basic ReAct pattern usage
- `examples/agent_deep_research/`: Complex multi-step research agent
- `examples/meta_planner_agent/`: Task planning and execution
- `examples/functionality/mcp/`: MCP integration examples
- `examples/functionality/rag/`: RAG implementation
- `examples/functionality/long_term_memory/`: Long-term memory usage

## Additional Resources

- Documentation: https://doc.agentscope.io/
- Tutorial: https://doc.agentscope.io/tutorial/
- GitHub: https://github.com/agentscope-ai/agentscope
- ArXiv Paper: https://arxiv.org/abs/2402.14034
- Discord: https://discord.gg/eYMpfnkG8h
