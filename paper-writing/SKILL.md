---
name: paper-writing
description: Use this skill whenever the user wants to write, draft, or improve sections of a research paper in LaTeX, OR wants to search for related papers. Trigger on any of these: help me write the method section, write a paragraph about the model, how should I describe X in the paper, write LaTeX for my training procedure, draft the abstract/introduction/related work/experiments/conclusion, this code does X how do I describe it in the paper, write a tmp.tex, write about the architecture, write about the loss function, describe the dataset collection, improve this paragraph, fix the writing in this section, search related papers, find papers on arxiv, look up related work, find references for, what papers are related to, search arxiv for, find me papers about, are there papers on.
---

# Paper Writing Assistant

## Step 0: Locate the paper and codebase

Before writing anything, identify the two key roots:

1. **LaTeX root** — find the directory containing `main.tex`. Look in the current working directory first, then check `~/latex-project/` recursively. Confirm with the user if ambiguous.
2. **Code root** — find the implementation directory. Check for `ARCHITECTURE.md`, `README.md`, or common ML project structures (`src/`, `configs/`, `ros2/`). Confirm with the user if ambiguous.

Write directly into `<latex-root>/main.tex`.

## Step 1: Read context before writing

Always read these before drafting:

- `<latex-root>/main.tex` — existing notation, structure, style, and already-written content
- `<latex-root>/refs.bib` — available citation keys
- `<code-root>/ARCHITECTURE.md` (if exists) — system overview and design decisions
- `<code-root>/README.md` (if exists) — high-level description

Then read the files most relevant to what the user asked for. Use glob/grep to find them — do not guess filenames.

> **IMPORTANT:** Always prioritize asking questions over exhaustive codebase searching. If you are unsure which files contain the relevant implementation, or if the requested details are ambiguous, **ask the user** to clarify rather than blindly hunting through the codebase.

## Step 2: Workflow

1. **Read** `main.tex` and `refs.bib`
2. **Read** `ARCHITECTURE.md` / `README.md` from the code repo
3. **Read** the specific source files relevant to the requested section
4. **Draft** the LaTeX content
5. **Write** directly into `<latex-root>/main.tex` (replace placeholder text or insert at the correct location)
6. **Tell the user** what you wrote, what source files you read, and any decisions or assumptions made

## Writing guidelines

**Voice and style:**
- Academic, third-person, concise. No fluff.
- Match the tense and style already present in `main.tex`
- Use the exact same notation as `main.tex` for variables, sets, and symbols — do not invent new ones without flagging it

**LaTeX specifics:**
- Use `\cite{key}` — check `refs.bib` for available keys; if a needed citation is missing, write `\cite{TODO:AuthorYear}` and tell the user
- Match equation/figure reference style already used in `main.tex`
- Prefer `\begin{equation}...\end{equation}` over `$$` (works for both IEEE and ACM styles)
- Wrap output in a header comment:
  ```latex
  % === DRAFT: [Section Name] ===
  % Source files read: [list them]
  % Review before merging into main.tex
  ```

**Code-to-paper questions** (e.g., "what does this function do in the paper?"):
- Read the relevant code first
- Explain the mathematical meaning
- Optionally draft a short LaTeX description

## Paper Search Mode

When the user asks to search for related papers (e.g., "search related papers on X", "find arxiv papers about Y", "look up references for Z"), switch to this workflow instead of the writing workflow above.

### Step 1: Understand the search scope

Read `<latex-root>/main.tex` and `<latex-root>/refs.bib` first to understand:
- What the paper is about
- What papers are already cited (avoid duplicates)
- The research domain and key terminology

If the user gave a specific topic, use that. Otherwise infer the search topic from the paper's content.

### Step 2: Search

Use `WebSearch` to search arxiv and other academic sources. Run multiple searches in parallel to cover different angles:
- `site:arxiv.org <topic keywords>`
- `<topic> survey`
- `<specific method or technique> <domain>`

Aim for 8–15 candidate papers. Prioritize arxiv, top venues (NeurIPS, ICRA, IROS, CVPR, ICLR, CoRL, RA-L, T-RO, IJRR), and highly cited work.

### Step 3: Assess quality

For each paper found, evaluate and present:
- **Title** and authors
- **Venue / year** — top venue or arxiv preprint?
- **Relevance** — how directly does it relate to the user's paper?
- **Contribution** — what is the core technical novelty?
- **Relationship** — does it support, compare against, or build upon the user's work?

Present as a numbered list. Be concise but honest — flag papers that seem tangentially related.

### Step 4: Ask which to add

After presenting the list, ask: "Which of these would you like to add to refs.bib? (Give me the numbers, or say 'all')"

### Step 5: Add to refs.bib

For each paper the user selects:
1. Use `WebSearch` or `WebFetch` to retrieve the BibTeX entry (search `<title> bibtex` or fetch from arxiv's export page)
2. Format the cite key as `lastnamedYear` (e.g., `li2020graph`) — check `refs.bib` for conflicts
3. Append the BibTeX entry to `<latex-root>/refs.bib`
4. Tell the user the cite key so they can use `\cite{key}` immediately

If BibTeX cannot be retrieved automatically, write a best-effort entry and mark it with `% TODO: verify` so the user knows to check it.

---

## Output format

`tmp.tex` must be a compilable document using the **same preamble as `main.tex`**. Structure it as follows:

1. Copy everything from `main.tex` between `\documentclass` and `\begin{document}` (the full preamble) verbatim into `tmp.tex`
2. Open `\begin{document}`
3. Write only the drafted content (the new section/paragraph/equations)
4. Close `\end{document}`

This means `tmp.tex` compiles standalone with the same packages, macros, and notation as the real paper. The user can diff or visually compare the two files and copy only the `\begin{document}...\end{document}` body into `main.tex`.
