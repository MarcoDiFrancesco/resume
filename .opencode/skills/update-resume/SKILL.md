---
name: Update Resume
description: Tailor the LaTeX resume sections (latex/cv/1-summary.tex, latex/cv/4-technologies.tex, latex/cv/5-keywords.tex, and latex/header.tex) to match any job description by dynamically pulling skills from the CV, honoring highlighted keywords, and following AGENTS.md.
---

# Update Resume Skill

Use this skill to tailor the LaTeX resume for a target job posting by updating four specific files (`latex/header.tex`, `latex/cv/1-summary.tex`, `latex/cv/4-technologies.tex`, and `latex/cv/5-keywords.tex`) while keeping work experience and project history as static sources of truth.

---

## 1. Input Sources

1. **Target Job Description**:
   - Located in `app/data/JOB_DESCRIPTION.md` or provided in the prompt.
   - Key attributes: Company name, job title, tech stack requirements, and keywords highlighted in ***bold italic***.
2. **Resume Files (Source of Truth)**:
   - Work experience: `latex/cv/2-work.tex`
   - Education: `latex/cv/3-education.tex`
   - Projects: `latex/cv/6-projects.tex`
   - Header & links: `latex/header.tex`
   - **Do not invent** technologies, experiences, or claims not present in these files or highlighted in ***bold italic*** in the job description.
3. **Target Files to Update**:
   - `latex/header.tex` (bottom footer company text)
   - `latex/cv/1-summary.tex` (summary statement)
   - `latex/cv/4-technologies.tex` (categorized and prioritized skill lists)
   - `latex/cv/5-keywords.tex` (hidden ATS keywords)

---

## 2. Style & Tone Guidelines (per `AGENTS.md`)

- **Tone**: Modest, concise, factual, and authentic.
- **Language & Technical Explanation Style**: Write like a computer scientist. Keep wordings technical, factual, and direct.
- **No Qualitative Adjectives**: Avoid subjective, qualitative, or superlative words (e.g., do not use words like *"complex"*, *"challenging"*, *"large-scale"*, *"significant"*, *"hands-on"*, *"solid"*, *"deep"*, *"strong"*, *"exceptional"*, *"best"*).
- **No Fluff or Corporate Buzzwords**: Avoid corporate jargon and inflated descriptors (e.g., avoid *"driving"*, *"leveraging"*, *"seamless"*, *"cutting-edge"*, *"incredibly"*, *"unbelievable"*).
- **No Parenthetical Keywords or Acronyms**: Write clean terms without parenthetical acronyms.
- **Authentic Profile Guardrails**:
  - Keep the candidate's true identity: Data Platform Engineer / Machine Learning Systems with strong infrastructure and systems capabilities.
  - Do not erase ML engineering background, nor overstate daily scope.
  - Never mention the Nature publication in the summary.

---

## 3. Section-by-Section Customization Rules

### A. `latex/header.tex` (`\bottomtext`)
- Update the application footer target in `\bottomtext{...}` to reflect the target company name:
  ```latex
  \bottomtext{Applying → \textbf{<Company Name>}}
  ```

### B. `latex/cv/1-summary.tex`
- Keep length strictly under 100 words (typically 50-80 words).
- Make targeted adjustments to emphasize skills and work experience relevant to the target role.
- Change a few focused words or phrases; do **not** rewrite the entire core description from scratch.
- Avoid laundry-listing specific everyday technologies (e.g., avoid listing Python, Docker, etc. here—those belong in the Technologies section).
- Do not mention the Nature publication.
- Ensure all statements remain modest, factual, and free of adjectives like *"complex"*.

### C. `latex/cv/4-technologies.tex`
- For each category (`Prog. Languages`, `Technologies`, `Libraries`, `Cloud`):
  1. **Always show**: Retain all items specified in `% Awalws show` / `% Always show` comments inside that category.
  2. **Optional selections**: Include relevant items listed under `% Optional` that match the job description.
  3. **Highlighted additions**: You may ONLY add technologies from `JOB_DESCRIPTION.md` if they are explicitly formatted in `***bold italic***`. Do NOT add any unhighlighted technologies from the posting.
  4. **Relevance ranking**: Reorder items in each line by relevance to the target job posting (most critical first).
  5. Retain the static `Languages` line unchanged.

### D. `latex/cv/5-keywords.tex`
- Extract 10 to 20 relevant keywords from `JOB_DESCRIPTION.md` that are missing from the visible resume text.
- Insert them as a clean comma-separated list into the `\keywords{...}` command:
  ```latex
  %==== KEYWORDS
  \keywords{keyword1, keyword2, keyword3, ...}
  ```

### E. Static Sections (Do Not Edit)
- Do **not** modify `latex/cv/2-work.tex`, `latex/cv/3-education.tex`, or `latex/cv/6-projects.tex`. These represent immutable career history.

---

## 4. Execution Rules

- Use the `edit` tool to make targeted modifications to the four target files.
- Keep LaTeX syntax strictly valid and preserve existing file comments.
- **Do not execute any git commands** (e.g., `git diff`, `git status`, `git commit`, `git reset`, `git checkout`).
- **Do not run ad-hoc verification scripts** after modifying files.
- After modifying the target files, compile the resume from `latex/` using:
  ```bash
  lualatex -output-directory=build -interaction=nonstopmode resume.tex
  ```
  This outputs the PDF to `latex/build/resume.pdf`.
