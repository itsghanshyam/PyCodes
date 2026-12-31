# Python Virtual Environments — Practical Learning

## Overview

This project is part of my Python learning journey. Its purpose is to understand Python virtual environments, dependency isolation, package management and reproducible development environments through practical implementation.

## Project Structure

```text
pytest/
├── README.md
├── ai_project/
│   ├── .gitignore
│   ├── main.py
│   └── requirements.txt
└── security_project/
    ├── main.py
    └── requirements.txt
```

Virtual environment folders are excluded from Git.

## Project Dependencies

| Dependency | AI Project | Security Project |
|---|---|---|
| Requests | 2.31.0 | 2.32.5 |
| NumPy | 2.6.0 | — |
| Pytest | — | 9.2.0 |

Both projects use separate virtual environments to prevent dependency conflicts.

## Setup and Execution

### 1. Navigate to the project

```bash
cd ai_project
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

### 3. Activate the environment (Linux/WSL)

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the program

```bash
python main.py
```

### 6. Deactivate the environment

```bash
deactivate
```

Repeat the same process for `security_project`.

## Expected Results

**AI Project:**

```text
Requests Version: 2.31.0
```

**Security Project:**

```text
Requests Version: 2.32.5
```

These results demonstrate that different versions of the same package can coexist in separate virtual environments.

## Concepts Practised

- Creating and activating Python virtual environments.
- Installing specific package versions using pip.
- Managing independent project dependencies.
- Exporting dependencies using `pip freeze`.
- Restoring dependencies using `requirements.txt`.
- Deleting and recreating virtual environments.
- Managing ignored files using `.gitignore`.
- Verifying ignored files using `git check-ignore`.
- Troubleshooting Python interpreter commands in WSL.

## Key Learnings

- Virtual environments prevent dependency conflicts between projects.
- Changing directories does not automatically switch the active environment.
- Python uses the packages available to the interpreter executing the program.
- Virtual environments can be recreated using dependency files.
- Virtual environment folders should not be committed to GitHub.

## Git Best Practices

```gitignore
.venv/
__pycache__/
.pytest_cache/
.env
```

## Technologies Used

- Python
- venv
- pip
- Git and GitHub
- WSL
- Visual Studio Code

## References

- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [Pytest Documentation](https://docs.pytest.org/)
- [Python Packaging Guide](https://packaging.python.org/)

---

Part of my **PyCodes — Python Learning Journey**, documenting my progress through hands-on exercises and practical software engineering concepts.