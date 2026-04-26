# Hermes Agent vs OpenHands: Comprehensive Comparison

**OpenHands (All-Hands-AI)**: 71.3k stars | **Hermes Agent**: 89.4k stars

## Executive Summary

While Hermes Agent leads in GitHub stars, OpenHands has established itself as the production-grade standard for AI-powered software engineering. This analysis provides actionable insights for closing the gap.

---

## 1. Architecture Comparison

### OpenHands Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      OpenHands Core                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Runtime    │  │   Agent     │  │   Memory System     │  │
│  │  Sandbox     │◄─┤  Controller │◄─┤  (Conversation +    │  │
│  │  (Docker/    │  │  (Multi-    │  │   Persistent)       │  │
│  │   Local)     │  │   model)    │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│         ▲                ▲                    ▲             │
│         │                │                    │             │
│  ┌──────┴────────────────┴────────────────────┴──────────┐  │
│  │              Action Executor & Tool Layer             │  │
│  │  (Browser, FileSystem, Terminal, Search, CodeExec)   │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Hermes Agent Architecture

```python
# Hermes Core Architecture Pattern
# Based on analysis of NousResearch/hermes-agent

class HermesArchitecture:
    """
    Hermes uses a modular, skill-based architecture
    with ACP (Agent Communication Protocol) at its core
    """
    
    def __init__(self):
        self.message_bus = MessageBus()
        self.skill_registry = SkillRegistry()
        self.agent_pool = AgentPool()
        self.state_manager = HermesState()
        
    async def execute_task(self, task: Task) -> Result:
        # Hierarchical task decomposition
        # Skill-based execution
        # Multi-agent coordination via ACP
        pass
```

### Key Architectural Differences

| Aspect | OpenHands | Hermes Agent |
|--------|-----------|--------------|
| **Runtime** | Docker sandbox + Local execution | Container + ACP adapter |
| **Agent Model** | Single controller + specialized sub-agents | Multi-agent pool with message bus |
| **Skill System** | Tool-based with runtime detection | Named skill system with skill.yml |
| **Memory** | Persistent + conversation | Conversation + persistent state |
| **Protocol** | REST API + WebSocket | ACP (Agent Communication Protocol) |

---

## 2. Feature Parity Matrix

| Feature | OpenHands | Hermes | Priority |
|---------|-----------|--------|----------|
| Code Execution | ✅ Docker/Local | ✅ Container | P0 |
| Browser Interaction | ✅ Playwright | ⚠️ MCP-based | P1 |
| File Operations | ✅ Full FS | ✅ Full FS | P0 |
| Terminal Access | ✅ Full | ✅ Full | P0 |
| Multi-agent Orchestration | ⚠️ Basic | ✅ ACP | P0 |
| Skill Registration | ⚠️ Runtime | ✅ Declarative | P1 |
| Self-Correction | ✅ Reflexion | ⚠️ Basic | P1 |
| Persistent Memory | ✅ | ✅ | P0 |
| Code Review | ✅ Built-in | ⚠️ Reviewer agent | P2 |
| SWE-bench Integration | ✅ Full | ✅ | P0 |

---

## 3. What Hermes Has That OpenHands Doesn't

### 3.1 Agent Communication Protocol (ACP)

```python
# Hermes ACP Implementation
# Ref: hermes-agent-2026.4.13/acp_adapter/

from typing import Optional
from dataclasses import dataclass
from enum import Enum

class MessageType(Enum):
    REQUEST = "request"
    RESPONSE = "response"
    BROADCAST = "broadcast"
    QUERY = "query"

@dataclass
class ACPMessage:
    id: str
    sender: str
    receiver: Optional[str]
    message_type: MessageType
    content: dict
    timestamp: float
    
class MessageBus:
    """Core message routing system for multi-agent communication"""
    
    def __init__(self):
        self.routes: dict[str, list[Agent]] = {}
        self.message_queue: asyncio.Queue = asyncio.Queue()
        
    async def publish(self, message: ACPMessage):
        """Broadcast message to relevant agents"""
        if message.receiver:
            await self._send_direct(message)
        else:
            await self._broadcast(message)
            
    async def subscribe(self, agent: Agent, topics: list[str]):
        """Subscribe agent to message topics"""
        for topic in topics:
            if topic not in self.routes:
                self.routes[topic] = []
            self.routes[topic].append(agent)
```

