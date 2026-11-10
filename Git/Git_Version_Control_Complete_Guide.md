# Git & Version Control - Complete Guide
## Comprehensive Reference for Modern Development

---

## Table of Contents
1. [Fundamentals](#fundamentals)
2. [Git Architecture](#git-architecture)
3. [Core Concepts](#core-concepts)
4. [Branching Strategies](#branching-strategies)
5. [Merging & Conflict Resolution](#merging--conflict-resolution)
6. [Distributed Workflows](#distributed-workflows)
7. [Best Practices](#best-practices)
8. [Advanced Techniques](#advanced-techniques)

---

# Fundamentals

## What is Version Control?

Version control is a system that tracks and manages changes to files over time. It enables:

- **History tracking** — See every change made, when, and by whom
- **Collaboration** — Multiple developers working on the same codebase
- **Branching** — Work on features independently without affecting main code
- **Rollback** — Revert to previous versions if something breaks
- **Code review** — Review changes before merging to main branch
- **Attribution** — Know who made what changes and why

## Git vs Other VCS

Git is a **distributed** version control system, meaning every developer has a complete copy of the repository history on their machine. This differs from centralized systems like SVN where there's a single server copy.

### Git Advantages
- **Offline work** — Full history available locally
- **Performance** — Local operations are fast
- **Branching** — Lightweight, fast branch creation
- **Merging** — Smart merge algorithms
- **Flexibility** — Multiple workflows supported
- **Industry standard** — Used by most modern projects

## Installing Git

```bash
# macOS
brew install git

# Ubuntu/Debian
sudo apt-get install git

# Windows
# Download from https://git-scm.com/download/win

# Verify installation
git --version
```

## Initial Configuration

```bash
# Set global username and email (required for commits)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# View configuration
git config --global --list

# Set editor (optional)
git config --global core.editor "vim"

# Set merge tool (optional)
git config --global merge.tool "meld"

# Enable color output
git config --global color.ui true

# Set line ending handling
git config --global core.autocrlf true  # Windows
git config --global core.autocrlf input # macOS/Linux
```

---

# Git Architecture

## Three-Level Storage Model

Git operates with three levels where code can exist:

### 1. Working Directory
Your local files on disk. This is where you edit files and make changes.

```
Working Directory (your files)
        ↓
    (git add)
        ↓
```

### 2. Staging Area (Index)
A temporary holding area for changes you want to commit. Think of it as a buffer between your working directory and repository.

```
Staging Area (git add here)
        ↓
    (git commit)
        ↓
```

### 3. Repository (Git Database)
The actual git history stored in `.git/` directory. Contains all commits, branches, tags, and objects.

```
Repository (.git directory)
Objects, refs, logs, configuration
```

## Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│ WORKING DIRECTORY                                               │
│ (Your files - untracked, modified, unmodified)                 │
└────────────────────────────┬────────────────────────────────────┘
                             │ git add <file>
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│ STAGING AREA (INDEX)                                            │
│ (Files staged for commit)                                       │
└────────────────────────────┬────────────────────────────────────┘
                             │ git commit -m "message"
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│ REPOSITORY (.git)                                               │
│ (Commits stored in database)                                    │
└─────────────────────────────────────────────────────────────────┘
                             │
                             ↓ git push
                    ┌────────────────────┐
                    │  REMOTE REPOSITORY │
                    │ (GitHub/GitLab)    │
                    └────────────────────┘
```

## Git Objects

Git stores everything as objects in `.git/objects/`:

### 1. Blob (Binary Large Object)
Represents file contents. Identified by SHA-1 hash of content.

```bash
# View blob object (raw file content)
git cat-file -p abc123...
```

### 2. Tree
Represents a directory structure. Contains references to blobs and other trees.

```bash
# View tree object
git cat-file -p abc123...
# Output:
# 100644 blob 7c7f... file.txt
# 040000 tree 8f3d... subdirectory
```

### 3. Commit
Represents a snapshot with metadata:
- Tree reference (snapshot of files)
- Parent commit(s) (previous state)
- Author and committer
- Timestamp
- Commit message

```bash
# View commit object
git cat-file -p abc123...
# Output:
# tree 8f3d2c1...
# parent 7c7f1a2...
# author John Doe <john@example.com> 1704067200 +0000
# committer John Doe <john@example.com> 1704067200 +0000
# 
# Commit message here
```

### 4. Tag
A named reference to a specific commit. Can be annotated (full object) or lightweight (direct ref).

```bash
# Annotated tag (stored as object)
git tag -a v1.0 -m "Release 1.0"

# Lightweight tag (just reference)
git tag v1.0
```

## References

References are pointers to commits, stored in `.git/refs/`:

### Branches
Pointers to commits that move forward with new commits.

```
main: abc123... → def456... → ghi789... (HEAD)
      │          │           │
      commit     commit      commit (current)
```

### HEAD
Special reference pointing to the current branch/commit.

```bash
# HEAD usually points to a branch
.git/HEAD → ref: refs/heads/main

# In detached HEAD state, points directly to commit
.git/HEAD → abc123...
```

### Tags
Named references to specific commits (usually for releases).

```
v1.0 → abc123... (fixed commit, doesn't move)
v1.1 → def456... (fixed commit)
main → ghi789... (moves with new commits)
```

---

# Core Concepts

## Repository Initialization

```bash
# Create new git repository
git init

# Initialize with specific branch name
git init --initial-branch=main

# Clone existing repository
git clone https://github.com/user/repo.git

# Clone with specific branch
git clone -b develop https://github.com/user/repo.git

# Clone into specific directory
git clone https://github.com/user/repo.git my-project

# Clone single branch (faster for large repos)
git clone --single-branch -b main https://github.com/user/repo.git
```

## Status & Viewing Changes

```bash
# View repository status
git status

# Short status
git status -s
# Output:
#  M modified.txt         (modified in working directory)
# M  staged.txt          (modified in staging area)
# ?? untracked.txt       (untracked file)
# A  added.txt           (added to staging area)

# View all unstaged changes
git diff

# View staged changes
git diff --staged

# View changes in specific file
git diff -- path/to/file.txt

# View word-level differences (useful for code)
git diff --word-diff

# View changes since last commit
git diff HEAD
```

## Staging Changes

```bash
# Stage specific file
git add path/to/file.txt

# Stage all changes
git add .

# Stage all changes in current directory
git add .

# Stage interactively (choose hunks to stage)
git add -p

# Stage all modified files (not untracked)
git add -u

# Unstage file
git reset HEAD path/to/file.txt

# Unstage all
git reset HEAD
```

## Committing

```bash
# Create commit with message
git commit -m "Add user authentication"

# Add and commit in one step
git commit -am "Fix login bug"

# Commit with detailed message
git commit -m "Fix login bug" -m "Details about the fix here"

# Amend previous commit (modify last commit)
git commit --amend

# Amend without changing message
git commit --amend --no-edit

# Change commit author
git commit --amend --author="John Doe <john@example.com>"
```

## Viewing History

```bash
# View commit log
git log

# View in one-line format
git log --oneline

# Show last 5 commits
git log -5

# Show commits with statistics
git log --stat

# Show commits with diff
git log -p

# Pretty format (custom)
git log --pretty=format:"%h %an %s"
# %h = short hash
# %H = full hash
# %an = author name
# %ae = author email
# %s = subject
# %b = body
# %cr = committer date relative

# Show commits affecting specific file
git log -- path/to/file.txt

# Show commits in range
git log v1.0..v2.0

# Show commits from specific author
git log --author="John Doe"

# Show commits with grep
git log --grep="fix"

# Show commits since/until date
git log --since="2024-01-01" --until="2024-12-31"

# Visualize branch structure
git log --oneline --graph --all
```

## Viewing Commits

```bash
# Show commit details
git show abc123

# Show specific file version in commit
git show abc123:path/to/file.txt

# Show changes in commit
git show abc123 --stat

# Show commit without diff
git show abc123 --quiet
```

## Reverting Changes

### Discard Local Changes

```bash
# Discard changes to specific file
git checkout -- path/to/file.txt

# Discard all changes
git checkout -- .

# Discard changes (newer syntax)
git restore path/to/file.txt
```

### Remove Untracked Files

```bash
# List files that would be removed
git clean -n

# Remove untracked files
git clean -f

# Remove untracked files and directories
git clean -fd

# Remove untracked files, directories, and ignored files
git clean -fdx
```

### Unstage Changes

```bash
# Unstage file (older syntax)
git reset HEAD path/to/file.txt

# Unstage file (newer syntax)
git restore --staged path/to/file.txt

# Unstage all
git reset HEAD
```

---

# Branching Strategies

## Branch Operations

```bash
# List local branches
git branch

# List all branches (local and remote)
git branch -a

# List branches with last commit info
git branch -v

# Create new branch
git branch feature/login

# Create and checkout branch
git checkout -b feature/login

# Modern syntax for checkout and create
git switch -c feature/login

# Rename branch
git branch -m old-name new-name

# Delete branch (only if fully merged)
git branch -d feature/login

# Force delete branch
git branch -D feature/login

# Delete remote branch
git push origin --delete feature/login

# Switch to branch
git checkout main

# Modern syntax
git switch main

# Track remote branch
git branch --track feature main origin/feature
```

## Common Branching Strategies

### 1. Git Flow (Gitflow)

Best for: Large projects with scheduled releases

```
main (production ready)
    ↑
    └─── release/1.0
         ↑
         └─── develop (integration branch)
              ↑
              ├─── feature/auth
              ├─── feature/payments
              └─── hotfix/critical-bug
```

**Branch Types:**
- `main` — Production-ready code, tagged with versions
- `develop` — Integration branch, base for features
- `feature/*` — Individual features, branch from develop
- `release/*` — Release preparation, branch from develop
- `hotfix/*` — Critical fixes for production, branch from main

**Workflow:**
```bash
# Start feature
git checkout -b feature/user-profile develop

# Work on feature...
git add .
git commit -m "Add user profile"

# Create pull request to develop

# Finish release
git checkout -b release/1.1 develop
# Update version numbers
git commit -m "Bump version to 1.1"

# Merge to main
git checkout main
git merge --no-ff release/1.1
git tag -a v1.1 -m "Release 1.1"

# Back to develop
git checkout develop
git merge --no-ff release/1.1

# Delete release branch
git branch -d release/1.1
```

### 2. GitHub Flow (Simpler)

Best for: Continuous deployment, small teams

```
main (always deployable)
    ↑
    └─── feature/auth
    ↑
    └─── bugfix/login-issue
    ↑
    └─── docs/readme
```

**Workflow:**
```bash
# Create feature branch
git checkout -b feature/search main

# Work on feature
git add .
git commit -m "Add search functionality"

# Push and create PR
git push origin feature/search

# After review and merge to main
git checkout main
git pull
```

### 3. Trunk-Based Development

Best for: High-frequency deployments, DevOps teams

```
main (deployed multiple times daily)
    ↑
    ├─── Feature flags for incomplete work
    ├─── Short-lived branches (<1 day)
    └─── Rapid merging and deployment
```

**Characteristics:**
- Very short-lived branches (1-2 days max)
- Frequent commits to main
- Feature flags for incomplete features
- Continuous deployment pipeline

```bash
# Short-lived feature branch
git checkout -b feature/analytics main

# Minimal changes, quick turnaround
git add .
git commit -m "Add basic analytics"

# Merge and deploy same day
git push origin feature/analytics
# (PR approved)
git checkout main
git pull
git merge feature/analytics
git push origin main
```

---

# Merging & Conflict Resolution

## Merge Strategies

### Fast-Forward Merge

When feature branch is directly ahead of main:

```
Before:
main ─── A ─── B ─── C
                     ↑ feature

After Fast-Forward:
main ─── A ─── B ─── C
                     ↑
```

```bash
git merge feature
# Result: main points to C
```

### Three-Way Merge

When branches have diverged:

```
Before:
main   ─── A ─── B ─── D
                 ↓
feature        ─── C

After Three-Way Merge:
main   ─── A ─── B ─── D ─── M (merge commit)
                 ↓           ↗
feature        ─── C ─────────

M is created by combining:
- Common ancestor: B
- Version from main: D
- Version from feature: C
```

```bash
git merge feature
# Creates merge commit M combining D and C
```

### Rebase Merge

Reapplying commits on top of another branch:

```
Before:
main   ─── A ─── B ─── D
                 ↓
feature        ─── C

After Rebase:
main   ─── A ─── B ─── D
                       ↓
feature              ─── C'

Then fast-forward main:
main   ─── A ─── B ─── D ─── C'
```

```bash
# Rebase feature onto main
git rebase main feature

# Fast-forward main
git checkout main
git merge feature
# Result: linear history
```

## Performing Merges

```bash
# Merge branch into current branch
git merge feature

# Merge without fast-forward (always creates merge commit)
git merge --no-ff feature

# Squash and merge (all feature commits become one)
git merge --squash feature
git commit -m "Add feature X"

# Abort merge if conflicts occur
git merge --abort
```

## Conflict Resolution

### Understanding Conflicts

When Git can't automatically merge changes:

```
<<<<<<< HEAD
function login() {
    // Current branch implementation
}
======= 
function login() {
    // Incoming branch implementation
}
>>>>>>> feature/auth
```

### Resolving Conflicts

**Step 1: Identify conflicted files**
```bash
git status
# Shows files with conflicts
```

**Step 2: View conflict details**
```bash
git diff

# Or use merge tool
git mergetool
```

**Step 3: Manually resolve**
Edit file and choose which version to keep:

```javascript
// Option A: Keep current branch
function login() {
    // Current branch implementation
}

// Option B: Keep incoming branch
function login() {
    // Incoming branch implementation
}

// Option C: Combine both
function login() {
    // Merged implementation with both changes
}
```

**Step 4: Mark as resolved and complete merge**
```bash
# Old syntax
git add resolved-file.js
git commit -m "Resolve merge conflict"

# Newer syntax
git add resolved-file.js
git commit
```

### Advanced Conflict Resolution

```bash
# Accept current branch version for all conflicts
git checkout --ours -- conflicted-file.js
git add conflicted-file.js

# Accept incoming branch version for all conflicts
git checkout --theirs -- conflicted-file.js
git add conflicted-file.js

# Abort entire merge
git merge --abort

# View changes from both sides
git diff --ours   # Current branch
git diff --theirs # Incoming branch

# Configure merge strategy
git config merge.strategy recursive

# Custom merge driver for specific file types
git config merge.*.driver 'custom-merge-script %O %A %B'
```

---

# Distributed Workflows

## Remote Operations

```bash
# List remote repositories
git remote

# List remote URLs
git remote -v

# Add remote
git remote add origin https://github.com/user/repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin upstream

# View remote details
git remote show origin
```

## Fetching, Pulling, Pushing

### Fetch
Downloads changes from remote without merging

```bash
# Fetch from default remote
git fetch

# Fetch from specific remote
git fetch origin

# Fetch specific branch
git fetch origin main

# Fetch all remotes
git fetch --all

# Prune deleted remote branches
git fetch --prune
```

### Pull
Fetch + merge in one command

```bash
# Pull from default remote/branch
git pull

# Pull and rebase instead of merge
git pull --rebase

# Pull with specific strategy
git pull --strategy=recursive

# Pull specific branch
git pull origin feature
```

### Push
Upload commits to remote

```bash
# Push to default remote
git push

# Push specific branch
git push origin feature

# Push all branches
git push --all

# Push tags
git push --tags

# Push specific tag
git push origin v1.0

# Force push (use with caution!)
git push --force

# Force push safely (fails if remote has new commits)
git push --force-with-lease

# Push and set upstream
git push -u origin feature
```

## Upstream Tracking

```bash
# Set upstream when pushing
git push -u origin feature

# Track existing remote branch
git branch -u origin/main

# View tracking information
git branch -vv

# Unset tracking
git branch --unset-upstream
```

## Common Workflows

### Feature Branch Workflow

```bash
# 1. Create and checkout feature branch
git checkout -b feature/dark-mode

# 2. Work on feature
echo "/* Dark mode styles */" >> styles.css
git add styles.css
git commit -m "Add dark mode styles"

# 3. Push branch to remote
git push -u origin feature/dark-mode

# 4. Create pull request on GitHub/GitLab

# 5. After approval, merge on remote

# 6. Update local main
git checkout main
git pull

# 7. Delete feature branch
git branch -d feature/dark-mode
git push origin --delete feature/dark-mode
```

### Fork Workflow

Used in open source projects:

```bash
# 1. Fork repository on GitHub (creates your copy)

# 2. Clone your fork
git clone https://github.com/yourname/project.git
cd project

# 3. Add upstream to track original repo
git remote add upstream https://github.com/original/project.git

# 4. Create feature branch
git checkout -b fix/bug-123

# 5. Work and commit
git add .
git commit -m "Fix issue #123"

# 6. Fetch latest from upstream
git fetch upstream

# 7. Rebase on upstream main
git rebase upstream/main

# 8. Push to your fork
git push origin fix/bug-123

# 9. Create pull request from your fork to upstream

# 10. After merge, sync your fork
git fetch upstream
git checkout main
git rebase upstream/main
git push origin main
```

### Pull Request Review Workflow

```bash
# Someone submits PR
# You want to review their branch

# 1. Fetch all remote changes
git fetch origin

# 2. Checkout their branch
git checkout -b reviewer/feature origin/feature/new-search

# 3. Test and review locally
# ... run tests, try functionality ...

# 4. If changes needed, comment on PR

# 5. If approved, merge on GitHub/GitLab

# 6. Clean up
git checkout main
git pull
git branch -d reviewer/feature
```

---

# Best Practices

## Commit Hygiene

### Write Good Commit Messages

**Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat` — New feature
- `fix` — Bug fix
- `docs` — Documentation
- `style` — Formatting, missing semicolons
- `refactor` — Code restructuring without feature change
- `perf` — Performance improvement
- `test` — Tests
- `chore` — Tooling, dependencies

**Example:**
```
feat(auth): add two-factor authentication

Add optional 2FA for user accounts using TOTP algorithm.
Users can enable 2FA in account settings.

- Generate secret key on backend
- Implement TOTP validation
- Add QR code display

Closes #456
```

### Atomic Commits

Each commit should represent a single logical change:

```bash
# Good: Each commit is one clear change
commit 1: Add user model
commit 2: Add user repository
commit 3: Add user controller
commit 4: Add user tests

# Bad: Multiple unrelated changes in one commit
commit 1: Fix login bug, add user model, update styling, fix typo
```

### Avoid Common Mistakes

```bash
# Don't commit sensitive data
# .env files, API keys, passwords

# Don't commit large binary files
# Use Git LFS for images, videos

# Don't commit dependencies
# Use package manager (npm, Maven)

# Don't commit build artifacts
# Use .gitignore for /build, /dist, /node_modules
```

## Gitignore Best Practices

```
# .gitignore

# Environment variables
.env
.env.local
.env.*.local

# Dependencies
node_modules/
vendor/
.venv/

# Build artifacts
dist/
build/
*.class
*.jar

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Logs
logs/
*.log

# Coverage
coverage/
.nyc_output/
```

## Code Review Guidelines

**For Reviewers:**
- Test the changes locally
- Review logic and architecture
- Check for code quality and consistency
- Ask questions if unclear
- Approve when satisfied

**For Contributors:**
- Keep PRs small and focused
- Write clear PR description
- Link related issues
- Respond to feedback promptly
- Rebase instead of merge commits when requested

## Authentication & Security

### SSH Keys

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# List keys
ls -la ~/.ssh/

# Add to SSH agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Add public key to GitHub
# Copy contents of ~/.ssh/id_ed25519.pub

# Test connection
ssh -T git@github.com
```

### Signing Commits

```bash
# Setup GPG key
gpg --gen-key

# List keys
gpg --list-secret-keys

# Configure Git to use key
git config --global user.signingKey ABC123...

# Sign commits
git commit -S -m "message"

# Always sign commits
git config --global commit.gpgSign true

# Verify signatures
git log --show-signature
```

---

# Advanced Techniques

## Interactive Rebase

Reorder, squash, or edit commits:

```bash
# Rebase last 3 commits
git rebase -i HEAD~3

# Interactive rebase opens editor with:
# pick abc123 First commit
# pick def456 Second commit
# pick ghi789 Third commit

# Commands:
# p = pick (use commit)
# r = reword (change commit message)
# e = edit (modify commit)
# s = squash (combine with previous, keep message)
# f = fixup (combine, discard message)
# d = drop (remove commit)
```

## Cherry-Pick

Apply specific commits to current branch:

```bash
# Apply single commit
git cherry-pick abc123

# Apply multiple commits
git cherry-pick abc123 def456 ghi789

# Apply range of commits
git cherry-pick abc123..ghi789

# Continue after conflict
git cherry-pick --continue

# Abort cherry-pick
git cherry-pick --abort
```

## Stashing

Temporarily save changes without committing:

```bash
# Stash current changes
git stash

# Stash with message
git stash push -m "work in progress"

# List stashes
git stash list

# Apply stash (keeps it)
git stash apply

# Pop stash (removes it)
git stash pop

# Pop specific stash
git stash pop stash@{2}

# Drop stash
git stash drop

# Create branch from stash
git stash branch feature-from-stash
```

## Reflog

Reference log tracking HEAD movements:

```bash
# View reflog
git reflog

# Shows:
# abc123 HEAD@{0}: commit: Add feature
# def456 HEAD@{1}: checkout: switch to main
# ghi789 HEAD@{2}: rebase -i: squash commit

# Recover lost commit
git checkout abc123

# Reset to previous state
git reset --hard HEAD@{2}
```

## Bisect

Binary search to find which commit introduced a bug:

```bash
# Start bisect
git bisect start

# Mark current (broken) commit
git bisect bad

# Mark known good commit
git bisect good v1.0

# Git checks out middle commit
# Test if bug exists

# If bug exists
git bisect bad

# If bug doesn't exist
git bisect good

# Repeat until Git identifies culprit

# End bisect
git bisect reset
```

## Submodules

Include external repositories:

```bash
# Add submodule
git submodule add https://github.com/user/lib.git lib

# Clone repo with submodules
git clone --recurse-submodules https://github.com/user/project.git

# Initialize submodules
git submodule init
git submodule update

# Update all submodules
git submodule update --remote

# Remove submodule
git rm lib
rm -rf .git/modules/lib
```

## Hooks

Scripts that run automatically on Git events:

```bash
# Location: .git/hooks/

# Common hooks:
# pre-commit — Before commit (run tests, linters)
# pre-push — Before push (run tests, check format)
# post-merge — After merge (install dependencies)
# commit-msg — Validate commit message format

# Example pre-commit hook:
#!/bin/bash
npm run lint
npm run test

# Make executable
chmod +x .git/hooks/pre-commit
```

---

## Reference Sheet

### Essential Commands

| Command | Purpose |
|---------|---------|
| `git init` | Initialize repository |
| `git clone <url>` | Clone repository |
| `git add <file>` | Stage changes |
| `git commit -m "msg"` | Create commit |
| `git push` | Upload commits |
| `git pull` | Download and merge |
| `git branch` | List branches |
| `git checkout -b <branch>` | Create and switch branch |
| `git merge <branch>` | Merge branch |
| `git log` | View history |
| `git diff` | View changes |
| `git status` | View state |

### When to Use Each Strategy

| Strategy | When | Pros | Cons |
|----------|------|------|------|
| Git Flow | Large projects, scheduled releases | Clear structure, hotfixes | Complex for small teams |
| GitHub Flow | Continuous deployment, small teams | Simple, frequent deploys | May need hotfix process |
| Trunk-Based | High frequency deployments, DevOps | Quick feedback, simple | Requires good testing |
| Fork Flow | Open source, many contributors | Preserves project control | More steps per change |

This guide covers modern Git practices used in production systems! 🚀
