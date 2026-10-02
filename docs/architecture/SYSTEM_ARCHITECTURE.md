# System Architecture

This document provides a comprehensive overview of the Hermes Agent Framework architecture, covering all major components, their interactions, and the data flow throughout the system.

## High-Level Component Overview

The Hermes Agent Framework consists of seven primary components:

```
┌────────────────────────────────────────────────────────────────────┐
│                        HERMES AGENT FRAMEWORK                       │
├────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Users/     │  │   External   │  │   Other      │              │
│  │   Clients    │  │   APIs       │  │   Services   │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                │                │                       │
│         └────────────────┼────────────────┘                       │
│                          ▼                                        │
│              ┌───────────────────────┐                           │
│              │    Message Bus        │                           │
│              │  (Async Pub/Sub)      │                           │
│              └───────────┬───────────┘                           │
│                          │                                        │
│    ┌─────────────────────┼─────────────────────┐                 │
│    ▼                     ▼                     ▼                 │
│ ┌─────────┐      ┌─────────────┐      ┌─────────────┐             │
│ │  Tool   │      │   Agent     │      │   Memory    │             │
│ │Registry │◄────►│Orchestrator │◄────►│   System    │             │
│ └─────────┘      └──────┬──────┘      └─────────────┘             │
│                        │                                          │
│                        ▼                                          │
│               ┌─────────────────┐                                 │
│               │   Agent Pool    │                                 │
│               │ ┌─────┐ ┌─────┐ │                                 │
│               │ │ Ag1 │ │ Ag2 │ │ ...                             │
│               │ └─────┘ └─────┘ │                                 │
│               └─────────────────┘                                 │
└────────────────────────────────────────────────────────────────────┘
```

## Agent Orchestrator

The Agent Orchestrator is the central coordination unit that manages agent lifecycle, message routing, and task distribution.

### Core Responsibilities

1. **Agent Registration**: Track all available agents and their capabilities
2. **Task Routing**: Direct tasks to appropriate agents based on requirements
3. **State Management**: Maintain agent states and session context
4. **Error Handling**: Manage retries, fallbacks, and graceful degradation
5. **Resource Allocation**: Allocate compute resources to agents

### Orchestrator Architecture

```
                    ┌─────────────────────────────┐
                    │     Orchestrator Core      │
                    ├─────────────────────────────┤
                    │  ┌───────────────────────┐ │
                    │  │   Task Queue          │ │
                    │  │   (Priority Queue)    │ │
                    │  └───────────────────────┘ │
                    │  ┌───────────────────────┐ │
                    │  │   Agent Registry      │ │
                    │  │   + Capabilities Map  │ │
                    │  └───────────────────────┘ │
                    │  ┌───────────────────────┐ │
                    │  │   State Manager       │ │
                    │  │   (Session Tracking)  │ │
                    │  └───────────────────────┘ │
                    └─────────────┬─────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
   ┌─────────────┐         ┌─────────────┐         ┌─────────────┐
   │  Researcher │         │    Coder    │         │   Reviewer  │
   │   Agent     │         │   Agent     │         │   Agent     │
   └─────────────┘         └─────────────┘         └─────────────┘
```

### Orchestrator Implementation