### 3.2 Named Skill System

```yaml
# Hermes skill.yml structure
# Ref: skills/*/skill.yml

name: code_review
version: 1.0.0
description: Performs comprehensive code review
triggers:
  - "review code"
  - "check for bugs"
  - "analyze code quality"
actions:
  - name: analyze_structure
    tool: ast_parser
    input: "{file_path}"
  - name: check_quality
    tool: linter
    input: "{file_path}"
  - name: generate_report
    tool: markdown_writer
    template: review_template.md
```

### 3.3 Hierarchical Agent Pool

```python
# Hermes Agent Pool Architecture
# Ref: src/agents/crew/crew_manager.py

class AgentPool:
    """Manages multiple specialized agents"""
    
    def __init__(self):
        self.agents: dict[str, Agent] = {}
        self.capabilities: dict[str, list[str]] = {}
        self负载均衡: dict[str, float] = {}
        
    def register(self, agent: Agent):
        self.agents[agent.id] = agent
        self.capabilities[agent.id] = agent.supported_tasks
        
    async def dispatch(self, task: Task) -> Agent:
        """Route task to optimal agent based on capability"""
        capable = [
            (aid, self._score_fit(aid, task))
            for aid in self.capabilities
            if task.type in self.capabilities[aid]
        ]
        return max(capable, key=lambda x: x[1])[0]
```

---

## 4. What OpenHands Has That Hermes Needs

### 4.1 Built-in Reflexion (Self-Correction)

OpenHands implements a sophisticated self-correction mechanism:

```python
# OpenHands Reflexion Pattern (simplified from source)
# Ref: https://github.com/All-Hands-AI/OpenHands

class ReflexionAgent:
    """Self-correcting agent using reflection on failures"""
    
    def __init__(self, llm, max_retries=3):
        self.llm = llm
        self.max_retries = max_retries
        self.memory = LessonMemory()
        
    async def execute_with_reflection(self, task: str) -> str:
        attempt = 0
        last_error = None
        
        while attempt < self.max_retries:
            try:
                result = await self.execute(task)
                
                # Evaluate the result
                evaluation = await self.evaluate(task, result)
                
                if evaluation.passed:
                    # Store successful pattern
                    await self.memory.store_success(task, result)
                    return result
                else:
                    # Get reflection and retry
                    reflection = await self.reflect(task, result, evaluation)
                    await self.memory.store_lesson(task, reflection)
                    last_error = evaluation.feedback
                    
            except Exception as e:
                last_error = str(e)
                
            attempt += 1
            
        raise ExecutionError(f"Failed after {self.max_retries} attempts: {last_error}")
    
    async def reflect(self, task, result, evaluation) -> Reflection:
        """Generate insight from failure"""
        prompt = f"""
        Task: {task}
        Result: {result}
        Feedback: {evaluation.feedback}
        
        What went wrong? What pattern should be avoided?
        """
        response = await self.llm.agenerate([prompt])
        return Reflection(lesson=response, avoid_patterns=[...])
```

### 4.2 Robust Sandbox Runtime

```python
# OpenHands Docker Sandbox (simplified)
# Ref: OpenHands runtime/sandbox.py

class DockerSandbox:
    """Secure code execution environment"""
    
    def __init__(self, image: str = "openhands/openhands"):
        self.client = docker.from_env()
        self.image = image
        self.container = None
        
    def execute(self, code: str, timeout: int = 60) -> ExecutionResult:
        self.container = self.client.containers.run(
            self.image,
            command="/bin/bash",
            detach=True,
            mem_limit="2g",
            cpu_period=100000,
            cpu_quota=50000
        )
        
        # Execute with proper isolation
        # Mount working directory
        # Capture output and errors
        # Clean up after execution
        
    def terminate(self):
        if self.container:
            self.container.remove(force=True)
```

### 4.3 Browser Agent with Multi-Tab Support

OpenHands includes a sophisticated browser agent:

