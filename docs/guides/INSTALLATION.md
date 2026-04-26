# Installation Guide

This guide covers installing and setting up the Hermes Agent Framework.

## Prerequisites

- Python 3.9 or higher
- pip (Python package manager)
- 4GB RAM minimum (8GB recommended)
- Internet connection for API access

## Standard Installation

### 1. Create a Virtual Environment

```bash
python -m venv hermes-env

# Activate the environment
# On Linux/macOS:
source hermes-env/bin/activate

# On Windows:
hermes-env\Scripts\activate
```

### 2. Install Dependencies

```bash
pip install asyncio
pip install dataclasses
pip install logging
pip install typing
```

### 3. Install the Hermes Framework

```bash
# From source (if you have the source code)
cd hermes-agent-2026.4.13
pip install -e .

# Or install from a wheel file
pip install hermes-agent.whl
```

### 4. Verify Installation

```python
import asyncio
from src.core.base_agent import BaseAgent, AgentConfig

print("Hermes Agent Framework installed successfully!")
```

## Development Installation

For development, install with additional dependencies:

```bash
pip install -e ".[dev]"

# Or manually install dev dependencies
pip install pytest pytest-asyncio black flake8 mypy
```

## Configuration

### Environment Variables

Set up environment variables for configuration:

```bash
# Required
export HERMES_CONFIG_PATH=/path/to/config.json

# Optional
export HERMES_LOG_LEVEL=INFO
export HERMES_MAX_ITERATIONS=10
export HERMES_TIMEOUT=300
```

### Configuration File

Create a `hermes.config.json` file:

```json
{
  "orchestrator": {
    "max_concurrent_tasks": 10,
    "task_timeout": 300,
    "enable_metrics": true
  },
  "memory": {
    "working_capacity": 50,
    "episodic_capacity": 1000,
    "semantic_enabled": false
  },
  "message_bus": {
    "type": "in_memory",
    "max_queue_size": 1000
  },
  "logging": {
    "level": "INFO",
    "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
  }
}
```

## Project Structure

After installation, your project should look like:

```
my-project/
├── hermes-env/          # Virtual environment
├── src/                 # Your source code
│   └── agents/          # Your agents
├── config/
│   └── hermes.config.json
├── tests/               # Your tests
├── requirements.txt
└── main.py              # Entry point
```

## Dependencies

### Core Dependencies

```txt
asyncio
dataclasses
logging
typing
```

### Optional Dependencies

```txt
# For semantic memory with embeddings
numpy
sentence-transformers

# For distributed deployment
redis
aioredis

# For persistence
sqlalchemy
asyncpg

# For monitoring
prometheus-client
```

## Docker Installation

### Using Docker

```bash
# Build the image
docker build -t hermes-agent:latest .

# Run a container
docker run -p 8000:8000 hermes-agent:latest
```

### Docker Compose

```yaml
version: '3.8'

services:
  hermes:
    build: .
    ports:
      - "8000:8000"
    environment:
      - HERMES_CONFIG_PATH=/app/config.json
    volumes:
      - ./config:/app/config

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

## Troubleshooting

### Import Errors

If you encounter import errors:

```bash
# Make sure you're in the correct virtual environment
source hermes-env/bin/activate

# Reinstall the package
pip uninstall hermes-agent
pip install -e .
```

### Async Issues

If you have async-related issues:

```bash
# Ensure you have Python 3.9+
python --version

# Upgrade asyncio if needed
pip install --upgrade asyncio
```

### Permission Errors

```bash
# On Linux/macOS, fix permissions
chmod +x hermes-env/bin/activate

# Or use sudo for system-wide install
sudo pip install hermes-agent
```

## Verifying Your Setup

Run this test script to verify everything works:

```python
import asyncio
from src.core.orchestrator import Orchestrator
from src.core.base_agent import BaseAgent, AgentConfig

async def test_setup():
    # Test orchestrator
    orchestrator = Orchestrator()
    await orchestrator.start()
    print("Orchestrator started successfully")
    
    # Test agent creation
    config = AgentConfig(name="TestAgent")
    agent = BaseAgent(config)
    print(f"Agent created: {agent.name}")
    
    await orchestrator.stop()
    print("Setup verified!")

asyncio.run(test_setup())
```

## Next Steps

- Read the [Configuration Guide](./CONFIGURATION.md) for detailed configuration options
- Read the [Architecture Overview](../architecture/SYSTEM_ARCHITECTURE.md) to understand the system
- Check out the [Agent Patterns](../patterns/AGENT_PATTERNS.md) for implementation patterns
- Review the [API Reference](../api-reference/API_REFERENCE.md) for detailed module documentation
