# claude-api-versioning

A Claude Code plugin and skill to enforce the API versioning policy.

See [check-api-compatibility](skills/check-api-compatibility/SKILL.md) for details.

## Usage

**Install skill (project level):**

```bash
npx skills add hrytsenko/claude-api-versioning
```

Commit `skills-lock.json`, so that your team and CI can install the same version with `npx skills install`.

**Install plugin (user level):**

```
/plugin marketplace add hrytsenko/claude-api-versioning
/plugin install api-versioning@claude-api-versioning
```

**Run skill:**

```
/check-api-compatibility <previous> <current>
```

With the plugin, the command is `/api-versioning:check-api-compatibility`.

Each version is a file on disk or a file at a commit, branch, or tag, for example:

```
/check-api-compatibility openapi.yaml at HEAD, openapi.yaml on disk
/check-api-compatibility openapi.yaml at the merge base with main, openapi.yaml at HEAD
```

## Policy

**Change policy:**

The default policy is in [DEFAULT_API_VERSIONING_POLICY.md](skills/check-api-compatibility/DEFAULT_API_VERSIONING_POLICY.md): breaking changes require a major version bump, non-breaking changes a minor one.
To override it for a project, place an `API_VERSIONING_POLICY.md` file in the project root.

## Pipeline

**Check branch:**

```bash
npm install -g @anthropic-ai/claude-code
npx skills install -a claude-code
claude -p "/check-api-compatibility openapi.yaml at the merge base with origin/main, openapi.yaml at HEAD" \
  --allowedTools "Read,Bash(git *)" | tee report.md
tail -n 1 report.md | grep -qx PASS
```

The check fails unless the last line of the report is `PASS`.
It needs Node.js, `ANTHROPIC_API_KEY`, and enough Git history to find the merge base.

## Develop

**Run evals:**

```bash
claude plugin eval . --scaffold --trust-plugin
```

Add `--runs 1 --ablation none` for a quick single run without the no-plugin baseline.
