# Hermes Agent vs GPT Researcher: Comprehensive Comparison

**GPT Researcher**: 26.5k stars | **Hermes Agent**: 89.4k stars

## Executive Summary

GPT Researcher pioneered the multi-agent research workflow pattern with its planner/executor architecture. This analysis details how Hermes can adopt these patterns for deep research capabilities.

---

## 1. GPT Researcher Architecture Deep Dive

### 1.1 Core Multi-Agent Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                   GPT RESEARCHER                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              ORCHESTRATOR (Planner)                   │    │
│  │  - Decomposes research query                          │    │
│  │  - Creates research plan                              │    │
│  │  - Coordinates executor agents                        │    │
│  │  - Synthesizes final report                           │    │
│  └─────────────────────────┬───────────────────────────┘    │
│                            │                                 │
│  ┌─────────────────────────┴───────────────────────────┐    │
│  │                   EXECUTOR AGENTS                     │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌────────┐ │    │
│  │  │ Web     │  │ Doc     │  │ Code    │  │ Data   │ │    │
│  │  │ Search  │  │ Parser  │  │ Search  │  │ Analyze│ │    │
│  │  │ Agent   │  │ Agent   │  │ Agent   │  │ Agent  │ │    │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬───┘ │    │
│  └───────┼────────────┼────────────┼────────────┼─────┘    │
│          │            │            │            │            │
│          └────────────┴────────────┴────────────┘            │
│                         │                                    │
│  ┌──────────────────────┴────────────────────────┐           │
│  │              SHARED CONTEXT / MEMORY           │           │
│  │  - Research findings cache                      │           │
│  │  - Source credibility tracking                  │           │
│  │  - Visit history                                │           │
│  └───────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 GPT Researcher Source Code Patterns

#### Planner Agent

```python
# GPT Researcher Planner Pattern
# Ref: https://github.com/assafelovic/gpt-researcher

from typing import Optional, list
from dataclasses import dataclass
from enum import Enum

class ResearchType(Enum):
    """Types of research strategies"""
    DEEP = "deep"          # Comprehensive, slow
    QUICK = "quick"        # Fast, surface-level
    COMPREHENSIVE = "comprehensive"  # Very detailed

@dataclass
class ResearchPlan:
    """Research plan created by planner"""
    query: str
    research_type: ResearchType
    sub_questions: list[str]
    sources_needed: list[str]
    estimated_duration: int  # minutes
    max_sources: int = 10

@dataclass
class ResearchTask:
    """Individual task in the research plan"""
    id: str
    question: str
    source_type: str  # web, document, code, data
    priority: int
    status: str = "pending"

class PlannerAgent:
    """
    Planner agent that decomposes research queries
    """
    
    def __init__(self, llm):
        self.llm = llm
        
    async def create_research_plan(
        self,
        query: str,
        research_type: ResearchType = ResearchType.DEEP
    ) -> ResearchPlan:
        """Create detailed research plan from query"""
        
        # Analyze query complexity
        complexity = await self._analyze_complexity(query)
        
        # Generate sub-questions
        sub_questions = await self._generate_sub_questions(
            query, complexity
        )
        
        # Determine sources needed
        sources = await self._determine_sources(query, sub_questions)
        
        return ResearchPlan(
            query=query,
            research_type=research_type,
            sub_questions=sub_questions,
            sources_needed=sources,
            estimated_duration=self._estimate_duration(complexity)
        )
    
    async def _analyze_complexity(self, query: str) -> dict:
        """Analyze query complexity to determine depth"""
        prompt = f"""
        Analyze this research query for complexity:
        Query: {query}
        
        Consider:
        - Number of distinct topics
        - Required depth of coverage
        - Need for specialized knowledge
        - Time sensitivity
        
        Return complexity assessment (1-10) and key aspects.
        """
        response = await self.llm.agenerate(prompt)
        return self._parse_complexity(response)
    
    async def _generate_sub_questions(
        self,
        query: str,
        complexity: dict
    ) -> list[str]:
        """Generate focused sub-questions for research"""
        prompt = f"""
        Generate focused research questions for: {query}
        
        Requirements:
        - Each question should be self-contained
        - Questions should cover different aspects
        - Avoid overlapping questions
        
        Generate {5 + complexity.get('score', 5) // 2} questions.
        """
        response = await self.llm.agenerate(prompt)
        return self._parse_questions(response)
```

