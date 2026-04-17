# OpenAI Agents SDK - Learning Labs

An educational repository for learning and experimenting with the **OpenAI Agents SDK** using local Ollama models. Build and test AI agents without API costs.

## Features

- **Local Model Execution** - Run agents using Ollama (no API keys required)
- **OpenAI Agents SDK** - Learn the official SDK for building AI agents
- **Structured Outputs** - Pydantic-based response validation
- **Function Tools** - Create custom tools for agents to use
- **Multi-Agent Systems** - Orchestrator patterns with agent handoffs
- **LiteLLM Integration** - Support for alternative model backends

## Quick Start

### Prerequisites

- Python 3.11+
- [Ollama](https://ollama.ai) installed and running

### Installation

```bash
# Clone and install dependencies
pip install -e .

# Copy environment template
cp .env.example .env
```

### Start Ollama

```bash
# In a separate terminal
ollama serve

# Pull a model (use any available model)
ollama pull minimax-m2.7:cloud
```

### Run the Notebooks

```bash
jupyter lab labs-notebook/
# or
jupyter notebook labs-notebook/
```

## Notebook Guide

| Notebook | Topic |
|----------|-------|
| `01_agents_sdk_basics.ipynb` | Agent creation, conversation history |
| `02_creating_agents.ipynb` | Structured outputs, Pydantic models, model settings |
| `03_ollama_with_agents_sdk.ipynb` | Ollama integration, local model setup |
| `04_tools_mastery.ipynb` | Function tools (sync/async), tool orchestration |
| `notebook-01.ipynb` | Basic agent patterns |
| `notebook-02.ipynb` | Structured outputs and configuration |
| `notebook-03.ipynb` | Tool definitions and usage |
| `notebook-04.ipynb` | Multi-agent handoffs, LiteLLM |

## Core Concepts

### Creating an Agent

```python
from agents import Agent, Runner
from openai import AsyncOpenAI
from agents.models.openai_chatcompletions import OpenAIChatCompletionsModel

# Connect to local Ollama
client = AsyncOpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama"
)
local_model = OpenAIChatCompletionsModel(
    model="minimax-m2.7:cloud",
    openai_client=client
)

# Create and run an agent
agent = Agent(
    name="Assistant",
    instructions="You are a helpful assistant.",
    model=local_model
)

result = await Runner.run(agent, "Hello!")
print(result.final_output)
```

### Defining Tools

```python
from agents import function_tool

@function_tool
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return f"The weather in {city} is sunny."
```

### Structured Outputs

```python
from pydantic import BaseModel

class Response(BaseModel):
    answer: str
    confidence: float

agent = Agent(
    name="Analyzer",
    model=local_model,
    output_type=Response
)
```

### Multi-Agent Handoffs

```python
specialist = Agent(name="Specialist", instructions="...")

orchestrator = Agent(
    name="Orchestrator",
    tools=[
        specialist.as_tool(
            tool_name="ask_specialist",
            tool_description="Consult the specialist agent"
        )
    ]
)
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `openai-agents` | OpenAI Agents SDK |
| `openai` | OpenAI client (Ollama compatible) |
| `litellm` | Unified LLM interface |
| `ollama` | Local model runtime |
| `python-dotenv` | Environment variable management |
| `ipykernel` | Jupyter notebook support |

## Project Structure

```
openai-agents-sd/
├── labs-notebook/          # Jupyter notebooks with examples
├── CLAUDE.md               # Development guidelines
├── pyproject.toml          # Project dependencies
├── .env.example            # Environment template
└── README.md               # This file
```

## Resources

- [OpenAI Agents SDK Docs](https://openai.github.io/openai-agents-python/)
- [Ollama Documentation](https://ollama.ai/)
- [LiteLLM Documentation](https://litellm.vercel.app/)

## License

MIT
