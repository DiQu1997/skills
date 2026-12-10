---
name: visual-code-review
description: >-
  Generates an interactive, IDE-style HTML code review walkthrough for git diffs,
  commits, branches, or pull requests. Renders 100% of every changed file's code
  without omitting unchanged context, highlights modified semantic blocks in a
  realistic dual-line-number editor pane, provides a toggleable pseudo-code
  abstraction per block, aligns structured What/Why/How/Design-Pattern callout
  cards directly beside their code blocks with live SVG curved arrows, supports
  sticky multi-file tabs and jump pills, and works both inside Antigravity's
  preview pane and standalone in Chrome. Use when the user asks for a visual
  code review, annotated diff walkthrough, or IDE-style explanation of code changes.
---

# Visual Code Review (`visual-code-review`)

Turn any git diff (working tree, staged changes, commit, or branch range) into an interactive IDE-style annotated code review artifact with **complete unabridged file context**, highlighted diff blocks, toggleable pseudo-code views per block, margin-aligned architectural review cards, and live SVG connector arrows.

## Workflow

### 1. Gather Complete Unabridged Diff Scope
Identify every changed file based on what the user wants to review, and always fetch **full-file unified diffs** (`-U999999`) so zero lines of context are lost:
- **Uncommitted working tree** (default):
  ```bash
  git status --short && git diff --stat
  git diff -U999999
  ```
- **Specific commit or range** (e.g. `HEAD~1..HEAD` or `main..feature`):
  ```bash
  git diff --stat <base>..<head>
  git diff -U999999 <base>..<head>
  ```
- Also inspect any relevant untracked (`??`) files that belong to the change (e.g. new test or benchmark scripts) in full so nothing in the logical change is omitted.

### 2. Preserve 100% Full Context & Highlight Semantic Change Blocks
**Ironclad Completeness Rule — Never Omit Unrelated or Unchanged Code:**
- Render **every single line** of each reviewed file from line 1 to EOF (`old_lineno`, `new_lineno`, diff marker, and full source text).
- **Never** replace unchanged functions, imports, or boilerplate with `...` placeholders or omitted fold bars (`⋯ 折叠未改动上下文`), and **never** skip or truncate lines inside a modified hunk. The reviewer must be able to scroll freely to inspect all surrounding context while modified blocks visually pop out.
- Because full files contain hundreds of lines, prefer generating the HTML code panes programmatically (e.g., via a small Python script in `<Artifact Directory Path>/scratch/` parsing `git diff -U999999`) rather than hand-transcribing lines, guaranteeing 100% verbatim fidelity.

For each changed file:
1. Keep all unchanged lines outside semantic blocks rendered as clean, neutral IDE editor lines (dual line numbers + syntax highlighting, no block tint).
2. Wrap contiguous or tightly coupled changed hunks (plus at most 1–3 bridging lines when two hunks belong to the same logical edit; leave long unchanged stretches outside the highlight!) into **1–6 highlighted semantic blocks** (`.code-block-group`). For newly added files (`A`), partition the entire file into contiguous logical blocks so 100% of lines are covered and explained.
3. **Create a Pseudo-Code Abstraction for Every Highlighted Block**:
   - Express the block's essential control flow, data transformations, invariants, and state transitions in clean, structured pseudo-code (`INPUT / STATE`, `LOOP / IF / GUARD`, `EMIT / RETURN`, or `[REMOVE] / [ADD]` contrast).
   - Keep pseudo-code concise (4–10 lines) so toggling `⇄ 查看伪代码` swaps only that highlighted block between its full verbatim diff lines and its algorithmic summary while all surrounding unchanged file context remains visible.
