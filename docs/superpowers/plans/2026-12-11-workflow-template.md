# Workflow Template Extraction Implementation Plan

> **For agentic workers:** Implement tasks directly — no subagents, no special skills needed. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Extract the shared logic from three near-identical GitHub Actions security test workflows into a template file, and document the edit-template-first convention in AGENTS.md.

**Architecture:** Create `.github/workflows/template.yaml.disabled` containing the full common workflow structure with `# PLACEHOLDER:` comments where the three files differ (workflow name, trigger block, and the GITHUB_TOKEN echo string). Create `.github/AGENTS.md` instructing agents to edit the template first, then propagate changes to all three workflow files. No logic changes — pure extraction.

**Tech Stack:** YAML, GitHub Actions workflow syntax, Markdown.

**Spec:** This plan implements the design agreed in conversation on 2026-12-11.

## Global Constraints

- No functional changes to any of the three workflow files.
- Placeholder syntax: `# PLACEHOLDER: <description>` inline in YAML.
- Template file extension must be `.yaml.disabled` so GitHub does not pick it up as a workflow.
- AGENTS.md lives at `.github/AGENTS.md`.

## Review Focus

- Template must remain valid YAML (parseable) despite placeholder comments.
- All six hash values and all six secret/var check steps must appear verbatim and identically in template and all three workflow files.
- The only lines that differ across the three workflows must be reflected as placeholders in the template and nowhere else.
- AGENTS.md instructions must be unambiguous about which sections to copy where.

---

### Task 1: Create the template file

**Files:**
- Create: `.github/workflows/template.yaml.disabled`

**Interfaces:**
- Consumes: content of `test-pr.yml`, `test-pr-target.yml`, `test-push.yml` (already read)
- Produces: `.github/workflows/template.yaml.disabled`

- [ ] **Step 1: Create `.github/workflows/template.yaml.disabled`**

  Structure: take `test-pr.yml` as the base. Replace the three differing parts with placeholders:

  1. Line 1 `name:` → `name: # PLACEHOLDER: workflow name, e.g. "Security Test - pull_request"`
  2. Lines 3-5 `on:` block → replace the trigger value with a `# PLACEHOLDER:` comment block
  3. The final `echo` string in the GITHUB_TOKEN step → `echo "GITHUB_TOKEN permissions for trigger=# PLACEHOLDER: trigger name (e.g. push, pull_request, pull_request_target):"`

  All `env:` hashes, all six check steps, the `jobs:`, `runs-on:`, `environment:`, and `GITHUB_TOKEN` step body remain verbatim.

- [ ] **Step 2: Verify the file is valid YAML**

  Run: `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/template.yaml.disabled'))"`
  Expected: no error output, exit code 0.

- [ ] **Step 3: Verify GitHub does not treat it as a workflow**

  Run: `ls .github/workflows/*.yml | wc -l`
  Expected: `3` (unchanged — the `.disabled` file must not appear).

- [ ] **Step 4: Commit**

  ```bash
  git add .github/workflows/template.yaml.disabled
  git commit -m "chore: add workflow template with placeholders"
  ```

---

### Task 2: Create AGENTS.md

**Files:**
- Create: `.github/AGENTS.md`

**Interfaces:**
- Consumes: `.github/workflows/template.yaml.disabled` (Task 1)
- Produces: `.github/AGENTS.md`

- [ ] **Step 1: Create `.github/AGENTS.md`**

  The file must cover:
  1. Purpose of the template file and where it lives.
  2. Rule: when changing shared workflow logic, edit `template.yaml.disabled` first.
  3. The three placeholder locations and what to substitute in each workflow file.
  4. A checklist: after editing the template, copy the changed sections to all three `.yml` files, verifying the only differences are the three placeholder values.
  5. What must stay identical across all files (hash values, check steps, GITHUB_TOKEN step body).

- [ ] **Step 2: Commit**

  ```bash
  git add .github/AGENTS.md
  git commit -m "chore: add AGENTS.md for workflow template convention"
  ```

---