```python
# src/core/orchestrator.py
import asyncio
from dataclasses import dataclass, field
from enum import Enum
from typing import Dict, List, Optional, Any, Callable
from collections import defaultdict
import uuid
import time
import logging

logger = logging.getLogger(__name__)


class TaskPriority(Enum):
    LOW = 0
    NORMAL = 1
    HIGH = 2
    CRITICAL = 3


class TaskStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"


@dataclass
class Task:
    id: str
    description: str
    priority: TaskPriority = TaskPriority.NORMAL
    status: TaskStatus = TaskStatus.PENDING
    assigned_agent: Optional[str] = None
    result: Optional[Any] = None
    error: Optional[str] = None
    created_at: float = field(default_factory=time.time)
    started_at: Optional[float] = None
    completed_at: Optional[float] = None
    metadata: Dict[str, Any] = field(default_factory=dict)
    dependencies: List[str] = field(default_factory=list)
    
    def __lt__(self, other):
        return self.priority.value > other.priority.value


@dataclass 
class AgentCapabilities:
    name: str
    description: str
    supported_task_types: List[str]
    tools: List[str]
    max_concurrent_tasks: int = 1
    metadata: Dict[str, Any] = field(default_factory=dict)


class Orchestrator:
    """
    Central orchestrator for managing agent lifecycle, task routing,
    and multi-agent coordination.
    """
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        self.config = config or {}
        self.agents: Dict[str, Any] = {}
        self.capabilities: Dict[str, AgentCapabilities] = {}
        self.tasks: Dict[str, Task] = {}
        self.task_queue: asyncio.PriorityQueue = asyncio.PriorityQueue()
        self.active_agents: Dict[str, asyncio.Task] = {}
        self.message_handlers: Dict[str, List[Callable]] = defaultdict(list)
        self.session_state: Dict[str, Any] = defaultdict(dict)
        self._running = False
        self._lock = asyncio.Lock()
        
    async def start(self):
        """Start the orchestrator and its background tasks."""
        self._running = True
        logger.info("Orchestrator started")
        
    async def stop(self):
        """Gracefully stop the orchestrator."""
        self._running = False
        for task in self.active_agents.values():
            task.cancel()
        logger.info("Orchestrator stopped")
        
    async def register_agent(self, agent: Any, capabilities: Optional[AgentCapabilities] = None):
        """
        Register an agent with the orchestrator.
        
        Args:
            agent: The agent instance to register
            capabilities: Optional capabilities descriptor
        """
        agent_id = getattr(agent, 'id', str(uuid.uuid4()))
        
        async with self._lock:
            self.agents[agent_id] = agent
            
            if capabilities is None:
                capabilities = AgentCapabilities(
                    name=agent_id,
                    description=getattr(agent, 'description', ''),
                    supported_task_types=getattr(agent, 'supported_tasks', []),
                    tools=getattr(agent, 'available_tools', [])
                )
            
            self.capabilities[agent_id] = capabilities
            logger.info(f"Registered agent: {agent_id}")
            
    async def unregister_agent(self, agent_id: str):
        """Unregister an agent from the orchestrator."""
        async with self._lock:
            if agent_id in self.agents:
                del self.agents[agent_id]
            if agent_id in self.capabilities:
                del self.capabilities[agent_id]
            logger.info(f"Unregistered agent: {agent_id}")
            
    def find_agent_for_task(self, task_type: str) -> Optional[str]:
        """
        Find the best agent for a given task type based on capabilities.
        
        Args:
            task_type: The type/category of task
            
        Returns:
            Agent ID of the best matching agent, or None
        """
        for agent_id, caps in self.capabilities.items():
            if task_type in caps.supported_task_types:
                return agent_id
        return None
    
    async def submit_task(
        self,
        description: str,
        task_type: Optional[str] = None,
        priority: TaskPriority = TaskPriority.NORMAL,
        dependencies: Optional[List[str]] = None,
        metadata: Optional[Dict[str, Any]] = None
    ) -> str:
        """
        Submit a new task for execution.
        
        Args:
            description: Human-readable task description
            task_type: Optional task type for routing
            priority: Task priority level
            dependencies: List of task IDs that must complete first
            metadata: Additional task metadata
            
        Returns:
            Task ID
        """
        task = Task(
            id=str(uuid.uuid4()),
            description=description,
            priority=priority,
            metadata=metadata or {},
            dependencies=dependencies or []
        )
        
        self.tasks[task.id] = task
        
        await self.task_queue.put((priority.value, task))
        logger.info(f"Submitted task: {task.id} - {description}")
        
        return task.id
    
    async def execute_task(self, task_id: str) -> Any:
        """
        Execute a specific task by finding and using an appropriate agent.
        
        Args:
            task_id: The ID of the task to execute
            
        Returns:
            Task result
        """
        task = self.tasks.get(task_id)
        if not task:
            raise ValueError(f"Task not found: {task_id}")
            
        task.status = TaskStatus.RUNNING
        task.started_at = time.time()
        
        agent_id = self.find_agent_for_task(task.metadata.get('task_type', ''))
        
        if not agent_id:
            available = list(self.agents.keys())
            if available:
                agent_id = available[0]
            else:
                task.status = TaskStatus.FAILED
                task.error = "No agents available"
                raise RuntimeError("No agents available to execute task")
                
        task.assigned_agent = agent_id
        agent = self.agents[agent_id]
        
        try:
            logger.info(f"Executing task {task_id} with agent {agent_id}")
            result = await agent.execute(task.description, context=task.metadata)
            task.result = result
            task.status = TaskStatus.COMPLETED
            task.completed_at = time.time()
            return result
            
        except Exception as e:
            logger.error(f"Task {task_id} failed: {e}")
            task.status = TaskStatus.FAILED
            task.error = str(e)
            raise
            
    async def execute_workflow(self, workflow: List[Dict[str, Any]]) -> List[Any]:
        """
        Execute a workflow consisting of multiple dependent tasks.
        
        Args:
            workflow: List of task definitions with potential dependencies
            
        Returns:
            List of results in order of task submission
        """
        task_ids = []
        
        for step in workflow:
            dependencies = step.get('dependencies', [])
            validated_deps = [tid for tid in dependencies if tid in task_ids]
            
            task_id = await self.submit_task(
                description=step['description'],
                task_type=step.get('task_type'),
                priority=TaskPriority[step.get('priority', 'NORMAL')],
                dependencies=validated_deps,
                metadata=step.get('metadata', {})
            )
            task_ids.append(task_id)
            
        results = []
        for task_id in task_ids:
            result = await self.execute_task(task_id)
            results.append(result)
            
        return results
```

## Memory System (3-Tier)

The memory system provides agents with different levels of memory with distinct purposes and access patterns.

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        MEMORY SYSTEM                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │              WORKING MEMORY (Short-Term)                   ││
│  │  ┌─────────────────────────────────────────────────────┐   ││
│  │  │  Current Context Window                             │   ││
│  │  │  - Active task information                          │   ││
│  │  │  - Recent messages & observations                   │   ││
│  │  │  - Available tools & resources                       │   ││
│  │  │  - Working variables & state                         │   ││
│  │  └─────────────────────────────────────────────────────┘   ││
│  │  Scope: Single task execution                              ││
│  │  Duration: Task lifetime                                   ││
│  │  Access: Read/Write fast                                   ││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │             EPISODIC MEMORY (Session-Based)                 ││
│  │  ┌─────────────────────────────────────────────────────┐   ││
│  │  │  Experience Log                                      │   ││
│  │  │  - Completed task summaries                          │   ││
│  │  │  - Agent interactions & outcomes                      │   ││
│  │  │  - User preferences observed                         │   ││
│  │  │  - Error patterns encountered                         │   ││
│  │  └─────────────────────────────────────────────────────┘   ││
│  │  Scope: Current session / conversation                      ││
│  │  Duration: Session lifetime (with optional persistence)      ││
│  │  Access: Indexed retrieval by time, similarity, relevance    ││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │             SEMANTIC MEMORY (Long-Term)                    ││
│  │  ┌─────────────────────────────────────────────────────┐   ││
│  │  │  Knowledge Base                                      │   ││
│  │  │  - Learned patterns & strategies                     │   ││
│  │  │  - Domain knowledge & facts                          │   ││
│  │  │  - Tool definitions & schemas                         │   ││
│  │  │  - Agent configurations                               │   ││
│  │  └─────────────────────────────────────────────────────┘   ││
│  │  Scope: Persistent across sessions                           ││
│  │  Duration: Permanent (until explicitly updated)              ││
│  │  Access: Query-based semantic search                         ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Working Memory

Working memory provides the context for current task execution. It contains:

