# Reflexion Self-Correction Pattern

## Overview

The Reflexion pattern implements a self-correcting loop where the agent reflects on failures, stores lessons learned, and applies them to future executions. This pattern significantly improves agent performance by learning from past mistakes.

Based on the Reflexion architecture from [Shinn et al.](https://arxiv.org/abs/2303.11366) and OpenHands implementation.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 REFLEXION SELF-CORRECTION LOOP               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│     ┌─────────┐     ┌─────────┐     ┌─────────┐              │
│     │ Execute │ ──► │Evaluate │ ──► │ Reflect │              │
│     └─────────┘     └─────────┘     └─────────┘              │
│          ▲              │              │                      │
│          │              ▼              ▼                      │
│          │         ┌─────────┐   ┌─────────┐                  │
│          │         │ Success │   │ Failure │                  │
│          │         │   ?     │   │ Lesson  │                  │
│          │         └─────────┘   └─────────┘                  │
│          │              │              │                       │
│          │              ▼              ▼                       │
│          │         ┌─────────────────────────┐                │
│          └─────────│        Plan            │                │
│                    │   (Avoid Pitfalls)     │                │
│                    └─────────────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

## Implementation

### Core Components

```python
# src/patterns/reflexion_agent.py

from dataclasses import dataclass, field
from typing import Optional, Any, Callable
from enum import Enum
import asyncio
import json
from pathlib import Path

class ExecutionStatus(Enum):
    """Result of execution evaluation"""
    SUCCESS = "success"
    FAILURE = "failure"
    RETRYABLE = "retryable"
    UNKNOWN = "unknown"

@dataclass
class Lesson:
    """
    A learned lesson from a failed execution
    """
    id: str
    task_pattern: str
    failure_mode: str
    correction: str
    avoid_patterns: list[str] = field(default_factory=list)
    success_count: int = 0
    failure_count: int = 0
    created_at: float = field(default_factory=lambda: __import__('time').time())
    last_accessed: float = field(default_factory=lambda: __import__('time').time())
    
    @property
    def success_rate(self) -> float:
        total = self.success_count + self.failure_count
        return self.success_count / total if total > 0 else 0.0
    
    def to_dict(self) -> dict:
        return {
            "id": self.id,
            "task_pattern": self.task_pattern,
            "failure_mode": self.failure_mode,
            "correction": self.correction,
            "avoid_patterns": self.avoid_patterns,
            "success_count": self.success_count,
            "failure_count": self.failure_count,
            "created_at": self.created_at,
            "last_accessed": self.last_accessed
        }

@dataclass
class ExecutionResult:
    """Result of an execution attempt"""
    output: Any
    status: ExecutionStatus
    feedback: Optional[str] = None
    metadata: dict = field(default_factory=dict)

@dataclass
class ReflexionConfig:
    """Configuration for reflexion agent"""
    max_retries: int = 3
    max_depth: int = 5
    lesson_storage_path: str = ".hermes/lessons"
    similarity_threshold: float = 0.7
    enable_lesson_lookup: bool = True

class LessonMemory:
    """
    Persistent storage for learned lessons
    """
    
    def __init__(self, storage_path: str):
        self.storage_path = Path(storage_path)
        self.storage_path.mkdir(parents=True, exist_ok=True)
        self.lessons: dict[str, Lesson] = {}
        self._load_lessons()
        
    def _lesson_file_path(self) -> Path:
        return self.storage_path / "lessons.json"
    
    def _load_lessons(self):
        """Load lessons from persistent storage"""
        lesson_file = self._lesson_file_path()
        if lesson_file.exists():
            with open(lesson_file, 'r') as f:
                data = json.load(f)
                for lesson_data in data:
                    lesson = Lesson(**lesson_data)
                    self.lessons[lesson.id] = lesson
                    
    def _save_lessons(self):
        """Persist lessons to storage"""
        lesson_file = self._lesson_file_path()
        data = [lesson.to_dict() for lesson in self.lessons.values()]
        with open(lesson_file, 'w') as f:
            json.dump(data, f, indent=2)
            
    def store_lesson(self, lesson: Lesson):
        """Store a new or updated lesson"""
        self.lessons[lesson.id] = lesson
        self._save_lessons()
        
    def get_lesson(self, lesson_id: str) -> Optional[Lesson]:
        """Retrieve a specific lesson"""
        if lesson_id in self.lessons:
            self.lessons[lesson_id].last_accessed = __import__('time').time()
        return self.lessons.get(lesson_id)
        
    def find_relevant_lessons(
        self,
        task_description: str,
        max_results: int = 5
    ) -> list[Lesson]:
        """Find lessons relevant to the task"""
        # Simple keyword matching - could be enhanced with embeddings
        relevant = []
        task_lower = task_description.lower()
        
        for lesson in self.lessons.values():
            # Check if any avoid pattern matches
            for pattern in lesson.avoid_patterns:
                if pattern.lower() in task_lower:
                    relevant.append(lesson)
                    continue
                    
            # Check task pattern similarity
            if lesson.task_pattern.lower() in task_lower:
                relevant.append(lesson)
                
        # Sort by relevance (success rate as tiebreaker)
        relevant.sort(
            key=lambda l: (len(l.avoid_patterns), l.success_rate),
            reverse=True
        )
        
        return relevant[:max_results]
    
    def increment_success(self, lesson_id: str):
        """Increment success counter for a lesson"""
        if lesson_id in self.lessons:
            self.lessons[lesson_id].success_count += 1
            self._save_lessons()
            
    def increment_failure(self, lesson_id: str):
        """Increment failure counter for a lesson"""
        if lesson_id in self.lessons:
            self.lessons[lesson_id].failure_count += 1
            self._save_lessons()


class ReflexionAgent:
    """
    Agent with self-correction via reflection
    
    This agent implements the Reflexion pattern where it:
    1. Executes a task
    2. Evaluates the result
    3. Reflects on failures and stores lessons
    4. Plans modifications for future attempts
    """
    
    def __init__(
        self,
        executor: Callable,
        evaluator: Callable,
        llm: Any,
        config: Optional[ReflexionConfig] = None
    ):
        self.executor = executor
        self.evaluator = evaluator
        self.llm = llm
        self.config = config or ReflexionConfig()
        self.lesson_memory = LessonMemory(self.config.lesson_storage_path)
        self.execution_history: list[dict] = []
        
    async def execute_with_reflexion(
        self,
        task: str,
        context: Optional[dict] = None
    ) -> ExecutionResult:
        """
        Execute task with self-correction loop
        
        Args:
            task: Task description
            context: Additional context for execution
            
        Returns:
            ExecutionResult with final output
        """
        attempt = 0
        current_task = task
        current_context = context or {}
        applied_lessons: list[str] = []
        
        while attempt < self.config.max_retries:
            # Check for relevant lessons
            if self.config.enable_lesson_lookup and attempt > 0:
                relevant = self.lesson_memory.find_relevant_lessons(task)
                if relevant and attempt <= len(relevant):
                    lesson = relevant[attempt - 1]
                    current_context["lesson"] = lesson
                    applied_lessons.append(lesson.id)
                    
            # Execute the task
            try:
                result = await self.executor(current_task, current_context)
            except Exception as e:
                result = ExecutionResult(
                    output=None,
                    status=ExecutionStatus.FAILURE,
                    feedback=f"Execution error: {str(e)}"
                )
                
            # Evaluate the result
            evaluation = await self.evaluator(task, result)
            
            if evaluation.status == ExecutionStatus.SUCCESS:
                # Store success pattern
                for lesson_id in applied_lessons:
                    self.lesson_memory.increment_success(lesson_id)
                    
                self.execution_history.append({
                    "task": task,
                    "attempt": attempt + 1,
                    "status": "success",
                    "lessons_applied": applied_lessons
                })
                
                return result
                
            # Reflection on failure
            reflection = await self._reflect(task, result, evaluation)
            
            if reflection.is_critical:
                # Store lesson for future
                lesson = Lesson(
                    id=f"lesson_{int(time.time())}",
                    task_pattern=task,
                    failure_mode=reflection.failure_analysis,
                    correction=reflection.correction,
                    avoid_patterns=reflection.avoid_patterns
                )
                self.lesson_memory.store_lesson(lesson)
                
            # Generate new approach
            if attempt < self.config.max_retries - 1:
                current_task, current_context = await self._plan_modification(
                    task, result, reflection, current_context
                )
                
            attempt += 1
            
        # Max retries exceeded
        return ExecutionResult(
            output=result.output if result else None,
            status=ExecutionStatus.FAILURE,
            feedback=f"Failed after {self.config.max_retries} attempts"
        )
        
    async def _reflect(
        self,
        task: str,
        result: ExecutionResult,
        evaluation: ExecutionResult
    ) -> "Reflection":
        """
        Generate reflection on the execution
        
        Returns Reflection object with analysis
        """
        prompt = f"""
        Analyze this failed execution and generate insights:
        
        Task: {task}
        Output: {result.output}
        Feedback: {result.feedback}
        Evaluation: {evaluation.feedback}
        
        Provide:
        1. What specifically went wrong
        2. What pattern to avoid in retry
        3. What correction strategy to use
        4. Is this a critical failure (yes/no)
        
        Be concise and specific.
        """
        
        response = await self.llm.agenerate([prompt])
        
        # Parse response (simplified - would need proper parsing)
        lines = response.split('\n')
        
        return Reflection(
            failure_analysis=self._extract_section(response, "went wrong"),
            avoid_patterns=self._extract_patterns(response),
            correction=self._extract_section(response, "correction"),
            is_critical="critical" in response.lower()
        )


@dataclass
class Reflection:
    """Result of reflection analysis"""
    failure_analysis: str
    avoid_patterns: list[str]
    correction: str
    is_critical: bool
    
    def _extract_section(self, text: str, key: str) -> str:
        """Extract a section from response"""
        for line in text.split('\n'):
            if key.lower() in line.lower():
                return line.split(':', 1)[-1].strip()
        return ""
        
    def _extract_patterns(self, text: str) -> list[str]:
        """Extract avoid patterns from response"""
        patterns = []
        for line in text.split('\n'):
            if 'avoid' in line.lower() or 'pattern' in line.lower():
                patterns.append(line.strip())
        return patterns


async def _plan_modification(
    task: str,
    result: ExecutionResult,
    reflection: Reflection,
    context: dict
) -> tuple[str, dict]:
    """
    Plan modifications for next attempt based on reflection
    """
    # Build modified task prompt
    modified_task = f"""
    Original task: {task}
    
    Previous attempt failed because: {reflection.failure_analysis}
    
    Correction to apply: {reflection.correction}
    
    Retry the task with these modifications.
    """
    
    # Update context with correction
    new_context = context.copy()
    new_context["correction"] = reflection.correction
    new_context["avoid"] = reflection.avoid_patterns
    
    return modified_task, new_context
```

### Integration with Hermes

```python
# Example integration with Hermes agent

from hermes_agent import HermesAgent
from src.patterns.reflexion_agent import (
    ReflexionAgent, 
    ReflexionConfig,
    LessonMemory
)

class HermesReflexionIntegration:
    """
    Integrate Reflexion pattern with Hermes agent
    """
    
    def __init__(self, hermes_agent: HermesAgent):
        self.hermes = hermes_agent
        self.config = ReflexionConfig(
            max_retries=3,
            lesson_storage_path=".hermes/reflexion_lessons"
        )
        
        # Create reflexion agent
        self.reflexion_agent = ReflexionAgent(
            executor=self._execute_task,
            evaluator=self._evaluate_result,
            llm=hermes_agent.llm,
            config=self.config
        )
        
    async def _execute_task(self, task: str, context: dict) -> ExecutionResult:
        """Execute task using Hermes tools"""
        try:
            result = await self.hermes.execute_task(task, context)
            return ExecutionResult(
                output=result,
                status=ExecutionStatus.SUCCESS
            )
        except Exception as e:
            return ExecutionResult(
                output=None,
                status=ExecutionStatus.FAILURE,
                feedback=str(e)
            )
            
    async def _evaluate_result(
        self, 
        task: str, 
        result: ExecutionResult
    ) -> ExecutionResult:
        """Evaluate if result meets success criteria"""
        # Use LLM to evaluate
        prompt = f"""
        Evaluate if this execution successfully completed the task:
        
        Task: {task}
        Result: {result.output}
        
        Does the result:
        1. Address all requirements?
        2. Contain the expected outputs?
        3. Have any errors or issues?
        
        Return: SUCCESS or FAILURE with brief justification.
        """
        
        response = await self.hermes.llm.agenerate([prompt])
        
        if "SUCCESS" in response.upper():
            return ExecutionResult(
                output=result.output,
                status=ExecutionStatus.SUCCESS
            )
        else:
            return ExecutionResult(
                output=result.output,
                status=ExecutionStatus.FAILURE,
                feedback=response
            )
            
    async def execute_with_learning(self, task: str) -> str:
        """Execute task with reflexion-based learning"""
        result = await self.reflexion_agent.execute_with_reflexion(task)
        return result.output
```

## Usage Example

```python
# Basic usage example

async def example_usage():
    from src.patterns.reflexion_agent import ReflexionAgent, ReflexionConfig
    
    config = ReflexionConfig(
        max_retries=3,
        lesson_storage_path=".hermes/lessons"
    )
    
    # Create reflexion agent
    agent = ReflexionAgent(
        executor=my_executor,
        evaluator=my_evaluator,
        llm=my_llm,
        config=config
    )
    
    # Execute with self-correction
    result = await agent.execute_with_reflexion(
        task="Write a function to parse JSON from API response"
    )
    
    print(f"Result: {result.output}")
    print(f"Status: {result.status}")
```

## Best Practices

1. **Lesson Storage**: Store lessons persistently to retain learning across sessions
2. **Pattern Matching**: Use semantic similarity for better lesson retrieval
3. **Avoid Patterns**: Track specific patterns that led to failures
4. **Success Metrics**: Track success rates per lesson to prioritize reliable patterns
5. **Timeout Handling**: Set appropriate timeouts to prevent infinite loops

## Comparison with Other Patterns

| Aspect | ReAct | Reflexion | Tree of Thoughts |
|--------|-------|-----------|------------------|
| **Self-Correction** | ❌ | ✅ | ⚠️ |
| **Lesson Learning** | ❌ | ✅ | ❌ |
| **Backtracking** | ❌ | ⚠️ | ✅ |
| **Complexity** | Low | Medium | High |
| **Best For** | Simple tasks | Repeated tasks | Complex exploration |

## References

- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [OpenHands Reflexion Implementation](https://github.com/All-Hands-AI/OpenHands)