#### Executor Agent

```python
# GPT Researcher Executor Pattern
# Ref: gpt-researcher/agents/executor.py

class ExecutorAgent:
    """
    Executes individual research tasks
    """
    
    def __init__(self, source_type: str, llm):
        self.source_type = source_type
        self.llm = llm
        self.source_handler = self._get_source_handler(source_type)
        
    async def execute_task(self, task: ResearchTask) -> ResearchResult:
        """Execute a single research task"""
        
        # Gather source information
        sources = await self.source_handler.gather(
            task.question,
            max_results=5
        )
        
        # Extract relevant information
        extracted = await self._extract_information(
            task.question,
            sources
        )
        
        # Generate summary
        summary = await self._summarize(task.question, extracted)
        
        return ResearchResult(
            task_id=task.id,
            summary=summary,
            sources=sources,
            confidence=self._calculate_confidence(sources)
        )
    
    async def _extract_information(
        self,
        question: str,
        sources: list[Source]
    ) -> list[ExtractedInfo]:
        """Extract relevant information from sources"""
        extracted = []
        
        for source in sources:
            # Get source content
            content = await self.source_handler.get_content(source)
            
            # Extract relevant sections
            relevant = await self.llm.agenerate(f"""
                Extract information related to: {question}
                
                Source: {source.url}
                Content: {content[:2000]}...
                
                Return relevant passages with citations.
            """)
            
            extracted.append(ExtractedInfo(
                source=source,
                content=relevant,
                relevance_score=self._score_relevance(question, relevant)
            ))
            
        # Sort by relevance
        return sorted(extracted, key=lambda x: x.relevance_score, reverse=True)
```

#### Report Synthesis

```python
# GPT Researcher Report Synthesis
# Ref: gpt-researcher/master.py

class ReportSynthesizer:
    """
    Synthesizes research findings into final report
    """
    
    def __init__(self, llm):
        self.llm = llm
        
    async def synthesize_report(
        self,
        query: str,
        plan: ResearchPlan,
        results: list[ResearchResult]
    ) -> ResearchReport:
        """Synthesize all research into final report"""
        
        # Organize findings by topic
        organized = self._organize_by_topic(results)
        
        # Identify key themes
        themes = await self._identify_themes(organized)
        
        # Generate outline
        outline = await self._generate_outline(query, themes)
        
        # Write sections
        sections = []
        for section in outline:
            content = await self._write_section(
                section,
                organized,
                themes
            )
            sections.append(Section(
                title=section.title,
                content=content,
                sources=self._get_section_sources(section)
            ))
            
        # Create citations
        citations = self._create_citations(results)
        
        return ResearchReport(
            query=query,
            sections=sections,
            citations=citations,
            executive_summary=await self._generate_executive_summary(sections)
        )
    
    async def _generate_outline(
        self,
        query: str,
        themes: list[str]
    ) -> list[SectionOutline]:
        """Generate report outline based on themes"""
        prompt = f"""
        Create a detailed outline for a research report on: {query}
        
        Key themes identified:
        {chr(10).join(f"- {t}" for t in themes)}
        
        Structure:
        - Executive Summary
        - Introduction
        - [Theme sections]
        - Conclusion
        - References
        
        Return outline with section titles and key points.
        """
        response = await self.llm.agenerate(prompt)
        return self._parse_outline(response)
```

---

## 2. Feature Comparison