- **Context Window**: The current conversation/messages
- **Task State**: Current task description, parameters, progress
- **Available Resources**: Tools, agents, and external capabilities
- **Intermediate Results**: Calculations, decisions, and observations

```python
@dataclass
class WorkingMemory:
    """Short-term memory for current task execution."""
    
    context_window: List[Message] = field(default_factory=list)
    task_description: Optional[str] = None
    task_parameters: Dict[str, Any] = field(default_factory=dict)
    available_tools: List[Tool] = field(default_factory=list)
    intermediate_results: Dict[str, Any] = field(default_factory=dict)
    max_window_size: int = 50
    
    def add_message(self, message: Message):
        """Add a message to the context window."""
        self.context_window.append(message)
        if len(self.context_window) > self.max_window_size:
            self.context_window.pop(0)
            
    def get_recent_messages(self, n: int = 10) -> List[Message]:
        """Get the n most recent messages."""
        return self.context_window[-n:]
    
    def update_result(self, key: str, value: Any):
        """Store an intermediate result."""
        self.intermediate_results[key] = value
        
    def get_result(self, key: str) -> Optional[Any]:
        """Retrieve an intermediate result."""
        return self.intermediate_results.get(key)
```

### Episodic Memory

Episodic memory stores experiences from the current session, enabling agents to learn from past actions.

```python
@dataclass
class Episode:
    """A single experience episode."""
    id: str
    timestamp: float
    task_type: str
    task_description: str
    actions_taken: List[Dict[str, Any]]
    outcome: str
    success: bool
    duration: float
    metadata: Dict[str, Any] = field(default_factory=dict)


class EpisodicMemory:
    """Session-based episodic memory system."""
    
    def __init__(self, max_episodes: int = 1000):
        self.episodes: List[Episode] = []
        self.max_episodes = max_episodes
        self._index: Dict[str, List[int]] = defaultdict(list)
        
    def add_episode(self, episode: Episode):
        """Add a new episode to memory."""
        self.episodes.append(episode)
        
        self._index['recent'].append(len(self.episodes) - 1)
        self._index[episode.task_type].append(len(self.episodes) - 1)
        
        if len(self.episodes) > self.max_episodes:
            self._evict_oldest()
            
    def _evict_oldest(self):
        """Remove the oldest episode when capacity is reached."""
        if self.episodes:
            oldest = self.episodes.pop(0)
            for indices in self._index.values():
                if len(indices) > 0:
                    indices.pop(0)
                    
    def get_recent(self, n: int = 10) -> List[Episode]:
        """Get the n most recent episodes."""
        return self.episodes[-n:]
    
    def get_by_task_type(self, task_type: str) -> List[Episode]:
        """Get all episodes for a specific task type."""
        indices = self._index.get(task_type, [])
        return [self.episodes[i] for i in indices if i < len(self.episodes)]
    
    def get_similar(self, description: str, threshold: float = 0.7) -> List[Episode]:
        """Find episodes with similar task descriptions."""
        similar = []
        for episode in self.episodes:
            similarity = self._calculate_similarity(description, episode.task_description)
            if similarity >= threshold:
                similar.append((episode, similarity))
        return sorted(similar, key=lambda x: x[1], reverse=True)
    
    def _calculate_similarity(self, text1: str, text2: str) -> float:
        """Calculate text similarity using simple word overlap."""
        words1 = set(text1.lower().split())
        words2 = set(text2.lower().split())
        if not words1 or not words2:
            return 0.0
        intersection = words1.intersection(words2)
        return len(intersection) / len(words1.union(words2))
```

### Semantic Memory

Semantic memory provides persistent long-term knowledge storage and retrieval.

```python
@dataclass
class KnowledgeEntry:
    """A knowledge entry in semantic memory."""
    id: str
    content: Any
    embedding: Optional[List[float]] = None
    tags: Set[str] = field(default_factory=set)
    source: str
    confidence: float = 1.0
    created_at: float = field(default_factory=time.time)
    updated_at: float = field(default_factory=time.time)


class SemanticMemory:
    """Long-term semantic memory with vector search capabilities."""
    
    def __init__(self, embedding_model: Optional[Any] = None):
        self.knowledge: Dict[str, KnowledgeEntry] = {}
        self.embedding_model = embedding_model
        self._tag_index: Dict[str, Set[str]] = defaultdict(set)
        
    async def store(
        self,
        content: Any,
        tags: Optional[Set[str]] = None,
        source: str = "user"
    ) -> str:
        """Store new knowledge."""
        entry_id = str(uuid.uuid4())
        
        embedding = None
        if self.embedding_model and isinstance(content, str):
            embedding = await self.embedding_model.encode(content)
            
        entry = KnowledgeEntry(
            id=entry_id,
            content=content,
            embedding=embedding,
            tags=tags or set(),
            source=source
        )
        
        self.knowledge[entry_id] = entry
        
        for tag in entry.tags:
            self._tag_index[tag].add(entry_id)
            
        return entry_id
    
    async def query(
        self,
        query: str,
        tags: Optional[Set[str]] = None,
        limit: int = 10
    ) -> List[KnowledgeEntry]:
        """Query knowledge base with optional tag filtering."""
        results = []
        
        if tags:
            candidate_ids = set()
            for tag in tags:
                candidate_ids.update(self._tag_index.get(tag, set()))
        else:
            candidate_ids = set(self.knowledge.keys())
            
        if self.embedding_model:
            query_embedding = await self.embedding_model.encode(query)
            
            for entry_id in candidate_ids:
                entry = self.knowledge[entry_id]
                if entry.embedding:
                    similarity = self._cosine_similarity(query_embedding, entry.embedding)
                    results.append((entry, similarity))
                    
            results.sort(key=lambda x: x[1], reverse=True)
            return [entry for entry, _ in results[:limit]]
        else:
            return [self.knowledge[eid] for eid in list(candidate_ids)[:limit]]
            
    def _cosine_similarity(self, vec1: List[float], vec2: List[float]) -> float:
        """Calculate cosine similarity between two vectors."""
        dot_product = sum(a * b for a, b in zip(vec1, vec2))
        magnitude = lambda v: sum(x * x for x in v) ** 0.5
        return dot_product / (magnitude(vec1) * magnitude(vec2) + 1e-8)
```

