---
name: review-pr
description: Review a PR with specialist reviewers (clean code, security, domain). Produces a structured todo file with findings.
argument-hint: [PR-NUMBER]
allowed-tools: Bash(gh *) Bash(git *) Bash(mkdir *) Bash(ls *) Bash(pwd) Bash(cat *) Bash(grep *) Bash(find *) Read Grep Glob Write(.claude/reviews/) Write Agent
---

# Review PR

You are performing a review of a pull request using three specialist reviewers. Each reviewer focuses on a different dimension. Findings are presented as a structured todo file.

## Step 1: Identify the PR

Determine the PR from the argument (`$0`) or current branch:

```bash
# Try argument first, then current branch
gh pr view ${0:-} --json number,headRefName,url,title,body 2>/dev/null || gh pr view --json number,headRefName,url,title,body
```

If no PR is found, ask the user for a PR number.

## Step 2: Gather Context

Get the diff and changed files:
```bash
gh pr diff <number>
gh pr diff <number> --name-only
```

Look for a Jira ticket key in the PR title, description, or branch name (e.g., `PROJ-123`). If found, note it for the domain checker.

## Step 3: Run Reviewers

Create the review directory:
```bash
mkdir -p .claude/reviews/PR-<number>
```

Discover the agent persona files:
```
Glob: skills/review-pr/agents/*.md
```

For each agent file:
1. Read the file. Parse the YAML frontmatter for `name`, `id`, and `model`.
2. The file body contains the persona instructions.
3. Build a prompt with three sections:

**Section 1 — Persona** (the agent file body, verbatim)

**Section 2 — Review Package**:
```
## Review Package

### PR
<PR number, title, description>

### Jira Ticket
<ticket key and summary, if found>

### Diff
<the full diff>

### Changed Files
<file list>
```

**Section 3 — Output Instructions**:
```
You are reviewing PR #<number>.

You have access to Read, Grep, Glob, and Bash tools to inspect files beyond the diff.

Changed files: <list>

Your response MUST end with a single JSON block fenced in ```json ... ```.
The JSON must conform to this schema:

{
  "reviewer": "<your id>",
  "findings": [
    {
      "id": "<your-id>-<n>",
      "title": "Short title (under 80 chars)",
      "severity": "critical | medium | low | nit",
      "file": "relative/file/path",
      "line": <line number or null>,
      "description": "Explanation with enough context to act on",
      "suggestion": "Concrete fix (optional)"
    }
  ],
  "summary": "One-sentence summary"
}

Rules:
- Your reviewer id is "<id>". Number findings: <id>-1, <id>-2, etc.
- Only report issues you are confident about.
- Include file paths and line numbers.
- Stick to your focus areas. Do not duplicate other reviewers' concerns.
- If you find nothing, return an empty findings array.
```

**Spawn all three agents in a single message** so they run in parallel. Use `run_in_background: true` for each.

## Step 4: Collect and Aggregate

As each agent completes, parse its JSON and write to `.claude/reviews/PR-<number>/<agent-id>.json`.

After all agents complete:
1. Pool all findings
2. Deduplicate — same file, overlapping lines, same issue → keep the higher severity one
3. Sort: critical first, then medium, then low, then nit

## Step 5: Present Findings

Create a todo file at the project root: `PR-<number>-REVIEW.todo`

```
PR #<number> Review — <PR title>

  Must Address:
    ☐ #1 <title> — <explanation> (<Reviewer>) @critical

  Needs Attention:
    ☐ #2 <title> — <explanation> (<Reviewer>) @medium

  Nitpicks:
    ☐ #3 <title> — <explanation> (<Reviewer>) @nit
```

Rules:
- Every item gets a sequential number
- Include file paths and line numbers
- Tag severity: `@critical`, `@medium`, `@low`, `@nit`
- Include reviewer attribution: `(Clean Coder)`, `(Security Hawk)`, etc.
- Verdict is `Approve` only if zero `@critical` items

Present a brief overview:
1. What this PR does
2. Key findings
3. Verdict and pointer to the todo file

## Step 6: Post Comments

When the user is ready, post inline comments using `gh api`:
```bash
gh api repos/{owner}/{repo}/pulls/<number>/comments \
  -f body="<comment>" \
  -f commit_id="$(gh pr view <number> --json headRefOid -q .headRefOid)" \
  -f path="<file>" \
  -F line=<line> \
  -f side="RIGHT"
```

Never approve or request changes programmatically — the user handles that.
