# Video script: First Python notebook walkthrough

**Target length:** about 4–5 minutes (within the 3–6 minute requirement)  
**Repo to mention:** [python-class-notebook on GitHub](https://github.com/jeevithjeevi/Tasks-Euron/tree/main/python-class-notebook)  
**Before you upload:** set the YouTube video to **Public**. Private and unlisted videos will not pass automatic review.

---

## Before you hit Record

1. Open VS Code with the `python-class-notebook` folder.
2. Open `first_notebook.ipynb`.
3. Confirm the kernel is your project **`.venv`** (status bar shows something like `.venv (Python 3.13)`).
4. Optional on screen: terminal showing you already ran `uv init` and `uv add ipykernel`, or briefly show `pyproject.toml` with `ipykernel` in dependencies.
5. Share your **screen** (notebook + output), not just your face.

---

## Script (read in your own words — paraphrasing is fine)

### [0:00 – 0:35] Introduction

> Hi, I’m [your name]. This video is for our Python class setup assignment.
>
> I built this project with **uv**: `uv init`, a **`.venv`** virtual environment, and **`uv add ipykernel`** so Jupyter can use that environment in VS Code.
>
> The code is on GitHub — I’ll put the link in the description: the **python-class-notebook** folder under **Tasks-Euron**.
>
> I’m going to run this notebook cell by cell and explain what each one does.

*Action: show kernel selector or status bar confirming `.venv`. Scroll through the notebook.*

---

### [0:35 – 1:20] Cell 1 — Three ways to write strings

*Action: run Cell 1 (the three `print` statements).*

> **Cell one** is about **strings** and how we write them in Python.
>
> The first line uses **single quotes** — Python treats what’s inside as text.
>
> The second line does the same thing with **double quotes**. For plain strings, single and double quotes work the same; you pick whichever is easier when your text contains an apostrophe or a quote.
>
> The third `print` uses **triple quotes**. That lets the string span **multiple lines**, so you can write a short paragraph or several lines without cramming everything into one line.
>
> When I run the cell, you should see three lines of output — the last one is the multi-line block.

---

### [1:20 – 2:05] Cell 2 — Variables and basic math

*Action: run Cell 2.*

> **Cell two** introduces two **variables**: `a` is 10 and `b` is 20.
>
> A variable is just a **name** that points to a value in memory. Here we store integers.
>
> Then we **print** three results: the **sum** — that’s addition — the **difference** — subtraction — and the **product** — multiplication.
>
> So we’re practicing assigning values, using the `+`, `-`, and `*` operators, and printing labeled output so it’s clear what each number means.

---

### [2:05 – 3:45] Cell 3 — Same object vs new assignment (`id`)

*Action: run Cell 3. Pause on the first pair of `id` values, then after `y = 2`.*

> **Cell three** is about **identity** — whether two names refer to the **same object** in memory. Python’s **`id()`** function gives us a numeric identity for an object; if two `id`s match, it’s the same object.
>
> I set `x` to 3, then `y = x`. That doesn’t copy a new 3 — `y` points to the **same** integer object as `x`. So `id(x)` and `id(y)` come out **equal**. That’s what we see in the output.
>
> Next I assign **`y = 2`**. Now `y` names a **different** integer object. The `id` of `y` **changes**, even though `x` is still 3.
>
> The important idea: **`=` rebinds a name** to a value. It doesn’t mean “change the old object in place” for a simple integer assignment like this. So after `y = 2`, `y` and `x` can refer to different objects — and the ids show that.

*Tip: if this runs long, shorten the last paragraph; aim to finish this cell by ~3:30.*

---

### [3:45 – 4:50] Cell 4 — Naming rules

*Action: run Cell 4. Point at the comments for invalid names.*

> **Cell four** is about **naming conventions** in Python.
>
> I defined three good variable names in **snake_case**: lowercase words separated by underscores, like `user_age`, `total_price`, and `is_active`. That’s the style most Python code uses for variables.
>
> **`MAX_LOGIN_ATTEMPTS`** is in **ALL_CAPS** to signal a **constant** — a value we don’t intend to change while the program runs. It’s a convention teams follow so readers recognize fixed configuration or limits.
>
> In the **comments**, I listed two names you **cannot** use:
> - **`2fast`** — invalid because a name **cannot start with a digit**.
> - **`class`** — invalid because it’s a **reserved keyword**; Python already uses it for defining classes.
>
> The last `print` just shows our valid names and the constant working together.

---

### [4:50 – 5:15] Closing

> That’s the full notebook: strings, variables and arithmetic, object identity with `id`, and naming rules.
>
> Everything is in the GitHub repo — **python-class-notebook** under **jeevithjeevi / Tasks-Euron**. Thanks for watching.

*Action: briefly show GitHub folder in browser or VS Code source control, then end.*

---

## YouTube checklist (automatic review)

| Item | Detail |
|------|--------|
| Visibility | **Public** (required) |
| Title idea | `Python class – First notebook (uv + VS Code)` |
| Description | Link to https://github.com/jeevithjeevi/Tasks-Euron/tree/main/python-class-notebook |
| Length | Stay between **3 and 6 minutes** |
| Content | You **run** the notebook and **explain** each code cell in your own words |

---

## Timing cheat sheet

| Section | Rough time |
|---------|------------|
| Intro + setup on screen | 35 s |
| Cell 1 strings | 45 s |
| Cell 2 variables / math | 45 s |
| Cell 3 `id` / assignment | 90–100 s |
| Cell 4 naming | 65 s |
| Outro | 25 s |
| **Total** | **~4.5 min** |

If you’re under 3 minutes, add one extra sentence per cell or show `pyproject.toml` and `.venv` for 20 seconds at the start. If you’re over 6 minutes, trim the Cell 3 explanation slightly and avoid repeating the intro.