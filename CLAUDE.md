# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Quick Reference

**Language & Runtime:** Python 3.11-3.12
**Package Manager:** uv (required)
**Framework:** FastAPI + LangGraph
**AI Providers:** OpenAI or Anthropic (at least one required)

## Common Development Commands

### Environment Setup
```bash
# Install dependencies with uv (required - faster than pip)
uv sync --all-extras

# Quick setup with Makefile
make install
make setup-env  # Creates .env from template

# Manual environment setup
cp .env.example .env
# Edit .env with required API keys: GITHUB_TOKEN, SECRET_KEY, and either OPENAI_API_KEY or ANTHROPIC_API_KEY
```

### Testing
```bash
# Run all tests (recommended)
make test
# OR
uv run pytest tests/ --ignore=tests/test_agent.py -v

# Run only unit tests
make test-unit
uv run pytest -m "not integration" -v

# Run only integration tests
make test-integration
uv run pytest tests/test_integration.py -m integration -v

# Run with coverage
make coverage
uv run pytest --cov=src/junior --cov-report=xml --cov-report=term-missing --ignore=tests/test_agent.py

# Quick test script (validates full flow)
uv run python scripts/quick_test.py
```

### Code Quality
```bash
# Linting and formatting (using ruff - fast Python linter)
make lint
uv run ruff check .

make format
uv run ruff format .

# Type checking (strict mode enabled)
make typecheck
uv run mypy src/

# Run all quality checks at once
make quality  # Runs lint + typecheck

# Pre-commit hooks (runs all checks)
make pre-commit
uv run pre-commit run --all-files

# Security scanning (used in CI)
uv run bandit -r src/ -f json -o bandit-report.json
uv run safety check --json --output safety-report.json
```

### Running the Application

#### Development Mode (with docs and auto-reload)
```bash
# Quick development startup (recommended)
./dev.sh
# Sets DEBUG=true, PYTHONPATH, and starts uvicorn with auto-reload
# API docs: http://127.0.0.1:8000/docs

# Using Makefile
make dev

# Manual debug mode with uv
DEBUG=true uv run python -m junior.app

# With uvicorn directly for more control
DEBUG=true uv run uvicorn junior.app:app --host 0.0.0.0 --port 8000 --reload --log-level debug
```

#### Production Mode
```bash
# Production startup script (validates env vars, creates dirs)
./scripts/start.sh
# Creates logs/ and temp/ directories automatically

# Direct commands
junior webhook-server --port 8000
python -m junior.app
make webhook  # Same as above
```

#### CLI Commands
```bash
# Manual testing and operations
junior review-pr owner/repo 123      # Review specific PR
junior review-local --base main      # Review local changes
junior config-check                   # Validate configuration
make config-check                     # Makefile alias

# Testing webhooks
uv run python scripts/test_webhook_simple.py       # Simple webhook test
uv run python scripts/test_complete_flow.py        # Full flow test
uv run python scripts/setup_webhook.py             # Configure GitHub webhook
```

#### VSCode Development
Launch configurations (`.vscode/launch.json`):
- **F5** or **Run → Start Debugging**:
  - "Junior API - Debug Mode" - Run with debugger, docs at http://localhost:8000/docs
  - "Junior API - Production Mode" - Run in production mode
  - "Uvicorn - Junior API (with reload)" - Auto-reload on port 8005, docs at http://localhost:8005/docs
  - "Junior CLI - Review Local" - Debug CLI with `review-local --base main`

Note: VSCode tasks are not defined yet - use Makefile commands instead.

### Docker
```bash
# Using Makefile (recommended)
make docker-build   # Build image
make docker-up      # Start with docker-compose
make docker-down    # Stop services
make docker-logs    # Follow logs

# Direct docker-compose
docker-compose up -d
docker-compose logs -f

# Standalone image
docker build -t junior .
docker run -p 8000:8000 --env-file .env junior
```

### Cleanup
```bash
# Remove cache files and build artifacts
make clean
# Removes: __pycache__, .pytest_cache, .mypy_cache, .ruff_cache, *.pyc, .coverage, coverage.xml
```