### Memory Manager

The Memory Manager coordinates all three memory tiers:

```python
class MemoryManager:
    """
    Unified memory management across all three tiers.
    Coordinates working, episodic, and semantic memory.
    """
    
    def __init__(
        self,
        working_capacity: int = 50,
        episodic_capacity: int = 1000,
        embedding_model: Optional[Any] = None
    ):
        self.working = WorkingMemory(max_window_size=working_capacity)
        self.episodic = EpisodicMemory(max_episodes=episodic_capacity)
        self.semantic = SemanticMemory(embedding_model=embedding_model)
        
    async def initialize_for_task(
        self,
        task_description: str,
        task_type: str,
        context: Optional[List[Message]] = None
    ):
        """Initialize memory for a new task."""
        self.working.task_description = task_description
        self.working.task_parameters = {'task_type': task_type}
        
        if context:
            for msg in context:
                self.working.add_message(msg)
                
    async def remember_relevant(
        self,
        query: str,
        limit: int = 5
    ) -> List[Any]:
        """Retrieve relevant memories from all tiers."""
        memories = []
        
        semantic_results = await self.semantic.query(query, limit=limit)
        memories.extend([('semantic', r) for r in semantic_results])
        
        episodic_similar = self.episodic.get_similar(query, threshold=0.5)
        memories.extend([('episodic', e) for e, _ in episodic_similar[:limit]])
        
        return memories
    
    async def save_episode(
        self,
        task_type: str,
        task_description: str,
        actions: List[Dict[str, Any]],
        outcome: str,
        success: bool,
        duration: float
    ):
        """Save a completed task as an episode."""
        episode = Episode(
            id=str(uuid.uuid4()),
            timestamp=time.time(),
            task_type=task_type,
            task_description=task_description,
            actions_taken=actions,
            outcome=outcome,
            success=success,
            duration=duration
        )
        self.episodic.add_episode(episode)
        
    def get_context_for_agent(self) -> Dict[str, Any]:
        """Get the full memory context for an agent."""
        return {
            'recent_messages': self.working.get_recent_messages(),
            'task': self.working.task_description,
            'intermediate_results': self.working.intermediate_results,
            'available_tools': self.working.available_tools
        }
```

## Tool Registry

The Tool Registry provides a centralized system for managing and accessing tools that agents can use.

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        TOOL REGISTRY                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Tool Registry Core                          │   │
│  │  ┌─────────────────────────────────────────────────────┐ │   │
│  │  │  Tool Index (Name → Tool)                           │ │   │
│  │  │  - web_search    → WebSearchTool                    │ │   │
│  │  │  - code_execute  → CodeExecutionTool               │ │   │
│  │  │  - file_read     → FileReadTool                     │ │   │
│  │  │  - ...                                            │ │   │
│  │  └─────────────────────────────────────────────────────┘ │   │
│  │  ┌─────────────────────────────────────────────────────┐ │   │
│  │  │  Category Index (Category → Tools[])                │ │   │
│  │  │  - search       → [web_search, file_search]         │ │   │
│  │  │  - execution    → [code_execute, command_run]       │ │   │
│  │  │  - io           → [file_read, file_write]          │ │   │
│  │  └─────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│    ┌─────────────────────────┼─────────────────────────┐      │
│    │                         │                         │      │
│    ▼                         ▼                         ▼      │
│ ┌─────────┐           ┌─────────────┐           ┌─────────┐    │
│ │  Tool   │           │    Tool     │           │  Tool   │    │
│ │ Wrapper │           │  Validator  │           │ Loader  │    │
│ └─────────┘           └─────────────┘           └─────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
# src/core/tool_registry.py
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Any, Callable, Set
from enum import Enum
import asyncio
import inspect
import json
import logging

logger = logging.getLogger(__name__)


class ToolCategory(Enum):
    SEARCH = "search"
    EXECUTION = "execution"
    IO = "io"
    API = "api"
    DATA = "data"
    CUSTOM = "custom"


@dataclass
class ToolSchema:
    """Schema definition for a tool's inputs and outputs."""
    name: str
    description: str
    parameters: Dict[str, Any]
    returns: Dict[str, Any]
    examples: List[Dict[str, Any]] = field(default_factory=list)
    
    def validate_parameters(self, params: Dict[str, Any]) -> bool:
        """Validate that parameters match the schema."""
        required = self.parameters.get('required', [])
        for req in required:
            if req not in params:
                raise ValueError(f"Missing required parameter: {req}")
        return True


@dataclass
class Tool:
    """
    A tool that agents can use to perform actions.
    
    Tools are the primary way agents interact with the external world,
    whether through web searches, file operations, API calls, or code execution.
    """
    name: str
    description: str
    category: ToolCategory
    schema: ToolSchema
    func: Callable
    is_async: bool = False
    tags: Set[str] = field(default_factory=set)
    metadata: Dict[str, Any] = field(default_factory=dict)
    
    def __post_init__(self):
        self.is_async = asyncio.iscoroutinefunction(self.func)
    
    async def execute(self, parameters: Dict[str, Any], context: Optional[Dict[str, Any]] = None) -> Any:
        """
        Execute the tool with given parameters.
        
        Args:
            parameters: Tool-specific parameters
            context: Optional execution context
            
        Returns:
            Tool execution result
        """
        self.schema.validate_parameters(parameters)
        
        context = context or {}
        
        if self.is_async:
            if inspect.iscoroutinefunction(self.func):
                return await self.func(**parameters, context=context)
            else:
                loop = asyncio.get_event_loop()
                return await loop.run_in_executor(None, lambda: self.func(**parameters, context=context))
        else:
            return self.func(**parameters, context=context)
    
    def execute_sync(self, parameters: Dict[str, Any], context: Optional[Dict[str, Any]] = None) -> Any:
        """Synchronous execution for compatibility."""
        self.schema.validate_parameters(parameters)
        context = context or {}
        return self.func(**parameters, context=context)


