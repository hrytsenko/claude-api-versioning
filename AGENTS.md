# AGENTS.md

The `check-api-compatibility` skill targets a wide range of models, including low-cost ones.
Keep the skill as straightforward as possible.

## Lessons learned

Low-cost models can look for files in the wrong folder, especially the policy file, either the project's own or the default one.
So the default policy sits next to `SKILL.md` rather than in a nested directory, and the skill names exact locations: "the current working directory" works better than "the project root".

## Verify

```bash
claude plugin eval . --scaffold --trust-plugin --runs 10 --ablation none --keep-temp
```

Failures are rare, so check the traces (`out/trace.jsonl`) for permission denials and wrong paths, not just the score.
Then delete the kept folders.
