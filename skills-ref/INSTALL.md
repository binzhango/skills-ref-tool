# Installation Guide

## Using uv (Recommended)

Install globally using uv:

```bash
uv tool install .
```

Or install from a git repository:

```bash
uv tool install git+https://github.com/your-username/skills-ref.git
```

## Usage

After installation, the `skills-ref` command will be available globally:

```bash
# Validate a skill
skills-ref validate path/to/skill

# Read skill properties
skills-ref read-properties path/to/skill

# Generate prompt XML
skills-ref to-prompt path/to/skill1 path/to/skill2

# Show help
skills-ref --help
```

## Development

For development, use uv to create a virtual environment and install in editable mode:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
uv pip install -e .
```

## Legacy Installation (pip)

If you prefer using pip:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```