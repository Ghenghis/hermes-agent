# Multi-Agent Patterns

This guide covers coordination patterns for multi-agent systems, enabling complex collaborative behaviors across multiple agents.

## Table of Contents

1. [Hierarchical Pattern](#hierarchical-pattern)
2. [Collaborative (Peer-to-Peer) Pattern](#collaborative-peer-to-peer-pattern)
3. [Debate/Negotiation Pattern](#debatenegotiation-pattern)
4. [Swarm Intelligence Pattern](#swarm-intelligence-pattern)

---

## Hierarchical Pattern

### Concept

In the hierarchical pattern, a manager agent coordinates subordinate worker agents. The manager decomposes tasks, assigns them to workers, and synthesizes results. Workers execute specialized subtasks and report back to the manager.

### When to Use

- Tasks that can be cleanly decomposed into independent subtasks
- Scenarios requiring different skill levels or agent specialization
- Situations where centralized control is beneficial
- Large-scale tasks that benefit from parallel execution

### Pros

- **Clear authority**: Well-defined chain of command
- **Scalable**: Add more workers for parallel processing
- **Manageable**: Easier to understand and debug
- **Specialized**: Workers can focus on specific domains

### Cons

- **Bottleneck risk**: Manager can become a bottleneck
- **Single point of failure**: Manager failure affects entire system
- **Communication overhead**: Multiple message hops

### Code Example

```python
# Hierarchical pattern implementation
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional
from enum import Enum
import logging

logger = logging.getLogger(__name__)


class WorkerStatus(Enum):
    IDLE = "idle"
    WORKING = "working"
    COMPLETED = "completed"
    FAILED = "failed"


@dataclass
class TaskAssignment:
    """A task assigned to a worker."""
    id: str
    description: str
    worker_id: str
    status: WorkerStatus = WorkerStatus.IDLE
    result: Any = None
    error: Optional[str] = None


@dataclass
class ManagerAgent:
    """
    Manager agent that coordinates worker agents.
    
    Responsibilities:
    - Decompose high-level tasks into subtasks
    - Assign subtasks to appropriate workers
    - Monitor progress and handle failures
    - Synthesize final results
    """
    
    name: str = "Manager"
    max_concurrent_workers: int = 5
    
    _workers: Dict[str, Any] = field(default_factory=dict)
    _assignments: Dict[str, TaskAssignment] = field(default_factory=dict)
    
    def register_worker(self, worker_id: str, worker: Any):
        """Register a worker agent."""
        self._workers[worker_id] = worker
        logger.info(f"Registered worker: {worker_id}")
    
    async def decompose_task(self, task: str) -> List[Dict[str, Any]]:
        """
        Decompose a high-level task into subtasks.
        
        Returns:
            List of subtask definitions
        """
        subtasks = [
            {"id": f"subtask_{i}", "description": f"Subtask {i}: {task}"}
            for i in range(3)
        ]
        return subtasks
    
    async def assign_task(self, subtask: Dict[str, Any], worker_id: str) -> TaskAssignment:
        """Assign a subtask to a worker."""
        assignment = TaskAssignment(
            id=subtask["id"],
            description=subtask["description"],
            worker_id=worker_id
        )
        self._assignments[assignment.id] = assignment
        return assignment
    
    async def coordinate(
        self,
        task: str,
        context: Optional[Dict[str, Any]] = None
    ) -> Dict[str, Any]:
        """
        Coordinate the execution of a task across workers.
        
        Args:
            task: The high-level task to coordinate
            context: Optional execution context
            
        Returns:
            Synthesized results from all workers
        """
        logger.info(f"Manager coordinating task: {task}")
        
        subtasks = await self.decompose_task(task)
        
        assignments = []
        for subtask in subtasks:
            worker_id = list(self._workers.keys())[len(assignments) % len(self._workers)]
            assignment = await self.assign_task(subtask, worker_id)
            assignments.append(assignment)
        
        results = await asyncio.gather(
            *[self._execute_assignment(a) for a in assignments],
            return_exceptions=True
        )
        
        successful = [r for r in results if not isinstance(r, Exception)]
        failed = [r for r in results if isinstance(r, Exception)]
        
        return {
            "task": task,
            "total_subtasks": len(subtasks),
            "successful": len(successful),
            "failed": len(failed),
            "results": successful,
            "errors": [str(e) for e in failed]
        }
    
    async def _execute_assignment(self, assignment: TaskAssignment) -> Any:
        """Execute a single task assignment."""
        assignment.status = WorkerStatus.WORKING
        
        try:
            worker = self._workers.get(assignment.worker_id)
            if not worker:
                raise ValueError(f"Unknown worker: {assignment.worker_id}")
            
            result = await worker.execute(assignment.description)
            
            assignment.status = WorkerStatus.COMPLETED
            assignment.result = result
            
            return result
            
        except Exception as e:
            assignment.status = WorkerStatus.FAILED
            assignment.error = str(e)
            raise


@dataclass
class WorkerAgent:
    """Base worker agent that executes assigned subtasks."""
    
    name: str
    specialty: str = ""
    
    async def execute(self, task_description: str) -> Dict[str, Any]:
        """
        Execute a task.
        
        Args:
            task_description: Description of the task to execute
            
        Returns:
            Task result
        """
        logger.info(f"Worker {self.name} executing: {task_description}")
        
        await asyncio.sleep(0.1)
        
        return {
            "worker": self.name,
            "task": task_description,
            "status": "completed",
            "output": f"Result from {self.name}"
        }


async def example_hierarchical():
    """Example of hierarchical multi-agent coordination."""
    
    manager = ManagerAgent(name="TaskManager", max_concurrent_workers=3)
    
    workers = [
        WorkerAgent(name=f"Worker-{i}", specialty=f"domain_{i}")
        for i in range(3)
    ]
    
    for worker in workers:
        manager.register_worker(worker.name, worker)
    
    result = await manager.coordinate("Complex task requiring multiple steps")
    
    print(f"Completed: {result['successful']}/{result['total_subtasks']}")
```

---

## Collaborative (Peer-to-Peer) Pattern

### Concept

In the collaborative pattern, agents work as peers, sharing information directly with each other. There is no central coordinator; agents negotiate and share findings to collectively solve problems.

### When to Use

- Tasks requiring diverse perspectives
- Situations where no single agent has all necessary information
- Scenarios benefiting from collective intelligence
- Tasks with interdependent subtasks

### Pros

- **No bottleneck**: Distributed decision-making
- **Robust**: No single point of failure
- **Flexible**: Dynamic role changes
- **Knowledge sharing**: Agents can share partial results

### Cons

- **Complex coordination**: Requires careful message protocols
- **Consistency challenges**: Ensuring coherent results
- **Communication overhead**: Many messages between agents

### Code Example

```python
# Collaborative peer-to-peer pattern implementation
import asyncio
from dataclasses import dataclass, field
from typing import Dict, List, Any, Optional, Set
from collections import defaultdict
import logging

logger = logging.getLogger(__name__)


@dataclass
class Message:
    """Message between agents."""
    sender: str
    receivers: Set[str]
    content: Any
    msg_type: str


@dataclass
class CollaborativeAgent:
    """
    A peer agent that collaborates with other agents.
    
    Agents share information directly without a central coordinator.
    """
    
    name: str
    knowledge_domains: List[str] = field(default_factory=list)
    
    _peers: Dict[str, 'CollaborativeAgent'] = field(default_factory=dict)
    _message_queue: asyncio.Queue = field(default_factory=asyncio.Queue)
    _shared_knowledge: Dict[str, Any] = field(default_factory=dict)
    _running: bool = field(default=False, init=False)
    
    def register_peer(self, peer: 'CollaborativeAgent'):
        """Register another agent as a peer."""
        self._peers[peer.name] = peer
        logger.info(f"{self.name} registered peer: {peer.name}")
    
    async def send_message(self, receivers: List[str], content: Any, msg_type: str = "info"):
        """Send a message to specified peers."""
        message = Message(
            sender=self.name,
            receivers=set(receivers),
            content=content,
            msg_type=msg_type
        )
        
        for receiver in receivers:
            if receiver in self._peers:
                await self._peers[receiver]._message_queue.put(message)
        
        logger.info(f"{self.name} sent message to {receivers}: {msg_type}")
    
    async def broadcast(self, content: Any, msg_type: str = "info"):
        """Broadcast a message to all peers."""
        receivers = list(self._peers.keys())
        await self.send_message(receivers, content, msg_type)
    
    async def receive_message(self) -> Optional[Message]:
        """Receive a message from the queue."""
        try:
            return await asyncio.wait_for(
                self._message_queue.get(),
                timeout=0.1
            )
        except asyncio.TimeoutError:
            return None
    
    async def contribute_knowledge(self, key: str, value: Any):
        """Contribute knowledge to the shared knowledge base."""
        self._shared_knowledge[key] = value
        logger.info(f"{self.name} contributed knowledge: {key}")
    
    def get_shared_knowledge(self, key: str) -> Optional[Any]:
        """Retrieve knowledge from the shared knowledge base."""
        return self._shared_knowledge.get(key)
    
    async def process_messages(self):
        """Process incoming messages."""
        while self._running:
            message = await self.receive_message()
            if message:
                await self.handle_message(message)
            else:
                await asyncio.sleep(0.01)
    
    async def handle_message(self, message: Message):
        """Handle an incoming message."""
        logger.info(f"{self.name} received from {message.sender}: {message.msg_type}")
        
        if message.msg_type == "knowledge":
            self._shared_knowledge.update(message.content)
        elif message.msg_type == "request":
            await self.handle_request(message)
    
    async def handle_request(self, message: Message):
        """Handle a knowledge request from another agent."""
        pass
    
    async def collaborate(
        self,
        task: str,
        rounds: int = 3
    ) -> Dict[str, Any]:
        """
        Collaborate with peers to solve a task.
        
        Args:
            task: The task to collaborate on
            rounds: Number of collaboration rounds
            
        Returns:
            Collaboratively generated result
        """
        self._running = True
        
        await self.broadcast({
            "task": task,
            "contribution": f"{self.name}'s initial analysis"
        }, "info")
        
        for round_num in range(rounds):
            logger.info(f"{self.name} - Round {round_num + 1}")
            await asyncio.sleep(0.05)
            
            await self.broadcast({
                "round": round_num,
                "data": f"{self.name}'s round {round_num} contribution"
            }, "progress")
        
        self._running = False
        
        return {
            "task": task,
            "collaborators": list(self._peers.keys()),
            "shared_knowledge": dict(self._shared_knowledge)
        }


async def example_collaborative():
    """Example of collaborative peer-to-peer interaction."""
    
    agent_a = CollaborativeAgent(name="Agent-A", knowledge_domains=["analysis"])
    agent_b = CollaborativeAgent(name="Agent-B", knowledge_domains=["implementation"])
    agent_c = CollaborativeAgent(name="Agent-C", knowledge_domains=["testing"])
    
    agent_a.register_peer(agent_b)
    agent_a.register_peer(agent_c)
    agent_b.register_peer(agent_a)
    agent_b.register_peer(agent_c)
    agent_c.register_peer(agent_a)
    agent_c.register_peer(agent_b)
    
    results = await asyncio.gather(
        agent_a.collaborate("Build a feature", rounds=2),
        agent_b.collaborate("Build a feature", rounds=2),
        agent_c.collaborate("Build a feature", rounds=2),
    )
    
    for result in results:
        print(f"{result['collaborators']}")
```

---

## Debate/Negotiation Pattern

### Concept

In the debate pattern, agents take positions on a topic and engage in structured debate. They present arguments, critique others' positions, and may update their views based on the discourse. A judge or consensus mechanism determines the final answer.

### When to Use

- Tasks requiring thorough exploration of multiple viewpoints
- Situations where errors need to be caught through adversarial processes
- Decision-making tasks with trade-offs
- Tasks benefiting from critical evaluation

### Pros

- **Error catching**: Adversarial critique surfaces flaws
- **Comprehensive**: Multiple perspectives explored
- **Quality**: Final answer withstands scrutiny

### Cons

- **Time-intensive**: Multiple rounds of debate
- **Complex**: Requires structured protocols
- **May not converge**: Agents may deadlock

### Code Example

```python
# Debate pattern implementation
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional
from enum import Enum
import logging

logger = logging.getLogger(__name__)


class DebateRound(Enum):
    OPENING = "opening"
    ARGUMENT = "argument"
    REBUTTAL = "rebuttal"
    CLOSING = "closing"


@dataclass
class Argument:
    """An argument made by an agent."""
    agent_id: str
    position: str
    reasoning: str
    evidence: List[str] = field(default_factory=list)
    critiques: List[str] = field(default_factory=list)
    round: DebateRound = DebateRound.ARGUMENT


@dataclass
class DebateAgent:
    """
    An agent that participates in structured debate.
    
    Agents take positions, present arguments, and critique others.
    """
    
    name: str
    position: str = ""
    
    _current_arguments: List[Argument] = field(default_factory=list)
    _opponents: List['DebateAgent'] = field(default_factory=list)
    
    def set_position(self, position: str):
        """Set the agent's position on the debate topic."""
        self.position = position
        logger.info(f"{self.name} adopted position: {position}")
    
    def add_opponent(self, opponent: 'DebateAgent'):
        """Add an opponent to debate against."""
        self._opponents.append(opponent)
    
    async def make_opening(self, topic: str) -> Argument:
        """Present opening argument."""
        argument = Argument(
            agent_id=self.name,
            position=self.position,
            reasoning=f"Opening argument for {topic}: {self.position}",
            round=DebateRound.OPENING
        )
        self._current_arguments.append(argument)
        return argument
    
    async def make_argument(self, topic: str) -> Argument:
        """Present a main argument."""
        argument = Argument(
            agent_id=self.name,
            position=self.position,
            reasoning=f"Main argument: {self.position}",
            round=DebateRound.ARGUMENT
        )
        self._current_arguments.append(argument)
        return argument
    
    async def make_rebuttal(self, opponent_argument: Argument) -> Argument:
        """Critique an opponent's argument."""
        rebuttal = Argument(
            agent_id=self.name,
            position=self.position,
            reasoning=f"Rebuttal to {opponent_argument.agent_id}: Your argument has flaw because...",
            round=DebateRound.REBUTTAL
        )
        rebuttal.critiques.append(opponent_argument.agent_id)
        self._current_arguments.append(rebuttal)
        return rebuttal
    
    async def make_closing(self) -> Argument:
        """Present closing argument."""
        argument = Argument(
            agent_id=self.name,
            position=self.position,
            reasoning="Closing: Based on the debate, my position remains strongest because...",
            round=DebateRound.CLOSING
        )
        self._current_arguments.append(argument)
        return argument
    
    async def evaluate_arguments(
        self,
        arguments: List[Argument]
    ) -> Dict[str, float]:
        """
        Evaluate debate arguments and score positions.
        
        Returns:
            Scores for each position
        """
        scores = {}
        
        for arg in arguments:
            score = 1.0
            if arg.critiques:
                score *= 0.8
            if arg.round == DebateRound.REBUTTAL:
                score *= 1.2
            
            if arg.position not in scores:
                scores[arg.position] = 0
            scores[arg.position] += score
        
        return scores


@dataclass
class DebateJudge:
    """
    A judge that evaluates debate outcomes.
    
    After debate concludes, the judge determines the winning position.
    """
    
    name: str = "Judge"
    
    async def evaluate_debate(
        self,
        topic: str,
        arguments: List[Argument],
        positions: List[str]
    ) -> Dict[str, Any]:
        """
        Evaluate the debate and determine winner.
        
        Args:
            topic: The debate topic
            arguments: All arguments made during debate
            positions: All positions taken
            
        Returns:
            Evaluation result with winner
        """
        position_scores = {}
        
        for position in positions:
            pos_arguments = [a for a in arguments if a.position == position]
            
            score = len(pos_arguments) * 10
            
            for arg in pos_arguments:
                if arg.round == DebateRound.OPENING:
                    score += 5
                elif arg.round == DebateRound.ARGUMENT:
                    score += 10
                elif arg.round == DebateRound.REBUTTAL:
                    score += 15
                elif arg.round == DebateRound.CLOSING:
                    score += 8
                
                score -= len(arg.critiques) * 3
            
            position_scores[position] = score
        
        winning_position = max(position_scores, key=position_scores.get)
        
        return {
            "topic": topic,
            "winning_position": winning_position,
            "scores": position_scores,
            "total_arguments": len(arguments)
        }


async def run_debate(
    topic: str,
    positions: List[str],
    rounds_per_phase: int = 2
) -> Dict[str, Any]:
    """
    Run a structured debate between agents.
    
    Args:
        topic: The debate topic
        positions: Positions each agent will take
        rounds_per_phase: Number of argument rounds per phase
        
    Returns:
        Debate results with winner
    """
    agents = [
        DebateAgent(name=f"Agent-{i}", position=pos)
        for i, pos in enumerate(positions)
    ]
    
    for agent in agents:
        for other in agents:
            if other.name != agent.name:
                agent.add_opponent(other)
    
    judge = DebateJudge()
    all_arguments = []
    
    for agent in agents:
        opening = await agent.make_opening(topic)
        all_arguments.append(opening)
    
    for round_num in range(rounds_per_phase):
        for agent in agents:
            argument = await agent.make_argument(topic)
            all_arguments.append(argument)
            
            for opponent in agent._opponents:
                rebuttal = await opponent.make_rebuttal(argument)
                all_arguments.append(rebuttal)
    
    for agent in agents:
        closing = await agent.make_closing()
        all_arguments.append(closing)
    
    result = await judge.evaluate_debate(topic, all_arguments, positions)
    
    return result


async def example_debate():
    """Example of debate pattern."""
    
    result = await run_debate(
        topic="Should AI systems have ethical constraints?",
        positions=[
            "Yes, AI should have strict ethical constraints",
            "No, AI constraints should be minimal",
            "AI should have contextual ethical constraints"
        ],
        rounds_per_phase=1
    )
    
    print(f"Winner: {result['winning_position']}")
    print(f"Scores: {result['scores']}")
```

---

## Swarm Intelligence Pattern

### Concept

Swarm intelligence models the collective behavior of decentralized, self-organized systems. Agents follow simple local rules and interact with neighbors, leading to emergent global intelligence without any central control.

### When to Use

- Optimization problems (routing, clustering)
- Distributed sensing and monitoring
- Scenarios requiring adaptation to dynamic environments
- Problems where global patterns emerge from local interactions

### Pros

- **Robust**: No single point of failure
- **Adaptive**: Responds to dynamic changes
- **Scalable**: Works with varying numbers of agents
- **Emergent**: Global intelligence from simple rules

### Cons

- **Unpredictable**: Emergent behavior can be unexpected
- **Difficult to debug**: No central logic
- **May be slow to converge**: Many interactions needed

### Code Example

```python
# Swarm intelligence pattern implementation
import asyncio
import math
import random
from dataclasses import dataclass, field
from typing import List, Dict, Any, Tuple, Set
import logging

logger = logging.getLogger(__name__)


@dataclass
class Vector2D:
    """2D vector for position and velocity."""
    x: float
    y: float
    
    def __add__(self, other: 'Vector2D') -> 'Vector2D':
        return Vector2D(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other: 'Vector2D') -> 'Vector2D':
        return Vector2D(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar: float) -> 'Vector2D':
        return Vector2D(self.x * scalar, self.y * scalar)
    
    def magnitude(self) -> float:
        return math.sqrt(self.x ** 2 + self.y ** 2)
    
    def normalize(self) -> 'Vector2D':
        mag = self.magnitude()
        if mag == 0:
            return Vector2D(0, 0)
        return Vector2D(self.x / mag, self.y / mag)
    
    def distance_to(self, other: 'Vector2D') -> float:
        return (self - other).magnitude()


@dataclass
class Pheromone:
    """Pheromone trail for ant colony optimization."""
    position: Vector2D
    intensity: float
    evaporation_rate: float = 0.99


@dataclass
class SwarmAgent:
    """
    An agent in a swarm intelligence system.
    
    Follows simple rules based on local information:
    - Separation: Avoid crowding neighbors
    - Alignment: Steer toward average heading
    - Cohesion: Move toward average position
    - (For ACO) Follow pheromone trails
    """
    
    name: str
    position: Vector2D
    velocity: Vector2D = field(default_factory=lambda: Vector2D(0, 0))
    
    separation_radius: float = 25.0
    alignment_radius: float = 50.0
    cohesion_radius: float = 50.0
    
    max_speed: float = 2.0
    max_force: float = 0.1
    
    _neighbors: Set['SwarmAgent'] = field(default_factory=set)
    
    def find_neighbors(self, all_agents: List['SwarmAgent']):
        """Find all agents within interaction radius."""
        self._neighbors = set()
        for agent in all_agents:
            if agent.name != self.name:
                dist = self.position.distance_to(agent.position)
                if dist < self.cohesion_radius:
                    self._neighbors.add(agent)
    
    def separation_force(self) -> Vector2D:
        """Steer away from nearby agents."""
        steering = Vector2D(0, 0)
        count = 0
        
        for neighbor in self._neighbors:
            dist = self.position.distance_to(neighbor.position)
            if dist < self.separation_radius and dist > 0:
                diff = self.position - neighbor.position
                diff = diff * (1.0 / dist)
                steering = steering + diff
                count += 1
        
        if count > 0:
            steering = steering * (1.0 / count)
            steering = steering.normalize() * self.max_speed
            steering = steering - self.velocity
            steering = Vector2D(
                max(-self.max_force, min(self.max_force, steering.x)),
                max(-self.max_force, min(self.max_force, steering.y))
            )
        
        return steering
    
    def alignment_force(self) -> Vector2D:
        """Steer toward average heading of neighbors."""
        avg_velocity = Vector2D(0, 0)
        count = 0
        
        for neighbor in self._neighbors:
            avg_velocity = avg_velocity + neighbor.velocity
            count += 1
        
        if count > 0:
            avg_velocity = avg_velocity * (1.0 / count)
            avg_velocity = avg_velocity.normalize() * self.max_speed
            steering = avg_velocity - self.velocity
            return Vector2D(
                max(-self.max_force, min(self.max_force, steering.x)),
                max(-self.max_force, min(self.max_force, steering.y))
            )
        
        return Vector2D(0, 0)
    
    def cohesion_force(self) -> Vector2D:
        """Steer toward average position of neighbors."""
        center = Vector2D(0, 0)
        count = 0
        
        for neighbor in self._neighbors:
            center = center + neighbor.position
            count += 1
        
        if count > 0:
            center = center * (1.0 / count)
            return self.seek(center)
        
        return Vector2D(0, 0)
    
    def seek(self, target: Vector2D) -> Vector2D:
        """Steer toward a target position."""
        desired = target - self.position
        desired = desired.normalize() * self.max_speed
        steering = desired - self.velocity
        return Vector2D(
            max(-self.max_force, min(self.max_force, steering.x)),
            max(-self.max_force, min(self.max_force, steering.y))
        )
    
    def update(self):
        """Update agent position and velocity based on forces."""
        sep = self.separation_force() * 1.5
        ali = self.alignment_force() * 1.0
        coh = self.cohesion_force() * 1.0
        
        acceleration = sep + ali + coh
        
        self.velocity = self.velocity + acceleration
        speed = self.velocity.magnitude()
        if speed > self.max_speed:
            self.velocity = self.velocity.normalize() * self.max_speed
        
        self.position = self.position + self.velocity


@dataclass
class AntSwarmAgent(SwarmAgent):
    """Ant agent for colony optimization."""
    
    target_position: Vector2D = field(default_factory=lambda: Vector2D(100, 100))
    pheromones: List[Pheromone] = field(default_factory=list)
    
    def follow_pheromone_trail(self) -> Vector2D:
        """Follow strongest pheromone trail toward target."""
        best_pheromone = None
        best_intensity = 0
        
        for pheromone in self.pheromones:
            dist = self.position.distance_to(pheromone.position)
            if dist < 30:
                intensity = pheromone.intensity / (dist + 1)
                if intensity > best_intensity:
                    best_intensity = intensity
                    best_pheromone = pheromone
        
        if best_pheromone:
            return self.seek(best_pheromone.position)
        
        return Vector2D(0, 0)
    
    def deposit_pheromone(self) -> Pheromone:
        """Deposit pheromone at current position."""
        pheromone = Pheromone(
            position=Vector2D(self.position.x, self.position.y),
            intensity=1.0
        )
        return pheromone
    
    def update(self):
        """Update with pheromone following."""
        self.find_neighbors([])
        
        pheromone_force = self.follow_pheromone_trail()
        target_force = self.seek(self.target_position)
        
        acceleration = pheromone_force * 2.0 + target_force * 1.0
        
        self.velocity = self.velocity + acceleration
        speed = self.velocity.magnitude()
        if speed > self.max_speed:
            self.velocity = self.velocity.normalize() * self.max_speed
        
        self.position = self.position + self.velocity


async def run_swarm_simulation(
    num_agents: int = 50,
    iterations: int = 100
) -> Dict[str, Any]:
    """
    Run a swarm intelligence simulation.
    
    Args:
        num_agents: Number of agents in the swarm
        iterations: Number of simulation steps
        
    Returns:
        Final swarm state
    """
    agents = [
        SwarmAgent(
            name=f"Agent-{i}",
            position=Vector2D(random.uniform(0, 100), random.uniform(0, 100)),
            velocity=Vector2D(random.uniform(-1, 1), random.uniform(-1, 1))
        )
        for i in range(num_agents)
    ]
    
    for iteration in range(iterations):
        for agent in agents:
            agent.find_neighbors(agents)
        
        for agent in agents:
            agent.update()
        
        if iteration % 20 == 0:
            logger.info(f"Iteration {iteration}: avg position = ({sum(a.position.x for a in agents)/len(agents):.2f}, {sum(a.position.y for a in agents)/len(agents):.2f})")
    
    avg_position = Vector2D(
        sum(a.position.x for a in agents) / len(agents),
        sum(a.position.y for a in agents) / len(agents)
    )
    
    return {
        "num_agents": num_agents,
        "iterations": iterations,
        "average_position": avg_position,
        "agent_positions": [(a.name, a.position) for a in agents[:5]]
    }


async def example_swarm():
    """Example of swarm intelligence simulation."""
    
    result = await run_swarm_simulation(num_agents=30, iterations=50)
    
    print(f"Swarm size: {result['num_agents']}")
    print(f"Average position: ({result['average_position'].x:.2f}, {result['average_position'].y:.2f})")
```

---

## Pattern Comparison Summary

| Pattern | Best For | Complexity | Scalability | Coordination |
|---------|----------|------------|-------------|--------------|
| Hierarchical | Decomposable tasks | Medium | High (add workers) | Centralized |
| Collaborative | Diverse expertise | High | Medium | Decentralized |
| Debate | Critical evaluation | High | Low | Structured rounds |
| Swarm | Optimization, distributed | Medium | Very High | Emergent |

Choose the pattern that best fits your multi-agent coordination requirements.