## Architecture Overview

Junior is a webhook-based AI code review agent with two distinct processing paths:
1. **Webhook Mode** - Automated reviews triggered by GitHub PR events
2. **CLI Mode** - Manual reviews via command-line interface

### Project Structure
```
junior/
├── src/junior/
│   ├── app.py                      # FastAPI application factory
│   ├── cli.py                      # CLI interface (Typer-based)
│   ├── config.py                   # Settings management (Pydantic Settings)
│   ├── models.py                   # Data models and enums
│   ├── agent/
│   │   ├── review_agent.py         # LangGraph review pipeline
│   │   ├── tools.py                # Repository analysis tools
│   │   └── prompts.py              # Specialized review prompts
│   ├── services/
│   │   ├── webhook.py              # Webhook signature verification
│   │   ├── github_service.py       # GitHub API integration
│   │   ├── github_client.py        # GitHub API client (PyGithub wrapper)
│   │   ├── git_client.py           # Git operations (GitPython)
│   │   ├── review_service.py       # Review orchestration
│   │   └── repository_service.py   # Repository analysis coordination
│   └── routers/
│       ├── webhook.py              # GitHub webhook endpoints
│       ├── review.py               # Manual review endpoints
│       └── health.py               # Health check and monitoring
├── tests/
│   ├── conftest.py                 # Pytest fixtures and mocks
│   ├── test_*.py                   # Test modules (mirrors src/)
│   └── test_integration.py         # Integration tests (marked)
├── scripts/
│   ├── start.sh                    # Production startup script
│   ├── quick_test.py               # Quick validation script
│   ├── test_webhook_simple.py      # Simple webhook test
│   ├── test_complete_flow.py       # Full flow test
│   └── setup_webhook.py            # GitHub webhook setup utility
├── .github/workflows/
│   ├── ci.yml                      # CI pipeline (test, lint, security, build)
│   └── deploy.yml                  # Deployment workflow
├── .vscode/
│   └── launch.json                 # VSCode debug configurations
├── dev.sh                          # Development startup script
├── Makefile                        # Common development commands
├── pyproject.toml                  # Project metadata and tool configs
├── docker-compose.yml              # Docker services definition
├── Dockerfile                      # Container image definition
└── CLAUDE.md                       # This file (AI assistant guidance)
```

### Core Components Architecture

**Application Layer:**
- `app.py` - FastAPI application factory with lifespan management, router registration, and middleware
- `cli.py` - Typer-based CLI with commands: `webhook-server`, `review-pr`, `review-local`, `config-check`

**API Routers (FastAPI):**
- `routers/webhook.py` - GitHub webhook endpoints (`POST /webhook/github`) with signature validation
- `routers/review.py` - Manual review endpoints (`POST /review/{owner}/{repo}/{pr_number}`)
- `routers/health.py` - Health checks (`GET /health`, `GET /health/ready`)

**Business Logic Services:**
- `services/webhook.py` - HMAC signature verification, event filtering, payload validation
- `services/github_service.py` - Review formatting, comment posting, PR status updates
- `services/github_client.py` - PyGithub wrapper for GitHub API operations
- `services/git_client.py` - GitPython wrapper for local repository operations
- `services/review_service.py` - Review orchestration, diff extraction, agent coordination
- `services/repository_service.py` - Project type detection, file prioritization, context extraction

**AI Agent Pipeline (LangGraph):**
- `agent/review_agent.py` - Multi-step review workflow (logic → security → bugs → naming → optimization → principles)
- `agent/tools.py` - Repository analysis: file reading, structure detection, dependency mapping
- `agent/prompts.py` - Specialized prompts for each review category:
  - `ANALYZE_PROJECT_LOGIC_PROMPT` - Business logic, control flow, edge cases
  - `CHECK_LOGICAL_SECURITY_PROMPT` - Auth logic, business logic vulnerabilities
  - `DETECT_CRITICAL_BUGS_PROMPT` - Memory safety, race conditions, data corruption
  - `REVIEW_NAMING_PROMPT` - Semantic clarity, domain appropriateness
  - `OPTIMIZE_CODE_PROMPT` - Algorithmic efficiency, performance bottlenecks
  - `CHECK_DESIGN_PRINCIPLES_PROMPT` - DRY, KISS, SOLID violations

