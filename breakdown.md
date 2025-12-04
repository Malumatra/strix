# Strix Repository Breakdown

## Overall Repository Purpose

Strix is an open-source AI-powered cybersecurity penetration testing tool that uses autonomous AI agents to act like real hackers. It finds and validates vulnerabilities in applications by running dynamic code analysis, penetration testing, and proof-of-concept exploits. The system is designed for developers and security teams who need fast, accurate security testing without manual pentesting overhead or false positives from static analysis tools.

The tool supports application security testing, rapid penetration testing, bug bounty automation, and CI/CD integration to block vulnerabilities before they reach production.

## File Breakdown

### Root Directory Files

- **README.md**: Main documentation file that describes the Strix project, its capabilities, use cases, quick start instructions, and configuration details. It includes information about installation, usage examples, and CI/CD integration.

- **pyproject.toml**: Python project configuration file that defines dependencies, build system, scripts, and development tools. It specifies dependencies like fastapi, litellm, openai, playwright, docker, rich, and various development tools like mypy, ruff, and pytest.

- **Makefile**: Contains Make commands for development tasks, though not visible in the file listing.

- **LICENSE**: Apache 2.0 license file.

- **CONTRIBUTING.md**: Contribution guidelines for the project.

### Strix Package Structure

#### Main Package (`strix/`)
- **`__init__.py`**: Package initialization file.

#### Agents Module (`strix/agents/`)
- **`__init__.py`**: Package initialization.
- **`base_agent.py`**: Core abstract base class for all agents, defining the agent lifecycle, message handling, tool execution, and state management.
- **`state.py`**: Defines the `AgentState` class that manages agent state, conversation history, iterations, and task management.
- **`StrixAgent/`**: Main agent implementation
  - **`__init__.py`**: Module initialization.
  - **`strix_agent.py`**: Implementation of the main StrixAgent that orchestrates security scans across different target types (repositories, web apps, IP addresses).
  - **`system_prompt.jinja`**: Jinja template for the main agent's system prompt (not visible in listing but likely present).

#### Interface Module (`strix/interface/`)
- **`__init__.py`**: Package initialization.
- **`main.py`**: Main entry point for the CLI application, handles argument parsing, environment validation, Docker setup, and launching either CLI or TUI modes.
- **`cli.py`**: Command-line interface implementation for non-interactive mode.
- **`tui.py`**: Textual User Interface implementation for interactive mode.
- **`utils.py`**: Utility functions for target inference, Docker operations, and run management.
- **`tool_components/`**: TUI components for displaying tool execution and agent status.
- **`assets/`**: Static assets for the TUI.

#### LLM Module (`strix/llm/`)
- **`__init__.py`**: Package initialization and main LLM class imports.
- **`config.py`**: Defines `LLMConfig` class for managing LLM configuration including model name, prompt modules, and timeouts.
- **`llm.py`**: Core LLM class that handles communication with language models via litellm, including request/response handling and token management.
- **`memory_compressor.py`**: Handles compression of conversation history to manage context length.
- **`request_queue.py`**: Manages LLM request queuing to handle rate limits and concurrent requests.
- **`utils.py`**: Utility functions for processing LLM responses and cleaning content.

#### Prompts Module (`strix/prompts/`)
- **`__init__.py`**: Functions for loading and managing prompt modules, including validation and module discovery.
- **`README.md`**: Documentation for the prompt system.
- **`coordination/`**: Prompt modules for multi-agent coordination (e.g., `root_agent.jinja`).
- **`vulnerabilities/`**: Specialized prompts for different vulnerability types (XSS, SQL injection, IDOR, CSRF, etc.).
- **`frameworks/`**: Framework-specific security prompts (FastAPI, NextJS).
- **`technologies/`**: Technology-specific prompts (Firebase, Supabase).
- **`protocols/`**: Protocol-specific prompts (GraphQL).
- **`cloud/`**: Cloud-specific security prompts.
- **`reconnaissance/`**: Reconnaissance and information gathering prompts.
- **`custom/`**: Custom prompt modules.

#### Runtime Module (`strix/runtime/`)
- **`__init__.py`**: Runtime factory function to get the appropriate runtime backend.
- **`runtime.py`**: Abstract base class defining the runtime interface.
- **`docker_runtime.py`**: Docker-based runtime implementation that manages containerized sandbox environments for agent execution.
- **`tool_server.py`**: HTTP server that exposes tools to agents running in sandbox containers.

