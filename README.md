# Job Hunter Agent

AI-powered job hunting assistant built with CrewAI.

## Description

This project uses CrewAI to create an intelligent agent that helps with job hunting tasks.

## Prerequisites

- Python >= 3.13
- UV package manager

## Installation

```bash
# Install dependencies using UV
uv sync
```

## Usage

```bash
# Run the agent
python main.py
```

## Project Structure

```
job-hunter-agent/
├── main.py           # Main application entry point
├── config/           # Configuration files
│   ├── agents.yaml   # Agent configurations
│   └── tasks.yaml    # Task definitions
├── knowledge/        # Knowledge base
│   └── resume.txt    # Resume information
├── pyproject.toml    # Project dependencies
└── README.md         # This file
```

## Dependencies

- crewai[tools] >= 0.152.0
- firecrawl-py == 2.16.3
- python-dotenv >= 1.1.1

## License

MIT
