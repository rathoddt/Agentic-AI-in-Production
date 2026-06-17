# project1-saas-agent

A SaaS Agent built with FastAPI.

## Prerequisites

- Python 3.11+
- [Poetry](https://python-poetry.org/docs/#installation)

### Install Poetry (if not already installed)

```powershell
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -
```

Verify installation:

```powershell
poetry --version
```

## Setup

### 1. Clone the repository

```bash
git clone <repo-url>
cd project1-saas-agent
```

### 2. Install dependencies

```bash
poetry install
```

This will:
- Create a virtual environment inside `.venv/`
- Install all dependencies defined in `pyproject.toml`

### 3. Activate the virtual environment

```bash
poetry shell
```

Or run commands directly without activating:

```bash
poetry run python instant.py
```

## Running the App

```bash
poetry run python instant.py
```

## Adding New Packages

```bash
poetry add <package-name>
```

Example:

```bash
poetry add requests
```

## Removing Packages

```bash
poetry remove <package-name>
```

## Dependency Overview

| Package   | Version   | Purpose              |
|-----------|-----------|----------------------|
| fastapi   | ^0.137.1  | Web framework        |
| uvicorn   | ^0.49.0   | ASGI server          |
