# Configuration Guide

Complete configuration options for the Hermes Agent Framework.

## Configuration File Format

The framework uses JSON configuration files. Default location is `hermes.config.json` in the project root.

## Full Configuration Schema

```json
{
  "version": "1.0",
  "orchestrator": OrchestratorConfig,
  "memory": MemoryConfig,
  "message_bus": MessageBusConfig,
  "tool_registry": ToolRegistryConfig,
  "agents": AgentsConfig,
  "logging": LoggingConfig,
  "monitoring": MonitoringConfig,
  "security": SecurityConfig
}
```

## Orchestrator Configuration

```python
@dataclass
class OrchestratorConfig:
    max_concurrent_tasks: int = 10        # Max parallel tasks
    task_timeout: float = 300.0          # Task timeout in seconds
    enable_metrics: bool = True          # Enable metrics collection
    default_priority: str = "NORMAL"     # Default task priority
    retry_attempts: int = 3             # Retry failed tasks
    retry_delay: float = 1.0             # Delay between retries
```

Example:

```json
{
  "orchestrator": {
    "max_concurrent_tasks": 20,
    "task_timeout": 600.0,
    "enable_metrics": true,
    "default_priority": "NORMAL",
    "retry_attempts": 5,
    "retry_delay": 2.0
  }
}
```

## Memory Configuration

```python
@dataclass
class MemoryConfig:
    working_capacity: int = 50          # Max messages in working memory
    episodic_capacity: int = 1000        # Max episodes in episodic memory
    semantic_enabled: bool = False        # Enable semantic memory
    semantic_model: Optional[str] = None  # Embedding model name
    episodic_ttl: float = 86400.0       # Episode TTL in seconds
    auto_save: bool = True              # Auto-save memory snapshots
```

Example:

```json
{
  "memory": {
    "working_capacity": 100,
    "episodic_capacity": 5000,
    "semantic_enabled": true,
    "semantic_model": "sentence-transformers/all-MiniLM-L6-v2",
    "episodic_ttl": 172800.0,
    "auto_save": true
  }
}
```

## Message Bus Configuration

```python
@dataclass
class MessageBusConfig:
    type: str = "in_memory"              # "in_memory", "redis", "rabbitmq"
    max_queue_size: int = 1000          # Max messages in queue
    message_ttl: float = 3600.0         # Message TTL in seconds
    enable_pubsub: bool = True          # Enable pub/sub
    redis_url: Optional[str] = None     # Redis URL for distributed
    redis_channel: str = "hermes"       # Redis channel name
```

Example (In-Memory):

```json
{
  "message_bus": {
    "type": "in_memory",
    "max_queue_size": 5000,
    "message_ttl": 7200.0,
    "enable_pubsub": true
  }
}
```

Example (Redis):

```json
{
  "message_bus": {
    "type": "redis",
    "redis_url": "redis://localhost:6379",
    "redis_channel": "hermes_messages",
    "max_queue_size": 10000,
    "message_ttl": 3600.0
  }
}
```

## Tool Registry Configuration

```python
@dataclass
class ToolRegistryConfig:
    auto_discover: bool = True          # Auto-discover tools
    tool_paths: List[str] = []          # Additional tool directories
    max_tool_timeout: float = 30.0      # Max tool execution time
    enable_tool_caching: bool = True    # Cache tool results
    tool_cache_ttl: float = 300.0       # Cache TTL
```

Example:

```json
{
  "tool_registry": {
    "auto_discover": true,
    "tool_paths": ["./custom_tools", "./plugins"],
    "max_tool_timeout": 60.0,
    "enable_tool_caching": true,
    "tool_cache_ttl": 600.0
  }
}
```

## Agent Configuration

```python
@dataclass
class AgentConfig:
    name: str                          # Agent name
    description: str = ""               # Agent description
    agent_type: str = "base"            # Agent type/class
    max_iterations: int = 10            # Max execution iterations
    timeout: float = 300.0             # Execution timeout
    tools: List[str] = []              # Available tool names
    capabilities: List[str] = []        # Agent capabilities
    pattern: str = "react"             # Agent pattern
    config: Dict[str, Any] = {}        # Agent-specific config
```

