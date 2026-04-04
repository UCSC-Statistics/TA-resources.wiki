# How to Update This Manual (Git + PR Guide)

This guide shows how to make clean, reviewable edits to the TA Wiki using Git and a pull request (PR). It follows the same workflow used in the TA Wiki sandbox and is designed to be fast, safe, and easy to review.

## Choose the Right Repo
- **Wiki pages** live in `UCSC-Statistics/TA-resources.wiki`.
- **Files and materials** (slides, PDFs, templates) live in `UCSC-Statistics/TA-resources`.

If you are unsure, start with the wiki repo and ask a maintainer.

## Recommended Path: Fork + PR (Most Contributors)
Use this if you do not have direct write access.

1. Fork the target repo on GitHub.
2. Clone your fork.
3. Create a branch.
4. Edit one small, focused change.
5. Stage, commit, and push.
6. Open a PR back to the upstream repo.

**Command path (replace placeholders):**
```bash
# clone your fork
git clone https://github.com/<your-username>/TA-resources.wiki.git
cd TA-resources.wiki

# create a branch
git switch -c <your-username>/<short-topic>

# check what changed
git status
git diff

# stage + commit
git add <file>
git commit -m "docs: <short description>"

# push branch
git push -u origin <your-username>/<short-topic>
```

Then open a PR from your fork to `UCSC-Statistics/TA-resources.wiki` (base branch `master`).

## Direct Write Access Path (Maintainers)
Use this if you are a maintainer with write access.

1. Clone the upstream repo (not a fork).
2. Create a branch.
3. Edit, commit, and push the branch.
4. Open a PR and request review.

**Command path:**
```bash
git clone https://github.com/UCSC-Statistics/TA-resources.wiki.git
cd TA-resources.wiki
git switch -c <short-topic>
git add <file>
git commit -m "docs: <short description>"
git push -u origin <short-topic>
```

## Branch Names and Commit Messages
- Branch naming: `username/<short-topic>`
- Commit prefix: `docs:` for documentation changes
- Commit prefix: `fix:` for small corrections (typos, links)

## Clean PR Checklist
- One purpose per PR.
- Preview Markdown in VS Code.
- Check any links you touched.
- Use a clear commit message.

## Common Problems (Fast Fixes)
- **“No commits between …”**: you did not commit any change yet.
- **Wrong remote**: run `git remote -v` and confirm `origin` is your fork.
- **Push rejected**: pull and rebase, or ask for help if you are unsure.

## Diagram: From Edit to PR
```mermaid
flowchart LR
  A[Working Tree] -->|git add| B[Staging Area]
  B -->|git commit| C[Local History]
  C -->|git push| D[Remote Branch]
  D -->|Open PR| E[Review + Merge]
```

## Practice First (Sandbox)
If you want a safe practice run, use the workshop repo:
https://github.com/AntonioAPDL/ta-wiki-sandbox

---

<div align="right">

### [Next: Home](https://github.com/UCSC-Statistics/TA-resources/wiki/Home) ➔

</div>

---
