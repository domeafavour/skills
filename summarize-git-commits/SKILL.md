---
name: summarize-git-commits
description: summarize git commits in one sentence for a PR title.
disable-model-invocation: true
---

Summarize git commits in one sentence for a PR title.

> Summarize only, DO NOT create a real PR.

## Defaults

- **commits**: diff changes from the same-named origin branch
- **language**: English
- **max words**: 20

## Output

PR title suggestion (<language>, ≤{max} words):

```
{the-PR-title}
```

{n} commits ahead of `{branch}`
