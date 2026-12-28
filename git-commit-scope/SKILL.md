---
name: git-commit-scope
description: "Commit staged/unstaged changes by file-path-based scope using Conventional Commits: `<type>(<scope>): <description>`. Trigger when the user asks to 'commit changes', 'split commits', 'commit by scope', or similar phrasing. Prefer this over a single bulk commit when multiple distinct changes exist."
disable-model-invocation: true
---

# Git Commit by Scope (Conventional Commits)

A structured workflow for committing changes in separate, well-scoped commits following Conventional Commits 1.0.0.

## Defaults

- **language**: English

## Why this approach matters

A single `git commit -a` lumps together unrelated changes — a route fix, a type change, and a data update all in one commit. That makes review harder, `git blame` less useful, and reverts riskier. Conventional Commits lets tooling derive changelogs and SemVer bumps from history; splitting by scope keeps each commit's purpose obvious and independently revertible.

## Team-specific rules (beyond the spec)

The base format is Conventional Commits 1.0.0. The following rules narrow the spec's open areas — follow these, not just "the spec".

### Type set

Accept these types: `feat`, `fix`, `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`, `revert`.

- `feat` / `fix` carry SemVer meaning per the spec; the rest have **no implicit SemVer effect** unless marked breaking.
- Pick the **dominant intent** per scope: new capability → `feat`; bug fix → `fix`; no behavior change → `refactor` / `style` / `chore`; dependency or tooling → `build` / `ci`.
- If a type outside this list seems necessary, ask the user before using it.

### Scope (file-path-based)

Derive scope from the **file path prefix** — the directory or module the file belongs to. Strip leading structural segments when the path is long, but keep enough to disambiguate:

- `src/data/blogs.json`, `src/data/blogs.ts` → `data`
- `src/features/blog/typings.ts` → `blog` or `features/blog`
- `CLAUDE.md`, `package.json` → each its own scope (e.g. `root`, `deps`)
- `src/routes/blog.$id.tsx` → `routes` or `blog`

**Naming**: lowercase, hyphen-separated for multi-word (`user-profile`), 1–2 words max. Omit the scope for changes that span the repo.

### Description style

The spec only asks for a "short summary". This project requires:

- **Imperative mood**, present tense: "add", "fix", "rename" — not "added", "fixes", "renaming".
- **Lowercase** first letter.
- **No trailing period**.
- ≤ 72 characters; 50 is ideal.
- Be specific: "prevent racing of requests" is better than "fix bug".

### Body

Explain **why**, not **what** — the diff already shows what. Include it only when the change is non-obvious or the reasoning isn't captured in the subject.

### Breaking changes — when to use which marker

The spec allows `!` after type/scope and a `BREAKING CHANGE:` footer independently, and both are valid alone or together. **Use both by default**:

- `!` in the subject draws attention: `feat(api)!: drop support for Node 6`
- A `BREAKING CHANGE:` footer is **required whenever there is a migration path or breaking detail worth documenting** — put the migration guide there, not in the body.

A commit with only `!` is acceptable when the breaking nature is self-evident and no migration guidance exists. A footer without `!` is acceptable when you want the subject to stay clean. Don't omit the footer when there's real migration guidance.

### Issue references

Use git trailer format: `Closes #123`, `Fixes #456`, `Refs #789`.

## Workflow

### 1. Show the current state

Run `git status`. Then run `git diff` (and `git diff --cached` if anything is staged) so both you and the user can see what each file changed.

### 2. Group files into scopes

Group modified files by their file-path prefix as described above. **Present the grouping to the user** — don't assume:

> "I see three scopes: `data` (blogs.json), `features/blog` (typings.ts), `routes` (blog.$id.tsx). Shall I commit them separately?"

Let the user confirm or suggest a different split. Don't commit automatically.

### 3. Determine type and breaking status per scope

For each scope, apply the type set and "dominant intent" rule above. If any change in the scope is **breaking**, mark it per the breaking-change rules above, regardless of type.

### 4. Commit each scope

In a sensible order (data/types first, then usage):

```bash
git add <files-for-this-scope>
git commit -m "<type>(<scope>): <description>"
```

For breaking changes with a footer:

```bash
git commit -m "feat(api)!: drop support for Node 6" -m "BREAKING CHANGE: use JavaScript features not available in Node 6."
```

After each commit, show the resulting log entry briefly.

### 5. One scope at a time

Stage and commit each scope in sequence. Don't batch multiple scopes into one commit unless the user explicitly asks.

### 6. Push only if asked

Never push unless the user explicitly asks. If they do, use `git push -u origin <current-branch>` for a new branch.

## Edge cases

- **Single file changed** → one scope, one commit. No grouping question needed.
- **All files in the same scope** → one commit; still mention what you observed.
- **Untracked files** → include them in the relevant scope commit, or ask if they should be tracked separately.
- **User says "commit all"** → respect it as one bulk commit, but mention the scopes you see and ask whether they'd prefer splitting.
- **Revert** → use `revert:` type and reference the original commit in the body/footer. If the original was breaking, consider whether the revert also needs a `BREAKING CHANGE:` footer.
- **Multiple breaking changes in one scope** → one footer line per change, or a multi-line `BREAKING CHANGE:` footer with a migration guide.