4. **Structure Every Review Card Around Four Core Questions**:
   - **Title + Line Range** (`L180–L188`) + synced **`⇄ 伪代码` toggle button**.
   - **What（在做什么）**: Concise statement of what this code block accomplishes and what behavior changed.
   - **Why（为什么需要）**: The problem, pain point, bug, or architectural constraint that makes this code necessary (include concrete *Before vs. After* failure modes or empirical bottleneck numbers where relevant).
   - **How（是怎么做的）**: Key implementation mechanism, data/control flow, and critical edge-case or boundary handling.
   - **Design Philosophy / Pattern（设计理念 / Design Pattern）**: Name explicit software design pattern(s) or systems engineering principles embodied by the block (e.g., *Inversion of Control*, *Sliding-Window State Machine*, *Information Hiding / Layered Architecture*, *Observability Side-Channel*, *Controlled Ablation*) with `.pattern-badge` tags and explain how the code applies them.

### 3. Build the Interactive IDE HTML Artifact
Use the reusable skeleton in [ide_diff_template.html](./resources/ide_diff_template.html) and populate every tab with the complete unabridged file lines, highlighted `.code-block-group` wrappers (each having `.source-view` and `.pseudo-view`), and 4-part review cards.

Write the resulting self-contained HTML file to `<Artifact Directory Path>/<topic>_code_review.html` using `write_file` with `ArtifactMetadata`:
- `UserFacing: true`
- `RequestFeedback: false`

#### Required Visual & Technical Invariants
- **Sticky Top Navigation Bar**: File tabs (`M`/`A`/`D` + `+N -M`), block jump pills, `↑ 上一处 / ↓ 下一处` stepper buttons, and `#global-pseudo-toggle` stay sticky (`position: sticky; top: 0; z-index: 40`) so users can jump between highlighted changes effortlessly while scrolling freely through long full-context files.
- **Full-Context Dual-Line-Number IDE Pane (Left)**:
  - Dual gutter columns (`oldLine` | `newLine` | `+`/`-`/` `) + syntax highlighting.
  - Unchanged context lines render cleanly without background tint; inside highlighted `.code-block-group` blocks, added lines (`+`) get subtle green diff tint and deleted lines (`-`) get red tint + strikethrough.
  - Per-block `.code-block-toolbar` + card header button (`data-toggle-pseudo="{fileKey}:{id}"`) and global `#global-pseudo-toggle` switch blocks between `.source-view` and `.pseudo-view` and re-trigger `layoutCardsAndArrows()`.
- **Margin-Aligned Review Cards & Live SVG Arrows (Middle + Right)**:
  - Because full files can have hundreds of unchanged lines between Block 1 and Block 2, `layoutCardsAndArrows()` dynamically positions each `.callout-card` vertically (`top = Math.max(codeBlockTop, prevCardBottom + 16)`) directly across from its corresponding `.code-block-group` on desktop (`>= 1024px`), preventing overlap while keeping cards right next to the code they explain!
  - Cubic Bézier SVG arrows connect each positioned card's left edge smoothly into the right edge of its highlighted code block, updating on `ResizeObserver`, `resize`, `themechange`, pseudo-code toggle, and tab switch.
- **Synchronized Focus**: Hovering or clicking any code block, explanation card, or jump pill highlights that pair and its SVG arrow while gently dimming other highlighted blocks (leaving unchanged surrounding context fully legible).
- **Dual-Environment Theme Compatibility**:
  - Inside Antigravity, inherit host-injected semantic CSS variables (`--background`, `--card`, `--border`, `--foreground`, `--chart-1`..`--chart-5`, etc.) — **never** declare fallback colors on `:root`.
  - Detect standalone browsers (`file://` in Chrome/Safari where `--background` is empty) in JS and attach `body.standalone-dark` / `body.standalone-light` plus expose a manual **Dark / Light** toggle button.

### 4. Deliver to the User
- Deliver as a **standalone** side-pane artifact (do **not** embed with `<agent-embed>`, as full-file multi-tab IDE diffs exceed inline height limits).
- Provide a clickable `file://` link to the generated HTML artifact and a brief bulleted list of the reviewed files and total `+N -M` stats.