class ToolRegistry:
    """
    Central registry for all available tools.
    
    Provides tool registration, discovery, and execution capabilities.
    Tools can be registered at startup or dynamically during runtime.
    """
    
    def __init__(self):
        self._tools: Dict[str, Tool] = {}
        self._categories: Dict[ToolCategory, List[str]] = {}
        self._tags: Dict[str, Set[str]] = {}
        self._aliases: Dict[str, str] = {}
        self._lock = asyncio.Lock()
        
    def register(self, tool: Tool) -> None:
        """
        Register a tool with the registry.
        
        Args:
            tool: The tool to register
        """
        if tool.name in self._tools:
            logger.warning(f"Tool {tool.name} already registered, replacing")
            
        self._tools[tool.name] = tool
        
        if tool.category not in self._categories:
            self._categories[tool.category] = []
        if tool.name not in self._categories[tool.category]:
            self._categories[tool.category].append(tool.name)
            
        for tag in tool.tags:
            if tag not in self._tags:
                self._tags[tag] = set()
            self._tags[tag].add(tool.name)
            
        logger.info(f"Registered tool: {tool.name} in category {tool.category.value}")
        
    def register_alias(self, alias: str, tool_name: str) -> None:
        """Register an alias for a tool."""
        if tool_name not in self._tools:
            raise ValueError(f"Cannot create alias: tool {tool_name} not found")
        self._aliases[alias] = tool_name
        
    def get(self, name: str) -> Optional[Tool]:
        """Get a tool by name or alias."""
        tool_name = self._aliases.get(name, name)
        return self._tools.get(tool_name)
    
    def get_by_category(self, category: ToolCategory) -> List[Tool]:
        """Get all tools in a category."""
        tool_names = self._categories.get(category, [])
        return [self._tools[name] for name in tool_names if name in self._tools]
    
    def get_by_tags(self, tags: Set[str]) -> List[Tool]:
        """Get all tools matching any of the given tags."""
        tool_names = set()
        for tag in tags:
            tool_names.update(self._tags.get(tag, set()))
        return [self._tools[name] for name in tool_names if name in self._tools]
    
    def search(self, query: str) -> List[Tool]:
        """Search tools by name, description, or tags."""
        query_lower = query.lower()
        results = []
        
        for tool in self._tools.values():
            if query_lower in tool.name.lower():
                results.append((tool, 1.0))
            elif query_lower in tool.description.lower():
                results.append((tool, 0.7))
            elif any(query_lower in tag.lower() for tag in tool.tags):
                results.append((tool, 0.5))
                
        return [tool for tool, _ in sorted(results, key=lambda x: x[1], reverse=True)]
    
    def list_all(self) -> List[Tool]:
        """List all registered tools."""
        return list(self._tools.values())
    
    def unregister(self, name: str) -> bool:
        """Unregister a tool."""
        if name not in self._tools:
            return False
            
        tool = self._tools[name]
        del self._tools[name]
        
        if tool.category in self._categories:
            self._categories[tool.category].remove(name)
            
        for tag in tool.tags:
            if tag in self._tags:
                self._tags[tag].discard(name)
                
        logger.info(f"Unregistered tool: {name}")
        return True


# Decorator for easy tool registration
def tool(
    name: str,
    description: str,
    category: ToolCategory = ToolCategory.CUSTOM,
    tags: Optional[Set[str]] = None
):
    """
    Decorator to register a function as a tool.
    
    Usage:
        @tool(name="web_search", description="Search the web", category=ToolCategory.SEARCH)
        async def web_search(query: str, context: dict = None) -> str:
            ...
    """
    def decorator(func: Callable) -> Tool:
        sig = inspect.signature(func)
        
        parameters = {
            'type': 'object',
            'properties': {},
            'required': []
        }
        
        for param_name, param in sig.parameters.items():
            if param_name == 'context':
                continue
                
            param_type = 'string'
            if param.annotation == int:
                param_type = 'integer'
            elif param.annotation == float:
                param_type = 'number'
            elif param.annotation == bool:
                param_type = 'boolean'
            elif param.annotation == list:
                param_type = 'array'
            elif param.annotation == dict:
                param_type = 'object'
                
            parameters['properties'][param_name] = {
                'type': param_type,
                'description': f'Parameter {param_name}'
            }
            
            if param.default == inspect.Parameter.empty:
                parameters['required'].append(param_name)
                
        schema = ToolSchema(
            name=name,
            description=description,
            parameters=parameters,
            returns={'type': 'any', 'description': 'Tool result'}
        )
        
        return Tool(
            name=name,
            description=description,
            category=category,
            schema=schema,
            func=func,
            tags=tags or set()
        )
    
    return decorator


# Built-in tool implementations
@tool(name="web_search", description="Search the web for information", category=ToolCategory.SEARCH, tags={"search", "web"})
async def web_search(query: str, num_results: int = 5, context: dict = None) -> List[Dict[str, str]]:
    """
    Search the web for information.
    
    Args:
        query: The search query
        num_results: Number of results to return
        context: Execution context
        
    Returns:
        List of search results with title, url, and snippet
    """
    # Implementation would use actual search API
    return [
        {
            "title": f"Result for '{query}'",
            "url": "https://example.com/result",
            "snippet": f"This is a sample result for {query}"
        }
    ]


