# Study Notes — Python / Pandas Learning Project

---

## Section 1: What Is a Python/Pandas Project Skeleton?

A project skeleton is the folder and file structure you set up *before* writing any real logic.
It keeps your code organized so you always know where things belong.

### Typical folders

| Folder    | Purpose |
|-----------|---------|
| `data/`   | Raw input files (CSVs, Excel, etc.). You read from here; you never write back here. |
| `output/` | Generated reports and results. Everything your script produces lands here. |
| `tests/`  | Test scripts that verify your calculations are correct. |
| `docs/`   | Markdown notes, study logs, design decisions — anything written, not code. |

### Typical files at the root

| File          | Purpose |
|---------------|---------|
| `main.py`     | The entry point. Running this file kicks off the whole pipeline. |
| `background.md` | Project context and goals (your reference document). |

### The general flow of a pandas project

```
Read CSVs (pandas)  →  Clean / validate data  →  Calculate  →  Write output CSVs
     data/                  in memory                logic           output/
```

pandas holds everything in memory as **DataFrames** — think of a DataFrame as a spreadsheet
table you can manipulate with code. Each step in the pipeline transforms one or more DataFrames
before the final results are written to `output/`.

---

*Next: loading CSVs with `pd.read_csv()` and inspecting a DataFrame.*