| Feature | GPT Researcher | Hermes | Notes |
|---------|---------------|--------|-------|
| **Multi-Agent Research** | ✅ Full | ⚠️ Basic | Hermes needs planner |
| **Parallel Task Execution** | ✅ Yes | ✅ ACP-based | Similar capability |
| **Source Credibility** | ✅ Built-in | ❌ Missing | Major addition needed |
| **Report Synthesis** | ✅ Yes | ❌ Missing | Critical gap |
| **Web Research** | ✅ Full | ⚠️ MCP | Both have capability |
| **Document Analysis** | ✅ PDF/Doc | ⚠️ Basic | Could be enhanced |
| **Citation Tracking** | ✅ Full | ❌ Missing | Needed for research |
| **Research Planning** | ✅ Yes | ❌ Missing | Planner needed |
| **Caching** | ✅ Yes | ⚠️ Basic | Hermes has memory |

---

## 3. What Hermes Has That GPT Researcher Doesn't

### 3.1 Agent Communication Protocol (ACP)

```python
# Hermes ACP for multi-agent coordination
# Ref: hermes-agent/acp_adapter/

class ACPMessage:
    """Rich message passing between agents"""
    id: str
    sender: str
    receiver: Optional[str]
    message_type: MessageType
    content: Any
    attachments: list[Any]
    timestamp: float

class MessageBus:
    """Topic-based message routing"""
    
    def subscribe(self, agent: Agent, topics: list[str]):
        """Subscribe to research topics"""
        for topic in topics:
            if topic not in self.topics:
                self.topics[topic] = []
            self.topics[topic].append(agent)
```

### 3.2 Named Skill System

```yaml
# Hermes skill.yml for research
# Ref: skills/researcher/skill.yml

name: deep_researcher
version: 1.0.0
description: Multi-source research with synthesis
triggers:
  - "research {topic}"
  - "investigate {topic}"
  - "find information about {topic}"
actions:
  - name: plan_research
    tool: planner_agent
    input: "{query}"
  - name: gather_sources
    tool: search
    parameters:
      query: "{sub_question}"
      max_results: 10
  - name: analyze_content
    tool: content_analyzer
    input: "{sources}"
  - name: generate_report
    tool: report_writer
    template: research_report.md
```

### 3.3 Hermes State Management

```python
# Hermes comprehensive state
# Ref: hermes_state.py

class HermesState:
    """Full state tracking for research sessions"""
    
    session_id: str
    conversation_history: list[Message]
    agent_states: dict[str, AgentState]
    research_context: dict[str, Any]
    checkpoints: list[Checkpoint]
    
    def create_checkpoint(self):
        """Checkpoint for recovery"""
        pass
    
    async def restore(self, checkpoint):
        """Restore from checkpoint"""
        pass
```

---

## 4. What GPT Researcher Has That Hermes Needs

### 4.1 Research Planner

```python
# Hermes Research Planner (based on GPT Researcher)

class HermesResearchPlanner:
    """
    Planner that decomposes research queries
    """
    
    def __init__(self, llm):
        self.llm = llm
        
    async def create_plan(
        self,
        query: str,
        research_type: str = "deep"
    ) -> ResearchPlan:
        """Create detailed research plan"""
        
        # Determine complexity
        complexity = await self._assess_complexity(query)
        
        # Generate sub-questions
        sub_questions = await self._generate_sub_questions(
            query,
            num_questions=self._get_num_questions(complexity, research_type)
        )
        
        # Assign to research agents
        tasks = []
        for i, question in enumerate(sub_questions):
            tasks.append(ResearchTask(
                id=f"task_{i}",
                question=question,
                source_types=self._determine_sources(question),
                priority=self._assess_priority(question)
            ))
            
        return ResearchPlan(
            query=query,
            tasks=tasks,
            estimated_time=self._estimate_time(complexity)
        )
    
    async def _assess_complexity(self, query: str) -> dict:
        """Assess query complexity"""
        prompt = f"""
        Analyze this research query:
        "{query}"
        
        Rate complexity (1-10) and identify:
        - Number of distinct topics
        - Required expertise level
        - Time sensitivity
        - Special requirements (data, code, etc.)
        
        Return JSON with scores and tags.
        """
        response = await self.llm.agenerate(prompt)
        return json.loads(response)
    
    async def _generate_sub_questions(
        self,
        query: str,
        num_questions: int
    ) -> list[str]:
        """Generate focused sub-questions"""
        prompt = f"""
        Decompose this research query into {num_questions} focused questions:
        
        Query: {query}
        
        Each question should:
        - Be self-contained and answerable independently
        - Cover a distinct aspect of the topic
        - Be specific enough for targeted research
        
        Return a JSON array of questions.
        """
        response = await self.llm.agenerate(prompt)
        return json.loads(response)
```