Example:

```json
{
  "agents": [
    {
      "name": "Researcher",
      "description": "Research specialist agent",
      "agent_type": "researcher",
      "max_iterations": 20,
      "timeout": 600.0,
      "tools": ["web_search", "read_file", "analyze_data"],
      "capabilities": ["research", "analysis"],
      "pattern": "react",
      "config": {
        "research_depth": "deep",
        "max_sources": 50
      }
    },
    {
      "name": "Coder",
      "description": "Code generation agent",
      "agent_type": "coder",
      "max_iterations": 15,
      "tools": ["write_code", "execute_code", "review_code"],
      "capabilities": ["coding", "testing"],
      "pattern": "planner_executor",
      "config": {
        "default_language": "python",
        "max_code_generations": 3
      }
    }
  ]
}
```

## Logging Configuration

```python
@dataclass
class LoggingConfig:
    level: str = "INFO"                # Log level
    format: str = "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
    file_path: Optional[str] = None     # Log file path
    enable_console: bool = True        # Enable console output
    enable_file: bool = False         # Enable file output
    max_file_size: int = 10485760      # Max log file size (10MB)
    backup_count: int = 5              # Number of backup files
    loggers: Dict[str, str] = {}       # Per-logger levels
```

Example:

```json
{
  "logging": {
    "level": "DEBUG",
    "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    "file_path": "./logs/hermes.log",
    "enable_console": true,
    "enable_file": true,
    "max_file_size": 10485760,
    "backup_count": 5,
    "loggers": {
      "hermes.core.orchestrator": "DEBUG",
      "hermes.patterns": "INFO"
    }
  }
}
```

## Monitoring Configuration

```python
@dataclass
class MonitoringConfig:
    enable_prometheus: bool = False     # Enable Prometheus metrics
    prometheus_port: int = 9090        # Prometheus port
    enable_tracing: bool = False       # Enable distributed tracing
    tracing_endpoint: Optional[str] = None
    sample_rate: float = 1.0           # Tracing sample rate
```

Example:

```json
{
  "monitoring": {
    "enable_prometheus": true,
    "prometheus_port": 9090,
    "enable_tracing": true,
    "tracing_endpoint": "http://jaeger:14268/api/traces",
    "sample_rate": 0.1
  }
}
```

## Security Configuration

```python
@dataclass
class SecurityConfig:
    enable_auth: bool = False          # Enable authentication
    api_key: Optional[str] = None      # API key
    allowed_origins: List[str] = ["*"]  # CORS origins
    rate_limit: int = 1000             # Requests per minute
    enable_encryption: bool = False     # Enable message encryption
```

Example:

```json
{
  "security": {
    "enable_auth": true,
    "api_key": "your-api-key-here",
    "allowed_origins": ["https://your-domain.com"],
    "rate_limit": 500,
    "enable_encryption": true
  }
}
```

## Environment-Specific Configurations

### Development

```json
{
  "logging": {
    "level": "DEBUG"
  },
  "monitoring": {
    "enable_tracing": true
  }
}
```

### Production

```json
{
  "orchestrator": {
    "max_concurrent_tasks": 50,
    "task_timeout": 600.0
  },
  "logging": {
    "level": "WARNING",
    "file_path": "/var/log/hermes/hermes.log"
  },
  "security": {
    "enable_auth": true
  }
}
```

## Loading Configuration

```python
import json
from pathlib import Path

def load_config(config_path: str = "hermes.config.json") -> dict:
    """Load configuration from file."""
    path = Path(config_path)
    if path.exists():
        with open(path) as f:
            return json.load(f)
    return {}

# Load and use configuration
config = load_config("config/hermes.config.json")
orchestrator = Orchestrator(config=config.get("orchestrator"))
```

## Configuration Validation

```python
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class ValidatedConfig:
    max_concurrent_tasks: int = 10
    
    def __post_init__(self):
        if self.max_concurrent_tasks < 1:
            raise ValueError("max_concurrent_tasks must be >= 1")
        if self.max_concurrent_tasks > 100:
            raise ValueError("max_concurrent_tasks must be <= 100")
```