**Data Layer (Pydantic):**
- `models.py` - Comprehensive data models:
  - `FileStatus`, `Severity`, `ReviewCategory` (enums)
  - `FileChange`, `ReviewComment`, `CodeReviewRequest`, `CodeReviewResult`
- `config.py` - Environment-based configuration with validation:
  - AI provider settings (OpenAI/Anthropic)
  - GitHub integration (token, webhook secret)
  - Review behavior toggles (enable/disable checks)
  - Processing limits (max files, timeout)

### Review Focus Areas

The system specifically targets logical and architectural issues, NOT linting:

**Primary Review Categories** (in `models.ReviewCategory`):
- `LOGIC` - Business logic, conditional flows, edge cases
- `SECURITY` - Authentication flows, authorization logic, business logic vulnerabilities
- `CRITICAL_BUG` - Memory safety, race conditions, zero-day potential
- `NAMING` - Semantic clarity, domain appropriateness (not style guide compliance)
- `OPTIMIZATION` - Algorithmic efficiency, performance bottlenecks
- `DRY_VIOLATION` / `KISS_VIOLATION` - Design principle adherence

### Webhook Processing Flow

1. **GitHub Event Reception** (`routers/webhook.py` `/webhook/github`)
   - Signature verification via HMAC through `services/webhook.py`
   - Event filtering (only PR opens/updates/ready-for-review)
   - Background task queuing via FastAPI background tasks

2. **Repository Analysis** (`agent/tools.py` + `services/repository_service.py`)
   - Temporary repo cloning via `services/git_client.py`
   - Project structure detection (Python/Node.js/Java/etc.)
   - Risk factor assessment (security files, config changes, etc.)
   - File content extraction with smart filtering

3. **AI Review Pipeline** (`agent/review_agent.py` LangGraph workflow)
   - Logic analysis → Security review → Critical bug detection → Naming review → Optimization → Design principles
   - Each step uses specialized prompts and JSON-structured responses
   - Findings aggregated with severity levels using `models.ReviewData`

4. **GitHub Integration** (`services/github_service.py`)
   - Review summary formatting via `_format_review_summary`
   - Inline comment posting (limited to 20 per PR) through `services/github_client.py`
   - Review submission with approve/request-changes/comment status

### Configuration Strategy

All configuration via environment variables through `config.py` (Pydantic Settings):

**Required Environment Variables:**
```bash
# AI Provider (at least one required)
OPENAI_API_KEY=sk-...              # OpenAI API key
# OR
ANTHROPIC_API_KEY=sk-ant-...       # Anthropic API key

# GitHub Integration
GITHUB_TOKEN=ghp_...               # GitHub Personal Access Token (repo, pull_requests:write)
SECRET_KEY=your-secret-key         # Application secret key
```

**Optional Configuration:**
```bash
# GitHub Webhook
GITHUB_WEBHOOK_SECRET=secret       # For webhook signature verification (recommended)
MENTION_USERNAME=@botname          # Username to trigger reviews on mention

# AI Model Settings
DEFAULT_MODEL=gpt-4o               # AI model to use (default: gpt-4o)
TEMPERATURE=0.1                    # Model temperature (default: 0.1)
MAX_TOKENS=4000                    # Max tokens for responses (default: 4000)

# Review Behavior Toggles
ENABLE_SECURITY_CHECKS=true        # Enable security checks (default: true)
ENABLE_PERFORMANCE_CHECKS=true     # Enable performance checks (default: true)
ENABLE_STYLE_CHECKS=true           # Enable style checks (default: true)
ENABLE_COMPLEXITY_CHECKS=true      # Enable complexity checks (default: true)

# Processing Limits
MAX_FILE_SIZE=100000               # Max file size in bytes (default: 100000)
MAX_FILES_PER_PR=50                # Max files per PR (default: 50)
REVIEW_TIMEOUT=300                 # Review timeout in seconds (default: 300)

# Application Settings
LOG_LEVEL=INFO                     # Logging level (DEBUG|INFO|WARNING|ERROR|CRITICAL)
DEBUG=false                        # Enable debug mode (default: false)
API_HOST=0.0.0.0                   # API host (default: 0.0.0.0)
API_PORT=8000                      # API port (default: 8000)

# Database (optional)
DATABASE_URL=sqlite:///junior.db   # Database connection URL (default: SQLite)
```