```python
# OpenHands Browser Agent (simplified)
# Ref: OpenHands agent/browser.py

class BrowserAgent:
    """Automated browser interaction"""
    
    def __init__(self):
        self.browser = PlaywrightBrowser()
        self.context = None
        
    async def navigate_and_interact(self, url: str, actions: list[Action]):
        """Execute multi-step browser interactions"""
        await self.browser.goto(url)
        
        for action in actions:
            if action.type == "click":
                await self.page.click(action.selector)
            elif action.type == "input":
                await self.page.fill(action.selector, action.value)
            elif action.type == "wait":
                await self.page.wait_for_selector(action.selector)
            elif action.type == "scrape":
                content = await self.page.content()
                
        return await self.get_page_state()
```

### 4.4 Comprehensive Evaluation Framework

OpenHands includes built-in evaluation:

```python
# OpenHands Evaluation Suite
# Ref: OpenHands evaluation/

class EvaluationSuite:
    """Benchmark agent performance"""
    
    def __init__(self, tasks: list[BenchmarkTask]):
        self.tasks = tasks
        
    def evaluate(self, agent: Agent) -> EvaluationResult:
        results = []
        
        for task in self.tasks:
            try:
                result = await agent.execute(task)
                score = self._grade(task, result)
                results.append(Score(task_id=task.id, score=score))
            except Exception as e:
                results.append(Score(task_id=task.id, error=str(e)))
                
        return EvaluationResult(scores=results, summary=...)
```

---

## 5. Source Code Patterns from OpenHands

### 5.1 Multi-Model Agent Controller

```python
# OpenHands Agent Controller Pattern
# Ref: OpenHands agent/controller.py

from typing import Optional, Literal

class AgentController:
    """
    OpenHands uses a single controller that orchestrates
    specialized sub-agents based on task requirements
    """
    
    SUPPORTED_MODELS = {
        "claude": ClaudeModel,
        "gpt-4": GPT4Model,
        "deepseek": DeepSeekModel,
    }
    
    def __init__(self, config: AgentConfig):
        self.current_model = self.SUPPORTED_MODELS[config.primary_model]()
        self.fallback_model = self.SUPPORTED_MODELS[config.fallback_model]()
        self.tools = self._initialize_tools(config.enabled_tools)
        
    async def run(self, task: str) -> TaskResult:
        """Main execution loop with error recovery"""
        state = History()
        
        while not state.is_complete():
            action = await self.select_action(state)
            
            if action.type == "retry":
                await self._handle_retry(state)
            elif action.type == "change_model":
                await self._switch_model()
            else:
                obs = await self._execute_action(action)
                state.add_step(action, obs)
                
        return state.to_result()
```

### 5.2 Action Observation Loop

```python
# OpenHands Action-observation Loop
# Ref: OpenHands agent/agent.py

class ActionObservationLoop:
    """
    Core agent loop pattern used by OpenHands
    """
    
    async def step(self, state: AgentState) -> Observation:
        # 1. Think - decide next action
        thought = await self.think(state)
        
        # 2. Action - execute the decided action
        action = self.parse_action(thought)
        
        # 3. Observe - get result of action
        observation = await self.execute(action)
        
        # 4. Append to history
        state.append(thought=thought, action=action, observation=observation)
        
        return observation
    
    async def think(self, state: AgentState) -> str:
        """Generate reasoning for next action"""
        prompt = self.prompt_generator.format_history(state.history)
        return await self.llm.agenerate(prompt)
```

### 5.3 File Operations with Safety

```python
# OpenHands Safe File Operations
# Ref: OpenHands utils/file.py

import os
from pathlib import Path

class SafeFileEditor:
    """File operations with safety checks and backups"""
    
    def __init__(self, workspace_root: str):
        self.workspace_root = Path(workspace_root).resolve()
        self.backup_dir = self.workspace_root / ".openhands_backups"
        
    def _validate_path(self, path: str) -> Path:
        """Ensure path is within workspace"""
        full_path = (self.workspace_root / path).resolve()
        if not str(full_path).startswith(str(self.workspace_root)):
            raise SecurityError(f"Path {path} is outside workspace")
        return full_path
    
    async def read(self, path: str) -> str:
        path = self._validate_path(path)
        return path.read_text()
    
    async def write(self, path: str, content: str):
        path = self._validate_path(path)
        # Create backup before writing
        if path.exists():
            self._create_backup(path)
        path.write_text(content)
        
    async def edit(self, path: str, find: str, replace: str):
        content = await self.read(path)
        if find not in content:
            raise ValueError(f"Pattern '{find}' not found in {path}")
        content = content.replace(find, replace)
        await self.write(path, content)
```

