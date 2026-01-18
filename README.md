# SecureVault

A security-first vault application built with Python 3.11+.

## Features

- **Security-First Design**: Fail-closed architecture, no hardcoded secrets
- **Secure Logging**: Automatic secret filtering, rotating logs with tamper detection
- **Immutable Configuration**: Type-safe, environment-aware configuration
- **OS-Aware Paths**: Automatic platform-specific directory handling

## Installation

### Prerequisites

- Python 3.11 or higher
- pip (Python package manager)

### Setup

1. **Clone or navigate to the project directory:**
   ```bash
   cd SecureVaultX
   ```

2. **Create a virtual environment:**
   
   **Windows (PowerShell):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
   
   **Linux/macOS:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install the package in development mode:**
   ```bash
   pip install -e .
   ```

4. **Run the application:**
   ```bash
   python -m securevault.main
   # or use the console script:
   securevault
   ```

## Configuration

SecureVault uses environment variables for configuration (prefix: `SECUREVAULT_`):

| Variable | Description | Default |
|----------|-------------|---------|
| `SECUREVAULT_LOGGING__LEVEL` | Log level | `INFO` |
| `SECUREVAULT_PATHS__DATA_DIR` | Data directory | OS-specific |
| `SECUREVAULT_PATHS__LOG_DIR` | Log directory | OS-specific |

## Project Structure

```
securevault/
├── core/           # Core components (config, logging)
├── gui/            # GUI components (placeholder)
├── cli/            # CLI components (placeholder)
├── db/             # Database layer (placeholder)
├── security/       # Security utilities
└── utils/          # General utilities
```

## Development

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run type checking
mypy securevault

# Run linting
ruff check securevault

# Run security scan
bandit -r securevault
```

## License

MIT License
