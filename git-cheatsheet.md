# Git cheatsheet

## Setup (one time)

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_ID+username@users.noreply.github.com"
git config --global init.defaultBranch main
```

## Daily workflow

```bash
git status
git add .
git commit -m "feat: describe what changed"
git push origin main
```

## Good commit message prefixes

| Prefix | Use when |
|--------|----------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | README or comments only |
| `chore:` | Tooling, deps, config |
| `refactor:` | Code change without new behavior |

## Undo mistakes

```bash
# Unstage file
git restore --staged <file>

# Discard local changes (careful!)
git restore <file>

# Amend last commit message
git commit --amend -m "better message"
```

## Branches

```bash
git checkout -b feature/my-change
git push -u origin feature/my-change
```