### 4.2 Source Credibility Tracking

```python
# GPT Researcher Credibility System

@dataclass
class Source:
    """Research source with credibility score"""
    url: str
    title: str
    domain: str
    credibility_score: float
    content: Optional[str] = None
    
class CredibilityTracker:
    """
    Track and score source credibility
    """
    
    DOMAIN_RATINGS = {
        "arxiv.org": 0.9,
        "github.com": 0.8,
        "wikipedia.org": 0.6,
        "blogspot.com": 0.4,
        "example-spam.com": 0.1
    }
    
    def __init__(self):
        self.visited_sources: dict[str, Source] = {}
        self.domain_cache: dict[str, float] = {}
        
    async def add_source(self, url: str, title: str) -> Source:
        """Add and score a new source"""
        
        # Get domain rating
        domain = self._extract_domain(url)
        base_score = self.DOMAIN_RATINGS.get(domain, 0.5)
        
        # Adjust based on factors
        score = await self._adjust_score(
            url,
            base_score,
            {
                "has_ssl": self._has_ssl(url),
                "is_peer_reviewed": self._is_peer_reviewed(url),
                "authoritative_domain": domain in self.DOMAIN_RATINGS
            }
        )
        
        source = Source(
            url=url,
            title=title,
            domain=domain,
            credibility_score=score
        )
        
        self.visited_sources[url] = source
        return source
    
    async def _adjust_score(
        self,
        url: str,
        base_score: float,
        factors: dict[str, bool]
    ) -> float:
        """Adjust credibility based on factors"""
        score = base_score
        
        if factors["has_ssl"]:
            score *= 1.1
        if factors["is_peer_reviewed"]:
            score *= 1.2
            
        return min(score, 1.0)
```

### 4.3 Report Generator

```python
# GPT Researcher Report Generator

class ReportGenerator:
    """
    Generate structured research reports
    """
    
    def __init__(self, llm):
        self.llm = llm
        self.template = self._load_template()
        
    async def generate(
        self,
        query: str,
        research_results: list[ResearchResult]
    ) -> ResearchReport:
        """Generate final research report"""
        
        # Organize by theme
        themes = await self._extract_themes(research_results)
        
        # Generate sections
        sections = []
        for theme in themes:
            section = await self._write_section(
                theme,
                self._get_relevant_results(theme, research_results)
            )
            sections.append(section)
            
        # Executive summary
        summary = await self._generate_summary(
            query,
            [s.content for s in sections]
        )
        
        # Citations
        citations = self._format_citations(research_results)
        
        return ResearchReport(
            title=self._generate_title(query),
            summary=summary,
            sections=sections,
            citations=citations,
            sources=self._list_sources(research_results)
        )
    
    async def _write_section(
        self,
        theme: str,
        results: list[ResearchResult]
    ) -> ReportSection:
        """Write a single report section"""
        prompt = f"""
        Write a detailed section for a research report.
        
        Theme: {theme}
        
        Research Findings:
        {self._format_findings(results)}
        
        Requirements:
        - Start with a brief introduction to the theme
        - Present key findings with citations
        - Analyze implications
        - Be objective and factual
        - Include relevant data points
        
        Write in professional academic style.
        """
        content = await self.llm.agenerate(prompt)
        
        return ReportSection(
            title=theme,
            content=content,
            citations=self._extract_citations(results)
        )
```

---

## 5. Integrating GPT Researcher Patterns into Hermes

