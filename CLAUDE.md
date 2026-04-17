# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an educational repository for learning and experimenting with the **OpenAI Agents SDK** (Python). It uses local Ollama models (no API costs) to demonstrate agent patterns including tools, structured outputs, multi-agent systems, and dynamic instructions.

## Environment Setup

```bash
# Install dependencies
pip install -e .

# Copy environment template
cp .env.example .env

# Start Ollama (must be running on localhost:11434)
ollama serve
ollama pull minimax-m2.7:cloud   # or your chosen model
```

## Running Notebooks

```bash
jupyter lab labs-notebook/
# or
jupyter notebook labs-notebook/
```

## Key Dependencies

- `openai-agents` — OpenAI Agents SDK (core framework)
- `openai` — OpenAI client (used with Ollama for OpenAI-compatible API)
- `litellm` — Unified LLM interface (alternative model backend)
- `ollama` — Local model runtime with OpenAI-compatible API

## Architecture Patterns

### Local Model Setup
The notebooks use Ollama with the OpenAI-compatible endpoint:
```python
client = AsyncOpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
local_model = OpenAIChatCompletionsModel(model="minimax-m2.7:cloud", openai_client=client)
```

### Agent Creation
```python
agent = Agent(
    name="Agent Name",
    instructions="Agent behavior description",
    model=local_model,           # or LitellmModel for LiteLLM
    tools=[tool1, tool2],        # optional
    output_type=SomePydanticModel # optional, for structured output
)
```

### Tool Definition
```python
@function_tool
def my_tool(param: str) -> str:
    """Tool description for the agent."""
    return result
```

### Running Agents
```python
result = await Runner.run(agent, "user input")
print(result.final_output)
```

### Multi-Agent with Handoffs
Specialist agents can be passed as tools to an orchestrator using `agent.as_tool()`:
```python
orchestrator = Agent(
    name="Orchestrator",
    tools=[specialist_agent.as_tool(tool_name="do_task", tool_description="...")]
)
```

## Notebook Organization

- `notebook-01.ipynb` — Basic agent creation, conversation history
- `notebook-02.ipynb` — Structured output with Pydantic, model settings (temperature, tokens)
- `notebook-03.ipynb` — Function tools (sync/async), tool orchestration
- `notebook-04.ipynb` — Multi-agent handoffs, LiteLLM integration, Ollama provider pattern
