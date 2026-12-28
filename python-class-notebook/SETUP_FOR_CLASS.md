# Python setup demo (12 December class)

Run these in the terminal from a parent folder (e.g. `Downloads`):

```bash
uv init python-class-notebook
cd python-class-notebook
uv add ipykernel
```

What you should see:

- A project folder `python-class-notebook/`
- A virtual environment at `.venv/` (created automatically by `uv`)
- `ipykernel` listed under `dependencies` in `pyproject.toml`

Open **`pyproject.toml`** in VS Code and confirm the `ipykernel` dependency.

## Notebook kernel in VS Code

1. Open `first_notebook.ipynb`.
2. **Select Kernel** → **Python Environments** → choose  
   `./python-class-notebook/.venv/bin/python`  
   (or the entry labeled **python-class-notebook**).

Run all cells to verify output.

## Commands reference (copy for demo)

| Step | Command |
|------|---------|
| Create project | `uv init python-class-notebook` |
| Enter folder | `cd python-class-notebook` |
| Add Jupyter kernel support | `uv add ipykernel` |