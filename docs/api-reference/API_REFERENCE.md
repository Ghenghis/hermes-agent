# API Reference

Complete API reference for the Hermes Agent Framework.

## Core Modules

### src.core.base_agent

Base class for all agents.

```python
from src.core.base_agent import BaseAgent, AgentConfig, AgentState, Message, Tool
```

#### AgentConfig

Configuration for an agent instance.

```python
@dataclass
class AgentConfig:
    name: str                    # Agent name
    description: str = ""        # Agent description
    max_iterations: int = 10    # Maximum execution iterations
    timeout: float = 300.0       # Execution timeout in seconds
    tools: List[str] = []       # List of tool names
    capabilities: Set[str] = set()  # Agent capabilities
```

#### AgentState

Agent execution states.

```python
class AgentState(Enum):
    IDLE = "idle"           # Agent is idle
    RUNNING = "running"      # Agent is executing
    WAITING = "waiting"     # Agent is waiting
    COMPLETED = "completed" # Task completed
    ERROR = "error"          # Error occurred
```

#### BaseAgent

Abstract base class for all agents.

```python
class BaseAgent(ABC):
    name: str
    description: str
    config: AgentConfig
    
    async def execute(task: str, context: Optional[Dict[str, Any]] = None) -> Any
    async def think(task: str, context: Dict[str, Any]) -> Dict[str, Any]
    async def act(thought_result: Dict[str, Any]) -> Any
    def register_tool(name: str, tool: Any)
    async def use_tool(tool_name: str, **kwargs) -> Any
    async def receive_message(message: Message)
    async def send_message(recipient: str, content: Any, msg_type: str = "info")
    def get_state() -> AgentState
    def get_memory() -> Dict[str, Any]
```

---

### src.core.orchestrator

Agent orchestration and task management.

```python
from src.core.orchestrator import Orchestrator, Task, TaskPriority, TaskStatus
```

#### Orchestrator

Main orchestrator class for managing agents and tasks.

```python
class Orchestrator:
    def __init__(self, config: Optional[Dict[str, Any]] = None)
    
    async def start()
    async def stop()
    async def register_agent(agent: Any, capabilities: Optional[AgentCapabilities] = None)
    async def unregister_agent(agent_id: str)
    def find_agent_for_task(task_type: str) -> Optional[str]
    async def submit_task(
        description: str,
        task_type: Optional[str] = None,
        priority: TaskPriority = TaskPriority.NORMAL,
        dependencies: Optional[List[str]] = None,
        metadata: Optional[Dict[str, Any]] = None
    ) -> str
    async def execute_task(task_id: str) -> Any
    async def execute_workflow(workflow: List[Dict[str, Any]]) -> List[Any]
    def get_task_status(task_id: str) -> Optional[TaskStatus]
    def get_orchestrator_stats() -> Dict[str, Any]
```

#### TaskPriority

Task priority levels.

```python
class TaskPriority(Enum):
    LOW = 0
    NORMAL = 1
    HIGH = 2
    CRITICAL = 3
```

#### TaskStatus

Task execution states.

```python
class TaskStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"
```

---

### src.core.memory_manager

3-tier memory system for agents.

```python
from src.core.memory_manager import (
    MemoryManager, WorkingMemory, EpisodicMemory, SemanticMemory,
    Message, Episode, KnowledgeEntry
)
```

#### MemoryManager

Unified memory management across all three tiers.

```python
class MemoryManager:
    def __init__(
        self,
        working_capacity: int = 50,
        episodic_capacity: int = 1000,
        embedding_model: Optional[Any] = None
    )
    async def initialize_for_task(
        task_description: str,
        task_type: str,
        context: Optional[List[Message]] = None
    )
    async def remember_relevant(query: str, limit: int = 5) -> List[Any]
    async def save_episode(
        task_type: str,
        task_description: str,
        actions: List[Dict[str, Any]],
        outcome: str,
        success: bool,
        duration: float
    )
    def get_context_for_agent() -> Dict[str, Any]
```

#### WorkingMemory

Short-term memory for current task execution.