**Configuration Validation:**
- Use `junior config-check` to validate your configuration
- Use `make config-check` as an alias
- The application will fail fast on startup if required config is missing

### Testing Strategy

**Test Structure:**
- Test files mirror `src/` directory structure
- `tests/conftest.py` provides shared fixtures and mocks
- Unit tests (default) - Fast, isolated tests with mocked dependencies
- Integration tests (marked) - End-to-end tests with real external dependencies

**Pytest Configuration (`pyproject.toml`):**
```python
markers = [
    "unit: marks tests as unit tests",
    "integration: marks tests as integration tests",
    "slow: marks tests as slow running",
]
```

**Common Test Patterns:**
```python
# Using fixtures from conftest.py
def test_something(mock_github_client, sample_pr_data):
    # mock_github_client is pre-configured
    # sample_pr_data contains realistic test data
    pass

# Marking integration tests
@pytest.mark.integration
async def test_real_api_call():
    # Requires real API keys in env
    pass

# Async testing with pytest-asyncio
@pytest.mark.asyncio
async def test_async_function():
    result = await some_async_function()
    assert result
```

**Key Testing Tools:**
- `pytest` - Test framework
- `pytest-asyncio` - Async test support
- `pytest-mock` - Mocking and spying (wraps unittest.mock)
- `pytest-cov` - Coverage reporting

**Test Data:**
- Realistic GitHub webhook payloads in fixtures
- Sample git diffs and file changes
- Mock API responses matching GitHub's actual format

**Coverage Configuration:**
- Target: `src/` directory only
- Excludes: tests, `__pycache__`, debug code, abstract methods
- Reports: XML (for CI) and terminal output

### Repository Analysis Pattern

**Overview:**
The `agent/tools.py` and `services/repository_service.py` implement intelligent repository analysis:

**Repository Operations (`services/git_client.py` using GitPython):**
- Temporary repository cloning to isolated directories
- Diff extraction between base and head branches
- File content retrieval at specific commits
- Automatic cleanup of temporary directories

**Project Type Detection (`services/repository_service.py`):**
```python
# Detected project types based on marker files
- Python: pyproject.toml, setup.py, requirements.txt
- Node.js: package.json, package-lock.json
- Java: pom.xml, build.gradle
- Go: go.mod, go.sum
- Rust: Cargo.toml
- Ruby: Gemfile, .gemspec
```

**Smart File Filtering:**
- Extension-based filtering (source code files prioritized)
- Size-based filtering (respects MAX_FILE_SIZE setting)
- Priority-based selection (changed files > new files > context files)
- Exclusion of binary files, generated code, and dependencies

**Repository Context Extraction:**
1. **Project Structure** - Directory layout, module organization
2. **Dependencies** - Detected from package files (package.json, pyproject.toml, etc.)
3. **Risk Factors** - Security files, config changes, migration files
4. **Framework Detection** - FastAPI, Django, React, Express, etc.

**Rate Limiting:**
- Throttled file operations (10 ops/second via asyncio-throttle)
- Prevents resource exhaustion on large repositories
- Configurable via REVIEW_TIMEOUT setting

### Logging Strategy

The system uses **structlog** for structured, machine-readable logging:

**Key Features:**
- **Structured data**: All logs include contextual information (repo, PR number, timing, etc.)
- **Machine-readable**: JSON output for production monitoring and alerting
- **Context binding**: Component-specific loggers with automatic context injection
- **Performance tracking**: Built-in timing and request correlation
- **Error correlation**: Trace errors across service boundaries with request IDs

**Log Levels (controlled by LOG_LEVEL env var):**
- `DEBUG` - Detailed debugging information (dev mode)
- `INFO` - General operational messages (default)
- `WARNING` - Warning messages for potential issues
- `ERROR` - Error messages for failures
- `CRITICAL` - Critical failures requiring immediate attention

**Best Practices:**
```python
import structlog
logger = structlog.get_logger(__name__)

# Good - descriptive context
logger.info("PR review started", repository=repo, pr_number=123, review_id=uuid)

# Bad - using 'event' as parameter name (reserved by structlog)
logger.info("processing", event=webhook_event)  # ❌ Don't do this

# Good - rename to avoid conflict
logger.info("processing", webhook_event=webhook_event)  # ✅ Do this
```

**Log Output:**
- Development: Pretty-printed to console with colors
- Production: JSON format to stdout (for log aggregation)
- Files: Optionally written to `logs/` directory (created by start.sh)

## CI/CD Pipeline

**GitHub Actions Workflows (`.github/workflows/`):**

**CI Pipeline (`ci.yml`)** - Runs on push to main/develop and all PRs:
1. **Test Job** (Matrix: Python 3.11, 3.12):
   - Install dependencies with uv
   - Run linting (ruff check + format check)
   - Run type checking (mypy)
   - Run tests with coverage
   - Upload coverage to Codecov

2. **Security Job**:
   - Run bandit (security linter for Python)
   - Run safety (dependency vulnerability scanner)
   - Upload security reports as artifacts

3. **Build Job** (needs: test, security):
   - Build Docker image with BuildKit
   - Cache layers for faster builds
   - No push (validation only)

4. **Integration Test Job** (needs: build):
   - Start PostgreSQL service container
   - Run integration tests marked with `@pytest.mark.integration`

5. **Release Job** (only on main branch):
   - Build Python package with uv
   - Upload package artifacts

**Deploy Pipeline (`deploy.yml`):**
- Triggered on release or manual dispatch
- Builds and pushes Docker image
- Deploys to configured environment

**Local CI Simulation:**
```bash
make ci  # Runs: lint, typecheck, test, coverage
```

## Dependencies and Tools

**Core Dependencies:**
```toml
# AI & LLM
langchain>=0.1.0              # LLM framework
langchain-openai>=0.1.0       # OpenAI integration
langchain-anthropic>=0.1.0    # Anthropic integration
langchain-community>=0.1.0    # Community integrations
langgraph>=0.1.0              # Graph-based workflows

# Web Framework
fastapi>=0.104.0              # Modern async web framework
uvicorn>=0.24.0               # ASGI server

# GitHub Integration
PyGithub>=2.1.0               # GitHub API client
gitpython>=3.1.0              # Git operations

# Data & Configuration
pydantic>=2.5.0               # Data validation
pydantic-settings>=2.0.0      # Settings management
python-dotenv>=1.0.0          # .env file support

# Utilities
structlog>=23.2.0             # Structured logging
typer>=0.9.0                  # CLI framework
rich>=13.7.0                  # Rich terminal output
aiohttp>=3.9.0                # Async HTTP client
httpx>=0.25.0                 # Modern HTTP client
diff-match-patch>=20230430    # Diff algorithms
asyncio-throttle>=1.0.0       # Rate limiting
mcp>=1.0.0                    # Model Context Protocol
```

**Development Dependencies:**
```toml
pytest>=7.4.0                 # Test framework
pytest-asyncio>=0.21.0        # Async test support
pytest-cov>=4.1.0             # Coverage plugin
pytest-mock>=3.12.0           # Mocking support
ruff>=0.1.0                   # Fast linter & formatter
mypy>=1.8.0                   # Static type checker
pre-commit>=3.6.0             # Git hooks framework
bandit                        # Security linter
safety                        # Dependency scanner
```

