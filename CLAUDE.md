# LlamaIndex Codebase Guide for AI Assistants

**Last Updated**: 2025-11-16
**Version**: 0.12.37

This document provides comprehensive guidance for AI assistants working with the LlamaIndex codebase. It covers architecture, conventions, workflows, and best practices to ensure effective code contributions.

---

## Table of Contents

1. [Repository Overview](#1-repository-overview)
2. [Monorepo Structure](#2-monorepo-structure)
3. [Development Environment](#3-development-environment)
4. [Code Organization Patterns](#4-code-organization-patterns)
5. [Development Workflows](#5-development-workflows)
6. [Testing Conventions](#6-testing-conventions)
7. [Code Quality Standards](#7-code-quality-standards)
8. [Integration Development](#8-integration-development)
9. [Common Tasks Guide](#9-common-tasks-guide)
10. [File Naming Conventions](#10-file-naming-conventions)
11. [Import Patterns](#11-import-patterns)
12. [Error Handling](#12-error-handling)
13. [Documentation Standards](#13-documentation-standards)
14. [Git Workflow](#14-git-workflow)
15. [CI/CD Pipeline](#15-cicd-pipeline)
16. [Troubleshooting](#16-troubleshooting)

---

## 1. Repository Overview

### Project Type
**Python Monorepo** - Single repository containing multiple related packages

### Purpose
Data framework for building LLM applications with Retrieval-Augmented Generation (RAG)

### Key Characteristics
- **Size**: ~807MB total, 300+ integration packages
- **Language**: Python 3.9-3.12
- **Package Manager**: `uv` (Rust-based, fast)
- **Build System**: Hatchling (PEP 517/518)
- **Test Framework**: pytest
- **Type Checking**: mypy (strict mode)

### Repository Root
```
/home/user/llama_index/
```

---

## 2. Monorepo Structure

### 2.1 Top-Level Layout

```
llama_index/
├── llama-index-core/              # Core framework (required)
├── llama-index-integrations/      # All integrations (optional)
│   ├── llms/                      # LLM providers
│   ├── embeddings/                # Embedding models
│   ├── vector_stores/             # Vector databases
│   ├── readers/                   # Data loaders
│   ├── graph_stores/              # Graph databases
│   ├── agent/                     # Agent integrations
│   ├── callbacks/                 # Callback handlers
│   ├── extractors/                # Information extractors
│   ├── indices/                   # Index types
│   ├── multi_modal_llms/          # Multi-modal models
│   ├── postprocessor/             # Post-processors
│   ├── program/                   # Program integrations
│   ├── question_gen/              # Question generators
│   └── tools/                     # Tool integrations
├── llama-index-packs/             # Pre-built templates (63 packs)
├── llama-index-networks/          # Distributed systems support
├── llama-index-cli/               # Command-line interface
├── llama-index-legacy/            # Deprecated code
├── docs/                          # Documentation (MkDocs/Sphinx)
├── .github/workflows/             # CI/CD pipelines
├── pyproject.toml                 # Root project config
├── README.md                      # Project overview
├── CONTRIBUTING.md                # Contribution guidelines
└── UPDATES.md                     # Repository status report
```

### 2.2 Core Package Structure

**Location**: `/home/user/llama_index/llama-index-core/`

```
llama-index-core/
├── llama_index/
│   └── core/                      # Main package namespace
│       ├── __init__.py            # Public API exports
│       ├── agent/                 # Agent implementations
│       ├── base/                  # Base classes
│       ├── callbacks/             # Callback system
│       ├── chat_engine/           # Chat interfaces
│       ├── data_structs/          # Data structures
│       ├── embeddings/            # Embedding interfaces
│       ├── extractors/            # Information extraction
│       ├── graph_stores/          # Graph store interfaces
│       ├── indices/               # Index implementations
│       ├── ingestion/             # Data ingestion pipeline
│       ├── llms/                  # LLM interfaces
│       ├── memory/                # Memory systems
│       ├── node_parser/           # Document parsing
│       ├── objects/               # Object abstractions
│       ├── postprocessor/         # Result post-processing
│       ├── program/               # Program synthesis
│       ├── prompts/               # Prompt templates
│       ├── query_engine/          # Query processing
│       ├── query_pipeline/        # Query pipelines
│       ├── readers/               # Reader interfaces
│       ├── response_synthesizers/ # Response generation
│       ├── retrievers/            # Retrieval systems
│       ├── schema/                # Core schemas
│       ├── selectors/             # Selection logic
│       ├── storage/               # Storage abstractions
│       ├── tools/                 # Tool interfaces
│       ├── utils.py               # Utility functions
│       └── vector_stores/         # Vector store interfaces
├── tests/                         # Test suite
│   ├── agent/                     # Agent tests
│   ├── embeddings/                # Embedding tests
│   ├── indices/                   # Index tests
│   ├── llms/                      # LLM tests
│   ├── ...                        # (mirrors core structure)
│   └── conftest.py                # Pytest fixtures
├── pyproject.toml                 # Package configuration
└── README.md                      # Package documentation
```

### 2.3 Integration Package Structure

**Location**: `/home/user/llama_index/llama-index-integrations/<type>/llama-index-<type>-<name>/`

**Example**: `/home/user/llama_index/llama-index-integrations/llms/llama-index-llms-openai/`

```
llama-index-llms-openai/
├── llama_index/
│   └── llms/                      # Integration namespace
│       └── openai/                # Provider-specific code
│           ├── __init__.py        # Public exports
│           ├── base.py            # Main implementation
│           └── utils.py           # Helper functions
├── tests/                         # Integration tests
│   ├── test_llms_openai.py        # Main tests
│   └── conftest.py                # Test fixtures
├── pyproject.toml                 # Package config
├── README.md                      # Integration docs
└── BUILD                          # Build configuration
```

---

## 3. Development Environment

### 3.1 Prerequisites

**Required**:
- Python 3.9, 3.10, 3.11, or 3.12
- `uv` package manager
- Git

**Optional**:
- Docker (for containerized testing)
- Pre-commit (installed automatically)

### 3.2 Initial Setup

```bash
# 1. Clone the repository
git clone https://github.com/run-llama/llama_index.git
cd llama_index

# 2. Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 3. Setup global environment (for pre-commit hooks)
uv sync

# 4. Install pre-commit hooks
uv run pre-commit install
```

### 3.3 Working on a Specific Package

```bash
# Navigate to the package directory
cd llama-index-core
# OR
cd llama-index-integrations/llms/llama-index-llms-openai

# Create virtual environment (optional, uv handles this)
uv venv

# Activate virtual environment (optional)
source .venv/bin/activate

# Run tests
uv run -- pytest

# Run specific test
uv run -- pytest tests/test_specific.py::test_function

# Run with coverage
uv run -- pytest --cov=llama_index
```

### 3.4 Package Manager: uv

**Why uv?**
- 10-100x faster than pip/poetry
- Rust-based, highly reliable
- Handles virtual environments automatically
- Compatible with standard Python packaging

**Common Commands**:
```bash
uv sync                    # Install all dependencies
uv add <package>           # Add dependency
uv remove <package>        # Remove dependency
uv run <command>           # Run command in venv
uv pip install <package>   # Install package
uv pip list                # List packages
```

---

## 4. Code Organization Patterns

### 4.1 Namespace Pattern

LlamaIndex uses a **namespace package** pattern:

- **Core imports**: Include `.core.` in path
- **Integration imports**: Omit `.core.`

**Examples**:
```python
# Core framework components
from llama_index.core.llms import LLM
from llama_index.core.embeddings import BaseEmbedding
from llama_index.core.vector_stores import VectorStore
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# Integration components (no 'core')
from llama_index.llms.openai import OpenAI
from llama_index.llms.anthropic import Anthropic
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.vector_stores.pinecone import PineconeVectorStore
```

### 4.2 Base Class Pattern

Most components inherit from base classes in `llama-index-core`:

```python
# Base classes in core
llama_index.core.llms.LLM                    # LLM base
llama_index.core.embeddings.BaseEmbedding    # Embedding base
llama_index.core.vector_stores.VectorStore   # Vector store base
llama_index.core.readers.BaseReader          # Reader base
llama_index.core.node_parser.NodeParser      # Parser base

# Integrations implement these interfaces
from llama_index.core.llms import LLM

class OpenAI(LLM):
    """OpenAI LLM implementation."""

    def complete(self, prompt: str, **kwargs) -> str:
        # Implementation
        pass

    async def acomplete(self, prompt: str, **kwargs) -> str:
        # Async implementation
        pass
```

### 4.3 Module Organization

**File Structure**:
```python
# __init__.py - Public API surface
from llama_index.llms.openai.base import OpenAI

__all__ = ["OpenAI"]

# base.py - Main implementation
class OpenAI(LLM):
    """OpenAI implementation."""
    pass

# utils.py - Helper functions
def resolve_openai_credentials(...) -> dict:
    """Helper to resolve credentials."""
    pass
```

---

## 5. Development Workflows

### 5.1 Feature Development Workflow

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Navigate to Package**
   ```bash
   cd llama-index-core  # or relevant integration package
   ```

3. **Make Changes**
   - Edit code
   - Add/update tests
   - Update documentation

4. **Run Tests Locally**
   ```bash
   uv run -- pytest
   ```

5. **Run Linters**
   ```bash
   # At repository root
   uv run make lint

   # Or run pre-commit manually
   uv run pre-commit run --all-files
   ```

6. **Check Type Hints**
   ```bash
   uv run mypy llama_index/
   ```

7. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: Add your feature description"
   ```

8. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   # Then create PR on GitHub
   ```

### 5.2 Bug Fix Workflow

1. **Create Bug Fix Branch**
   ```bash
   git checkout -b fix/issue-description
   ```

2. **Write Failing Test First** (TDD approach)
   ```python
   # tests/test_feature.py
   def test_bug_reproduction():
       """Test that reproduces the bug."""
       # This should fail initially
       assert buggy_function() == expected_result
   ```

3. **Fix the Bug**
   - Modify implementation
   - Verify test now passes

4. **Ensure No Regressions**
   ```bash
   uv run -- pytest
   ```

5. **Commit and Push**
   ```bash
   git commit -m "fix: Resolve issue with X"
   git push origin fix/issue-description
   ```

### 5.3 Adding New Integration

**Step-by-Step**:

1. **Choose Integration Type**
   - LLM, embedding, vector store, reader, etc.

2. **Create Package Directory**
   ```bash
   cd llama-index-integrations/<type>
   mkdir llama-index-<type>-<provider>
   cd llama-index-<type>-<provider>
   ```

3. **Copy Template Structure**
   ```
   llama-index-<type>-<provider>/
   ├── llama_index/
   │   └── <type>/
   │       └── <provider>/
   │           ├── __init__.py
   │           └── base.py
   ├── tests/
   │   └── test_<type>_<provider>.py
   ├── pyproject.toml
   ├── README.md
   └── BUILD
   ```

4. **Implement Base Class**
   ```python
   # base.py
   from llama_index.core.<type> import Base<Type>

   class <Provider><Type>(Base<Type>):
       """<Provider> implementation of <Type>."""

       def __init__(self, **kwargs):
           super().__init__(**kwargs)

       def required_method(self, ...):
           # Implementation
           pass
   ```

5. **Write Tests** (see Testing section)

6. **Update Documentation**
   - README.md in package
   - Docstrings in code
   - Examples

7. **Submit PR**

---

## 6. Testing Conventions

### 6.1 Test Structure

**Location**: Tests mirror source structure

```
llama-index-core/
├── llama_index/core/llms/base.py
└── tests/llms/test_base.py

llama-index-integrations/llms/llama-index-llms-openai/
├── llama_index/llms/openai/base.py
└── tests/test_llms_openai.py
```

### 6.2 Test Naming

```python
# tests/test_<module>.py

def test_<function>_<scenario>():
    """Test that <function> does <expected behavior> when <scenario>."""
    pass

# Examples:
def test_openai_complete_success():
    """Test that OpenAI.complete returns response on success."""
    pass

def test_openai_complete_handles_rate_limit():
    """Test that OpenAI.complete retries on rate limit."""
    pass

async def test_openai_acomplete_async():
    """Test that OpenAI.acomplete works asynchronously."""
    pass
```

### 6.3 Mocking External Services

**Always mock external API calls in tests:**

```python
import pytest
from unittest.mock import Mock, patch

@patch('llama_index.llms.openai.base.OpenAI._client')
def test_openai_with_mock(mock_client):
    """Test OpenAI with mocked client."""
    # Setup mock
    mock_client.completions.create.return_value = Mock(
        choices=[Mock(text="mocked response")]
    )

    # Test
    llm = OpenAI(api_key="fake-key")
    response = llm.complete("test prompt")

    # Verify
    assert response == "mocked response"
    mock_client.completions.create.assert_called_once()
```

### 6.4 Fixtures

**Location**: `tests/conftest.py`

```python
# tests/conftest.py
import pytest

@pytest.fixture
def sample_documents():
    """Provide sample documents for testing."""
    from llama_index.core.schema import Document
    return [
        Document(text="Sample document 1"),
        Document(text="Sample document 2"),
    ]

@pytest.fixture
def mock_llm():
    """Provide a mock LLM for testing."""
    from llama_index.core.llms import MockLLM
    return MockLLM()
```

### 6.5 Running Tests

```bash
# Run all tests in package
uv run -- pytest

# Run specific test file
uv run -- pytest tests/test_specific.py

# Run specific test function
uv run -- pytest tests/test_file.py::test_function

# Run with coverage
uv run -- pytest --cov=llama_index --cov-report=html

# Run with verbose output
uv run -- pytest -v

# Run async tests
uv run -- pytest -v tests/test_async.py

# Run in parallel (8 workers)
uv run -- pytest -n 8
```

### 6.6 Coverage Requirements

**Minimum**: 50% code coverage (CI enforced)

**Best Practice**: Aim for 80%+ on new code

**Check Coverage**:
```bash
uv run -- pytest --cov=llama_index --cov-report=term-missing
```

---

## 7. Code Quality Standards

### 7.1 Type Hints (Required)

**All functions must have type hints:**

```python
from typing import List, Optional, Dict, Any

def process_documents(
    documents: List[Document],
    metadata: Optional[Dict[str, Any]] = None
) -> VectorStoreIndex:
    """Process documents and create index.

    Args:
        documents: List of documents to process
        metadata: Optional metadata to attach

    Returns:
        VectorStoreIndex created from documents
    """
    # Implementation
    pass
```

**Configuration**: `pyproject.toml`
```toml
[tool.mypy]
disallow_untyped_defs = true
ignore_missing_imports = true
python_version = "3.9"
```

**Check Types**:
```bash
uv run mypy llama_index/
```

### 7.2 Code Formatting

**Tool**: Black (automatically applied via pre-commit)

**Configuration**: Default Black settings with Jupyter support

**Manual Format**:
```bash
uv run black llama_index/
```

### 7.3 Linting

**Tool**: Ruff (fast Python linter)

**Configuration**: `pyproject.toml` (see lines 115-214)

**Key Rules**:
- Google-style docstrings
- No unused imports (F401)
- No undefined names
- PEP 8 compliance (with exceptions)
- Type annotation requirements

**Run Linter**:
```bash
uv run ruff check llama_index/

# Auto-fix issues
uv run ruff check --fix llama_index/
```

### 7.4 Docstrings

**Style**: Google format

```python
def function_name(param1: str, param2: int = 10) -> bool:
    """Short one-line summary.

    Longer description if needed. Explain what the function does,
    not how it does it.

    Args:
        param1: Description of param1
        param2: Description of param2. Defaults to 10.

    Returns:
        Description of return value

    Raises:
        ValueError: When param1 is empty

    Examples:
        >>> function_name("test", 20)
        True
    """
    pass
```

### 7.5 Pre-commit Hooks

**Automatically run on `git commit`**:

1. Black formatting
2. Ruff linting
3. Mypy type checking
4. Codespell (spell checking)
5. TOML file formatting
6. Trailing whitespace removal
7. End of file fixes
8. YAML validation
9. Large file prevention
10. Merge conflict detection

**Manual Run**:
```bash
uv run pre-commit run --all-files
```

---

## 8. Integration Development

### 8.1 LLM Integration Template

**File**: `llama_index/llms/<provider>/base.py`

```python
from typing import Any, Sequence
from llama_index.core.base.llms.types import (
    ChatMessage,
    ChatResponse,
    CompletionResponse,
)
from llama_index.core.llms import LLM


class ProviderLLM(LLM):
    """Provider LLM implementation.

    Args:
        api_key: API key for provider
        model: Model name to use
        temperature: Sampling temperature
    """

    model: str = "default-model"
    temperature: float = 0.7
    api_key: str = ""

    def __init__(self, **kwargs: Any) -> None:
        """Initialize the Provider LLM."""
        super().__init__(**kwargs)
        # Initialize client

    @property
    def metadata(self) -> dict:
        """Return LLM metadata."""
        return {
            "model": self.model,
            "temperature": self.temperature,
        }

    def complete(self, prompt: str, **kwargs: Any) -> CompletionResponse:
        """Complete a prompt."""
        # Implementation
        pass

    def chat(self, messages: Sequence[ChatMessage], **kwargs: Any) -> ChatResponse:
        """Chat with messages."""
        # Implementation
        pass

    async def acomplete(self, prompt: str, **kwargs: Any) -> CompletionResponse:
        """Async complete."""
        # Implementation
        pass

    async def achat(self, messages: Sequence[ChatMessage], **kwargs: Any) -> ChatResponse:
        """Async chat."""
        # Implementation
        pass
```

### 8.2 Vector Store Integration Template

```python
from typing import List, Optional, Any
from llama_index.core.vector_stores import VectorStore
from llama_index.core.schema import BaseNode, VectorStoreQuery, VectorStoreQueryResult


class ProviderVectorStore(VectorStore):
    """Provider vector store implementation."""

    def __init__(
        self,
        api_key: str,
        index_name: str,
        **kwargs: Any,
    ) -> None:
        """Initialize vector store."""
        super().__init__(**kwargs)
        # Initialize client

    def add(self, nodes: List[BaseNode], **kwargs: Any) -> List[str]:
        """Add nodes to index."""
        pass

    def delete(self, ref_doc_id: str, **kwargs: Any) -> None:
        """Delete by document ID."""
        pass

    def query(self, query: VectorStoreQuery, **kwargs: Any) -> VectorStoreQueryResult:
        """Query the index."""
        pass

    def clear(self) -> None:
        """Clear all data."""
        pass
```

### 8.3 Reader Integration Template

```python
from typing import List
from llama_index.core.readers import BaseReader
from llama_index.core.schema import Document


class ProviderReader(BaseReader):
    """Provider data reader implementation."""

    def __init__(self, api_key: str, **kwargs: Any) -> None:
        """Initialize reader."""
        super().__init__(**kwargs)
        # Initialize client

    def load_data(self, **kwargs: Any) -> List[Document]:
        """Load data from provider."""
        # Implementation
        pass

    def lazy_load_data(self, **kwargs: Any):
        """Lazy load data (for large datasets)."""
        # Yield documents one at a time
        pass
```

### 8.4 Integration Testing

```python
# tests/test_<type>_<provider>.py
import pytest
from unittest.mock import Mock, patch


def test_provider_initialization():
    """Test that provider initializes correctly."""
    provider = Provider(api_key="test-key")
    assert provider.api_key == "test-key"


@patch('provider.client.ProviderClient')
def test_provider_main_function(mock_client):
    """Test main functionality with mocked client."""
    # Setup mock
    mock_client.return_value.method.return_value = "mocked"

    # Test
    provider = Provider(api_key="test-key")
    result = provider.main_function()

    # Verify
    assert result == "expected"
    mock_client.assert_called_once()
```

---

## 9. Common Tasks Guide

### 9.1 Add a New LLM Model to Existing Integration

**Example**: Adding Claude 4 to Anthropic integration

```python
# llama_index/llms/anthropic/base.py

# 1. Add model to constants
CLAUDE_MODELS = {
    "claude-3-opus": {...},
    "claude-3-sonnet": {...},
    "claude-4-opus": {  # NEW
        "context_window": 200000,
        "max_tokens": 8192,
    },
}

# 2. Update model field validation (if needed)
class Anthropic(LLM):
    model: str = "claude-3-sonnet"

    @validator("model")
    def validate_model(cls, v):
        if v not in CLAUDE_MODELS:
            raise ValueError(f"Invalid model: {v}")
        return v

# 3. Add tests
def test_claude_4_initialization():
    """Test Claude 4 model initialization."""
    llm = Anthropic(model="claude-4-opus", api_key="test")
    assert llm.model == "claude-4-opus"
```

### 9.2 Fix a Parsing Bug

**Example**: Fixing QueryFusionRetriever code block parsing

```python
# Original buggy code
def parse_response(response: str) -> str:
    return response

# Fixed code
def parse_response(response: str) -> str:
    """Parse LLM response, removing code block markers if present."""
    # Strip markdown code block backticks
    response = response.strip()
    if response.startswith("```"):
        # Remove opening ```
        response = response.split("\n", 1)[1] if "\n" in response else ""
    if response.endswith("```"):
        # Remove closing ```
        response = response.rsplit("\n", 1)[0] if "\n" in response else response
    return response.strip()

# Add test
def test_parse_response_strips_code_blocks():
    """Test that parse_response removes markdown code blocks."""
    response = "```\nactual content\n```"
    result = parse_response(response)
    assert result == "actual content"
```

### 9.3 Add New Index Type

1. Create index class in `llama-index-core/llama_index/core/indices/`
2. Inherit from `BaseIndex`
3. Implement required methods: `_build_index_from_nodes`, `_insert`, `_delete_node`
4. Add to `__init__.py` exports
5. Write comprehensive tests
6. Document in `docs/`

### 9.4 Update Dependencies

```bash
# Navigate to package
cd llama-index-core

# Add dependency
uv add package-name

# Add dev dependency
uv add --dev package-name

# Update dependency
uv add package-name@latest

# Remove dependency
uv remove package-name

# Sync all dependencies
uv sync
```

### 9.5 Debug Failing Tests

```bash
# Run with verbose output
uv run -- pytest -vv tests/test_failing.py

# Run with print statements visible
uv run -- pytest -s tests/test_failing.py

# Run with debugger
uv run -- pytest --pdb tests/test_failing.py

# Run and stop on first failure
uv run -- pytest -x tests/

# Show local variables on failure
uv run -- pytest -l tests/test_failing.py
```

---

## 10. File Naming Conventions

### 10.1 Python Files

- **Snake case**: `file_name.py`
- **Test files**: `test_<module>.py`
- **Private modules**: `_internal.py`

### 10.2 Directory Names

- **Snake case**: `directory_name/`
- **Package names**: Match PyPI naming
  - `llama-index-core` (PyPI)
  - `llama_index.core` (import)

### 10.3 Class Names

- **PascalCase**: `ClassName`
- **Descriptive**: `OpenAI`, `VectorStoreIndex`, `SimpleDirectoryReader`

### 10.4 Function Names

- **Snake case**: `function_name()`
- **Descriptive**: `load_data()`, `create_index()`, `get_response()`

---

## 11. Import Patterns

### 11.1 Core vs Integration Imports

```python
# CORRECT - Core framework
from llama_index.core import VectorStoreIndex
from llama_index.core.llms import LLM
from llama_index.core.schema import Document

# CORRECT - Integrations (no 'core')
from llama_index.llms.openai import OpenAI
from llama_index.vector_stores.pinecone import PineconeVectorStore

# INCORRECT - Don't mix
from llama_index.core.llms.openai import OpenAI  # Wrong!
from llama_index.llms.core import LLM  # Wrong!
```

### 11.2 Import Order

```python
# 1. Standard library
import os
from typing import List, Optional

# 2. Third-party
import pandas as pd
from pydantic import BaseModel

# 3. LlamaIndex core
from llama_index.core import VectorStoreIndex
from llama_index.core.schema import Document

# 4. LlamaIndex integrations
from llama_index.llms.openai import OpenAI

# 5. Local/relative imports
from .utils import helper_function
```

### 11.3 Type Imports

```python
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    # Import types only for type checking (avoid circular imports)
    from llama_index.core.indices import VectorStoreIndex
```

---

## 12. Error Handling

### 12.1 Exception Patterns

```python
# Use specific exceptions
from llama_index.core.exceptions import (
    LlamaIndexError,
    InvalidInputError,
    RetrieverError,
)

# Raise with helpful messages
if not documents:
    raise InvalidInputError(
        "Documents list is empty. Please provide at least one document."
    )

# Chain exceptions
try:
    result = external_call()
except ExternalError as e:
    raise RetrieverError(
        f"Failed to retrieve from {source}: {str(e)}"
    ) from e
```

### 12.2 Validation

```python
from pydantic import validator, Field

class MyClass(BaseModel):
    """My class with validation."""

    api_key: str = Field(..., description="API key")
    temperature: float = Field(0.7, ge=0.0, le=2.0)

    @validator("api_key")
    def validate_api_key(cls, v):
        """Validate API key is not empty."""
        if not v or not v.strip():
            raise ValueError("API key cannot be empty")
        return v.strip()
```

### 12.3 Graceful Degradation

```python
# Provide fallbacks
try:
    from optional_dependency import feature
    HAS_FEATURE = True
except ImportError:
    HAS_FEATURE = False

def use_feature():
    if not HAS_FEATURE:
        raise ImportError(
            "Feature requires 'optional_dependency'. "
            "Install with: pip install optional_dependency"
        )
    return feature()
```

---

## 13. Documentation Standards

### 13.1 Module Docstrings

```python
"""Module for <purpose>.

This module provides <functionality>. It includes:
- Feature 1
- Feature 2

Example:
    >>> from llama_index.module import Class
    >>> instance = Class()
    >>> result = instance.method()
"""
```

### 13.2 README Structure

Each integration should have:

```markdown
# Package Name

Brief description

## Installation

\`\`\`bash
pip install llama-index-<type>-<provider>
\`\`\`

## Usage

\`\`\`python
from llama_index.<type>.<provider> import Provider
# Example code
\`\`\`

## API Reference

Link to docs

## Examples

- Example 1
- Example 2

## Configuration

Available parameters

## Dependencies

Required packages
```

### 13.3 Changelog

Keep `CHANGELOG.md` or update release notes with:
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `refactor:` Code refactoring
- `test:` Test additions/changes
- `chore:` Maintenance tasks

---

## 14. Git Workflow

### 14.1 Branch Naming

```
feature/<description>      # New features
fix/<issue-description>    # Bug fixes
docs/<description>         # Documentation
refactor/<description>     # Code refactoring
test/<description>         # Test additions
chore/<description>        # Maintenance
```

### 14.2 Commit Messages

**Format**: `<type>: <description>`

```
feat: Add Claude 4 support to Anthropic integration
fix: Resolve QueryFusionRetriever parsing issue
docs: Update OpenAI integration README
refactor: Simplify vector store interface
test: Add tests for Ollama integration
chore: Update dependencies to latest versions
```

**Best Practices**:
- Use imperative mood ("Add" not "Added")
- Keep first line under 50 characters
- Add body with details if needed
- Reference issues: `Fixes #123`

### 14.3 Pull Request Process

1. **Create PR** with descriptive title
2. **Fill out template** (if provided)
3. **Link related issues**
4. **Ensure CI passes**:
   - All tests pass
   - Linting passes
   - Type checking passes
   - Coverage >= 50%
5. **Request review** from maintainers
6. **Address feedback**
7. **Squash and merge** (typically)

---

## 15. CI/CD Pipeline

### 15.1 GitHub Actions Workflows

**Location**: `.github/workflows/`

**Active Workflows**:

1. **unit_test.yml**
   - Triggers: PR, push to main
   - Matrix: Ubuntu + Windows, Python 3.12
   - Runs: All tests with coverage
   - Requirement: 50% minimum coverage

2. **lint.yml**
   - Triggers: PR, push
   - Runs: Ruff, Black, Codespell
   - Auto-fix: No

3. **core-typecheck.yml**
   - Triggers: PR to core package
   - Runs: mypy strict type checking
   - Requirement: No type errors

4. **build_package.yml**
   - Triggers: PR, push
   - Runs: Package build verification
   - Creates: Wheel + source dist

5. **publish_release.yml**
   - Triggers: Git tag `v*`
   - Publishes: To PyPI automatically
   - Requires: All tests passing

6. **codeql.yml**
   - Triggers: Schedule + PR
   - Runs: Security analysis
   - Language: Python

### 15.2 CI Success Criteria

For PR to merge:
- ✅ All tests pass (Ubuntu + Windows)
- ✅ Code coverage >= 50%
- ✅ Linting passes (ruff, black)
- ✅ Type checking passes (mypy)
- ✅ No merge conflicts
- ✅ Approved by maintainer

### 15.3 Local Pre-CI Checks

Before pushing:
```bash
# Run full pre-commit suite
uv run pre-commit run --all-files

# Run tests with coverage
uv run -- pytest --cov=llama_index --cov-report=term-missing

# Type check
uv run mypy llama_index/

# Lint
uv run ruff check llama_index/

# Format
uv run black llama_index/
```

---

## 16. Troubleshooting

### 16.1 Common Issues

**Issue**: Import errors after installation
```bash
# Solution: Ensure virtual environment is activated
source .venv/bin/activate

# Or use uv run
uv run python script.py
```

**Issue**: Tests fail with "module not found"
```bash
# Solution: Install package in editable mode
uv pip install -e .

# Or run tests with uv
uv run -- pytest
```

**Issue**: Pre-commit hooks fail
```bash
# Solution: Update hooks
uv run pre-commit autoupdate

# Re-run
uv run pre-commit run --all-files
```

**Issue**: Mypy type errors
```bash
# Solution: Check mypy configuration in pyproject.toml
# Add type ignores if necessary (sparingly)
result = function()  # type: ignore[arg-type]
```

**Issue**: Coverage below 50%
```bash
# Solution: Add more tests
# Check missing coverage
uv run -- pytest --cov=llama_index --cov-report=html
# Open htmlcov/index.html in browser
```

### 16.2 Getting Help

1. **Check Documentation**: https://docs.llamaindex.ai
2. **Search Issues**: GitHub issues for similar problems
3. **Discord Community**: https://discord.gg/dGcwcsnxhU
4. **Create Issue**: With reproducible example

### 16.3 Debugging Tips

**Enable Debug Logging**:
```python
import logging
logging.basicConfig(level=logging.DEBUG)

# LlamaIndex specific
from llama_index.core import set_global_handler
set_global_handler("simple")
```

**Use Interactive Debugger**:
```python
# Add breakpoint in code
import pdb; pdb.set_trace()

# Or use built-in
breakpoint()
```

**Inspect Objects**:
```python
# Check available attributes
print(dir(object))

# Check type
print(type(object))

# Inspect source
import inspect
print(inspect.getsource(function))
```

---

## Quick Reference Card

### Essential Commands

```bash
# Setup
uv sync                              # Install dependencies
uv run pre-commit install            # Install hooks

# Development
cd llama-index-<package>             # Navigate to package
uv run -- pytest                     # Run tests
uv run -- pytest -v -s               # Verbose with prints
uv run black llama_index/            # Format code
uv run ruff check llama_index/       # Lint code
uv run mypy llama_index/             # Type check

# Testing
uv run -- pytest --cov               # With coverage
uv run -- pytest -n 8                # Parallel (8 workers)
uv run -- pytest --pdb               # With debugger
uv run -- pytest -k test_name        # Run specific test

# Git
git checkout -b feature/name         # Create branch
git commit -m "feat: description"    # Commit
git push origin feature/name         # Push
```

### Key File Locations

```
/home/user/llama_index/
├── llama-index-core/                # Core framework
├── llama-index-integrations/        # All integrations
├── pyproject.toml                   # Root config
├── CONTRIBUTING.md                  # Contribution guide
└── UPDATES.md                       # Status report
```

### Import Patterns

```python
# Core
from llama_index.core import VectorStoreIndex
from llama_index.core.llms import LLM

# Integrations
from llama_index.llms.openai import OpenAI
from llama_index.vector_stores.pinecone import PineconeVectorStore
```

### Test Structure

```python
def test_function_scenario():
    """Test that function does X when Y."""
    # Arrange
    setup = create_test_data()

    # Act
    result = function(setup)

    # Assert
    assert result == expected
```

---

**Document Maintained By**: LlamaIndex Community
**Last Updated**: 2025-11-16
**For Updates**: Check UPDATES.md for repository status changes