#### Telemetry Module (`strix/telemetry/`)
- **`__init__.py`**: Package initialization.
- **`tracer.py`**: Centralized logging and tracking system that records agent activities, tool executions, chat messages, and vulnerability reports. It manages run data persistence and generates reports.

#### Tools Module (`strix/tools/`)
- **`__init__.py`**: Package initialization and tool processing functions.
- **`registry.py`**: Tool registration and management system that maintains a catalog of available tools and their schemas.
- **`executor.py`**: Tool execution logic.
- **`argument_parser.py`**: Tool argument parsing functionality.
- **`agents_graph/`**: Multi-agent coordination tools
  - **`__init__.py`**: Module initialization.
  - **`agents_graph_actions.py`**: Multi-agent management tools including `view_agent_graph`, `create_agent`, `send_message_to_agent`, `agent_finish`, `wait_for_message`, and `stop_agent`.
  - **`agents_graph_actions_schema.xml`**: XML schema definitions for agent graph tools.
- **`browser/`**: Web browser automation tools
  - **`__init__.py`**: Module initialization.
  - **`browser_actions.py`**: Browser interaction tools (navigate, click, fill forms, etc.).
  - **`browser_actions_schema.xml`**: Schema for browser tools.
  - **`browser_instance.py`**: Browser instance management.
  - **`tab_manager.py`**: Browser tab management.
- **`file_edit/`**: File manipulation tools
  - **`__init__.py`**: Module initialization.
  - **`file_edit_actions.py`**: File reading, writing, and editing tools.
  - **`file_edit_actions_schema.xml`**: Schema for file tools.
- **`finish/`**: Scan completion tools
  - **`__init__.py`**: Module initialization.
  - **`finish_actions.py`**: Tools for completing scans and reporting results.
  - **`finish_actions_schema.xml`**: Schema for finish tools.
- **`notes/`**: Note-taking tools
  - **`__init__.py`**: Module initialization.
  - **`notes_actions.py`**: Tools for taking and managing security notes.
  - **`notes_actions_schema.xml`**: Schema for note tools.
- **`proxy/`**: HTTP proxy tools
  - **`__init__.py`**: Module initialization.
  - **`proxy_actions.py`**: Tools for HTTP traffic interception and analysis.
  - **`proxy_actions_schema.xml`**: Schema for proxy tools.
  - **`proxy_manager.py`**: Proxy management functionality.
- **`python/`**: Python execution tools
  - **`__init__.py`**: Module initialization.
  - **`python_actions.py`**: Tools for executing Python code in sandboxed environment.
  - **`python_actions_schema.xml`**: Schema for Python tools.
  - **`python_instance.py`**: Python execution environment management.
  - **`python_manager.py`**: Python environment management.
- **`terminal/`**: Terminal/command-line tools
  - **`__init__.py`**: Module initialization.
  - **`terminal_actions.py`**: Tools for executing shell commands.
  - **`terminal_actions_schema.xml`**: Schema for terminal tools.
  - **`terminal_manager.py`**: Terminal session management.
  - **`terminal_session.py`**: Terminal session implementation.
- **`thinking/`**: Internal reasoning tools
  - **`__init__.py`**: Module initialization.
  - **`thinking_actions.py`**: Tools for internal agent reasoning and planning.
  - **`thinking_actions_schema.xml`**: Schema for thinking tools.
- **`web_search/`**: Web search tools
  - **`__init__.py`**: Module initialization.
  - **`web_search_actions.py`**: Tools for performing web searches and research.
  - **`web_search_actions_schema.xml`**: Schema for web search tools.

#### Test Module (`tests/`)
- **`__init__.py`**: Test package initialization.
- **`conftest.py`**: pytest configuration and fixtures.
- **Subdirectories**: Tests organized by module (agents, interface, llm, runtime, telemetry, tools) following the same structure as the main codebase.

### Container Infrastructure (`containers/`)
- **`Dockerfile`**: Docker image definition for the sandbox environment that agents run in.
- **`docker-entrypoint.sh`**: Entry point script for the Docker container that sets up the security testing environment.

### Other Files
- **`.gitignore`**: Git ignore patterns (not visible in listing).
- **`poetry.lock`**: Locked dependency versions for reproducible builds.