---

## 6. Integration Points for Hermes

### 6.1 Adopt OpenHands Reflexion Pattern

```python
# Proposed Hermes Reflexion Integration
# Based on OpenHands implementation

from dataclasses import dataclass, field
from typing import Optional
from enum import Enum

class ExecutionStatus(Enum):
    SUCCESS = "success"
    FAILURE = "failure"
    RETRYABLE = "retryable"

@dataclass
class Lesson:
    task_pattern: str
    failure_mode: str
    correction: str
    avoid_patterns: list[str] = field(default_factory=list)
    success_count: int = 0
    failure_count: int = 0

class HermesReflexionManager:
    """
    Integrates OpenHands-style reflexion into Hermes
    """
    
    def __init__(self, storage_path: str = ".hermes/lessons"):
        self.lesson_store = LessonStore(storage_path)
        self.max_retries = 3
        
    async def execute_with_self_correction(
        self, 
        task: str, 
        executor: TaskExecutor
    ) -> ExecutionResult:
        """Execute task with self-correction loop"""
        context = ExecutionContext(task=task)
        
        for attempt in range(self.max_retries):
            # Get relevant lessons for this task type
            relevant_lessons = self.lesson_store.get_relevant(task)
            
            # Modify execution based on lessons
            if relevant_lessons:
                context = self._apply_lessons(context, relevant_lessons)
            
            try:
                result = await executor.execute(context)
                evaluation = await self._evaluate_result(result)
                
                if evaluation.status == ExecutionStatus.SUCCESS:
                    await self._store_success(context, result)
                    return result
                    
                # Store failure lesson
                await self._store_failure(context, evaluation)
                
            except Exception as e:
                await self._handle_exception(context, e)
                
        return context.final_result
```

### 6.2 Sandbox Container Pattern

```python
# Hermes Sandbox Container (improved from OpenHands)

class HermesSandbox:
    """
    Docker-based execution sandbox for Hermes
    Integrates best practices from OpenHands sandbox
    """
    
    def __init__(
        self,
        image: str = "hermes/agent-runtime:latest",
        memory_limit: str = "4g",
        cpu_limit: float = 2.0
    ):
        self.image = image
        self.memory_limit = memory_limit
        self.cpu_limit = cpu_limit
        self.client = docker.from_env()
        
    async def __aenter__(self):
        self.container = self.client.containers.run(
            self.image,
            detach=True,
            mem_limit=self.memory_limit,
            cpu_period=100000,
            cpu_quota=int(100000 * self.cpu_limit),
            volumes={
                str(Path.cwd()): {"bind": "/workspace", "mode": "rw"}
            },
            working_dir="/workspace",
            stdout=True,
            stderr=True
        )
        await self._wait_ready()
        return self
        
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self.container:
            self.container.remove(force=True)
            
    async def execute(self, command: str, timeout: int = 120) -> str:
        """Execute command in sandbox"""
        result = await asyncio.wait_for(
            self._run_command(command),
            timeout=timeout
        )
        return result
        
    async def _run_command(self, command: str) -> str:
        # Implementation
        pass
```

---

## 7. Recommendations for Hermes

### High Priority

1. **Implement Full Reflexion Loop**
   - Add self-evaluation after each major step
   - Store lessons in persistent storage
   - Apply learned patterns to future tasks

2. **Enhance Browser Agent**
   - Add multi-tab support
   - Implement visual page understanding
   - Add form auto-fill capabilities

3. **Improve Code Review Integration**
   - Make reviewer agent more autonomous
   - Add multi-file context analysis
   - Integrate with CI/CD feedback

### Medium Priority

4. **Add Comprehensive Benchmark Suite**
   - SWE-bench full integration
   - LiveCodeBench
   - Custom Hermes benchmarks

5. **Improve Model Fallback**
   - Add OpenHands-style model switching
   - Implement cost-aware routing
   - Add local model support

---

## 8. Conclusion

Hermes Agent has a stronger foundation with ACP and multi-agent architecture, but OpenHands has more mature implementations of:

- Self-correction (Reflexion)
- Sandbox security
- Browser automation
- Evaluation frameworks

**Recommended Strategy**: Adopt OpenHands' reflexion pattern and evaluation framework while maintaining Hermes' multi-agent ACP architecture as the differentiator.
