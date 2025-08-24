# LLM-Robotics Agent Evaluation

Research project investigating the complexity-performance trade-off in LLM-robotics integration through dual-phase evaluation methodology.

## Research Question

Is agent complexity worth the computational and development cost in LLM-robotics applications?

## Architecture

- **Baseline Agent**: Direct tool calling without planning or memory
- **ReAct Agent**: Think-Act-Observe planning loops
- **Memory Agent**: ReAct + persistent action memory

## Evaluation Methodology

- **Red Teaming**: Exploratory testing for maximum capabilities
- **Benchmarking**: Systematic comparison under controlled conditions
- **Cross-Phase Analysis**: Integration of exploratory and systematic results

## Setup

1. Install uv: `curl -LsSf https://astral.sh/uv/install.sh | sh`
2. Install dependencies: `uv sync`
3. Configure environment: Copy `.env.example` to `.env` and add API keys

## Usage

Coming soon...