```python
@dataclass
class WorkingMemory:
    context_window: List[Message]          # Recent messages
    task_description: Optional[str]        # Current task
    task_parameters: Dict[str, Any]        # Task parameters
    available_tools: List[Any]             # Available tools
    intermediate_results: Dict[str, Any]   # Intermediate results
    max_window_size: int = 50
    
    def add_message(role: str, content: str)
    def get_recent_messages(n: int = 10) -> List[Message]
    def update_result(key: str, value: Any)
    def get_result(key: str) -> Optional[Any]
```

#### EpisodicMemory

Session-based episodic memory system.

```python
class EpisodicMemory:
    def add_episode(episode: Episode)
    def get_recent(n: int = 10) -> List[Episode]
    def get_by_task_type(task_type: str) -> List[Episode]
    def get_similar(description: str, threshold: float = 0.7) -> List[Episode]
```

#### SemanticMemory

Long-term semantic memory with vector search.

```python
class SemanticMemory:
    async def store(
        content: Any,
        tags: Optional[Set[str]] = None,
        source: str = "user"
    ) -> str
    async def query(
        query: str,
        tags: Optional[Set[str]] = None,
        limit: int = 10
    ) -> List[KnowledgeEntry]
```

---

### src.core.tool_registry

Tool registration and management.

```python
from src.core.tool_registry import ToolRegistry, Tool, ToolSchema, ToolCategory, tool
```

#### ToolRegistry

Central registry for all available tools.

```python
class ToolRegistry:
    def register(tool: Tool)
    def register_alias(alias: str, tool_name: str)
    def get(name: str) -> Optional[Tool]
    def get_by_category(category: ToolCategory) -> List[Tool]
    def get_by_tags(tags: Set[str]) -> List[Tool]
    def search(query: str) -> List[Tool]
    def list_all() -> List[Tool]
    def unregister(name: str) -> bool
```

#### ToolCategory

Categories for organizing tools.

```python
class ToolCategory(Enum):
    SEARCH = "search"
    EXECUTION = "execution"
    IO = "io"
    API = "api"
    DATA = "data"
    CUSTOM = "custom"
```

#### @tool Decorator

Decorator for registering tool functions.

```python
@tool(
    name="tool_name",
    description="Tool description",
    category=ToolCategory.CUSTOM,
    tags={"tag1", "tag2"}
)
async def my_tool(param1: str, context: dict = None) -> str:
    """Tool implementation"""
```

---

## Agent Patterns

### src.patterns.react_agent

ReAct (Reasoning + Acting) agent implementation.

```python
from src.patterns.react_agent import ReActAgent, ReActStep, ActionResult
```

#### ReActAgent

```python
class ReActAgent:
    name: str
    description: str
    max_iterations: int = 10
    tools: Dict[str, Callable]
    llm_provider: Optional[Any]
    
    def register_tool(name: str, func: Callable, description: str = "")
    async def think(prompt: str, context: Dict[str, Any]) -> ReActStep
    async def execute_tool(action: str, action_input: Dict[str, Any]) -> ActionResult
    async def run(prompt: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]
```

---

### src.patterns.tot_agent

Tree of Thoughts agent implementation.

```python
from src.patterns.tot_agent import TreeOfThoughtsAgent, ThoughtNode, NodeStatus
```

#### TreeOfThoughtsAgent

```python
class TreeOfThoughtsAgent:
    name: str
    max_depth: int = 5
    max_breadth: int = 3
    num_workers: int = 3
    prune_threshold: float = 0.3
    
    async def generate_thoughts(context: str, num_thoughts: int = 3) -> List[str]
    async def evaluate_node(node: ThoughtNode) -> float
    async def expand_node(node_id: str) -> List[ThoughtNode]
    async def should_prune(node: ThoughtNode) -> bool
    def get_best_leaf() -> Optional[ThoughtNode]
    def get_best_path() -> List[ThoughtNode]
    async def run(problem: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]
```

---

### src.patterns.planner_executor

Plan-and-Execute agent implementation.

```python
from src.patterns.planner_executor import PlannerExecutor, ExecutionPlan, ExecutionStep, StepStatus
```

#### PlannerExecutor

```python
class PlannerExecutor:
    name: str
    max_plan_steps: int = 10
    tools: Dict[str, Callable]
    
    def register_tool(name: str, func: Callable, description: str = "")
    async def plan(goal: str, context: Optional[Dict[str, Any]] = None) -> ExecutionPlan
    async def execute(plan: ExecutionPlan) -> Dict[str, Any]
    async def run(goal: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]
```

