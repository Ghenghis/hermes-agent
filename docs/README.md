# Hermes Agent Framework Documentation

Welcome to the Hermes Agent Framework documentation. Hermes is a production-ready multi-agent orchestration system designed for building intelligent, autonomous agents that can reason, plan, and execute complex tasks.

## Table of Contents

### Getting Started
- [Installation Guide](./guides/INSTALLATION.md)
- [Configuration](./guides/CONFIGURATION.md)
- [Quick Start Tutorial](./guides/QUICK_START.md)

### Architecture
- [System Architecture](./architecture/SYSTEM_ARCHITECTURE.md)
- [Component Diagrams](../img/architecture/)

### Patterns
- [Agent Patterns](./patterns/AGENT_PATTERNS.md)
- [Multi-Agent Patterns](./patterns/MULTI_AGENT_PATTERNS.md)
- [Pattern Implementations](../src/patterns/)

### Guides
- [End-to-End Workflows](./guides/E2E_WORKFLOWS.md)
- [Best Practices](./guides/BEST_PRACTICES.md)

### API Reference
- [API Reference](./api-reference/API_REFERENCE.md)
- [Core Modules](../src/core/)
- [Specialized Agents](../src/agents/specialized/)
- [Crew Management](../src/agents/crew/)

## Core Concepts

### Agent
An agent is an autonomous entity that can perceive its environment, reason about it, and take actions to achieve specific goals. Agents in Hermes are built on proven patterns like ReAct, Tree of Thoughts, and Plan-and-Execute.

### Orchestrator
The orchestrator manages agent lifecycle, message routing, and coordination between multiple agents in a crew.

### Memory System
Hermes implements a 3-tier memory architecture:
- **Working Memory**: Short-term context within a single task
- **Episodic Memory**: Session-based history and experiences
- **Semantic Memory**: Long-term knowledge and learned patterns

### Tool Registry
A extensible registry that provides agents with capabilities through tools. Tools can be anything from web search to code execution to API calls.

### Message Bus
The internal message bus handles asynchronous communication between agents, enabling both direct messaging and pub/sub patterns.

## Quick Example

```python
from hermes.core import Orchestrator
from hermes.agents.specialized import CoderAgent, ReviewerAgent

# Create orchestrator
orchestrator = Orchestrator()

# Register agents
orchestrator.register_agent(CoderAgent())
orchestrator.register_agent(ReviewerAgent())

# Run a task
result = await orchestrator.execute_task(
    "Write a function to calculate fibonacci numbers"
)
```

## Key Features

- **Multiple Agent Patterns**: ReAct, Plan-and-Execute, Tree of Thoughts, Reflexion
- **Multi-Agent Coordination**: Hierarchical, collaborative, and debate patterns
- **3-Tier Memory**: Working, episodic, and semantic memory systems
- **Extensible Tools**: Easy integration of custom tools and capabilities
- **Async-First**: Built on asyncio for high-performance concurrent operations
- **Type-Safe**: Full type hints and runtime validation
- **Production-Ready**: Built-in monitoring, logging, and error handling

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Interface                           │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Agent Orchestrator                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  Researcher │  │    Coder    │  │   Reviewer  │  ...         │
│  │   Agent     │  │   Agent     │  │   Agent     │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│     Tool      │     │    Memory     │     │    Message    │
│   Registry    │     │    System     │     │      Bus      │
└───────────────┘     └───────────────┘     └───────────────┘
```

## Support

- GitHub Issues: Report bugs and feature requests
- Documentation: You're reading it!
- Examples: Check the `examples/` directory

---

*Hermes Agent Framework - Building Intelligent Agents*
