# Git & Version Control - Practical Examples
## Real-World Workflows & Complete Scenarios

---

## Table of Contents
1. [Initial Setup & Configuration](#initial-setup--configuration)
2. [Feature Development Workflow](#feature-development-workflow)
3. [Git Flow Implementation](#git-flow-implementation)
4. [Handling Merge Conflicts](#handling-merge-conflicts)
5. [Collaborative Development](#collaborative-development)
6. [Code Review & Pull Requests](#code-review--pull-requests)
7. [Release Management](#release-management)
8. [Troubleshooting Common Issues](#troubleshooting-common-issues)
9. [Advanced Scenarios](#advanced-scenarios)
10. [Team Collaboration Patterns](#team-collaboration-patterns)

---

# Initial Setup & Configuration

## First-Time Git Setup

```bash
# 1. Install Git
# macOS: brew install git
# Ubuntu: sudo apt-get install git
# Verify: git --version

# 2. Configure user identity (required for commits)
git config --global user.name "Jane Developer"
git config --global user.email "jane@example.com"

# 3. Configure editor for commit messages
git config --global core.editor "nano"  # or vim, code, etc.

# 4. Configure merge tool
git config --global merge.tool "vimdiff"

# 5. Enable useful options
git config --global color.ui true           # Colored output
git config --global core.autocrlf true      # Line ending handling (Windows)
git config --global pull.rebase false       # Prefer merge over rebase on pull
git config --global push.default current    # Push current branch only

# 6. Configure aliases for faster work
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --graph --oneline --all'

# 7. Verify configuration
git config --global --list
```

## Repository Setup

```bash
# Create new repository
mkdir my-project
cd my-project
git init

# Create .gitignore
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
vendor/
.venv/

# Environment variables
.env
.env.local

# Build artifacts
dist/
build/
*.class

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Logs
logs/
*.log
EOF

# Initial commit
git add .gitignore
git commit -m "chore: initial commit with .gitignore"

# Connect to remote
git remote add origin https://github.com/yourusername/my-project.git
git branch -M main
git push -u origin main
```

---

# Feature Development Workflow

## Complete Feature Branch Workflow

```bash
# ============================================
# SCENARIO: Implementing user authentication
# ============================================

# Step 1: Update local main branch
git checkout main
git pull origin main

# Step 2: Create feature branch
git checkout -b feature/user-auth

# Step 3: Make first commit
# Create User.java
cat > src/main/java/User.java << 'EOF'
public class User {
    private Long id;
    private String email;
    private String password;
    
    // Constructor, getters, setters
}
EOF

git add src/main/java/User.java
git commit -m "feat(auth): add User entity"

# Step 4: Make second commit
# Create UserRepository.java
cat > src/main/java/UserRepository.java << 'EOF'
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
EOF

git add src/main/java/UserRepository.java
git commit -m "feat(auth): add UserRepository"

# Step 5: Make third commit
# Create AuthController.java
cat > src/main/java/AuthController.java << 'EOF'
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody LoginRequest request) {
        // Login logic
    }
}
EOF

git add src/main/java/AuthController.java
git commit -m "feat(auth): add AuthController with login endpoint"

# Step 6: View commits
git log --oneline
# Output:
# abc123 feat(auth): add AuthController with login endpoint
# def456 feat(auth): add UserRepository
# ghi789 feat(auth): add User entity
# jkl012 chore: initial commit with .gitignore

# Step 7: Push feature branch
git push -u origin feature/user-auth

# Step 8: Create pull request (on GitHub/GitLab)
# Click "Compare & pull request"
# Add title: "Add user authentication"
# Add description:
# - Implements login endpoint
# - Adds User entity and repository
# - Uses Spring Security for password hashing

# Step 9: Respond to code review feedback
# Reviewer asks to add @Valid annotation

# Make adjustment
git add src/main/java/AuthController.java
git commit -m "refactor(auth): add validation to LoginRequest"

git push origin feature/user-auth
# PR updates automatically

# Step 10: After approval, merge on GitHub/GitLab
# (Use "Squash and merge" or "Create merge commit" option)

# Step 11: Update local repository
git checkout main
git pull origin main

# Step 12: Delete local feature branch
git branch -d feature/user-auth

# Step 13: Delete remote feature branch
git push origin --delete feature/user-auth

# Step 14: Verify history on main
git log --oneline
```

## Interactive Development Session

```bash
# ============================================
# SCENARIO: Working with multiple commits
# ============================================

# Start feature
git checkout -b feature/search-functionality

# First work session - search basic structure
echo "class SearchService { }" > SearchService.java
git add SearchService.java
git commit -m "feat: add SearchService class"

# Second work session - add search logic
cat >> SearchService.java << 'EOF'

public List<Product> search(String query) {
    return repository.findByNameContaining(query);
}
EOF

git add SearchService.java
git commit -m "feat: implement basic search logic"

# Third work session - add filters
cat >> SearchService.java << 'EOF'

public List<Product> searchWithFilters(String query, SearchFilter filter) {
    return repository.findByNameContainingAndFilter(query, filter);
}
EOF

git add SearchService.java
git commit -m "feat: add search filtering"

# Fourth work session - write tests
cat > SearchServiceTest.java << 'EOF'
public class SearchServiceTest {
    @Test
    public void testSearchReturnsResults() { }
    
    @Test
    public void testSearchWithFiltersWorks() { }
}
EOF

git add SearchServiceTest.java
git commit -m "test: add SearchService tests"

# View all commits
git log --oneline

# Push for review
git push -u origin feature/search-functionality

# After approval, squash commits for cleaner history
git checkout main
git pull origin main

# Option 1: Squash when merging (on GitHub)
# Use "Squash and merge" button

# Option 2: Squash locally before push
git checkout feature/search-functionality
git rebase -i main
# Mark all commits except first as 'f' (fixup)
# This squashes them into first commit
git push --force-with-lease origin feature/search-functionality
```

---

# Git Flow Implementation

## Complete Git Flow Example

```bash
# ============================================
# SCENARIO: Multi-feature development with Git Flow
# ============================================

# Initial setup
git clone https://github.com/project/repo.git
cd repo

# Create develop branch (if doesn't exist)
git branch develop origin/develop
git checkout develop

# ============================================
# DEVELOPER 1: Feature A
# ============================================

# Create feature branch
git checkout -b feature/payment-gateway develop

# Work on feature
echo "class PaymentGateway { }" > PaymentGateway.java
git add PaymentGateway.java
git commit -m "feat(payment): add PaymentGateway integration"

git push -u origin feature/payment-gateway

# Create PR to develop branch
# After approval, merge to develop

# ============================================
# DEVELOPER 2: Feature B (concurrent work)
# ============================================

git checkout develop
git pull origin develop

git checkout -b feature/email-notifications develop

echo "class EmailService { }" > EmailService.java
git add EmailService.java
git commit -m "feat(email): add EmailService"

git push -u origin feature/email-notifications

# Create PR to develop
# After approval, merge to develop

# ============================================
# RELEASE PREPARATION
# ============================================

git checkout develop
git pull origin develop

# Create release branch
git checkout -b release/1.2 develop

# Update version number
sed -i 's/version=1.1/version=1.2/' pom.xml
git add pom.xml
git commit -m "chore: bump version to 1.2"

# Fix any release-related bugs
# ... make fixes ...
git add .
git commit -m "fix(release): correct migration script"

# Merge to main
git checkout main
git pull origin main
git merge --no-ff release/1.2
git tag -a v1.2 -m "Release version 1.2"
git push origin main
git push origin v1.2

# Merge back to develop
git checkout develop
git pull origin develop
git merge --no-ff release/1.2
git push origin develop

# Delete release branch
git branch -d release/1.2
git push origin --delete release/1.2

# ============================================
# HOTFIX FOR PRODUCTION BUG
# ============================================

# Create hotfix branch from main
git checkout -b hotfix/critical-payment-bug main

# Fix the bug
# ... edit PaymentGateway.java ...
git add PaymentGateway.java
git commit -m "fix(payment): handle null pointer in amount validation"

# Merge to main
git checkout main
git merge --no-ff hotfix/critical-payment-bug
git tag -a v1.2.1 -m "Hotfix release 1.2.1"
git push origin main
git push origin v1.2.1

# Merge back to develop
git checkout develop
git merge --no-ff hotfix/critical-payment-bug
git push origin develop

# Clean up
git branch -d hotfix/critical-payment-bug
git push origin --delete hotfix/critical-payment-bug

# ============================================
# Visualize flow
# ============================================

git log --graph --oneline --all
# Output shows branching pattern:
# *   v1.2.1 Merge hotfix...
# |\
# | * fix(payment): handle null pointer...
# |/
# *   v1.2 Merge release/1.2...
# |\
# | * chore: bump version to 1.2
# |/
# *   Merge feature/email-notifications...
# |\
# | * feat(email): add EmailService
# |/
# *   Merge feature/payment-gateway...
```

---

# Handling Merge Conflicts

## Conflict Resolution in Practice

```bash
# ============================================
# SCENARIO: Merge conflict and resolution
# ============================================

# Step 1: Try to merge feature branch
git merge feature/new-ui

# Output:
# Auto-merging src/main/java/UserController.java
# CONFLICT (content): Merge conflict in src/main/java/UserController.java
# Automatic merge failed; fix conflicts and then commit the result.

# Step 2: Check status
git status

# Output:
# On branch main
# You have unmerged paths.
#   (use "git add/rm <file>..." as appropriate to mark resolution)
# both modified:   src/main/java/UserController.java

# Step 3: View the conflict
cat src/main/java/UserController.java

# Output shows:
# <<<<<<< HEAD
# @GetMapping("/users/{id}")
# public ResponseEntity<User> getUser(@PathVariable Long id) {
#     return ResponseEntity.ok(userService.findById(id));
# }
# =======
# @GetMapping("/users/{id}")
# public ResponseEntity<UserDTO> getUser(@PathVariable Long id) {
#     return ResponseEntity.ok(userService.findUserDTO(id));
# }
# >>>>>>> feature/new-ui

# Step 4: Understand the conflict
# HEAD (current branch): Returns User object
# feature/new-ui: Returns UserDTO object (new implementation)

# Step 5: Decide on resolution
# Option 1: Keep our version
git checkout --ours src/main/java/UserController.java
git add src/main/java/UserController.java

# Option 2: Use their version
git checkout --theirs src/main/java/UserController.java
git add src/main/java/UserController.java

# Option 3: Manually merge (most common)
cat > src/main/java/UserController.java << 'EOF'
@GetMapping("/users/{id}")
public ResponseEntity<UserDTO> getUser(@PathVariable Long id) {
    User user = userService.findById(id);
    return ResponseEntity.ok(mapper.toDTO(user));
}
EOF

git add src/main/java/UserController.java

# Step 6: Check for other conflicts
git diff --name-only --diff-filter=U

# Step 7: Complete merge
git commit -m "Merge feature/new-ui with UserDTO conversion"

# Step 8: Verify result
git log --oneline -2
```

## Conflict Prevention

```bash
# ============================================
# BEST PRACTICE: Avoid conflicts through good workflow
# ============================================

# 1. Keep branches short-lived
# Merge within 1-2 days to minimize divergence

# 2. Communicate with team
# Don't work on same files simultaneously

# 3. Pull frequently
git pull origin develop
# Pull often to stay in sync

# 4. Rebase on develop before pushing
git fetch origin
git rebase origin/develop
git push -u origin feature/my-feature

# 5. Use feature branches correctly
# Each feature in separate branch
# Don't commit directly to develop/main

# 6. Small, focused commits
# Easier to resolve conflicts manually

# Example avoiding conflicts:
git checkout -b feature/user-profile
# Only modify UserProfile.java and UserProfileController.java
# Don't touch other files
git push -u origin feature/user-profile

# Teammate can work on:
git checkout -b feature/payment-system
# Only modify Payment.java and PaymentController.java
# No conflict since different files!
```

---

# Collaborative Development

## Multiple Developers Workflow

```bash
# ============================================
# SCENARIO: 3 developers on same feature
# ============================================

# Initial state: All start with updated main
git checkout main
git pull origin main

# ============================================
# DEVELOPER 1: UserService
# ============================================

git checkout -b feature/advanced-search

# Create UserService
cat > UserService.java << 'EOF'
@Service
public class UserService {
    public List<User> searchByName(String name) {
        return userRepository.findByName(name);
    }
}
EOF

git add UserService.java
git commit -m "feat: add UserService with search"
git push -u origin feature/advanced-search

# ============================================
# DEVELOPER 2: SearchRepository
# ============================================

git checkout main
git pull origin main

# Fetch the feature branch to work on same feature
git checkout feature/advanced-search
git pull origin feature/advanced-search

# Create SearchRepository
cat > SearchRepository.java << 'EOF'
public interface SearchRepository extends JpaRepository<SearchLog, Long> {
    List<SearchLog> findByUser(User user);
}
EOF

git add SearchRepository.java
git commit -m "feat: add SearchRepository for search logging"
git push origin feature/advanced-search

# ============================================
# DEVELOPER 1: Updates and pulls
# ============================================

git pull origin feature/advanced-search
# Now has SearchRepository from Developer 2

# Adds caching to UserService
cat > UserService.java << 'EOF'
@Service
public class UserService {
    @Cacheable("userSearch")
    public List<User> searchByName(String name) {
        return userRepository.findByName(name);
    }
}
EOF

git add UserService.java
git commit -m "refactor: add caching to search"
git push origin feature/advanced-search

# ============================================
# DEVELOPER 3: SearchController (joins later)
# ============================================

git checkout feature/advanced-search
git pull origin feature/advanced-search

# Has both UserService (with caching) and SearchRepository

cat > SearchController.java << 'EOF'
@RestController
@RequestMapping("/api/search")
public class SearchController {
    @GetMapping
    public ResponseEntity<List<User>> search(@RequestParam String query) {
        return ResponseEntity.ok(userService.searchByName(query));
    }
}
EOF

git add SearchController.java
git commit -m "feat: add SearchController endpoint"
git push origin feature/advanced-search

# ============================================
# FINAL: Create pull request
# ============================================

# All developers agree to merge feature branch
# Create PR on GitHub/GitLab
# After review: Merge to main

git checkout main
git pull origin main

# All three developers update local
git checkout main
git pull origin main
# Now have feature on main

# Clean up
git branch -d feature/advanced-search
git push origin --delete feature/advanced-search
```

---

# Code Review & Pull Requests

## Complete PR Workflow

```bash
# ============================================
# CONTRIBUTOR CREATING PR
# ============================================

# Create feature branch with meaningful name
git checkout -b feature/add-user-validation

# Make focused changes
cat > UserValidator.java << 'EOF'
public class UserValidator {
    public boolean isValidEmail(String email) {
        return email.matches("^[A-Za-z0-9+_.-]+@(.+)$");
    }
    
    public boolean isValidPassword(String password) {
        return password.length() >= 8;
    }
}
EOF

git add UserValidator.java
git commit -m "feat(validation): add UserValidator class"

# Add tests
cat > UserValidatorTest.java << 'EOF'
public class UserValidatorTest {
    @Test
    public void testValidEmail() {
        assertTrue(validator.isValidEmail("user@example.com"));
    }
    
    @Test
    public void testInvalidEmail() {
        assertFalse(validator.isValidEmail("invalid.email"));
    }
    
    @Test
    public void testPasswordMinLength() {
        assertTrue(validator.isValidPassword("password123"));
        assertFalse(validator.isValidPassword("short"));
    }
}
EOF

git add UserValidatorTest.java
git commit -m "test: add UserValidatorTest cases"

# Update documentation
cat > VALIDATION.md << 'EOF'
# Validation

This module provides validation utilities for user input.

## UserValidator

Validates email and password formats.

```java
UserValidator validator = new UserValidator();
validator.isValidEmail("user@example.com"); // true
validator.isValidPassword("secure123"); // true
```
EOF

git add VALIDATION.md
git commit -m "docs: add validation documentation"

# Push and create PR
git push -u origin feature/add-user-validation

# On GitHub: Click "Create Pull Request"
# Fill in template:
# Title: Add user input validation
# Description:
# ## What does this PR do?
# Implements validation for user email and password
# 
# ## Why?
# Improve security by validating user input before processing
# 
# ## Changes
# - Added UserValidator class with email and password validation
# - Added comprehensive unit tests
# - Updated documentation
# 
# ## Related Issues
# Closes #123
# 
# ## Testing
# Run: mvn test
# All tests passing locally

# ============================================
# REVIEWER REVIEWING PR
# ============================================

# Step 1: Fetch the PR branch locally
git fetch origin pull/456/head:pr-review
git checkout pr-review

# Step 2: Run tests locally
mvn test
# All tests pass ✓

# Step 3: Review code
# - Check logic
# - Look for bugs
# - Check performance
# - Verify tests cover changes

# Step 4: Test manually
# Build and test the feature

# Step 5: Leave comments on GitHub/GitLab
# Comment on specific lines:
# "Consider using EmailValidator utility from commons-validator"
# "Password validation should also check for special characters"

# Step 6: After contributor makes changes
# Pull latest
git pull origin feature/add-user-validation

# Verify fixes
# Leave approval comment: "Looks great! 👍"

# ============================================
# MERGING THE PR
# ============================================

# On GitHub: Click "Merge pull request"
# Choose merge strategy:
# - "Create a merge commit" (preserves history)
# - "Squash and merge" (clean history)
# - "Rebase and merge" (linear history)

# Usually: Use "Squash and merge" for feature PRs

# Local cleanup after merge
git checkout main
git pull origin main

git branch -d feature/add-user-validation
git push origin --delete feature/add-user-validation

# Verify PR merged
git log --oneline main | head -5
```

---

# Release Management

## Release Process

```bash
# ============================================
# CREATING A RELEASE
# ============================================

# Step 1: Create release branch
git checkout -b release/2.0 develop

# Step 2: Update version numbers
# pom.xml, build.gradle, package.json, etc.
sed -i 's/<version>1.9.0/<version>2.0.0/' pom.xml

# CHANGELOG.md
cat > CHANGELOG.md << 'EOF'
# Changelog

## [2.0.0] - 2024-11-05

### Added
- User authentication system
- Advanced search functionality
- Email notifications

### Fixed
- Performance issue in product listing
- Memory leak in background jobs

### Breaking Changes
- Removed deprecated /api/v1/users endpoint
- Changed password requirements to minimum 12 characters
EOF

git add pom.xml CHANGELOG.md
git commit -m "chore(release): prepare release 2.0.0"

# Step 3: Test release candidate
# Run all tests
mvn clean test

# Run integration tests
mvn integration-test

# Manual testing
# ... test all features ...

# Step 4: Merge to main
git checkout main
git pull origin main
git merge --no-ff release/2.0

# Step 5: Tag release
git tag -a v2.0.0 -m "Release version 2.0.0"

# Step 6: Push
git push origin main
git push origin v2.0.0

# Step 7: Merge back to develop
git checkout develop
git pull origin develop
git merge --no-ff release/2.0
git push origin develop

# Step 8: Delete release branch
git branch -d release/2.0
git push origin --delete release/2.0

# Step 9: Create release notes on GitHub
# Go to Releases tab
# Create new release from tag v2.0.0
# Add release notes from CHANGELOG.md

# ============================================
# HOTFIX FOR PRODUCTION BUG
# ============================================

# Customer reports: "Can't login with special characters in password"

# Step 1: Create hotfix branch
git checkout -b hotfix/special-chars-auth main

# Step 2: Fix the bug
# Edit UserValidator.java
cat > UserValidator.java << 'EOF'
public class UserValidator {
    public boolean isValidPassword(String password) {
        // Allow special characters now
        return password.length() >= 8;
    }
}
EOF

git add UserValidator.java
git commit -m "fix(auth): allow special characters in passwords"

# Step 3: Test fix
mvn test

# Step 4: Merge to main
git checkout main
git merge --no-ff hotfix/special-chars-auth

# Step 5: Tag hotfix release
git tag -a v2.0.1 -m "Hotfix: allow special chars in passwords"

# Step 6: Push
git push origin main
git push origin v2.0.1

# Step 7: Merge back to develop
git checkout develop
git merge --no-ff hotfix/special-chars-auth
git push origin develop

# Step 8: Clean up
git branch -d hotfix/special-chars-auth
git push origin --delete hotfix/special-chars-auth

# ============================================
# DEPLOY PROCESS
# ============================================

# After tagging release:
git checkout v2.0.0

# Build
mvn clean package

# Run deployment script
./scripts/deploy.sh production v2.0.0

# Verify
curl https://api.example.com/health
# Should return 200 with version 2.0.0

# Monitor
# Watch logs, metrics, error tracking
```

---

# Troubleshooting Common Issues

## Undoing Changes

```bash
# ============================================
# Undo unsaved changes
# ============================================

# Discard all unstaged changes
git checkout -- .

# Discard changes to specific file
git checkout -- src/main/java/User.java

# Remove untracked files
git clean -fd

# ============================================
# Undo staged changes
# ============================================

# Unstage file (keep changes)
git reset HEAD src/main/java/User.java

# Unstage all
git reset HEAD

# ============================================
# Undo commits
# ============================================

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Undo specific commit in history (creates new commit)
git revert abc123

# ============================================
# Recover lost commits
# ============================================

# View all recent actions
git reflog

# Output:
# abc123 HEAD@{0}: commit: Add feature X
# def456 HEAD@{1}: reset: moving to HEAD~1
# ghi789 HEAD@{2}: commit: Work in progress

# Recover lost work
git checkout abc123

# Or reset to specific point
git reset --hard HEAD@{2}
```

## Fixing Common Mistakes

```bash
# ============================================
# Committed to wrong branch
# ============================================

# Created 3 commits on main by mistake
# Meant to create feature branch

# Solution:
# 1. Create feature branch with commits
git branch feature/my-feature

# 2. Reset main to before commits
git reset --hard HEAD~3

# 3. Switch to feature branch
git checkout feature/my-feature

# ============================================
# Committed sensitive data
# ============================================

# Accidentally committed .env with API key

# Solution: Remove from history
git filter-branch --tree-filter 'rm -f .env' HEAD

# Or better: Use git-filter-repo
git filter-repo --invert-paths --path .env

# Then force push
git push --force-with-lease origin main

# Rotate API key immediately!

# ============================================
# Wrong commit message
# ============================================

# Committed with typo: "feat: added user authentification"

# Amend message
git commit --amend -m "feat: add user authentication"
git push --force-with-lease

# ============================================
# Need to squash commits before pushing
# ============================================

# Made 5 commits, want to squash into 1
git rebase -i HEAD~5

# Interactive editor shows:
# pick abc123 First commit
# pick def456 Second commit
# pick ghi789 Third commit
# pick jkl012 Fourth commit
# pick mno345 Fifth commit

# Change to:
# pick abc123 First commit
# squash def456 Second commit
# squash ghi789 Third commit
# squash jkl012 Fourth commit
# squash mno345 Fifth commit

# Save and edit final message
# Push
git push -u origin feature/my-feature
```

## Merge Issues

```bash
# ============================================
# Merge conflict during pull
# ============================================

git pull origin develop

# Output:
# CONFLICT (content): Merge conflict in UserController.java
# Automatic merge failed

# Resolution: (see earlier section)

# ============================================
# Accidentally merged wrong branch
# ============================================

# Merged feature into main instead of develop

# Undo merge
git merge --abort  # If merge not completed
git reset --hard HEAD~1  # If already committed

# Recreate merge to correct branch
git checkout develop
git merge feature/my-feature

# ============================================
# Need to abort merge in progress
# ============================================

git merge --abort

# Or go back if already committed
git reset --hard HEAD~1
```

---

# Advanced Scenarios

## Cherry-Pick Workflow

```bash
# ============================================
# Apply specific commit from another branch
# ============================================

# Scenario: Fix is on develop, need it on main immediately

# Find commit hash
git log develop --oneline

# Output includes:
# abc123 fix: critical security vulnerability

# Cherry-pick to main
git checkout main
git cherry-pick abc123

# Verify
git log --oneline main | head -1
# Output: abc123 fix: critical security vulnerability

# If conflict occurs:
# Resolve conflicts manually
git add resolved-file.java
git cherry-pick --continue

# Or abort
git cherry-pick --abort

# ============================================
# Cherry-pick range of commits
# ============================================

# Apply commits def456 through ghi789 from develop to main
git checkout main
git cherry-pick def456..ghi789

# Or with inclusive range
git cherry-pick def456^..ghi789
```

## Interactive Rebase

```bash
# ============================================
# Clean up commit history before pushing
# ============================================

git log --oneline
# Output:
# abc123 feat: add search
# def456 fix: typo in search
# ghi789 feat: add filters
# jkl012 refactor: rename variable
# mno345 feat: add caching

# Want to: squash fix into search commit, reorder others

git rebase -i HEAD~5

# Editor shows:
# pick abc123 feat: add search
# pick def456 fix: typo in search
# pick ghi789 feat: add filters
# pick jkl012 refactor: rename variable
# pick mno345 feat: add caching

# Change to:
# pick abc123 feat: add search
# fixup def456 fix: typo in search
# pick mno345 feat: add caching
# pick ghi789 feat: add filters
# pick jkl012 refactor: rename variable

# Save and exit

# Result: cleaner history
# git log --oneline
# abc123 feat: add search (includes typo fix)
# def456 feat: add caching
# ghi789 feat: add filters
# jkl012 refactor: rename variable

git push --force-with-lease
```

## Stash Management

```bash
# ============================================
# Save work in progress
# ============================================

# Started work on feature, manager needs you on hotfix

# Stash current work
git stash push -m "WIP: feature X implementation"

# Switch to main for hotfix
git checkout main
git pull
git checkout -b hotfix/critical-bug

# ... fix bug ...

git add .
git commit -m "fix: critical bug"
git push

# Back to feature
git checkout feature/feature-x
git stash pop

# Continue working

# ============================================
# Multiple stashes
# ============================================

# View all stashes
git stash list
# Output:
# stash@{0}: WIP: feature X implementation
# stash@{1}: WIP: feature Y investigation
# stash@{2}: fix: experiment with approach

# Apply specific stash without removing
git stash apply stash@{1}

# Pop specific stash (remove after applying)
git stash pop stash@{1}

# Delete specific stash
git stash drop stash@{1}

# Create branch from stash
git stash branch feature-from-stash stash@{1}
```

## Bisect for Bug Finding

```bash
# ============================================
# Find which commit introduced a bug
# ============================================

# Noticed bug in v2.0.0 but wasn't in v1.9.0

git bisect start

# Mark current as bad
git bisect bad v2.0.0

# Mark known good
git bisect good v1.9.0

# Git checks out middle commit
# Test it...

# Bug exists here too
git bisect bad

# Tests middle point between good and bad
# ... continue testing ...

# Eventually finds exact commit
# Output:
# abc123 is the first bad commit
# commit abc123
# Author: John Doe
# Date: Mon Nov 05 10:00:00 2024
#
#   feat: implement new caching layer
#
#   This commit introduced a memory leak
#   ...

# End bisect
git bisect reset

# Now you know exactly which commit caused bug!
```

---

# Team Collaboration Patterns

## Pull Request Review Template

```markdown
# Pull Request

## Description
Brief description of changes

## Related Issues
Closes #123

## Changes
- Change 1
- Change 2
- Change 3

## Type
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation

## How to Test
Steps to test the changes:
1. Step 1
2. Step 2
3. Verify result

## Testing
- [ ] Tested locally
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] No breaking changes

## Checklist
- [ ] Code follows style guidelines
- [ ] No console errors/warnings
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No new warnings generated
```

## Commit Message Style Guide

```
# Good commit messages follow this format:

[Type]([Scope]): [Subject]

[Body - optional]

[Footer - optional]

# Types:
# feat - new feature
# fix - bug fix
# docs - documentation
# style - formatting, missing semicolons
# refactor - code restructuring
# perf - performance improvement
# test - tests
# chore - tooling, dependencies

# Examples:

feat(auth): add two-factor authentication
- Generates TOTP secret
- Validates codes
- Stores backup codes

Closes #456

---

fix(api): handle null pointer in payment processing
PaymentProcessor was not checking for null amount
before calling Math.round()

Closes #789

---

docs: update README with new API endpoint

---

refactor(database): extract connection pooling logic
Extracted connection pooling to separate class
for reusability

---

perf(search): optimize database query
Added index on user_email field
Reduces search time from 500ms to 50ms

Closes #123
```

## Daily Standup with Git

```bash
# ============================================
# Check what changed yesterday
# ============================================

# See commits from yesterday
git log --since="yesterday" --until="today" --oneline

# See your commits
git log --since="yesterday" --until="today" --author="Jane" --oneline

# See commits from team
git log --since="yesterday" --until="today" --all --oneline --graph

# ============================================
# Prepare status update
# ============================================

# What did I work on?
git log --author="jane@example.com" --since="1 week ago" --oneline

# What PRs did I open?
git log --author="jane@example.com" --grep="feat\|fix" --since="1 week ago"

# What's blocking?
git branch -a | grep "feature/"
# Check which branches have open PRs

# ============================================
# Check team progress
# ============================================

# How many commits per developer this week?
git shortlog --since="1 week ago" --summary

# Output:
#     12 Jane Developer
#      8 John Smith
#      5 Bob Johnson

# Most active files
git log --since="1 week ago" --name-only --pretty=format: | sort | uniq -c | sort -rn | head -10
```

---

## Real-World Command Aliases

```bash
# Add to ~/.gitconfig

[alias]
  # Status shortcuts
  st = status
  co = checkout
  br = branch
  ci = commit
  
  # View history
  lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
  
  # Unstage
  unstage = reset HEAD --
  
  # Last commit
  last = log -1 HEAD
  
  # Amend without edit
  amend = commit --amend --no-edit
  
  # Show all branches
  branches = branch -a
  
  # Show remotes
  remotes = remote -v
  
  # Clone all branches
  clone-all = clone --mirror
  
  # Fetch and rebase
  up = pull --rebase
  
  # Interactive rebase on develop
  rebase-develop = rebase -i develop
  
  # Quick stash
  save = stash push -m
  
  # Show what changed
  changes = diff --name-status
  
  # Show commits not yet pushed
  unpushed = log @{u}..
  
  # Delete merged branches
  delete-merged = branch --merged | grep -v '\*\|main\|develop' | xargs -n 1 git branch -d
```

Perfect reference for modern Git workflows and team collaboration! 🚀