---

## Specialized Agents

### src.agents.specialized.researcher

Research agent for information gathering.

```python
from src.agents.specialized.researcher import ResearcherAgent, ResearchResult
```

#### ResearcherAgent

```python
class ResearcherAgent(BaseAgent):
    research_depth: str = "medium"
    max_sources: int = 10
    
    async def research(topic: str, depth: Optional[str] = None) -> ResearchResult
```

#### ResearchResult

```python
@dataclass
class ResearchResult:
    topic: str
    summary: str
    sources: List[Dict[str, str]]
    key_findings: List[str]
    confidence: float
    research_time: float
```

---

### src.agents.specialized.coder

Code generation agent.

```python
from src.agents.specialized.coder import CoderAgent, CodeResult
```

#### CoderAgent

```python
class CoderAgent(BaseAgent):
    default_language: str = "python"
    max_iterations: int = 3
    
    async def generate_code(
        specification: str,
        language: Optional[str] = None
    ) -> CodeResult
```

---

### src.agents.specialized.reviewer

Review agent for code and document review.

```python
from src.agents.specialized.reviewer import ReviewerAgent, ReviewResult
```

#### ReviewerAgent

```python
class ReviewerAgent(BaseAgent):
    review_strictness: float = 0.7
    auto_approve_threshold: float = 0.9
    
    async def review(
        item_type: str,
        item_content: Any,
        **kwargs
    ) -> ReviewResult
```

---

### src.agents.crew.crew_manager

Multi-agent crew management.

```python
from src.agents.crew.crew_manager import CrewManager, CrewMember, CrewRole, TaskAssignment
```

#### CrewManager

```python
class CrewManager:
    def __init__(self, name: str = "Crew")
    
    def add_member(
        agent: BaseAgent,
        role: CrewRole = CrewRole.SPECIALIST,
        specialties: Optional[Set[str]] = None
    ) -> str
    def remove_member(member_id: str) -> bool
    def get_available_member(
        task: str,
        required_specialties: Optional[Set[str]] = None
    ) -> Optional[str]
    async def assign_task(
        task: str,
        required_specialties: Optional[Set[str]] = None,
        priority: int = 1
    ) -> str
    async def execute_task(task_id: str) -> Any
    async def execute_workflow(workflow: List[Dict[str, Any]]) -> List[Any]
    async def run_crew(initial_task: str, max_rounds: int = 10) -> Dict[str, Any]
    def get_status() -> Dict[str, Any]
```

#### CrewRole

```python
class CrewRole(Enum):
    COORDINATOR = "coordinator"
    SPECIALIST = "specialist"
    WORKER = "worker"
```

---

## Usage Examples

### Basic Agent Execution

```python
from src.core.base_agent import BaseAgent, AgentConfig

config = AgentConfig(name="MyAgent", description="My agent")
agent = BaseAgent(config)

result = await agent.execute("My task")
```

### Using the Orchestrator

```python
from src.core.orchestrator import Orchestrator, TaskPriority

orchestrator = Orchestrator()
await orchestrator.start()

await orchestrator.register_agent(my_agent)

task_id = await orchestrator.submit_task(
    description="Task description",
    priority=TaskPriority.HIGH
)

result = await orchestrator.execute_task(task_id)
```

### Tool Registration

```python
from src.core.tool_registry import ToolRegistry, ToolCategory, tool

registry = ToolRegistry()

@tool(name="my_tool", description="My tool", category=ToolCategory.UTILITY)
async def my_tool(param: str) -> str:
    return f"Result: {param}"

registry.register(my_tool)
```

### Multi-Agent Crew

```python
from src.agents.crew.crew_manager import CrewManager, CrewRole

crew = CrewManager("MyCrew")

crew.add_member(researcher, CrewRole.SPECIALIST, {"research"})
crew.add_member(coder, CrewRole.SPECIALIST, {"coding"})

results = await crew.execute_workflow([
    {"task": "Research topic", "specialties": {"research"}},
    {"task": "Write code", "specialties": {"coding"}}
])
```