### 5.1 Hermes Deep Research Agent

```python
# Hermes Deep Research Agent
# Ref: src/agents/specialized/research_agent.py

from typing import Optional, list
from dataclasses import dataclass, field
from enum import Enum
import asyncio

class ResearchDepth(Enum):
    QUICK = "quick"          # 5-10 min, surface level
    DEEP = "deep"            # 20-30 min, comprehensive
    COMPREHENSIVE = "full"   # 60+ min, exhaustive

@dataclass
class ResearchSource:
    """Source with credibility tracking"""
    url: str
    title: str
    domain: str
    credibility_score: float
    content: Optional[str] = None
    accessed_at: float = field(default_factory=time.time)

@dataclass
class ResearchFinding:
    """A single research finding"""
    question: str
    answer: str
    sources: list[ResearchSource]
    confidence: float
    relevance_score: float

@dataclass
class DeepResearchResult:
    """Complete research result"""
    query: str
    plan: "ResearchPlan"
    findings: list[ResearchFinding]
    report: Optional[str] = None
    sources: list[ResearchSource] = field(default_factory=list)
    duration: float = 0.0

class HermesDeepResearchAgent:
    """
    Hermes agent with GPT Researcher-style deep research
    """
    
    def __init__(
        self,
        llm,
        message_bus: MessageBus,
        config: Optional[ResearchConfig] = None
    ):
        self.llm = llm
        self.message_bus = message_bus
        self.config = config or ResearchConfig()
        self.credibility_tracker = CredibilityTracker()
        
    async def research(
        self,
        query: str,
        depth: ResearchDepth = ResearchDepth.DEEP
    ) -> DeepResearchResult:
        """Execute deep research on query"""
        
        start_time = time.time()
        
        # Phase 1: Planning
        plan = await self._create_research_plan(query, depth)
        
        # Phase 2: Parallel research execution
        findings = await self._execute_research(plan)
        
        # Phase 3: Synthesis
        report = await self._synthesize_report(query, findings)
        
        # Collect all sources
        all_sources = []
        for finding in findings:
            all_sources.extend(finding.sources)
            
        return DeepResearchResult(
            query=query,
            plan=plan,
            findings=findings,
            report=report,
            sources=all_sources,
            duration=time.time() - start_time
        )
    
    async def _create_research_plan(
        self,
        query: str,
        depth: ResearchDepth
    ) -> ResearchPlan:
        """Create research plan based on query and depth"""
        
        # Assess complexity
        complexity = await self._assess_complexity(query)
        
        # Determine number of sub-questions
        num_questions = {
            ResearchDepth.QUICK: 3,
            ResearchDepth.DEEP: 7,
            ResearchDepth.COMPREHENSIVE: 15
        }[depth]
        
        # Generate sub-questions
        sub_questions = await self._generate_sub_questions(
            query,
            num_questions=num_questions,
            complexity=complexity
        )
        
        # Create tasks for each sub-question
        tasks = []
        for i, question in enumerate(sub_questions):
            task = ResearchTask(
                id=f"research_{i}",
                question=question,
                source_types=self._determine_source_types(question),
                priority=self._assess_priority(question)
            )
            tasks.append(task)
            
        return ResearchPlan(
            query=query,
            tasks=tasks,
            depth=depth,
            complexity=complexity
        )
    
    async def _execute_research(
        self,
        plan: ResearchPlan
    ) -> list[ResearchFinding]:
        """Execute research tasks in parallel"""
        
        # Create tasks for all research questions
        research_tasks = []
        for task in plan.tasks:
            research_tasks.append(
                self._research_single_question(task)
            )
        
        # Execute in parallel with concurrency limit
        findings = await asyncio.gather(*research_tasks)
        
        return list(findings)
    
    async def _research_single_question(
        self,
        task: ResearchTask
    ) -> ResearchFinding:
        """Research a single question thoroughly"""
        
        # Gather sources
        sources = await self._gather_sources(
            task.question,
            max_results=self.config.max_sources_per_question
        )
        
        # Score and filter sources
        credible_sources = [
            s for s in sources
            if s.credibility_score >= self.config.min_credibility_score
        ]
        
        # Extract information
        extracted_info = await self._extract_information(
            task.question,
            credible_sources
        )
        
        # Generate answer
        answer = await self._generate_answer(
            task.question,
            extracted_info
        )
        
        # Calculate confidence
        confidence = self._calculate_confidence(
            extracted_info,
            credible_sources
        )
        
        return ResearchFinding(
            question=task.question,
            answer=answer,
            sources=credible_sources,
            confidence=confidence,
            relevance_score=self._assess_relevance(task.question, answer)
        )
    
    async def _gather_sources(
        self,
        question: str,
        max_results: int
    ) -> list[ResearchSource]:
        """Gather sources for a research question"""
        
        # Use web search
        search_results = await self._web_search(
            question,
            num_results=max_results * 2  # Get extra for filtering
        )
        
        sources = []
        for result in search_results:
            source = await self.credibility_tracker.add_source(
                url=result["url"],
                title=result["title"]
            )
            source.content = await self._fetch_content(source.url)
            sources.append(source)
            
        # Sort by credibility
        sources.sort(key=lambda s: s.credibility_score, reverse=True)
        
        return sources[:max_results]
    
    async def _extract_information(
        self,
        question: str,
        sources: list[ResearchSource]
    ) -> list[dict]:
        """Extract relevant information from sources"""
        
        extracted = []
        
        for source in sources:
            if not source.content:
                continue
                
            # Extract relevant passages
            prompt = f"""
            Question: {question}
            
            Source: {source.url}
            Content: {source.content[:4000]}...
            
            Extract passages directly relevant to answering the question.
            Return JSON array of passages with relevance scores.
            """
            
            response = await self.llm.agenerate(prompt)
            try:
                passages = json.loads(response)
                for passage in passages:
                    extracted.append({
                        "source": source,
                        "passage": passage["text"],
                        "relevance": passage.get("score", 0.5)
                    })
            except:
                continue
                
        # Sort by relevance
        extracted.sort(key=lambda x: x["relevance"], reverse=True)
        
        return extracted
    
    async def _generate_answer(
        self,
        question: str,
        extracted_info: list[dict]
    ) -> str:
        """Generate answer from extracted information"""
        
        # Build context from top sources
        context = "\n\n".join([
            f"[Source: {e['source'].url}]\n{e['passage']}"
            for e in extracted_info[:5]  # Use top 5
        ])
        
        prompt = f"""
        Based on the following research, provide a comprehensive answer.
        
        Question: {question}
        
        Research Findings:
        {context}
        
        Write a clear, accurate answer citing sources.
        """
        
        return await self.llm.agenerate(prompt)
    
    async def _synthesize_report(
        self,
        query: str,
        findings: list[ResearchFinding]
    ) -> str:
        """Synthesize findings into final report"""
        
        # Group findings by theme/topic
        organized = self._organize_findings(findings)
        
        # Generate report sections
        sections = []
        for theme, theme_findings in organized.items():
            section = await self._write_report_section(
                theme,
                theme_findings
            )
            sections.append(section)
            
        # Generate executive summary
        summary = await self._generate_executive_summary(
            query,
            findings
        )
        
        # Format full report
        report = f"# Research Report: {query}\n\n"
        report += f"## Executive Summary\n\n{summary}\n\n"
        
        for section in sections:
            report += f"## {section['title']}\n\n{section['content']}\n\n"
            
        report += "## Sources\n\n"
        report += self._format_source_list(findings)
        
        return report
    
    def _organize_findings(
        self,
        findings: list[ResearchFinding]
    ) -> dict[str, list[ResearchFinding]]:
        """Organize findings by theme"""
        
        organized = {}
        
        for finding in findings:
            theme = self._categorize_question(finding.question)
            if theme not in organized:
                organized[theme] = []
            organized[theme].append(finding)
            
        return organized
```

