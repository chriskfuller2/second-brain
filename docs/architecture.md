# Module Dependency Map

Arrows show **import direction** (A → B means A imports from B).
Dashed arrows show pytest **fixture injection** — not a Python import, but changing `conftest.py` will affect every test.

No circular dependencies were found.

```mermaid
flowchart LR
    subgraph entry["Entry Points"]
        MAIN["__main__.py"]
        SERVE["scripts/serve_docs.py"]
    end

    subgraph pkg["second_brain (src/)"]
        CLI["cli.py"]
        APP["app.py"]
        NOTES["notes.py"]
    end

    subgraph testgroup["Tests"]
        CONF["conftest.py"]
        TAPP["test_app.py"]
        TCLI["test_cli.py"]
        TNOTES["test_notes.py"]
    end

    subgraph deps["External / stdlib"]
        CLICK(["click"])
        LOGURU(["loguru"])
        PYTEST(["pytest"])
        STDLIB(["stdlib"])
    end

    %% Entry points
    MAIN --> CLI
    SERVE --> STDLIB

    %% Core package
    CLI --> APP
    CLI --> NOTES
    CLI --> CLICK
    CLI --> STDLIB
    APP --> LOGURU
    APP --> STDLIB
    NOTES --> STDLIB

    %% Tests
    TAPP --> APP
    TAPP --> PYTEST
    TCLI --> CLI
    TCLI --> CLICK
    TCLI --> PYTEST
    TNOTES --> NOTES
    TNOTES --> PYTEST
    CONF --> PYTEST

    %% conftest autouse fixture injection (not a direct import)
    CONF -.->|fixtures| TAPP
    CONF -.->|fixtures| TCLI
    CONF -.->|fixtures| TNOTES
```

## What you can safely change

| Module | Safe to change? | Downstream impact |
|---|---|---|
| `notes.py` | Yes — pure stdlib, no internal deps | `cli.py`, `test_notes.py` |
| `app.py` | Yes — only imports `loguru` + stdlib | `cli.py`, `test_app.py` |
| `cli.py` | With care | `__main__.py`, `test_cli.py` |
| `conftest.py` | With care | All three test files via fixtures |
| `__main__.py` | Yes — thin entry point | Nothing imports it |
| `scripts/serve_docs.py` | Yes — isolated, stdlib only | Nothing imports it |

`notes.py` and `app.py` are the safest to refactor: they are leaf nodes within the package and only the modules one level up depend on them.
