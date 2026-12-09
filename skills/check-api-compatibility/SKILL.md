---
name: check-api-compatibility
description: Check API compatibility and verify the version bump.
argument-hint: <previous> <current>
---

## Instructions

You are performing a structured API backward-compatibility review based on the provided policy.
Follow each step below in order. Work through the steps silently: do not narrate your process, list differences, or explain classifications in your response.
Your only output should be the report produced in the final step, or the specified error message if a step instructs you to stop.

### Step 1 — Read policy

Read `API_VERSIONING_POLICY.md` in the current working directory, which is the user's project root, not this skill's folder. If it exists, use it as the policy.
Otherwise read the default policy `DEFAULT_API_VERSIONING_POLICY.md` at the skill folder. Do not look for the policy anywhere else.
This is your authoritative definition of what constitutes a breaking vs. non-breaking change. Keep it in mind throughout.

### Step 2 — Obtain specifications

Compare two versions of the same API specification: the previous version and the current version.
Identify both from `$ARGUMENTS` and the task. Each one is either a file on disk or a file at a point in the repository history, such as a commit, branch, or tag.
If the task does not identify both versions, tell the user that the previous and current versions are required and stop.

Obtain the content of both versions without changing the working tree or the repository.
If a version cannot be obtained or is not in OpenAPI format, tell the user which one and why, and stop.

### Step 3 — Compare specifications

Carefully compare the two spec versions yourself. Identify every difference: added, removed, renamed, or changed operations, parameters, request fields, response fields, headers, data types, and value constraints.

Do not count changes to `info.version` as a functional API change.

### Step 4 — Report results

Classify each difference from Step 3 as breaking, non-breaking, or negligible per policy. Check the negligible category first: a difference it covers is negligible even if it also looks like an addition or removal. Leave negligible changes out of the report and treat them as no change when choosing the verdict.

Format each change as a bullet on one line: the operation name, a concise description of what changed, and the line number in the current specification where the change is located, e.g. `GET /books: added optional isbn query parameter (line 42)`.

Prepare the following inputs:

**Breaking changes** — bullets for breaking changes. Write `None.` if there are none.

**Non-breaking changes** — bullets for non-breaking changes. Write `None.` if there are none.

**Version verdict line** — extract `info.version` from both specs as a `major.minor` string. Determine the required bump using the versioning rules from the policy. Compute the expected version and compare it with the current version: if they are equal, choose from lines 1–3; if they differ, choose from lines 4–6. Then choose the line that matches the detected changes:

1. No changes, version unchanged: `✓ No changes — version unchanged (<old>).`
2. Breaking changes, major bumped: `✓ Breaking changes — major version correctly updated (<old> → <new>).`
3. Non-breaking changes, minor bumped: `✓ Non-breaking changes — minor version correctly updated (<old> → <new>).`
4. No changes, incorrect version: `✗ No changes detected — expected <old> (unchanged), not <new>.`
5. Breaking present, incorrect version: `✗ Breaking changes detected — expected <expected>, not <new>.`
6. Non-breaking present, incorrect version: `✗ Non-breaking changes detected — expected <expected>, not <new>.`

**Result** — `PASS` for cases 1–3, `FAIL` for cases 4–6.

Print the report by filling in the following template. 
Output it as plain Markdown, without the `<template>` tags and without wrapping it in a code block:

<template>
# Report

## Compatibility verdict

### Breaking changes

<one "- " bullet per breaking change, or None.>

### Non-breaking changes

<one "- " bullet per non-breaking change, or None.>

## Version verdict

<version verdict line>

<PASS or FAIL>
</template>

The report must be your entire final output. Do not add any text before or after it, such as step-by-step notes, a summary, analysis, or recommendations. 
The last line must be exactly `PASS` or `FAIL` with no other characters, so that external tools can parse the result.