### 5.2 Hermes Research Configuration

```python
# Research Agent Configuration

@dataclass
class ResearchConfig:
    """Configuration for deep research"""
    
    # Source gathering
    max_sources_per_question: int = 10
    min_credibility_score: float = 0.4
    
    # Parallel execution
    max_concurrent_tasks: int = 5
    
    # Report generation
    max_report_sections: int = 10
    include_citations: bool = True
    
    # Quality thresholds
    min_confidence_threshold: float = 0.5
    min_relevance_threshold: float = 0.3
    
    # Depth settings
    quick_research_time_limit: int = 300  # 5 min
    deep_research_time_limit: int = 1800  # 30 min
    comprehensive_time_limit: int = 3600  # 60 min
```

---

## 6. Hermes GPT Researcher-Style Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              HERMES DEEP RESEARCH ARCHITECTURE               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              RESEARCH PLANNER                         │    │
│  │  - Analyze query complexity                          │    │
│  │  - Generate sub-questions                            │    │
│  │  - Create research plan                              │    │
│  └─────────────────────────┬───────────────────────────┘    │
│                            │                                 │
│  ┌─────────────────────────┴───────────────────────────┐    │
│  │              TASK DISTRIBUTOR                         │    │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐            │    │
│  │  │Web      │  │Doc      │  │Code     │            │    │
│  │  │Research-│  │Research-│  │Research-│            │    │
│  │  │er       │  │er       │  │er       │            │    │
│  │  └────┬────┘  └────┬────┘  └────┬────┘            │    │
│  └───────┼────────────┼────────────┼─────────────────┘    │
│          │            │            │                        │
│          └────────────┴────────────┘                        │
│                         │                                   │
│  ┌──────────────────────┴────────────────────────┐        │
│  │              SOURCE CREDIBILITY TRACKER          │        │
│  │  - Domain scoring                               │        │
│  │  - Content validation                           │        │
│  │  - Freshness tracking                          │        │
│  └─────────────────────────────────────────────────┘        │
│                         │                                   │
│  ┌──────────────────────┴────────────────────────┐        │
│  │              FINDING SYNTHESIZER                 │        │
│  │  - Organize by theme                           │        │
│  │  - Generate report sections                     │        │
│  │  - Create citations                             │        │
│  └─────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Recommendations