@tool(name="calculator", description="Perform mathematical calculations", category=ToolCategory.EXECUTION, tags={"math", "calculate"})
def calculator(expression: str, context: dict = None) -> float:
    """
    Evaluate a mathematical expression.
    
    Args:
        expression: Mathematical expression to evaluate
        context: Execution context
        
    Returns:
        Result of the calculation
    """
    # WARNING: In production, use safe evaluation (e.g., ast.literal_eval or restricted eval)
    import ast
    import operator
    
    operators = {
        ast.Add: operator.add,
        ast.Sub: operator.sub,
        ast.Mult: operator.mul,
        ast.Div: operator.truediv,
        ast.Pow: operator.pow,
        ast.USub: operator.neg,
    }
    
    def eval_expr(node):
        if isinstance(node, ast.Num):
            return node.n
        elif isinstance(node, ast.BinOp):
            op_type = type(node.op)
            if op_type in operators:
                return operators[op_type](eval_expr(node.left), eval_expr(node.right))
        elif isinstance(node, ast.UnaryOp):
            if isinstance(node.op, ast.USub):
                return -eval_expr(node.operand)
        raise ValueError(f"Unsupported expression: {expression}")
    
    tree = ast.parse(expression, mode='eval')
    return eval_expr(tree.body)
```

## Message Bus

The Message Bus handles asynchronous communication between all system components.

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        MESSAGE BUS                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                      Message Router                        │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Routing Table                                      │  │ │
│  │  │  - topic: "agent.researcher" → [subscriber1, ...]   │  │ │
│  │  │  - topic: "tool.*" → [orchestrator, logger]         │  │ │
│  │  │  - topic: "system.*" → [monitor, ...]               │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  └───────────────────────────────────────────────────────────┘ │
│                              │                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                     Message Queue                          │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │ │
│  │  │ Queue 1 │ │ Queue 2 │ │ Queue 3 │ │ Queue N │  ...     │ │
│  │  │(high pri)│ │(normal) │ │(low pri)│ │(background)│       │ │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘          │ │
│  └───────────────────────────────────────────────────────────┘ │
│                              │                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │                   Transport Layer                          │ │
│  │  - In-process (default)                                    │ │
│  │  - Redis (distributed)                                      │ │
│  │  - RabbitMQ (enterprise)                                   │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
import asyncio
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Any, Callable, Set
from enum import Enum
from collections import defaultdict
import uuid
import time
import json
import logging

logger = logging.getLogger(__name__)


class MessagePriority(Enum):
    LOW = 0
    NORMAL = 1
    HIGH = 2
    CRITICAL = 3


class MessageType(Enum):
    REQUEST = "request"
    RESPONSE = "response"
    EVENT = "event"
    BROADCAST = "broadcast"
    ERROR = "error"


@dataclass
class Message:
    """A message in the message bus."""
    id: str
    type: MessageType
    topic: str
    payload: Any
    sender: str
    recipient: Optional[str] = None
    priority: MessagePriority = MessagePriority.NORMAL
    timestamp: float = field(default_factory=time.time)
    correlation_id: Optional[str] = None
    headers: Dict[str, str] = field(default_factory=dict)
    metadata: Dict[str, Any] = field(default_factory=dict)
    
    def to_json(self) -> str:
        return json.dumps({
            'id': self.id,
            'type': self.type.value,
            'topic': self.topic,
            'payload': self.payload,
            'sender': self.sender,
            'recipient': self.recipient,
            'priority': self.priority.value,
            'timestamp': self.timestamp,
            'correlation_id': self.correlation_id,
            'headers': self.headers,
            'metadata': self.metadata
        })
    
    @classmethod
    def from_json(cls, json_str: str) -> 'Message':
        data = json.loads(json_str)
        return cls(
            id=data['id'],
            type=MessageType(data['type']),
            topic=data['topic'],
            payload=data['payload'],
            sender=data['sender'],
            recipient=data.get('recipient'),
            priority=MessagePriority(data['priority']),
            timestamp=data['timestamp'],
            correlation_id=data.get('correlation_id'),
            headers=data.get('headers', {}),
            metadata=data.get('metadata', {})
        )


class Subscription:
    """A subscription to a topic or pattern."""
    def __init__(
        self,
        topic_pattern: str,
        callback: Callable[[Message], Any],
        subscriber_id: str,
        priority_filter: Optional[MessagePriority] = None
    ):
        self.topic_pattern = topic_pattern
        self.callback = callback
        self.subscriber_id = subscriber_id
        self.priority_filter = priority_filter
        self.is_active = True
        
    def matches(self, topic: str) -> bool:
        """Check if this subscription matches a topic."""
        import fnmatch
        return fnmatch.fnmatch(topic, self.topic_pattern)


class MessageBus:
    """
    Async message bus for inter-component communication.
    
    Supports:
    - Pub/Sub messaging
    - Point-to-point messaging
    - Topic patterns with wildcards
    - Priority queues
    - Message persistence (optional)
    """
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        self.config = config or {}
        self._subscriptions: Dict[str, List[Subscription]] = defaultdict(list)
        self._queues: Dict[MessagePriority, asyncio.PriorityQueue] = {
            priority: asyncio.PriorityQueue() 
            for priority in MessagePriority
        }
        self._active = False
        self._processor_task: Optional[asyncio.Task] = None
        self._lock = asyncio.Lock()
        self._delivery_tasks: Set[asyncio.Task] = set()
        self._metrics: Dict[str, int] = defaultdict(int)
        
    async def start(self):
        """Start the message bus."""
        self._active = True
        self._processor_task = asyncio.create_task(self._process_messages())
        logger.info("Message bus started")
        
    async def stop(self):
        """Stop the message bus."""
        self._active = False
        
        for task in self._delivery_tasks:
            task.cancel()
            
        if self._processor_task:
            self._processor_task.cancel()
            
        logger.info("Message bus stopped")
        
    def subscribe(
        self,
        topic_pattern: str,
        callback: Callable[[Message], Any],
        subscriber_id: str,
        priority_filter: Optional[MessagePriority] = None
    ) -> Subscription:
        """
        Subscribe to a topic or topic pattern.
        
        Args:
            topic_pattern: Topic pattern (supports * and ? wildcards)
            callback: Function to call when message is received
            subscriber_id: Unique identifier for subscriber
            priority_filter: Optional filter by message priority
            
        Returns:
            Subscription object
        """
        subscription = Subscription(
            topic_pattern=topic_pattern,
            callback=callback,
            subscriber_id=subscriber_id,
            priority_filter=priority_filter
        )
        
        self._subscriptions[topic_pattern].append(subscription)
        logger.debug(f"Subscribed {subscriber_id} to {topic_pattern}")
        
        return subscription
    
    def unsubscribe(self, subscription: Subscription):
        """Unsubscribe from a topic."""
        if subscription.topic_pattern in self._subscriptions:
            if subscription in self._subscriptions[subscription.topic_pattern]:
                self._subscriptions[subscription.topic_pattern].remove(subscription)
                subscription.is_active = False
                
    async def publish(
        self,
        topic: str,
        payload: Any,
        sender: str,
        message_type: MessageType = MessageType.EVENT,
        priority: MessagePriority = MessagePriority.NORMAL,
        recipient: Optional[str] = None,
        correlation_id: Optional[str] = None,
        headers: Optional[Dict[str, str]] = None,
        metadata: Optional[Dict[str, Any]] = None
    ) -> str:
        """
        Publish a message to a topic.
        
        Args:
            topic: The topic to publish to
            payload: The message payload
            sender: The sender identifier
            message_type: Type of message
            priority: Message priority
            recipient: Optional specific recipient (for point-to-point)
            correlation_id: Optional correlation ID for tracking
            headers: Optional message headers
            metadata: Optional metadata
            
        Returns:
            Message ID
        """
        message = Message(
            id=str(uuid.uuid4()),
            type=message_type,
            topic=topic,
            payload=payload,
            sender=sender,
            recipient=recipient,
            priority=priority,
            correlation_id=correlation_id,
            headers=headers or {},
            metadata=metadata or {}
        )
        
        await self._queues[priority].put((3 - priority.value, message))
        self._metrics['published'] += 1
        
        logger.debug(f"Published message {message.id} to {topic}")
        
        return message.id
    
    async def send(
        self,
        recipient: str,
        payload: Any,
        sender: str,
        priority: MessagePriority = MessagePriority.NORMAL,
        correlation_id: Optional[str] = None
    ) -> str:
        """
        Send a direct message to a specific recipient.
        
        Args:
            recipient: The recipient identifier
            payload: The message payload
            sender: The sender identifier
            priority: Message priority
            correlation_id: Optional correlation ID
            
        Returns:
            Message ID
        """
        return await self.publish(
            topic=f"direct.{recipient}",
            payload=payload,
            sender=sender,
            message_type=MessageType.REQUEST,
            priority=priority,
            recipient=recipient,
            correlation_id=correlation_id
        )
    
    async def request(
        self,
        topic: str,
        payload: Any,
        sender: str,
        timeout: float = 30.0,
        priority: MessagePriority = MessagePriority.NORMAL
    ) -> Any:
        """
        Send a request and wait for a response.
        
        Args:
            topic: The topic to send to
            payload: The request payload
            sender: The sender identifier
            timeout: Timeout in seconds
            priority: Message priority
            
        Returns:
            Response payload
        """
        correlation_id = str(uuid.uuid4())
        response_queue = asyncio.Queue()
        
        async def response_handler(message: Message):
            if message.correlation_id == correlation_id:
                await response_queue.put(message.payload)
                
        subscription = self.subscribe(
            f"response.{correlation_id}",
            response_handler,
            f"{sender}.response_handler"
        )
        
        try:
            await self.publish(
                topic=topic,
                payload=payload,
                sender=sender,
                message_type=MessageType.REQUEST,
                priority=priority,
                correlation_id=correlation_id
            )
            
            response = await asyncio.wait_for(response_queue.get(), timeout=timeout)
            return response
            
        except asyncio.TimeoutError:
            raise TimeoutError(f"Request to {topic} timed out after {timeout}s")
        finally:
            self.unsubscribe(subscription)
    
    async def _process_messages(self):
        """Background task to process messages from queues."""
        while self._active:
            try:
                message = None
                
                for priority in MessagePriority:
                    if not self._queues[priority].empty():
                        _, message = await self._queues[priority].get()
                        break
                        
                if message is None:
                    await asyncio.sleep(0.01)
                    continue
                    
                await self._deliver_message(message)
                self._metrics['processed'] += 1
                
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Error processing message: {e}")
                
    async def _deliver_message(self, message: Message):
        """Deliver a message to all matching subscribers."""
        matching_subscriptions = []
        
        for topic_pattern, subscriptions in self._subscriptions.items():
            for sub in subscriptions:
                if sub.is_active and sub.matches(message.topic):
                    if sub.priority_filter is None or message.priority == sub.priority_filter:
                        matching_subscriptions.append(sub)
                        
        for subscription in matching_subscriptions:
            task = asyncio.create_task(self._safe_deliver(subscription, message))
            self._delivery_tasks.add(task)
            task.add_done_callback(self._delivery_tasks.discard)
            
    async def _safe_deliver(self, subscription: Subscription, message: Message):
        """Safely deliver a message to a subscriber."""
        try:
            if asyncio.iscoroutinefunction(subscription.callback):
                await subscription.callback(message)
            else:
                subscription.callback(message)
        except Exception as e:
            logger.error(f"Error delivering to {subscription.subscriber_id}: {e}")
            self._metrics['errors'] += 1
            
    def get_metrics(self) -> Dict[str, int]:
        """Get message bus metrics."""
        return dict(self._metrics)
```

