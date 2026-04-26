# Agent Patterns

This guide covers the fundamental agent patterns used in the Hermes framework. Each pattern addresses different agentic AI scenarios with distinct trade-offs.

## Table of Contents

1. [ReAct (Reasoning + Acting)](#react-reasoning--acting)
2. [Plan-and-Execute](#plan-and-execute)
3. [Self-Refinement / Reflexion](#self-refinement--reflexion)
4. [Tree of Thoughts](#tree-of-thoughts)
5. [Voyager (Skill Acquisition)](#voyager-skill-acquisition)
6. [ChatDev-Style Collaborative](#chatdev-style-collaborative)

---

## ReAct (Reasoning + Acting)

### Concept

ReAct (Reasoning + Acting) is a pattern that interleaves reasoning steps with actions. The agent thinks about what to do, takes an action, observes the result, and repeats until the task is complete.

The key insight is that reasoning about a task helps the agent adapt to unexpected observations and correct its course.

### When to Use

- Complex tasks requiring multiple tool calls
- Situations where the agent needs to recover from errors
- Tasks where intermediate results affect next steps
- Exploration and information gathering tasks

### Pros

- **Robust to errors**: Can recover and adjust course
- **Interpretable**: Clear reasoning trace
- **Flexible**: Handles unexpected observations
- **Well-suited for tools**: Natural tool-use integration

### Cons

- **Token overhead**: Reasoning traces add context
- **Slow**: Each step requires LLM call
- **May over-think**: Simple tasks become complex

### Code Example

```python
# src/patterns/react_agent.py
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Callable
from enum import Enum
import logging

logger = logging.getLogger(__name__)


class ActionResult:
    """Result of an action execution."""
    def __init__(self, success: bool, data: Any = None, error: Optional[str] = None):
        self.success = success
        self.data = data
        self.error = error


@dataclass
class ReActStep:
    """A single step in the ReAct loop."""
    thought: str
    action: str
    action_input: Dict[str, Any]
    observation: Optional[str] = None
    result: Optional[ActionResult] = None


@dataclass
class ReActAgent:
    """
    ReAct (Reasoning + Acting) agent implementation.
    
    This agent follows the ReAct pattern where each iteration consists of:
    1. Thought: Reason about the current situation
    2. Action: Decide what to do next
    3. Observe: Get the result of the action
    4. Repeat until task is complete
    """
    
    name: str
    description: str = ""
    max_iterations: int = 10
    tools: Dict[str, Callable] = field(default_factory=dict)
    llm_provider: Optional[Any] = field(default_factory=None, repr=False)
    
    _history: List[ReActStep] = field(default_factory=list, init=False)
    _context: Dict[str, Any] = field(default_factory=dict, init=False)
    
    def register_tool(self, name: str, func: Callable, description: str = ""):
        """Register a tool for the agent to use."""
        self.tools[name] = func
        logger.info(f"Registered tool: {name}")
        
    async def think(self, prompt: str, context: Dict[str, Any]) -> ReActStep:
        """
        Generate the next thought-action pair using the LLM.
        
        Args:
            prompt: The task prompt
            context: Current execution context
            
        Returns:
            ReActStep with thought and action
        """
        history_text = self._format_history()
        tools_description = self._format_tools()
        
        system_prompt = f"""You are a {self.name} agent that follows the ReAct pattern.
        
TASK: {prompt}

AVAILABLE TOOLS:
{tools_description}

PREVIOUS STEPS:
{history_text if history_text else "No previous steps taken."}

Current context:
{self._format_context(context)}

Follow the ReAct pattern:
1. THOUGHT: Analyze the situation and determine what to do next
2. ACTION: Choose a tool to use (or "finish" if task is complete)
3. ACTION_INPUT: Provide the arguments for the tool

Respond in this format:
THOUGHT: [your reasoning]
ACTION: [tool_name or "finish"]
ACTION_INPUT: {{"param1": "value1", ...}}
"""
        
        response = await self._call_llm(system_prompt)
        return self._parse_llm_response(response)
    
    def _format_history(self) -> str:
        """Format the history of steps for the prompt."""
        if not self._history:
            return ""
        
        lines = []
        for i, step in enumerate(self._history, 1):
            lines.append(f"Step {i}:")
            lines.append(f"  Thought: {step.thought}")
            lines.append(f"  Action: {step.action}")
            lines.append(f"  Action Input: {step.action_input}")
            if step.observation:
                lines.append(f"  Observation: {step.observation}")
            lines.append("")
        
        return "\n".join(lines)
    
    def _format_tools(self) -> str:
        """Format the available tools for the prompt."""
        if not self.tools:
            return "No tools available."
        
        lines = []
        for name, func in self.tools.items():
            doc = func.__doc__ or "No description"
            lines.append(f"- {name}: {doc.strip().split(chr(10))[0]}")
        
        return "\n".join(lines)
    
    def _format_context(self, context: Dict[str, Any]) -> str:
        """Format the context for the prompt."""
        if not context:
            return "No additional context."
        
        lines = []
        for key, value in context.items():
            if len(str(value)) > 200:
                value = str(value)[:200] + "..."
            lines.append(f"- {key}: {value}")
        
        return "\n".join(lines)
    
    async def _call_llm(self, prompt: str) -> str:
        """Call the LLM with the given prompt."""
        if self.llm_provider:
            response = await self.llm_provider.complete(prompt)
            return response
        else:
            return self._mock_llm_response(prompt)
    
    def _mock_llm_response(self, prompt: str) -> str:
        """Mock LLM response for testing."""
        return """THOUGHT: I need to search for information about Python list comprehensions to understand how they work.
ACTION: web_search
ACTION_INPUT: {"query": "Python list comprehension tutorial", "num_results": 3}"""
    
    def _parse_llm_response(self, response: str) -> ReActStep:
        """Parse the LLM response into a ReActStep."""
        lines = response.strip().split("\n")
        
        thought = ""
        action = ""
        action_input = {}
        
        for line in lines:
            line = line.strip()
            if line.startswith("THOUGHT:"):
                thought = line[8:].strip()
            elif line.startswith("ACTION:"):
                action = line[7:].strip()
            elif line.startswith("ACTION_INPUT:"):
                input_str = line[13:].strip()
                action_input = self._parse_action_input(input_str)
        
        return ReActStep(
            thought=thought,
            action=action,
            action_input=action_input
        )
    
    def _parse_action_input(self, input_str: str) -> Dict[str, Any]:
        """Parse action input from string representation."""
        import json
        
        try:
            return json.loads(input_str)
        except json.JSONDecodeError:
            try:
                cleaned = input_str.replace("'", '"')
                return json.loads(cleaned)
            except json.JSONDecodeError:
                return {}
    
    async def execute_tool(self, action: str, action_input: Dict[str, Any]) -> ActionResult:
        """Execute a tool with the given input."""
        if action == "finish":
            return ActionResult(success=True, data="Task completed")
        
        if action not in self.tools:
            return ActionResult(success=False, error=f"Unknown tool: {action}")
        
        try:
            tool = self.tools[action]
            
            if asyncio.iscoroutinefunction(tool):
                result = await tool(**action_input)
            else:
                result = tool(**action_input)
            
            return ActionResult(success=True, data=result)
            
        except Exception as e:
            logger.error(f"Tool {action} failed: {e}")
            return ActionResult(success=False, error=str(e))
    
    async def run(self, prompt: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
        """
        Run the ReAct agent on a task.
        
        Args:
            prompt: The task to perform
            context: Optional initial context
            
        Returns:
            Final result with history
        """
        self._history = []
        self._context = context or {}
        
        for iteration in range(self.max_iterations):
            logger.info(f"ReAct iteration {iteration + 1}/{self.max_iterations}")
            
            step = await self.think(prompt, self._context)
            self._history.append(step)
            
            logger.info(f"Action: {step.action}")
            
            if step.action == "finish":
                final_result = step.action_input.get("response", "Task completed")
                return {
                    "result": final_result,
                    "history": self._history,
                    "iterations": iteration + 1
                }
            
            result = await self.execute_tool(step.action, step.action_input)
            step.result = result
            step.observation = str(result.data) if result.success else result.error
            
            self._context["last_result"] = result.data
            self._context["last_observation"] = step.observation
            
            if not result.success:
                logger.warning(f"Tool failed: {result.error}")
        
        return {
            "result": "Max iterations reached",
            "history": self._history,
            "iterations": self.max_iterations
        }


async def example_usage():
    """Example usage of the ReAct agent."""
    
    def web_search(query: str, num_results: int = 5) -> List[Dict[str, str]]:
        """Search the web for information."""
        return [
            {
                "title": f"Result for '{query}'",
                "url": "https://example.com/1",
                "snippet": f"This is a sample result about {query}"
            }
        ]
    
    def calculator(expression: str) -> float:
        """Evaluate a mathematical expression."""
        import ast
        import operator
        
        operators = {
            ast.Add: operator.add,
            ast.Sub: operator.sub,
            ast.Mult: operator.mul,
            ast.Div: operator.truediv,
        }
        
        tree = ast.parse(expression, mode='eval')
        left = tree.body.left
        right = tree.body.right
        op = operators[type(tree.body.op)]
        
        return op(eval(ast.unparse(left)), eval(ast.unparse(right)))
    
    agent = ReActAgent(
        name="ResearchAssistant",
        description="An agent that researches topics and performs calculations"
    )
    
    agent.register_tool("web_search", web_search)
    agent.register_tool("calculator", calculator)
    
    result = await agent.run(
        "Search for information about Python decorators, then calculate 15 + 25"
    )
    
    print(f"Result: {result['result']}")
    print(f"Iterations: {result['iterations']}")


if __name__ == "__main__":
    asyncio.run(example_usage())
```

### Visual Representation

```
┌─────────────────────────────────────────────────────────────┐
│                      ReAct Cycle                             │
│                                                              │
│    ┌──────────┐     ┌──────────┐     ┌──────────┐         │
│    │  THINK   │────▶│   ACT    │────▶│ OBSERVE  │         │
│    │          │     │          │     │          │         │
│    └──────────┘     └──────────┘     └────┬─────┘         │
│         ▲                                    │               │
│         │                                    │               │
│         └────────────────────────────────────┘               │
│                    (repeat until done)                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Plan-and-Execute

### Concept

The Plan-and-Execute pattern separates planning from execution. A planner generates a sequence of steps, then an executor carries them out. This is useful for complex tasks that benefit from upfront planning but can also adapt if needed.

### When to Use

- Complex multi-step tasks with clear subgoals
- Tasks where the overall plan can be verified before execution
- Situations where planning and execution may need different models
- Tasks with known decomposable subtasks

### Pros

- **Efficient**: Planning can be done once, execution is fast
- **Clear structure**: Easy to understand and debug
- **Parallelizable**: Executor steps can potentially run in parallel
- **Reversible**: Can replan if execution fails

### Cons

- **Rigid**: May struggle with unexpected situations mid-execution
- **Planning overhead**: Initial planning phase adds latency
- **May over-plan**: Simple tasks don't need full planning

### Code Example

```python
# src/patterns/planner_executor.py
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Callable
from enum import Enum
import logging
import uuid

logger = logging.getLogger(__name__)


class StepStatus(Enum):
    PENDING = "pending"
    EXECUTING = "executing"
    COMPLETED = "completed"
    FAILED = "failed"
    SKIPPED = "skipped"


@dataclass
class ExecutionStep:
    """A single step in the execution plan."""
    id: str
    description: str
    tool_name: str
    parameters: Dict[str, Any]
    status: StepStatus = StepStatus.PENDING
    result: Any = None
    error: Optional[str] = None
    dependencies: List[str] = field(default_factory=list)


@dataclass 
class ExecutionPlan:
    """A plan consisting of multiple execution steps."""
    id: str
    goal: str
    steps: List[ExecutionStep]
    created_at: float = field(default_factory=0)
    completed_at: Optional[float] = None
    
    def get_step(self, step_id: str) -> Optional[ExecutionStep]:
        """Get a step by ID."""
        for step in self.steps:
            if step.id == step_id:
                return step
        return None
    
    def get_ready_steps(self) -> List[ExecutionStep]:
        """Get steps that are ready to execute (dependencies met)."""
        ready = []
        for step in self.steps:
            if step.status != StepStatus.PENDING:
                continue
            deps_met = all(
                self.get_step(dep_id).status == StepStatus.COMPLETED
                for dep_id in step.dependencies
            )
            if deps_met:
                ready.append(step)
        return ready


@dataclass
class PlannerExecutor:
    """
    Plan-and-Execute agent implementation.
    
    Separates the planning phase (creating a sequence of steps)
    from the execution phase (carrying out those steps).
    """
    
    name: str
    description: str = ""
    max_plan_steps: int = 10
    tools: Dict[str, Callable] = field(default_factory=dict)
    planner_llm: Optional[Any] = field(default_factory=None, repr=False)
    executor_llm: Optional[Any] = field(default_factory=None, repr=False)
    
    _current_plan: Optional[ExecutionPlan] = field(default=None, init=False)
    
    def register_tool(self, name: str, func: Callable, description: str = ""):
        """Register a tool for execution."""
        self.tools[name] = func
        logger.info(f"Registered tool: {name}")
    
    async def plan(self, goal: str, context: Optional[Dict[str, Any]] = None) -> ExecutionPlan:
        """
        Create a plan for achieving the goal.
        
        Args:
            goal: The task to plan for
            context: Optional context information
            
        Returns:
            ExecutionPlan with ordered steps
        """
        logger.info(f"Planning for goal: {goal}")
        
        tools_description = "\n".join(
            f"- {name}: {func.__doc__ or 'No description'}"
            for name, func in self.tools.items()
        )
        
        context_str = "\n".join(
            f"- {k}: {v}" for k, v in (context or {}).items()
        )
        
        prompt = f"""You are a planner for {self.name}.

GOAL: {goal}

AVAILABLE TOOLS:
{tools_description}

CONTEXT:
{context_str or "No additional context"}

Create a plan to achieve the goal. Break it down into clear, actionable steps.
Each step should use one tool and have clear dependencies on previous steps if any.

Respond with a JSON array of steps:
[
  {{
    "id": "step_1",
    "description": "Description of what this step does",
    "tool_name": "tool_to_use",
    "parameters": {{"param1": "value1"}},
    "dependencies": []
  }},
  ...
]

Only include steps that are necessary. Maximum {self.max_plan_steps} steps.
"""
        
        if self.planner_llm:
            response = await self.planner_llm.complete(prompt)
        else:
            response = self._mock_plan_response(goal)
        
        steps = self._parse_plan_response(response)
        
        plan = ExecutionPlan(
            id=str(uuid.uuid4()),
            goal=goal,
            steps=steps
        )
        
        self._current_plan = plan
        logger.info(f"Created plan with {len(steps)} steps")
        
        return plan
    
    def _mock_plan_response(self, goal: str) -> str:
        """Generate a mock plan for testing."""
        return f'''[
  {{
    "id": "step_1",
    "description": "Search for information about the topic",
    "tool_name": "web_search",
    "parameters": {{"query": "{goal}"}},
    "dependencies": []
  }},
  {{
    "id": "step_2", 
    "description": "Process and summarize the search results",
    "tool_name": "process_results",
    "parameters": {{"data": "{{context.last_result}}"}},
    "dependencies": ["step_1"]
  }}
]'''
    
    def _parse_plan_response(self, response: str) -> List[ExecutionStep]:
        """Parse the LLM response into ExecutionSteps."""
        import json
        
        try:
            steps_data = json.loads(response)
        except json.JSONDecodeError:
            logger.error("Failed to parse plan response")
            return []
        
        steps = []
        for step_data in steps_data:
            step = ExecutionStep(
                id=step_data["id"],
                description=step_data["description"],
                tool_name=step_data["tool_name"],
                parameters=step_data.get("parameters", {}),
                dependencies=step_data.get("dependencies", [])
            )
            steps.append(step)
        
        return steps
    
    async def execute(self, plan: ExecutionPlan) -> Dict[str, Any]:
        """
        Execute a plan.
        
        Args:
            plan: The plan to execute
            
        Returns:
            Execution results
        """
        logger.info(f"Executing plan {plan.id} with {len(plan.steps)} steps")
        
        pending_steps = {step.id: asyncio.create_task(self._execute_step(step))
                        for step in plan.get_ready_steps()}
        
        completed = 0
        total = len(plan.steps)
        
        while pending_steps and completed < total:
            done, pending_steps = await asyncio.wait(
                pending_steps.values(),
                return_when=asyncio.FIRST_COMPLETED
            )
            
            for task in done:
                step = None
                for s, t in list(pending_steps.items()):
                    if t == task:
                        step = s
                        break
                
                result = task.result()
                if result["status"] == StepStatus.COMPLETED:
                    completed += 1
                    logger.info(f"Step {result['step_id']} completed")
                    
                    for new_step in plan.get_ready_steps():
                        pending_steps[new_step.id] = asyncio.create_task(
                            self._execute_step(new_step)
                        )
                elif result["status"] == StepStatus.FAILED:
                    logger.error(f"Step {result['step_id']} failed: {result['error']}")
            
            await asyncio.sleep(0.1)
        
        return {
            "plan_id": plan.id,
            "completed_steps": completed,
            "total_steps": total,
            "success": completed == total,
            "steps": [
                {
                    "id": s.id,
                    "description": s.description,
                    "status": s.status.value,
                    "result": s.result,
                    "error": s.error
                }
                for s in plan.steps
            ]
        }
    
    async def _execute_step(self, step: ExecutionStep) -> Dict[str, Any]:
        """Execute a single step."""
        step.status = StepStatus.EXECUTING
        logger.info(f"Executing step {step.id}: {step.description}")
        
        if step.tool_name not in self.tools:
            step.status = StepStatus.FAILED
            step.error = f"Unknown tool: {step.tool_name}"
            return {
                "step_id": step.id,
                "status": step.status,
                "error": step.error
            }
        
        try:
            tool = self.tools[step.tool_name]
            
            resolved_params = self._resolve_parameters(step.parameters)
            
            if asyncio.iscoroutinefunction(tool):
                result = await tool(**resolved_params)
            else:
                result = tool(**resolved_params)
            
            step.status = StepStatus.COMPLETED
            step.result = result
            
            return {
                "step_id": step.id,
                "status": step.status,
                "result": result
            }
            
        except Exception as e:
            logger.error(f"Step {step.id} failed: {e}")
            step.status = StepStatus.FAILED
            step.error = str(e)
            
            return {
                "step_id": step.id,
                "status": step.status,
                "error": str(e)
            }
    
    def _resolve_parameters(self, parameters: Dict[str, Any]) -> Dict[str, Any]:
        """Resolve parameter references like {{context.key}}."""
        resolved = {}
        for key, value in parameters.items():
            if isinstance(value, str) and value.startswith("{{context."):
                context_key = value[10:-2]
                resolved[key] = self._context.get(context_key)
            else:
                resolved[key] = value
        return resolved
    
    async def run(self, goal: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
        """
        Run the full plan-and-execute cycle.
        
        Args:
            goal: The task to perform
            context: Optional context information
            
        Returns:
            Final result
        """
        self._context = context or {}
        
        plan = await self.plan(goal, self._context)
        result = await self.execute(plan)
        
        return {
            "goal": goal,
            "plan_id": plan.id,
            **result
        }


async def example_usage():
    """Example usage of the Planner-Executor agent."""
    
    def web_search(query: str, num_results: int = 5) -> List[Dict[str, str]]:
        """Search the web for information."""
        return [
            {
                "title": f"Result for '{query}'",
                "url": "https://example.com/result",
                "snippet": f"Information about {query}"
            }
        ]
    
    def save_to_file(filename: str, content: str) -> str:
        """Save content to a file."""
        return f"Saved {len(content)} characters to {filename}"
    
    agent = PlannerExecutor(name="ResearchAgent")
    agent.register_tool("web_search", web_search)
    agent.register_tool("save_to_file", save_to_file)
    
    result = await agent.run(
        "Research Python async programming and save the findings to a file"
    )
    
    print(f"Success: {result['success']}")
    print(f"Completed: {result['completed_steps']}/{result['total_steps']}")
```

### Visual Representation

```
┌─────────────────────────────────────────────────────────────┐
│                  Plan-and-Execute Pattern                  │
│                                                              │
│    ┌──────────────────────────────────────────────────┐      │
│    │                   PLANNING PHASE                  │      │
│    │  ┌────────────┐                                   │      │
│    │  │   Analyze  │                                   │      │
│    │  │    Goal    │                                   │      │
│    │  └─────┬──────┘                                   │      │
│    │        ▼                                           │      │
│    │  ┌────────────┐                                   │      │
│    │  │  Create    │                                   │      │
│    │  │   Plan     │                                   │      │
│    │  └─────┬──────┘                                   │      │
│    │        ▼                                           │      │
│    │  ┌────────────┐                                   │      │
│    │  │   Verify   │                                   │      │
│    │  │    Plan    │                                   │      │
│    │  └─────┬──────┘                                   │      │
│    └────────┼───────────────────────────────────────────┘      │
│             │                                                   │
│             ▼                                                   │
│    ┌──────────────────────────────────────────────────┐      │
│    │                  EXECUTION PHASE                  │      │
│    │                                                   │      │
│    │   Step 1 ──▶ Step 2 ──▶ Step 3 ──▶ ...          │      │
│    │      │         │         │                       │      │
│    │      ▼         ▼         ▼                       │      │
│    │   Result    Result    Result                     │      │
│    │                                                   │      │
│    └───────────────┬───────────────────────────────────┘      │
│                    │                                            │
│                    ▼                                            │
│             ┌─────────────┐                                     │
│             │   Synthesize │                                     │
│             │    Results   │                                     │
│             └─────────────┘                                     │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Refinement / Reflexion

### Concept

Self-Refinement (also called Reflexion) enables agents to critique and improve their own outputs. After generating an initial response, the agent reflects on its quality and iteratively refines it.

### When to Use

- Tasks requiring high-quality outputs
- Code generation and review tasks
- Writing and editing tasks
- Situations where self-correction improves results

### Pros

- **Higher quality**: Iterative improvement often yields better results
- **Self-correcting**: Can identify and fix its own errors
- **Adaptable**: Refines based on feedback

### Cons

- **Slow**: Multiple iterations
- **Token intensive**: Each refinement adds overhead
- **May not converge**: Could oscillate between solutions

### Code Example

```python
# src/patterns/reflexion_agent.py
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Callable, Tuple
import logging

logger = logging.getLogger(__name__)


@dataclass
class ReflexionStep:
    """A single refinement step."""
    iteration: int
    draft: Any
    critique: str
    refinement: Any
    score: float


@dataclass
class ReflexionAgent:
    """
    Self-Refinement agent implementation.
    
    Generates an initial response, critiques it, and iteratively
    refines based on the critique.
    """
    
    name: str
    description: str = ""
    max_iterations: int = 3
    improvement_threshold: float = 0.05
    llm_provider: Optional[Any] = field(default_factory=None, repr=False)
    
    _history: List[ReflexionStep] = field(default_factory=list, init=False)
    
    async def generate_draft(self, prompt: str, context: Dict[str, Any]) -> Tuple[str, float]:
        """Generate the initial draft response."""
        return await self._call_llm(f"Generate a response to: {prompt}")
    
    async def critique(self, prompt: str, draft: Any, context: Dict[str, Any]) -> str:
        """Critique the current draft."""
        critique_prompt = f"""Critique the following draft response to: {prompt}

DRAFT:
{draft}

Provide specific, actionable feedback on how to improve this response.
Focus on:
1. Accuracy of information
2. Completeness
3. Clarity and coherence
4. Any errors or omissions

Be specific about what needs to change.
"""
        return await self._call_llm(critique_prompt)
    
    async def refine(self, prompt: str, draft: Any, critique: str, context: Dict[str, Any]) -> Tuple[Any, float]:
        """Refine the draft based on critique."""
        refine_prompt = f"""Refine the following draft based on the critique.

ORIGINAL PROMPT: {prompt}

CURRENT DRAFT:
{draft}

CRITIQUE:
{critique}

Generate an improved version that addresses the critique.
"""
        improved = await self._call_llm(refine_prompt)
        score = await self.score(prompt, improved, context)
        return improved, score
    
    async def score(self, prompt: str, draft: Any, context: Dict[str, Any]) -> float:
        """Score the quality of a draft."""
        score_prompt = f"""Score the following response to: {prompt}

RESPONSE:
{draft}

Provide a quality score from 0.0 to 1.0 based on:
1. Accuracy (0-0.3)
2. Completeness (0-0.3)
3. Clarity (0-0.2)
4. usefulness (0-0.2)

Return only the numeric score.
"""
        score_str = await self._call_llm(score_prompt)
        try:
            return float(score_str.strip())
        except ValueError:
            return 0.5
    
    async def _call_llm(self, prompt: str) -> str:
        """Call the LLM with the given prompt."""
        if self.llm_provider:
            return await self.llm_provider.complete(prompt)
        return f"Mock response to: {prompt[:50]}..."
    
    async def run(self, prompt: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
        """
        Run the reflexion agent on a task.
        
        Args:
            prompt: The task to perform
            context: Optional context information
            
        Returns:
            Final refined result
        """
        context = context or {}
        self._history = []
        
        draft, score = await self.generate_draft(prompt, context)
        self._history.append(ReflexionStep(
            iteration=0,
            draft=draft,
            critique="",
            refinement=draft,
            score=score
        ))
        
        logger.info(f"Initial draft score: {score}")
        
        for iteration in range(1, self.max_iterations + 1):
            critique = await self.critique(prompt, draft, context)
            
            refined, new_score = await self.refine(prompt, draft, critique, context)
            
            self._history.append(ReflexionStep(
                iteration=iteration,
                draft=draft,
                critique=critique,
                refinement=refined,
                score=new_score
            ))
            
            logger.info(f"Iteration {iteration} score: {new_score}")
            
            if new_score - score < self.improvement_threshold:
                logger.info("Improvement threshold reached")
                break
            
            draft = refined
            score = new_score
        
        return {
            "result": refined,
            "final_score": score,
            "iterations": len(self._history),
            "history": self._history
        }
```

---

## Tree of Thoughts

### Concept

Tree of Thoughts (ToT) explores multiple reasoning paths simultaneously. Rather than a single linear chain of thought, the agent maintains a tree of possible approaches, exploring branches in parallel and pruning unsuccessful ones.

### When to Use

- Complex problems with multiple valid approaches
- Tasks where exploration vs. exploitation trade-off matters
- Strategic planning and decision making
- Problems requiring backtracking

### Pros

- **Exploratory**: Can try multiple approaches
- **Flexible**: Can backtrack and try alternatives
- **Thorough**: Considers multiple paths

### Cons

- **Complex**: More difficult to implement
- **Resource intensive**: Explores many branches
- **Selection challenge**: Choosing which branches to explore

### Code Example

```python
# src/patterns/tot_agent.py
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Callable, Set
from enum import Enum
import logging
import uuid

logger = logging.getLogger(__name__)


class NodeStatus(Enum):
    ACTIVE = "active"
    COMPLETED = "completed"
    PRUNED = "pruned"
    FAILED = "failed"


@dataclass
class ThoughtNode:
    """A node in the tree of thoughts."""
    id: str
    content: str
    parent_id: Optional[str]
    children_ids: List[str] = field(default_factory=list)
    status: NodeStatus = NodeStatus.ACTIVE
    score: float = 0.0
    depth: int = 0
    reasoning: str = ""
    
    def is_leaf(self) -> bool:
        return len(self.children_ids) == 0


@dataclass
class TreeOfThoughtsAgent:
    """
    Tree of Thoughts agent implementation.
    
    Explores multiple reasoning paths in a tree structure,
    evaluating and pruning branches to find the best solution.
    """
    
    name: str
    description: str = ""
    max_depth: int = 5
    max_breadth: int = 3
    num_workers: int = 3
    prune_threshold: float = 0.3
    llm_provider: Optional[Any] = field(default_factory=None, repr=False)
    
    _nodes: Dict[str, ThoughtNode] = field(default_factory=dict, init=False)
    _root_id: Optional[str] = field(default=None, init=False)
    _active_nodes: Set[str] = field(default_factory=set, init=False)
    
    def _create_node(self, content: str, parent_id: Optional[str], depth: int) -> ThoughtNode:
        """Create a new thought node."""
        node = ThoughtNode(
            id=str(uuid.uuid4()),
            content=content,
            parent_id=parent_id,
            depth=depth
        )
        self._nodes[node.id] = node
        
        if parent_id:
            self._nodes[parent_id].children_ids.append(node.id)
        
        return node
    
    async def generate_thoughts(self, context: str, num_thoughts: int = 3) -> List[str]:
        """Generate candidate thoughts for expansion."""
        prompt = f"""Generate {num_thoughts} different approaches or thoughts for solving this problem:

{context}

For each approach, provide:
1. The key insight or strategy
2. How it would proceed
3. Why it might succeed or fail

Respond with a JSON array of approach descriptions."""
        
        if self.llm_provider:
            response = await self.llm_provider.complete(prompt)
        else:
            response = str([
                f"Approach {i}: Systematic analysis" for i in range(num_thoughts)
            ])
        
        return self._parse_thoughts(response)
    
    def _parse_thoughts(self, response: str) -> List[str]:
        """Parse thoughts from LLM response."""
        import json
        try:
            return json.loads(response)
        except json.JSONDecodeError:
            lines = response.strip().split("\n")
            return [line for line in lines if line.strip()]
    
    async def evaluate_node(self, node: ThoughtNode) -> float:
        """Evaluate the quality/promising nature of a node."""
        prompt = f"""Evaluate this thought or approach:

{node.content}

Score it from 0.0 to 1.0 based on:
1. Likelihood of success (0-0.4)
2. Efficiency of approach (0-0.3)
3. Quality of reasoning (0-0.3)

Return only the numeric score."""
        
        if self.llm_provider:
            score_str = await self.llm_provider.complete(prompt)
        else:
            score_str = "0.5"
        
        try:
            return float(score_str.strip())
        except ValueError:
            return 0.5
    
    async def expand_node(self, node_id: str) -> List[ThoughtNode]:
        """Expand a node by generating child thoughts."""
        node = self._nodes[node_id]
        
        if node.depth >= self.max_depth:
            return []
        
        thoughts = await self.generate_thoughts(node.content, self.max_breadth)
        
        children = []
        for thought in thoughts:
            child = self._create_node(
                content=thought,
                parent_id=node_id,
                depth=node.depth + 1
            )
            child.score = await self.evaluate_node(child)
            children.append(child)
        
        node.status = NodeStatus.COMPLETED
        
        return children
    
    async def should_prune(self, node: ThoughtNode) -> bool:
        """Determine if a node should be pruned."""
        if node.parent_id is None:
            return False
        
        parent = self._nodes[node.parent_id]
        siblings = [self._nodes[cid] for cid in parent.children_ids]
        
        avg_sibling_score = sum(s.score for s in siblings) / len(siblings) if siblings else 0
        
        return node.score < avg_sibling_score * (1 - self.prune_threshold)
    
    def get_best_leaf(self) -> Optional[ThoughtNode]:
        """Get the highest-scoring leaf node."""
        leaves = [n for n in self._nodes.values() if n.is_leaf()]
        if not leaves:
            return None
        return max(leaves, key=lambda n: n.score)
    
    def get_best_path(self) -> List[ThoughtNode]:
        """Get the path from root to best leaf."""
        best_leaf = self.get_best_leaf()
        if not best_leaf:
            return []
        
        path = []
        current = best_leaf
        while current:
            path.insert(0, current)
            current = self._nodes[current.parent_id] if current.parent_id else None
        
        return path
    
    async def run(self, problem: str, context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
        """
        Run the Tree of Thoughts agent on a problem.
        
        Args:
            problem: The problem to solve
            context: Optional context information
            
        Returns:
            Best solution found
        """
        self._nodes = {}
        self._active_nodes = set()
        
        root = self._create_node(problem, None, 0)
        self._root_id = root.id
        root.score = await self.evaluate_node(root)
        self._active_nodes.add(root.id)
        
        logger.info(f"Starting ToT with root node: {root.id}")
        
        while self._active_nodes:
            current_batch = list(self._active_nodes)[:self.num_workers]
            
            tasks = [self.expand_node(node_id) for node_id in current_batch]
            results = await asyncio.gather(*tasks)
            
            new_nodes = []
            for node_id, children in zip(current_batch, results):
                self._active_nodes.discard(node_id)
                new_nodes.extend(children)
            
            for node in new_nodes:
                self._active_nodes.add(node.id)
                
                if await self.should_prune(node):
                    node.status = NodeStatus.PRUNED
                    self._active_nodes.discard(node.id)
                    logger.info(f"Pruned node: {node.id} (score: {node.score})")
            
            await asyncio.sleep(0.1)
        
        best_path = self.get_best_path()
        best_leaf = self.get_best_leaf()
        
        return {
            "problem": problem,
            "best_solution": best_leaf.content if best_leaf else None,
            "best_score": best_leaf.score if best_leaf else 0,
            "total_nodes": len(self._nodes),
            "best_path": [n.content for n in best_path],
            "nodes_explored": len([n for n in self._nodes.values() if n.status == NodeStatus.COMPLETED])
        }


async def example_usage():
    """Example usage of the Tree of Thoughts agent."""
    
    agent = TreeOfThoughtsAgent(
        name="ProblemSolver",
        max_depth=4,
        max_breadth=2,
        num_workers=2
    )
    
    result = await agent.run(
        "Find the most efficient sorting algorithm for nearly sorted data"
    )
    
    print(f"Best solution: {result['best_solution']}")
    print(f"Best score: {result['best_score']}")
    print(f"Total nodes: {result['total_nodes']}")
    print(f"Best path length: {len(result['best_path'])}")
```

### Visual Representation

```
┌─────────────────────────────────────────────────────────────┐
│                  Tree of Thoughts Pattern                   │
│                                                              │
│                        ┌─────────┐                          │
│                        │ Problem │                          │
│                        └────┬────┘                          │
│                    ┌─────────┼─────────┐                    │
│                    ▼         ▼         ▼                    │
│               ┌────────┐ ┌────────┐ ┌────────┐             │
│               │ Thought│ │ Thought│ │ Thought│             │
│               │   A    │ │   B    │ │   C    │             │
│               └───┬────┘ └───┬────┘ └───┬────┘             │
│              ┌────┴───┐ ┌────┴───┐ ┌────┴───┐              │
│              ▼        ▼         ▼         ▼               │
│          ┌────┐  ┌────┐    ┌────┐    ┌────┐  ┌────┐        │
│          │A1  │  │A2  │    │B1  │    │C1  │  │C2  │        │
│          └────┘  └────┘    └────┘    └────┘  └────┘        │
│              │        │        │         │        │        │
│              ▼        │        ▼         │        │        │
│          ┌────┐       │    ┌────┐         │        │        │
│          │A1a │       │    │B1a │         │        │        │
│          └────┘       │    └────┘         │        │        │
│              │        │        │         │        │        │
│              ▼        ▼        ▼         ▼        ▼        │
│           ┌────┐  ┌────┐  ┌────┐    ┌────┐  ┌────┐          │
│           │ ✓  │  │ ✗  │  │ ✓  │    │ ✗  │  │ ✓  │          │
│           │0.9 │  │0.2 │  │0.8 │    │0.1 │  │0.7 │          │
│           └────┘  └────┘  └────┘    └────┘  └────┘          │
│                                                              │
│         ✓ = Pruned  ✓ = Active/Completed                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Voyager (Skill Acquisition)

### Concept

Voyager is a pattern where agents learn and accumulate skills over time. When encountering a new task, the agent may learn new skills (procedures/macros) from successful task completions, building a skill library for future use.

### When to Use

- Long-running agent deployments
- Tasks with repeated patterns
- Continuous learning scenarios
- Building agent expertise over time

### Pros

- **Learning**: Improves over time
- **Efficient**: Reuses learned skills
- **Adaptive**: Builds task-specific expertise

### Cons

- **Complex**: Requires skill management
- **Storage overhead**: Skill library grows
- **Generalization**: Skills may not transfer

### Code Example

```python
# src/patterns/voyager_agent.py
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Callable
from datetime import datetime
import logging

logger = logging.getLogger(__name__)


@dataclass
class Skill:
    """A learned skill that can be reused."""
    id: str
    name: str
    description: str
    procedure: str
    examples: List[str] = field(default_factory=list)
    usage_count: int = 0
    success_rate: float = 0.0
    last_used: Optional[datetime] = None
    created_at: datetime = field(default_factory=datetime.now)
    
    def execute(self, context: Dict[str, Any]) -> Any:
        """Execute the skill procedure."""
        pass


@dataclass
class VoyagerAgent:
    """
    Voyager-style agent with skill acquisition.
    
    Learns skills from successful task completions and 
    applies them to future tasks.
    """
    
    name: str
    skill_library: Dict[str, Skill] = field(default_factory=dict)
    skill_extraction_llm: Optional[Any] = field(default_factory=None, repr=False)
    
    _current_task_id: Optional[str] = field(default=None, init=False)
    _task_history: List[Dict[str, Any]] = field(default_factory=list, init=False)
    
    async def extract_skill(
        self,
        task_description: str,
        successful_actions: List[Dict[str, Any]],
        outcome: str
    ) -> Optional[Skill]:
        """Extract a reusable skill from successful task execution."""
        prompt = f"""Analyze this successful task execution and extract a reusable skill:

TASK: {task_description}

SUCCESSFUL ACTIONS:
{chr(10).join(str(a) for a in successful_actions)}

OUTCOME: {outcome}

Create a reusable skill (procedure/macro) that could be applied to similar tasks.
Describe:
1. When this skill should be used
2. The procedure (step-by-step)
3. Prerequisites and context requirements

If no useful skill can be extracted, respond with "NONE".
"""
        
        if self.skill_extraction_llm:
            response = await self.skill_extraction_llm.complete(prompt)
        else:
            response = "NONE"
        
        if response == "NONE":
            return None
        
        skill = Skill(
            id=str(uuid.uuid4()),
            name=f"Skill_{len(self.skill_library) + 1}",
            description=f"Learned from: {task_description}",
            procedure=response
        )
        
        self.skill_library[skill.id] = skill
        logger.info(f"Extracted new skill: {skill.name}")
        
        return skill
    
    async def find_applicable_skills(
        self,
        task_description: str
    ) -> List[Skill]:
        """Find skills that might be applicable to a task."""
        applicable = []
        
        for skill in self.skill_library.values():
            if self._is_applicable(skill, task_description):
                skill.usage_count += 1
                skill.last_used = datetime.now()
                applicable.append(skill)
        
        applicable.sort(key=lambda s: s.success_rate * s.usage_count, reverse=True)
        
        return applicable[:3]
    
    def _is_applicable(self, skill: Skill, task_description: str) -> bool:
        """Check if a skill is applicable to a task."""
        keywords = skill.description.lower().split()
        task_lower = task_description.lower()
        return any(kw in task_lower for kw in keywords if len(kw) > 3)
    
    async def execute_with_skills(
        self,
        task_description: str,
        executor: Callable
    ) -> Dict[str, Any]:
        """Execute a task, potentially using learned skills."""
        applicable_skills = await self.find_applicable_skills(task_description)
        
        if applicable_skills:
            logger.info(f"Using {len(applicable_skills)} applicable skills")
        
        context = {
            "skills": [s.procedure for s in applicable_skills]
        }
        
        result = await executor(task_description, context)
        
        self._task_history.append({
            "task": task_description,
            "skills_used": [s.id for s in applicable_skills],
            "result": result,
            "timestamp": datetime.now()
        })
        
        return result
```

---

## ChatDev-Style Collaborative

### Concept

ChatDev-style collaborative agents work together in a structured workflow, often mimicking a software development team with roles like programmer, reviewer, and tester communicating through messages.

### When to Use

- Complex tasks requiring multiple specialized agents
- Software development workflows
- Tasks with inherent role separation
- When different perspectives improve outcomes

### Pros

- **Specialized**: Each agent can focus on strengths
- **Parallelizable**: Can work simultaneously
- **Structured**: Clear communication patterns

### Cons

- **Coordination overhead**: Requires careful orchestration
- **Communication costs**: Many messages between agents
- **Consistency challenges**: Ensuring coherent output

### Code Example

See `src/agents/crew/crew_manager.py` for the multi-agent crew implementation.

### Visual Representation

```
┌─────────────────────────────────────────────────────────────┐
│              ChatDev-Style Collaborative Pattern             │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   SUPERVISOR/ORCHESTRATOR             │   │
│  │              (Coordinates workflow between agents)     │   │
│  └───────────────────────┬──────────────────────────────┘   │
│                          │                                    │
│          ┌───────────────┼───────────────┐                   │
│          │               │               │                    │
│          ▼               ▼               ▼                    │
│    ┌─────────┐    ┌─────────┐    ┌─────────┐                 │
│    │Project  │    │   Coder │    │ Reviewer│                 │
│    │Manager  │    │  Agent  │    │  Agent  │                 │
│    └────┬────┘    └────┬────┘    └────┬────┘                 │
│         │              │               │                      │
│         │              │               │                      │
│         └──────────────┴───────────────┘                      │
│                      │                                         │
│                      ▼                                         │
│              ┌─────────────┐                                   │
│              │   Testing   │                                   │
│              │   Agent     │                                   │
│              └─────────────┘                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Pattern Comparison Summary

| Pattern | Best For | Complexity | Quality | Speed |
|---------|----------|------------|---------|-------|
| ReAct | Tool use, exploration | Medium | Good | Medium |
| Plan-and-Execute | Structured tasks | Medium | Good | Fast (after planning) |
| Self-Refinement | High-quality output | Medium-High | Excellent | Slow |
| Tree of Thoughts | Complex exploration | High | Excellent | Slow |
| Voyager | Long-term learning | High | Improves | Fast (with skills) |
| Collaborative | Multi-domain tasks | High | Good | Parallel |

Choose the pattern that best matches your task requirements, considering the trade-offs between quality, speed, and implementation complexity.