**Tool Configurations:**
- `ruff` - Replaces black, isort, flake8 (configured in pyproject.toml)
- `mypy` - Strict type checking enabled (disallow_untyped_defs=true)
- `pytest` - Strict markers and config validation
- `black` - Line length 88, Python 3.11 target (legacy, use ruff instead)
- `isort` - Black-compatible profile

## Development Conventions

**Code Style:**
- Line length: 88 characters (Black/Ruff standard)
- Type hints: Required for all function signatures (enforced by mypy)
- Imports: Sorted with isort/ruff (stdlib → third-party → local)
- Formatting: Automated with `ruff format` (or `make format`)
- Docstrings: Not strictly enforced but recommended for public APIs

**Python Version:**
- **Minimum**: Python 3.11
- **Tested**: Python 3.11, 3.12 (CI matrix)
- **Type hints**: Use modern syntax (`str | None` instead of `Optional[str]`)

**Async/Await:**
- Use async/await for I/O operations (GitHub API, file operations, etc.)
- Services are primarily async (follow existing patterns)
- Use `asyncio.gather()` for concurrent operations

**Error Handling:**
```python
# Catch specific exceptions, log with context
try:
    result = await github_client.get_pr(repo, pr_number)
except GitHubException as e:
    logger.error("Failed to fetch PR", repo=repo, pr_number=pr_number, error=str(e))
    raise

# Use Pydantic validation for data validation
from pydantic import BaseModel, ValidationError
try:
    data = ReviewComment(**raw_data)
except ValidationError as e:
    logger.error("Invalid review data", errors=e.errors())
    raise
```

**Naming Conventions:**
- Files: `snake_case.py`
- Classes: `PascalCase`
- Functions/variables: `snake_case`
- Constants: `UPPER_SNAKE_CASE`
- Private methods: `_leading_underscore`
- Test files: `test_*.py`

**Git Conventions:**
- Feature branches: `feature/description`
- Bug fixes: `fix/description`
- Commits: Conventional commits preferred (`feat:`, `fix:`, `docs:`, `refactor:`, etc.)

## Important Notes

**Key Architectural Principle:**
The system maintains separation between:
1. **General-purpose review agent** (for CLI use) - Flexible, user-driven reviews
2. **Specialized logical review agent** (for webhook automation) - Focused on logic, security, bugs

This allows different review criteria and workflows while sharing common infrastructure.

**Security Considerations:**
- Never commit API keys or secrets (use .env, excluded in .gitignore)
- Webhook signature verification is optional but **strongly recommended**
- Temporary repositories are cloned to `temp/` directory (auto-created, git-ignored)
- Use GITHUB_WEBHOOK_SECRET for production webhooks

**Performance Optimizations:**
- Repository operations use temporary directories (cleaned up automatically)
- File reading is throttled (10 ops/second) to prevent resource exhaustion
- Review comments limited to 20 most critical per PR
- Large files skipped (configurable via MAX_FILE_SIZE)

**Ignored Directories:**
- `helm/` - Kubernetes deployment files (not for code review)
- Standard ignores: `.git`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `node_modules`, `.venv`

## Troubleshooting

**Common Issues:**

1. **"No AI provider configured"**
   - Set either OPENAI_API_KEY or ANTHROPIC_API_KEY in .env

2. **"GitHub token missing or invalid"**
   - Ensure GITHUB_TOKEN is set with correct permissions (repo, pull_requests:write)

3. **Tests failing with "test-key" errors**
   - Set real API keys for integration tests (marked with @pytest.mark.integration)
   - Unit tests should work with mock keys

4. **Import errors**
   - Ensure PYTHONPATH includes src/: `export PYTHONPATH=$(pwd)/src`
   - Or use uv run: `uv run python -m junior.app`

5. **Port already in use**
   - Change API_PORT in .env or use --port flag: `junior webhook-server --port 8001`

**Getting Help:**
```bash
junior --help              # CLI help
make help                  # Makefile targets
python -m junior.app --help
```
