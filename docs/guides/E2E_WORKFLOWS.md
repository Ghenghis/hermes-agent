# End-to-End Workflows

This guide provides complete workflow implementations for common agent tasks, showing how to combine patterns, tools, and memory systems.

## Table of Contents

1. [Research Task Workflow](#research-task-workflow)
2. [Code Generation Workflow](#code-generation-workflow)
3. [Debugging Workflow](#debugging-workflow)
4. [Data Analysis Workflow](#data-analysis-workflow)

---

## Research Task Workflow

The research workflow uses a hierarchical pattern with specialized agents for web search, content synthesis, and fact-checking.

### Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    RESEARCH TASK WORKFLOW                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│    ┌────────────────────────────────────────────────────────────┐  │
│    │                    ORCHESTRATOR                             │  │
│    │   (Task Manager - Coordinates research process)            │  │
│    └──────────────────────────┬─────────────────────────────────┘  │
│                               │                                      │
│    ┌──────────────────────────┼─────────────────────────────────┐  │
│    │                          ▼                                  │  │
│    │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │  │
│    │   │  Researcher │  │  Synthesizer │  │  Fact Checker│     │  │
│    │   │   Agent     │  │    Agent     │  │   Agent     │     │  │
│    │   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘     │  │
│    │          │                 │                 │              │  │
│    │          ▼                 │                 │              │  │
│    │   ┌─────────────┐          │                 │              │  │
│    │   │  Web Search │          │                 │              │  │
│    │   │    Tool     │          │                 │              │  │
│    │   └─────────────┘          │                 │              │  │
│    │          │                 │                 │              │  │
│    │          ▼                 ▼                 ▼              │  │
│    │   ┌─────────────────────────────────────────────────────┐  │  │
│    │   │                    MEMORY SYSTEM                     │  │  │
│    │   │  Working: Search results  │  Episodic: Past research  │  │  │
│    │   │  Semantic: Domain knowledge                          │  │  │
│    │   └─────────────────────────────────────────────────────┘  │  │
│    └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
# Research workflow implementation
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional
from datetime import datetime
import logging

logger = logging.getLogger(__name__)


@dataclass
class ResearchResult:
    """Result of a research task."""
    topic: str
    summary: str
    sources: List[Dict[str, str]]
    key_findings: List[str]
    confidence: float
    research_time: float


class ResearchAgent:
    """
    Research agent that gathers and synthesizes information.
    
    Uses a hierarchical approach with specialized sub-agents for:
    - Information gathering (web search)
    - Content synthesis
    - Fact verification
    """
    
    def __init__(self, config: Optional[Dict[str, Any]] = None):
        self.config = config or {}
        self.tools = self._initialize_tools()
        self.memory = self._initialize_memory()
    
    def _initialize_tools(self) -> Dict[str, callable]:
        """Initialize available tools."""
        return {
            "web_search": self._web_search,
            "read_file": self._read_file,
            "save_to_memory": self._save_to_memory,
        }
    
    def _initialize_memory(self) -> Dict[str, Any]:
        """Initialize memory store."""
        return {
            "working": [],
            "episodic": [],
            "semantic": {}
        }
    
    async def _web_search(
        self,
        query: str,
        num_results: int = 10
    ) -> List[Dict[str, str]]:
        """Search the web for information."""
        await asyncio.sleep(0.1)
        
        return [
            {
                "title": f"Result for '{query}' - Source {i}",
                "url": f"https://example.com/result{i}",
                "snippet": f"This is a sample search result snippet for '{query}' containing relevant information.",
                "relevance_score": 0.9 - (i * 0.1)
            }
            for i in range(num_results)
        ]
    
    async def _read_file(self, filepath: str) -> str:
        """Read content from a file."""
        return f"Content from {filepath}"
    
    async def _save_to_memory(self, key: str, value: Any):
        """Save information to memory."""
        self.memory["working"].append({
            "key": key,
            "value": value,
            "timestamp": datetime.now().isoformat()
        })
    
    async def research(
        self,
        topic: str,
        depth: str = "medium"
    ) -> ResearchResult:
        """
        Conduct comprehensive research on a topic.
        
        Args:
            topic: The research topic
            depth: Research depth ('quick', 'medium', 'deep')
            
        Returns:
            ResearchResult with findings
        """
        logger.info(f"Starting research on: {topic}")
        start_time = datetime.now()
        
        num_results = {"quick": 5, "medium": 10, "deep": 20}.get(depth, 10)
        
        search_results = await self.tools["web_search"](
            query=topic,
            num_results=num_results
        )
        
        await self.tools["save_to_memory"]("search_results", search_results)
        
        sources = [
            {"title": r["title"], "url": r["url"]}
            for r in search_results
        ]
        
        key_findings = await self._extract_key_findings(search_results, topic)
        
        summary = await self._synthesize_findings(topic, key_findings)
        
        verified_findings = await self._verify_findings(key_findings)
        
        confidence = self._calculate_confidence(verified_findings, search_results)
        
        research_time = (datetime.now() - start_time).total_seconds()
        
        result = ResearchResult(
            topic=topic,
            summary=summary,
            sources=sources,
            key_findings=verified_findings,
            confidence=confidence,
            research_time=research_time
        )
        
        self._save_episode(topic, result)
        
        return result
    
    async def _extract_key_findings(
        self,
        search_results: List[Dict[str, str]],
        topic: str
    ) -> List[str]:
        """Extract key findings from search results."""
        findings = []
        
        for i, result in enumerate(search_results[:5]):
            findings.append(
                f"Finding {i+1}: {result['snippet'][:100]}... "
                f"(Source: {result['title']})"
            )
        
        return findings
    
    async def _synthesize_findings(
        self,
        topic: str,
        findings: List[str]
    ) -> str:
        """Synthesize findings into a coherent summary."""
        summary = f"Research Summary for '{topic}':\n\n"
        
        for i, finding in enumerate(findings, 1):
            summary += f"{i}. {finding}\n"
        
        summary += f"\nConclusion: Based on {len(findings)} key findings, "
        summary += f"the research on '{topic}' reveals important insights "
        summary += f"that can guide further investigation."
        
        return summary
    
    async def _verify_findings(self, findings: List[str]) -> List[str]:
        """Verify findings for accuracy."""
        verified = []
        for finding in findings:
            if len(finding) > 20:
                verified.append(finding)
        return verified
    
    def _calculate_confidence(
        self,
        verified_findings: List[str],
        search_results: List[Dict]
    ) -> float:
        """Calculate confidence score for the research."""
        if not search_results:
            return 0.0
        
        source_quality = sum(
            r.get('relevance_score', 0.5) 
            for r in search_results
        ) / len(search_results)
        
        verification_ratio = len(verified_findings) / max(len(search_results), 1)
        
        confidence = (source_quality * 0.6) + (verification_ratio * 0.4)
        
        return min(1.0, max(0.0, confidence))
    
    def _save_episode(self, topic: str, result: ResearchResult):
        """Save research episode to episodic memory."""
        self.memory["episodic"].append({
            "topic": topic,
            "timestamp": datetime.now().isoformat(),
            "confidence": result.confidence,
            "num_findings": len(result.key_findings),
            "research_time": result.research_time
        })


async def example_research_workflow():
    """Example of the research task workflow."""
    
    agent = ResearchAgent()
    
    result = await agent.research(
        topic="Latest developments in renewable energy storage",
        depth="medium"
    )
    
    print(f"Topic: {result.topic}")
    print(f"Confidence: {result.confidence:.2f}")
    print(f"Research time: {result.research_time:.2f}s")
    print(f"\nSummary:\n{result.summary}")
    print(f"\nSources: {len(result.sources)}")
    print(f"Key findings: {len(result.key_findings)}")
```

---

## Code Generation Workflow

The code generation workflow uses a collaborative pattern with agents for specification, implementation, and code review.

### Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                  CODE GENERATION WORKFLOW                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐      │
│  │   User   │───▶│ Spec     │───▶│  Code    │───▶│  Review  │      │
│  │  Request │    │ Generator│    │ Generator│    │  Agent   │      │
│  └──────────┘    └──────────┘    └──────────┘    └────┬─────┘      │
│                                                        │            │
│                                                        ▼            │
│                                                  ┌──────────┐       │
│                                                  │  Tests   │       │
│                                                  │ Generator│       │
│                                                  └────┬─────┘       │
│                                                       │            │
│                                                       ▼            │
│                                                  ┌──────────┐       │
│                                                  │ Iteration│◀──────┘
│                                                  │  Loop   │
│                                                  └────┬─────┘       │
│                                                       │            │
│                                                       ▼            │
│                                                ┌──────────┐       │
│                                                │  Final   │       │
│                                                │   Code   │       │
│                                                └──────────┘       │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
# Code generation workflow implementation
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Tuple
import logging

logger = logging.getLogger(__name__)


@dataclass
class CodeSpec:
    """Specification for code to be generated."""
    name: str
    description: str
    language: str
    requirements: List[str]
    inputs: List[str]
    outputs: List[str]


@dataclass
class CodeResult:
    """Result of code generation."""
    spec: CodeSpec
    code: str
    tests: str
    documentation: str
    iterations: int
    errors: List[str]


class SpecGeneratorAgent:
    """Agent that generates specifications from user requirements."""
    
    async def generate_spec(
        self,
        requirement: str,
        context: Optional[Dict[str, Any]] = None
    ) -> CodeSpec:
        """
        Generate a specification from user requirements.
        
        Args:
            requirement: User's requirement description
            context: Optional context information
            
        Returns:
            CodeSpec with detailed specification
        """
        await asyncio.sleep(0.1)
        
        spec = CodeSpec(
            name="GeneratedFunction",
            description=requirement,
            language="python",
            requirements=[
                "Must handle edge cases",
                "Must be well-documented",
                "Must include type hints"
            ],
            inputs=["input: str"],
            outputs=["output: str"]
        )
        
        return spec


class CodeGeneratorAgent:
    """Agent that generates code from specifications."""
    
    async def generate_code(self, spec: CodeSpec) -> str:
        """
        Generate code based on specification.
        
        Args:
            spec: The code specification
            
        Returns:
            Generated source code
        """
        await asyncio.sleep(0.1)
        
        code = f'''"""
{spec.description}
Generated by Hermes Agent Framework
"""

from typing import {", ".join(t.split(":")[1].strip() for t in spec.outputs) if spec.outputs else "Any"}


def {spec.name.lower()}({", ".join(spec.inputs)}) -> {spec.outputs[0].split(":")[1].strip() if spec.outputs else "Any"}:
    """
    {spec.description}
    
    Args:
        {", ".join(f"{i.split(':')[0].strip()}: {i.split(':')[1].strip()}" for i in spec.inputs) if spec.inputs else "No parameters"}
    
    Returns:
        {spec.outputs[0].split(":")[1].strip() if spec.outputs else "Any"}: {spec.description}
    """
    result = None  # TODO: Implement logic
    
    return result
'''
        return code
    
    async def generate_tests(self, spec: CodeSpec, code: str) -> str:
        """Generate unit tests for the code."""
        await asyncio.sleep(0.1)
        
        tests = f'''"""
Unit tests for {spec.name}
"""

import pytest
from {spec.name.lower()} import {spec.name}


def test_{spec.name.lower()}_basic():
    """Test basic functionality."""
    result = {spec.name}(test_input)
    assert result is not None


def test_{spec.name.lower()}_edge_cases():
    """Test edge cases."""
    # TODO: Add edge case tests
    pass


if __name__ == "__main__":
    pytest.main([__file__])
'''
        return tests


class CodeReviewAgent:
    """Agent that reviews code for issues."""
    
    async def review_code(
        self,
        code: str,
        spec: CodeSpec
    ) -> Tuple[List[str], List[str]]:
        """
        Review code for issues.
        
        Returns:
            Tuple of (errors, suggestions)
        """
        await asyncio.sleep(0.1)
        
        errors = []
        suggestions = []
        
        if "TODO" in code:
            errors.append("Code contains unimplemented TODO items")
        
        if "pass" in code and code.count("pass") > 2:
            suggestions.append("Consider implementing the placeholder logic")
        
        if "Any" in code:
            suggestions.append("Consider adding more specific type hints")
        
        return errors, suggestions


@dataclass
class CodeGenerationWorkflow:
    """
    Complete code generation workflow.
    
    Coordinates spec generation, code generation, review, and testing.
    """
    
    spec_generator: SpecGeneratorAgent = field(default_factory=SpecGeneratorAgent)
    code_generator: CodeGeneratorAgent = field(default_factory=CodeGeneratorAgent)
    review_agent: CodeReviewAgent = field(default_factory=CodeReviewAgent)
    
    max_iterations: int = 3
    
    async def generate(
        self,
        requirement: str
    ) -> CodeResult:
        """
        Execute the code generation workflow.
        
        Args:
            requirement: User's code requirement
            
        Returns:
            CodeResult with generated code and tests
        """
        spec = await self.spec_generator.generate_spec(requirement)
        
        code = await self.code_generator.generate_code(spec)
        tests = await self.code_generator.generate_tests(spec, code)
        
        iterations = 0
        all_errors = []
        
        while iterations < self.max_iterations:
            errors, suggestions = await self.review_agent.review_code(code, spec)
            
            if not errors:
                break
            
            all_errors.extend(errors)
            
            for suggestion in suggestions:
                code = self._apply_suggestion(code, suggestion)
            
            iterations += 1
        
        documentation = self._generate_documentation(spec)
        
        return CodeResult(
            spec=spec,
            code=code,
            tests=tests,
            documentation=documentation,
            iterations=iterations,
            errors=all_errors
        )
    
    def _apply_suggestion(self, code: str, suggestion: str) -> str:
        """Apply a review suggestion to code."""
        return code
    
    def _generate_documentation(self, spec: CodeSpec) -> str:
        """Generate documentation for the code."""
        return f'''# {spec.name}

## Description
{spec.description}

## Requirements
{chr(10).join(f"- {req}" for req in spec.requirements)}

## Usage
```python
from {spec.name.lower()} import {spec.name}

result = {spec.name}({", ".join(i.split(":")[0].strip() for i in spec.inputs)})
```
'''


async def example_codegen_workflow():
    """Example of code generation workflow."""
    
    workflow = CodeGenerationWorkflow()
    
    result = await workflow.generate(
        requirement="Create a function to calculate fibonacci numbers"
    )
    
    print(f"Generated: {result.spec.name}")
    print(f"Iterations: {result.iterations}")
    print(f"Errors: {len(result.errors)}")
    print(f"\nCode:\n{result.code}")
```

---

## Debugging Workflow

The debugging workflow uses a combination of ReAct and collaborative patterns to identify, analyze, and fix bugs.

### Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                     DEBUGGING WORKFLOW                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│    ┌──────────┐                                                     │
│    │  Bug     │                                                     │
│    │ Report   │                                                     │
│    └────┬─────┘                                                     │
│         │                                                           │
│         ▼                                                           │
│    ┌──────────┐     ┌──────────┐     ┌──────────┐                  │
│    │ Analyzer │────▶│ Root     │────▶│ Fixer    │                  │
│    │  Agent   │     │ Cause    │     │  Agent   │                  │
│    └────┬─────┘     │ Agent    │     └────┬─────┘                  │
│         │           └──────────┘          │                         │
│         │                                 │                         │
│         ▼                                 ▼                         │
│    ┌──────────┐                    ┌──────────┐                    │
│    │ Test     │◀───────────────────│ Verifier │                    │
│    │ Runner   │                    │  Agent   │                    │
│    └────┬─────┘                    └──────────┘                    │
│         │                                                         │
│         ▼                                                         │
│    ┌──────────┐                                                    │
│    │  Report  │                                                    │
│    └──────────┘                                                    │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
# Debugging workflow implementation
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Tuple
import logging

logger = logging.getLogger(__name__)


@dataclass
class BugReport:
    """A bug report with details."""
    id: str
    title: str
    description: str
    reproduction_steps: List[str]
    expected_behavior: str
    actual_behavior: str
    severity: str = "medium"


@dataclass
class DebugResult:
    """Result of debugging process."""
    bug: BugReport
    root_cause: Optional[str]
    fix_applied: bool
    fix_description: str
    tests_added: List[str]
    verification_passed: bool


class BugAnalyzerAgent:
    """Agent that analyzes bug reports."""
    
    async def analyze(self, bug: BugReport) -> Dict[str, Any]:
        """
        Analyze a bug report to understand the issue.
        
        Args:
            bug: The bug report
            
        Returns:
            Analysis results
        """
        logger.info(f"Analyzing bug: {bug.title}")
        
        await asyncio.sleep(0.1)
        
        analysis = {
            "likely_causes": [
                "Null pointer exception in data processing",
                "Race condition in async code",
                "Incorrect boundary condition"
            ],
            "affected_components": ["data_processor.py", "api_handler.py"],
            "priority": bug.severity,
            "suggested_tools": ["debugger", "profiler"]
        }
        
        return analysis


class RootCauseAgent:
    """Agent that identifies root causes."""
    
    async def find_root_cause(
        self,
        bug: BugReport,
        analysis: Dict[str, Any]
    ) -> Optional[str]:
        """
        Find the root cause of the bug.
        
        Args:
            bug: The bug report
            analysis: Previous analysis
            
        Returns:
            Root cause description or None
        """
        await asyncio.sleep(0.1)
        
        return (
            f"Root cause identified: The issue is in the data processing "
            f"pipeline where input validation is missing, causing null "
            f"values to propagate through the system."
        )


class FixerAgent:
    """Agent that proposes and applies fixes."""
    
    async def propose_fix(
        self,
        bug: BugReport,
        root_cause: str
    ) -> str:
        """
        Propose a fix for the bug.
        
        Args:
            bug: The bug report
            root_cause: Identified root cause
            
        Returns:
            Fix description
        """
        await asyncio.sleep(0.1)
        
        fix = '''Proposed fix:
        
1. Add input validation at the entry point:
```python
def process_data(input_data):
    if input_data is None:
        raise ValueError("Input data cannot be None")
    if not isinstance(input_data, dict):
        raise TypeError("Input must be a dictionary")
    
    # Existing processing logic
    return transform(input_data)
```

2. Add null checks throughout the pipeline:
```python
def transform(data):
    if data is None:
        return {}
    return {k: v for k, v in data.items() if v is not None}
```
'''
        return fix
    
    async def apply_fix(self, fix: str, file_path: str) -> bool:
        """Apply the fix to the codebase."""
        logger.info(f"Applying fix to {file_path}")
        await asyncio.sleep(0.1)
        return True


class VerifierAgent:
    """Agent that verifies fixes."""
    
    async def verify_fix(
        self,
        bug: BugReport,
        fix: str
    ) -> Tuple[bool, List[str]]:
        """
        Verify that the fix resolves the bug.
        
        Args:
            bug: The original bug
            fix: The applied fix
            
        Returns:
            Tuple of (passed, messages)
        """
        await asyncio.sleep(0.1)
        
        messages = [
            "Test case 1 (basic input): PASSED",
            "Test case 2 (null input): PASSED",
            "Test case 3 (edge cases): PASSED",
            "Regression tests: PASSED"
        ]
        
        return True, messages


@dataclass
class DebuggingWorkflow:
    """
    Complete debugging workflow.
    
    Orchestrates bug analysis, root cause identification,
    fix application, and verification.
    """
    
    max_iterations: int = 3
    
    async def debug(
        self,
        bug: BugReport
    ) -> DebugResult:
        """
        Execute the debugging workflow.
        
        Args:
            bug: The bug report to debug
            
        Returns:
            DebugResult with fix details
        """
        analyzer = BugAnalyzerAgent()
        root_cause_agent = RootCauseAgent()
        fixer = FixerAgent()
        verifier = VerifierAgent()
        
        logger.info(f"Starting debugging workflow for: {bug.title}")
        
        analysis = await analyzer.analyze(bug)
        logger.info(f"Analysis complete: {len(analysis['likely_causes'])} causes identified")
        
        root_cause = await root_cause_agent.find_root_cause(bug, analysis)
        logger.info(f"Root cause: {root_cause}")
        
        fix = await fixer.propose_fix(bug, root_cause)
        fix_applied = await fixer.apply_fix(fix, "src/processor.py")
        
        verification_passed, messages = await verifier.verify_fix(bug, fix)
        
        return DebugResult(
            bug=bug,
            root_cause=root_cause,
            fix_applied=fix_applied,
            fix_description=fix,
            tests_added=["test_null_input", "test_empty_dict", "test_edge_case"],
            verification_passed=verification_passed
        )


async def example_debugging_workflow():
    """Example of debugging workflow."""
    
    bug = BugReport(
        id="BUG-001",
        title="Application crashes on empty input",
        description="When passing empty data to the processor, the application crashes with a null pointer exception.",
        reproduction_steps=[
            "1. Launch application",
            "2. Pass empty data {}",
            "3. Application crashes"
        ],
        expected_behavior="Application should handle empty input gracefully",
        actual_behavior="Application crashes with NullPointerException",
        severity="high"
    )
    
    workflow = DebuggingWorkflow()
    result = await workflow.debug(bug)
    
    print(f"Root cause: {result.root_cause}")
    print(f"Fix applied: {result.fix_applied}")
    print(f"Verified: {result.verification_passed}")
```

---

## Data Analysis Workflow

The data analysis workflow uses a pipeline pattern with specialized agents for data loading, cleaning, analysis, and visualization.

### Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                   DATA ANALYSIS WORKFLOW                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐      │
│  │   Data   │───▶│  Data    │───▶│Analysis  │───▶│ Visualize│      │
│  │  Loader  │    │  Cleaner │    │  Agent   │    │  Agent   │      │
│  └──────────┘    └──────────┘    └──────────┘    └────┬─────┘      │
│                                                       │            │
│                                                       ▼            │
│                                                ┌──────────┐       │
│                                                │  Report  │       │
│                                                │Generator │       │
│                                                └──────────┘       │
└─────────────────────────────────────────────────────────────────────┘
```

### Implementation

```python
# Data analysis workflow implementation
import asyncio
from dataclasses import dataclass, field
from typing import List, Dict, Any, Optional, Callable
from datetime import datetime
import logging

logger = logging.getLogger(__name__)


@dataclass
class Dataset:
    """A dataset for analysis."""
    name: str
    data: List[Dict[str, Any]]
    schema: Dict[str, str]
    source: str


@dataclass
class AnalysisResult:
    """Result of data analysis."""
    dataset: str
    summary_statistics: Dict[str, Any]
    patterns_found: List[str]
    anomalies: List[str]
    visualizations: List[str]
    insights: List[str]


class DataLoaderAgent:
    """Agent that loads data from various sources."""
    
    async def load_data(
        self,
        source: str,
        source_type: str = "csv"
    ) -> Dataset:
        """
        Load data from a source.
        
        Args:
            source: Path or URL to data
            source_type: Type of data source
            
        Returns:
            Loaded Dataset
        """
        logger.info(f"Loading data from: {source}")
        
        await asyncio.sleep(0.1)
        
        data = [
            {"id": 1, "value": 100, "category": "A"},
            {"id": 2, "value": 150, "category": "B"},
            {"id": 3, "value": 120, "category": "A"},
            {"id": 4, "value": 200, "category": "C"},
            {"id": 5, "value": 80, "category": "B"},
        ]
        
        return Dataset(
            name=source.split("/")[-1] if "/" in source else source,
            data=data,
            schema={"id": "int", "value": "float", "category": "str"},
            source=source
        )


class DataCleanerAgent:
    """Agent that cleans and preprocesses data."""
    
    async def clean_data(
        self,
        dataset: Dataset
    ) -> Dataset:
        """
        Clean the dataset.
        
        Args:
            dataset: Raw dataset
            
        Returns:
            Cleaned dataset
        """
        logger.info(f"Cleaning dataset: {dataset.name}")
        
        cleaned_data = [
            row for row in dataset.data
            if row.get("value") is not None and row.get("value", 0) > 0
        ]
        
        return Dataset(
            name=dataset.name,
            data=cleaned_data,
            schema=dataset.schema,
            source=dataset.source
        )
    
    async def preprocess(
        self,
        dataset: Dataset,
        transformations: List[str]
    ) -> Dataset:
        """Apply preprocessing transformations."""
        data = dataset.data
        
        if "normalize" in transformations:
            values = [row["value"] for row in data]
            min_val, max_val = min(values), max(values)
            for row in data:
                row["value_normalized"] = (row["value"] - min_val) / (max_val - min_val)
        
        if "encode_categorical" in transformations:
            categories = list(set(row["category"] for row in data))
            for row in data:
                row["category_encoded"] = categories.index(row["category"])
        
        return dataset


class AnalysisAgent:
    """Agent that performs data analysis."""
    
    async def analyze(self, dataset: Dataset) -> Dict[str, Any]:
        """
        Analyze the dataset.
        
        Args:
            dataset: Dataset to analyze
            
        Returns:
            Analysis results
        """
        logger.info(f"Analyzing dataset: {dataset.name}")
        
        values = [row["value"] for row in dataset.data]
        
        analysis = {
            "row_count": len(dataset.data),
            "column_count": len(dataset.schema),
            "value_stats": {
                "mean": sum(values) / len(values) if values else 0,
                "min": min(values) if values else 0,
                "max": max(values) if values else 0,
                "sum": sum(values)
            },
            "categories": list(set(row["category"] for row in dataset.data))
        }
        
        return analysis
    
    async def find_patterns(self, dataset: Dataset) -> List[str]:
        """Find patterns in the data."""
        patterns = []
        
        categories = {}
        for row in dataset.data:
            cat = row.get("category", "unknown")
            categories[cat] = categories.get(cat, 0) + 1
        
        patterns.append(f"Category distribution: {categories}")
        
        return patterns
    
    async def detect_anomalies(
        self,
        dataset: Dataset
    ) -> List[str]:
        """Detect anomalies in the data."""
        values = [row["value"] for row in dataset.data]
        mean = sum(values) / len(values) if values else 0
        
        anomalies = []
        for row in dataset.data:
            if abs(row["value"] - mean) > mean * 0.5:
                anomalies.append(f"Potential anomaly in row {row['id']}: {row['value']}")
        
        return anomalies


class VisualizerAgent:
    """Agent that generates visualizations."""
    
    async def create_visualizations(
        self,
        analysis: Dict[str, Any],
        patterns: List[str]
    ) -> List[str]:
        """Create visualization specifications."""
        visualizations = [
            {
                "type": "bar_chart",
                "title": "Value by Category",
                "data_key": "categories"
            },
            {
                "type": "histogram",
                "title": "Value Distribution",
                "data_key": "value_stats"
            },
            {
                "type": "scatter_plot",
                "title": "ID vs Value",
                "x": "id",
                "y": "value"
            }
        ]
        
        return visualizations


class ReportGeneratorAgent:
    """Agent that generates analysis reports."""
    
    async def generate_report(
        self,
        analysis_result: AnalysisResult
    ) -> str:
        """Generate a comprehensive report."""
        report = f"""# Data Analysis Report
Generated: {datetime.now().isoformat()}

## Dataset: {analysis_result.dataset}

## Summary Statistics
- Total Rows: {analysis_result.summary_statistics.get('row_count', 'N/A')}
- Total Columns: {analysis_result.summary_statistics.get('column_count', 'N/A')}

## Key Insights

"""
        
        for i, insight in enumerate(analysis_result.insights, 1):
            report += f"{i}. {insight}\n"
        
        report += """

## Patterns Found

"""
        
        for pattern in analysis_result.patterns_found:
            report += f"- {pattern}\n"
        
        return report


@dataclass
class DataAnalysisWorkflow:
    """
    Complete data analysis workflow.
    
    Orchestrates data loading, cleaning, analysis,
    visualization, and reporting.
    """
    
    async def analyze(
        self,
        data_source: str,
        transformations: Optional[List[str]] = None
    ) -> AnalysisResult:
        """
        Execute the data analysis workflow.
        
        Args:
            data_source: Path or URL to data
            transformations: List of preprocessing transformations
            
        Returns:
            AnalysisResult with findings
        """
        transformations = transformations or ["normalize", "encode_categorical"]
        
        loader = DataLoaderAgent()
        cleaner = DataCleanerAgent()
        analyzer = AnalysisAgent()
        visualizer = VisualizerAgent()
        reporter = ReportGeneratorAgent()
        
        dataset = await loader.load_data(data_source)
        logger.info(f"Loaded {len(dataset.data)} rows")
        
        cleaned = await cleaner.clean_data(dataset)
        preprocessed = await cleaner.preprocess(cleaned, transformations)
        logger.info(f"Cleaned and preprocessed data")
        
        analysis = await analyzer.analyze(preprocessed)
        patterns = await analyzer.find_patterns(preprocessed)
        anomalies = await analyzer.detect_anomalies(preprocessed)
        
        visualizations = await visualizer.create_visualizations(analysis, patterns)
        
        insights = [
            f"Found {len(patterns)} patterns in the data",
            f"Identified {len(anomalies)} potential anomalies",
            f"Value range: {analysis['value_stats']['min']:.2f} to {analysis['value_stats']['max']:.2f}"
        ]
        
        result = AnalysisResult(
            dataset=dataset.name,
            summary_statistics=analysis,
            patterns_found=patterns,
            anomalies=anomalies,
            visualizations=visualizations,
            insights=insights
        )
        
        report = await reporter.generate_report(result)
        logger.info(f"Generated report:\n{report[:200]}...")
        
        return result


async def example_data_analysis_workflow():
    """Example of data analysis workflow."""
    
    workflow = DataAnalysisWorkflow()
    
    result = await workflow.analyze(
        data_source="/data/sales_2024.csv",
        transformations=["normalize", "encode_categorical"]
    )
    
    print(f"Dataset: {result.dataset}")
    print(f"Insights: {result.insights}")
    print(f"Patterns: {len(result.patterns_found)}")
    print(f"Anomalies: {len(result.anomalies)}")
```

---

## Summary

These end-to-end workflows demonstrate how to combine agent patterns, tools, and memory systems into complete solutions:

| Workflow | Primary Pattern | Agents | Key Features |
|----------|-----------------|--------|--------------|
| Research | Hierarchical | Researcher, Synthesizer, Fact Checker | Multi-source gathering, verification |
| Code Gen | Collaborative | Spec, Code, Review, Test | Iteration loop, specification-driven |
| Debugging | ReAct + Collaborative | Analyzer, Root Cause, Fixer, Verifier | Systematic diagnosis, fix verification |
| Data Analysis | Pipeline | Loader, Cleaner, Analyzer, Visualizer | ETL pattern, statistical analysis |

Each workflow can be customized and extended based on specific requirements.