## Data Flow

The following diagram shows how data flows through the system:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              USER INPUT                                  │
│                         (Task/Question/Command)                          │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           MESSAGE BUS                                    │
│                    (Routes to appropriate agents)                       │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
    ┌───────────┐          ┌───────────┐          ┌───────────┐
    │  Research │          │   Code    │          │  Review   │
    │   Agent   │          │   Agent   │          │   Agent   │
    └─────┬─────┘          └─────┬─────┘          └─────┬─────┘
          │                       │                       │
          ▼                       ▼                       ▼
    ┌───────────┐          ┌───────────┐          ┌───────────┐
    │  Working  │          │  Working  │          │  Working  │
    │  Memory   │          │  Memory   │          │  Memory   │
    └─────┬─────┘          └───────────┘          └─────┬─────┘
          │                                             │
          ▼                                             ▼
    ┌───────────────────────────────────────────────────────────┐
    │                      EPISODIC MEMORY                       │
    │              (Stores task experiences)                     │
    └─────────────────────────────────┬─────────────────────────┘
                                      │
                                      ▼
    ┌───────────────────────────────────────────────────────────┐
    │                      SEMANTIC MEMORY                       │
    │                  (Long-term knowledge)                     │
    └─────────────────────────────────┬─────────────────────────┘
                                      │
                                      ▼
    ┌───────────────────────────────────────────────────────────┐
    │                        TOOL REGISTRY                       │
    │          (web_search, code_execute, etc.)                  │
    └─────────────────────────────────┬─────────────────────────┘
                                      │
                                      ▼
    ┌───────────────────────────────────────────────────────────┐
    │                       EXTERNAL WORLD                       │
    │              (Web, APIs, File System, etc.)                │
    └───────────────────────────────────────────────────────────┘
                                      │
                                      ▼
    ┌───────────────────────────────────────────────────────────┐
    │                      AGENT OBSERVATION                      │
    │            (Process results, update state)                 │
    └─────────────────────────────────┬─────────────────────────┘
                                      │
                                      ▼
    ┌───────────────────────────────────────────────────────────┐
    │                         RESPONSE                            │
    │                    (Synthesized answer)                      │
    └───────────────────────────────────────────────────────────┘