### Priority 1: Implement Research Planner

```python
# Add to Hermes as a new skill/agent

class ResearchPlanner:
    """
    Planner that decomposes research queries
    Based on GPT Researcher approach
    """
    
    async def create_plan(self, query: str) -> ResearchPlan:
        """Create research plan from query"""
        complexity = await self._assess_complexity(query)
        sub_questions = await self._generate_questions(query)
        return ResearchPlan(query=query, tasks=sub_questions)
```

### Priority 2: Add Source Credibility Tracking

```python
# Source tracking with domain ratings

class SourceCredibilityTracker:
    """
    Track source quality and credibility
    """
    
    DOMAIN_RATINGS = {
        "arxiv.org": 0.9,
        "github.com": 0.8,
        "wikipedia.org": 0.6,
        # ... more domains
    }
    
    def track_source(self, url: str) -> float:
        """Return credibility score for URL"""
        pass
```

### Priority 3: Implement Report Synthesis

```python
# Generate structured research reports

class ReportSynthesizer:
    """
    Synthesize research findings into reports
    """
    
    async def synthesize(
        self,
        query: str,
        findings: list[ResearchFinding]
    ) -> str:
        """Generate final research report"""
        pass
```

---

## 8. Conclusion

GPT Researcher demonstrates the power of multi-agent research with:
- Planner/executor architecture
- Source credibility tracking
- Automatic report synthesis

Hermes can adopt these patterns while leveraging:
- ACP for agent communication
- Named skill system for extensibility
- Comprehensive state management

**Key Integration Points**:
1. Create `research_planner` agent skill
2. Implement `source_credibility_tracker` 
3. Add `report_synthesizer` to output skills
4. Integrate with existing ACP message bus