```

## Scaling Architecture

For production deployments, the Hermes framework supports horizontal scaling:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           LOAD BALANCER                                   │
│                    (Routes requests to instances)                         │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
        ▼                         ▼                         ▼
┌───────────────┐          ┌───────────────┐          ┌───────────────┐
│   Hermes      │          │   Hermes      │          │   Hermes      │
│  Instance 1   │          │  Instance 2   │          │  Instance N   │
│ ┌───────────┐ │          │ ┌───────────┐ │          │ ┌───────────┐ │
│ │Orchestrator│ │          │ │Orchestrator│ │          │ │Orchestrator│ │
│ │  + Agents │ │          │ │  + Agents │ │          │ │  + Agents │ │
│ └───────────┘ │          │ └───────────┘ │          │ └───────────┘ │
│      │        │          │      │        │          │      │        │
│      └────────┴──────────┴──────┴────────┴──────────┴──────┘        │
│                           │                                            │
│                           ▼                                            │
│              ┌────────────────────────┐                               │
│              │   Shared Infrastructure │                               │
│              ├────────────────────────┤                               │
│              │  - Redis (Messages)    │                               │
│              │  - Redis (Memory)      │                               │
│              │  - PostgreSQL (State)   │                               │
│              │  - Object Storage       │                               │
│              └────────────────────────┘                               │
└─────────────────────────────────────────────────────────────────────────┘
```

### Scaling Components

1. **Stateless Orchestrators**: Each orchestrator instance is stateless, sharing state through Redis/PostgreSQL
2. **Distributed Message Bus**: Redis-based pub/sub for inter-instance communication
3. **Shared Memory System**: Redis + PostgreSQL for persistent memory across instances
4. **Agent Pool**: Each instance runs a pool of agents, work is distributed by the load balancer
5. **Tool Registry**: Shared tool registry with Redis caching

### Configuration for Scaling

```python
# Example scaled configuration
scaled_config = {
    "orchestrator": {
        "instances": 4,
        "agents_per_instance": 8,
        "max_concurrent_tasks": 32
    },
    "message_bus": {
        "type": "redis",
        "host": "redis-cluster.internal",
        "port": 6379,
        "channels": ["agent_tasks", "agent_results", "system_events"]
    },
    "memory": {
        "working": {"type": "local"},
        "episodic": {"type": "redis", "ttl": 86400},
        "semantic": {"type": "postgresql", "embedding_model": "all-MiniLM-L6-v2"}
    },
    "persistence": {
        "type": "postgresql",
        "host": "postgres.internal",
        "database": "hermes",
        "pool_size": 20
    }
}
```

## Component Interactions

### Sequence: Task Execution

```
User       MessageBus    Orchestrator    Agent       Memory      Tools
  │            │              │            │            │           │
  │──POST─────▶│              │            │            │           │
  │            │──FORWARD────▶│            │            │           │
  │            │              │            │            │           │
  │            │              │─REGISTER──▶│            │           │
  │            │              │            │            │           │
  │            │              │─QUERY──────▶│            │           │
  │            │              │◀─CONTEXT────│            │           │
  │            │              │            │            │           │
  │            │              │─EXECUTE────▶│            │           │
  │            │              │            │──LOOKUP───▶│           │
  │            │              │            │◀─TOOL──────│           │
  │            │              │            │            │           │
  │            │              │            │─STORE──────▶│           │
  │            │              │◀─RESULT────│            │           │
  │            │              │            │            │           │
  │◀─RESPONSE──│              │            │            │           │
  │            │              │            │            │           │
```

## Error Handling

The architecture includes comprehensive error handling at each layer:

1. **Message Bus**: Dead letter queues for failed message delivery
2. **Orchestrator**: Task retries with exponential backoff, fallback agents
3. **Agent**: Graceful degradation, partial results return
4. **Memory**: Corruption detection and recovery
5. **Tool Registry**: Tool timeout handling, fallback tools

## Performance Considerations

- **Connection Pooling**: Reuse database and Redis connections
- **Batch Processing**: Aggregate multiple memory operations
- **Caching**: Cache frequently accessed semantic memories
- **Async I/O**: All external calls are non-blocking
- **Backpressure**: Queue depth limits prevent memory exhaustion
