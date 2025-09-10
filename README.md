# Git Commands Reference Guide

## Table of Contents
- [What is Git?](#what-is-git)
- [Git Architecture](#git-architecture)
- [Basic Git Commands](#basic-git-commands)
- [Intermediate Git Commands](#intermediate-git-commands)
- [Advanced Git Commands](#advanced-git-commands)
- [Command Comparisons](#command-comparisons)
- [Workflow Examples](#workflow-examples)
- [Troubleshooting](#troubleshooting)

---

## What is Git?

Git is a **distributed version control system** that tracks changes in files and coordinates work among multiple developers. Unlike centralized systems, every Git repository is a complete copy with full history and version tracking capabilities.

**Key Concepts:**
- **Repository (Repo)**: A directory containing your project files and Git metadata
- **Commit**: A snapshot of your project at a specific point in time
- **Branch**: An independent line of development
- **Remote**: A version of your repository hosted elsewhere (like GitHub)
- **Working Directory**: Your local files where you make changes
- **Staging Area**: A holding area for changes before committing

---

## Git Architecture

Git operates with three main areas:

```
Working Directory  →  Staging Area  →  Repository (.git)
   (your files)       (index/cache)     (commit history)
       ↓                    ↓                 ↓
   [file.txt]         [staged file.txt]  [commit abc123]
       ↓                    ↓                 ↓
    git add            git commit         git push
```

**Working Directory**: Where you edit files
**Staging Area**: Prepares changes for commit (like a draft)
**Repository**: Permanent record of committed changes

---

## Basic Git Commands

### Repository Setup

#### `git init`
**Purpose**: Initialize a new Git repository in the current directory.

**What it does internally:**
- Creates a `.git` directory containing repository metadata
- Sets up initial repository structure (objects, refs, hooks, etc.)
- Creates initial branch (usually `main` or `master`)

**When to use:**
- Starting a new project
- Converting an existing project to use Git
- Creating a bare repository for sharing

```bash
# Initialize a new repository
git init

# Initialize with specific branch name
git init --initial-branch=main

# Initialize bare repository (for servers)
git init --bare

# Initialize with custom template
git init --template=/path/to/template
```

**Detailed Example:**
```bash
# Create new project directory
mkdir my-project
cd my-project

# Initialize Git repository
git init
# Output: Initialized empty Git repository in /path/to/my-project/.git/

# Check what was created
ls -la
# Output: 
# drwxr-xr-x  3 user user  4096 Jan 01 12:00 .git/

# Check repository status
git status
# Output:
# On branch main
# No commits yet
# nothing to commit (create/copy files and use "git add" to track)
```

**Visualization:**
```
Before: [my-project/]
         └── (empty directory)

After:  [my-project/]
         ├── .git/
         │   ├── objects/
         │   ├── refs/
         │   ├── HEAD
         │   └── config
         └── (ready for files)
```

#### `git clone`
**Purpose**: Create a complete copy of a remote repository on your local machine.

**What it does internally:**
- Downloads all repository data (commits, branches, tags, history)
- Sets up remote tracking branches
- Creates local working directory with latest commit
- Configures remote origin URL
- Sets up default branch tracking

**When to use:**
- Starting work on an existing project
- Creating a backup of a repository
- Contributing to open-source projects
- Setting up development environment

```bash
# Basic clone
git clone https://github.com/user/repo.git

# Clone with custom directory name
git clone https://github.com/user/repo.git my-custom-name

# Clone specific branch only
git clone -b feature-branch https://github.com/user/repo.git

# Shallow clone (limited history)
git clone --depth 1 https://github.com/user/repo.git

# Clone without checking out files
git clone --no-checkout https://github.com/user/repo.git

# Clone with specific protocol
git clone git@github.com:user/repo.git  # SSH
git clone https://github.com/user/repo.git  # HTTPS
```

**Detailed Example:**
```bash
# Clone a repository
git clone https://github.com/facebook/react.git
# Output:
# Cloning into 'react'...
# remote: Enumerating objects: 198234, done.
# remote: Total 198234 (delta 0), reused 0 (delta 0), pack-reused 198234
# Receiving objects: 100% (198234/198234), 135.75 MiB | 2.10 MiB/s, done.
# Resolving deltas: 100% (141234/141234), done.

# Check what was created
ls -la react/
# Output:
# total 156
# drwxr-xr-x  15 user user  4096 Jan 01 12:00 .git/
# -rw-r--r--   1 user user  1234 Jan 01 12:00 README.md
# drwxr-xr-x   5 user user  4096 Jan 01 12:00 src/
# -rw-r--r--   1 user user   856 Jan 01 12:00 package.json

# Check remote configuration
cd react
git remote -v
# Output:
# origin  https://github.com/facebook/react.git (fetch)
# origin  https://github.com/facebook/react.git (push)

# Check branches
git branch -a
# Output:
# * main
#   remotes/origin/HEAD -> origin/main
#   remotes/origin/main
#   remotes/origin/17.0.2-release
#   remotes/origin/gh-pages
```

**Visualization:**
```
Remote Repository (GitHub):
[A] ← [B] ← [C] ← [D] (main)
 ↑     ↑     ↑
[E] ← [F]   [G] ← [H] (feature-branch)
              ↓ clone
              ↓
Local Repository:
[A] ← [B] ← [C] ← [D] (main, origin/main)
 ↑     ↑     ↑
[E] ← [F]   [G] ← [H] (origin/feature-branch)

Working Directory: Files from commit D
```

**Clone vs Fork:**
- **Clone**: Copy to your local machine
- **Fork**: Copy to your GitHub account, then clone locally

### Basic File Operations

#### `git add`
**Purpose**: Stage changes for the next commit by moving them from working directory to staging area.

**What it does internally:**
- Calculates SHA-1 hash of file contents
- Creates blob objects in `.git/objects/`
- Updates the index (staging area) to track changes
- Prepares changes for inclusion in next commit

**When to use:**
- Before every commit to select which changes to include
- To stage specific files or portions of changes
- To track new files
- To stage resolved merge conflicts

```bash
# Add specific file
git add filename.txt

# Add multiple specific files
git add file1.txt file2.txt

# Add all files in current directory
git add .

# Add all files (including deletions from anywhere)
git add -A

# Add all modified files (not new files)
git add -u

# Add files interactively
git add -i

# Add parts of a file (patch mode)
git add -p filename.txt

# Add files matching pattern
git add "*.js"

# Add directory and all contents
git add src/
```

**Detailed Example:**
```bash
# Create some files
echo "console.log('Hello');" > app.js
echo "# My Project" > README.md
echo "node_modules/" > .gitignore

# Check status
git status
# Output:
# On branch main
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#     .gitignore
#     README.md
#     app.js

# Add specific file
git add app.js

# Check status again
git status
# Output:
# On branch main
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#     new file:   app.js
# 
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#     .gitignore
#     README.md

# Add all remaining files
git add .

# Check final status
git status
# Output:
# On branch main
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#     new file:   .gitignore
#     new file:   README.md
#     new file:   app.js
```

**Interactive Adding Example:**
```bash
# Start interactive add
git add -i
# Output:
#            staged     unstaged path
#   1:    unchanged        +1/-0 file1.txt
#   2:    unchanged        +2/-1 file2.txt
# 
# *** Commands ***
#   1: status       2: update       3: revert       4: add untracked
#   5: patch        6: diff         7: quit         8: help
# What now> 2
# 
#            staged     unstaged path
#   1:    unchanged        +1/-0 file1.txt
#   2:    unchanged        +2/-1 file2.txt
# Update>> 1
#            staged     unstaged path
# * 1:    unchanged        +1/-0 file1.txt
#   2:    unchanged        +2/-1 file2.txt
# Update>> 
# updated one path
```

**Patch Mode Example:**
```bash
# Add parts of a file
git add -p app.js
# Output:
# diff --git a/app.js b/app.js
# index abc1234..def5678 100644
# --- a/app.js
# +++ b/app.js
# @@ -1,3 +1,6 @@
#  console.log('Hello');
# +console.log('World');
# +
# +function greet() {
# +  return 'Hello World';
# +}
# Stage this hunk [y,n,q,a,d,/,s,e,?]? s
```

**Visualization:**
```
Working Directory    Staging Area         Repository
[app.js (modified)]      [empty]         [last commit]
       ↓ git add app.js      ↓                ↓
[app.js (modified)]  [app.js (staged)]   [last commit]
                           ↓ git commit        ↓
[app.js (clean)]     [app.js (clean)]   [new commit]
```

**File States:**
- **Untracked**: New files not yet tracked by Git
- **Modified**: Changes in working directory not yet staged
- **Staged**: Changes ready for commit
- **Committed**: Changes saved in repository history

#### `git commit`
**Purpose**: Create a permanent snapshot of staged changes in the repository history.

**What it does internally:**
- Creates tree objects representing directory structure
- Creates commit object with metadata (author, timestamp, parent commits)
- Generates unique SHA-1 hash for the commit
- Updates branch reference to point to new commit
- Clears staging area

**When to use:**
- After staging changes you want to save permanently
- At logical points in development (completed features, bug fixes)
- Before switching branches or pulling changes
- When you want to create a checkpoint

```bash
# Commit with inline message
git commit -m "Add user authentication feature"

# Commit with detailed message (opens editor)
git commit

# Commit all tracked changes (skip staging)
git commit -am "Quick fix for login bug"

# Commit only specific files (bypassing staging)
git commit filename.txt -m "Fix specific file"

# Amend the last commit (change message or add files)
git commit --amend -m "Updated commit message"

# Amend without changing message
git commit --amend --no-edit

# Create empty commit (useful for triggering CI)
git commit --allow-empty -m "Trigger deployment"

# Commit with different author
git commit --author="Name <email@example.com>" -m "Message"
```

**Detailed Example:**
```bash
# Make some changes and stage them
echo "function login() { return true; }" >> app.js
git add app.js

# Commit with descriptive message
git commit -m "Add basic login function

This commit introduces:
- Basic login function structure
- Returns true for now (temporary)
- Will be enhanced with actual authentication later"

# Output:
# [main abc1234] Add basic login function
#  1 file changed, 1 insertion(+)

# View the commit
git log -1
# Output:
# commit abc1234567890abcdef1234567890abcdef12345
# Author: Your Name <your.email@example.com>
# Date:   Wed Jan 01 12:00:00 2025 +0000
# 
#     Add basic login function
#     
#     This commit introduces:
#     - Basic login function structure
#     - Returns true for now (temporary)
#     - Will be enhanced with actual authentication later
```

**Commit Message Best Practices:**
```bash
# Good commit messages follow this format:
# <type>: <short description>
# 
# <optional longer explanation>
# 
# Examples:

git commit -m "feat: add user registration endpoint"
git commit -m "fix: resolve null pointer exception in login"
git commit -m "docs: update API documentation for auth routes"
git commit -m "refactor: extract validation logic to separate module"
git commit -m "test: add unit tests for password validation"

# Multi-line commit message example:
git commit -m "feat: implement OAuth2 integration

- Add OAuth2 client configuration
- Implement Google and GitHub providers
- Add user profile synchronization
- Update database schema for external IDs

Closes #123, #124"
```

**Amending Commits Example:**
```bash
# Make a commit
git commit -m "Add login form"

# Realize you forgot to add a file
echo "input { border: 1px solid #ccc; }" > styles.css
git add styles.css

# Amend the previous commit to include the new file
git commit --amend --no-edit
# Output:
# [main def5678] Add login form
#  2 files changed, 2 insertions(+)

# Or amend with new message
git commit --amend -m "Add login form with basic styling"
```

**Visualization:**
```
Before commit:
Working Directory    Staging Area         Repository
[app.js (clean)]   [app.js (staged)]   [commit A] ← [commit B]
                                                      ↑ HEAD

After commit:
Working Directory    Staging Area         Repository  
[app.js (clean)]     [empty]           [commit A] ← [commit B] ← [commit C]
                                                                    ↑ HEAD

Commit Object Structure:
commit C {
  tree: sha1_of_project_snapshot
  parent: sha1_of_commit_B
  author: Your Name <email> timestamp
  committer: Your Name <email> timestamp
  message: "Add basic login function"
}
```

**Common Commit Patterns:**
- **Atomic commits**: One logical change per commit
- **WIP commits**: Work in progress (use `git commit -m "WIP: feature X"`)
- **Fixup commits**: Temporary commits later squashed with `git commit --fixup=<commit>`

#### `git status`
**Purpose**: Display the current state of your working directory and staging area, showing which files are modified, staged, or untracked.

**What it does internally:**
- Compares working directory with staging area (index)
- Compares staging area with last commit (HEAD)
- Identifies untracked files not in `.gitignore`
- Shows branch information and tracking status

**When to use:**
- Before making commits to review changes
- To understand what files need to be staged
- To check if you're on the correct branch
- To see if your branch is up to date with remote
- After resolving merge conflicts

```bash
# Full status (verbose)
git status

# Short format (compact)
git status -s

# Show ignored files too
git status --ignored

# Show branch tracking info
git status -b

# Porcelain format (for scripts)
git status --porcelain

# Show untracked files in directories
git status -u
```

**Detailed Example:**
```bash
# Create various file states
echo "console.log('new');" > new-file.js        # New file
echo "// modified" >> existing-file.js          # Modified file
git add existing-file.js                        # Stage the modification
echo "// more changes" >> existing-file.js      # Modify staged file again

# Check full status
git status
# Output:
# On branch feature/user-auth
# Your branch is ahead of 'origin/feature/user-auth' by 2 commits.
#   (use "git push" to publish your local commits)
# 
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#         modified:   existing-file.js
# 
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git restore <file>..." to discard changes in working directory)
#         modified:   existing-file.js
# 
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         new-file.js
```

**Short Status Format:**
```bash
git status -s
# Output:
# MM existing-file.js    # M=modified in staging, M=modified in working
#  M other-file.js       # Modified in working directory only  
# A  staged-file.js      # Added (staged)
# ?? new-file.js         # Untracked
# D  deleted-file.js     # Deleted
# R  renamed-file.js     # Renamed
```

**Status Symbols Explained:**
```
First column (staging area):  Second column (working directory):
M = Modified                  M = Modified
A = Added                     D = Deleted  
D = Deleted                   ? = Untracked
R = Renamed                   ! = Ignored
C = Copied
U = Updated but unmerged
? = Untracked
! = Ignored
```

**Branch Tracking Information:**
```bash
git status -b
# Output examples:

# Up to date with remote
# On branch main
# Your branch is up to date with 'origin/main'.

# Ahead of remote
# On branch main
# Your branch is ahead of 'origin/main' by 3 commits.
#   (use "git push" to publish your local commits)

# Behind remote
# On branch main
# Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded.
#   (use "git pull" to update your local branch)

# Diverged from remote
# On branch main
# Your branch and 'origin/main' have diverged,
# and have 2 and 1 different commits each, respectively.
#   (use "git pull" to merge the remote branch into yours)
```

**During Merge Conflicts:**
```bash
git status
# Output:
# On branch main
# You have unmerged paths.
#   (fix conflicts and run "git commit")
#   (use "git merge --abort" to abort the merge)
# 
# Unmerged paths:
#   (use "git add <file>..." to mark resolution)
#         both modified:   conflicted-file.js
# 
# Changes to be committed:
#         modified:   resolved-file.js
```

**Visualization:**
```
Repository State Overview:

Working Directory     Staging Area        Repository
[new-file.js]         [empty]            [last commit]
[modified-file.js]    [old-file.js]      [last commit] 
[deleted-file.js]     [to-be-added.js]   [last commit]

Status Output:
?? new-file.js        (untracked)
 M modified-file.js   (modified in working)
 D deleted-file.js    (deleted in working)
A  to-be-added.js     (added to staging)
M  old-file.js        (staged modification)
```

**Using Status in Workflows:**
```bash
# Typical development workflow
git status                    # Check current state
git add file1.js file2.js    # Stage specific changes
git status -s                # Quick check of staged files
git commit -m "Add features" # Commit staged changes
git status                   # Confirm clean working directory
```

#### `git log`
**Purpose**: Display commit history in various formats to understand project evolution.

**What it does internally:**
- Traverses commit graph starting from HEAD (or specified commit)
- Reads commit objects and their metadata
- Formats output according to specified options
- Can filter by author, date, file paths, commit messages

**When to use:**
- To review project history and changes
- To find specific commits or changes
- To understand when and why changes were made
- To generate release notes or changelogs
- To debug when issues were introduced

```bash
# Basic log (full format)
git log

# One line per commit
git log --oneline

# Graphical representation
git log --graph --oneline --all

# Show last N commits
git log -5
git log -n 10

# Show commits with file changes
git log --stat

# Show actual changes (patch format)
git log -p

# Filter by author
git log --author="John Doe"

# Filter by date range
git log --since="2025-01-01" --until="2025-01-31"

# Filter by commit message
git log --grep="fix"

# Show commits that changed specific file
git log -- filename.txt

# Show commits in date order (not topological)
git log --date-order

# Custom format
git log --pretty=format:"%h - %an, %ar : %s"

# Show merge commits only
git log --merges

# Show non-merge commits only
git log --no-merges
```

**Detailed Examples:**

**Basic Log Output:**
```bash
git log -3
# Output:
# commit a1b2c3d4e5f6789012345678901234567890abcd (HEAD -> main, origin/main)
# Author: John Doe <john@example.com>
# Date:   Wed Jan 1 12:00:00 2025 +0000
#
#     feat: add user authentication system
#     
#     - Implement JWT token generation
#     - Add password hashing with bcrypt
#     - Create login and registration endpoints
#     
#     Closes #123
#
# commit b2c3d4e5f6789012345678901234567890abcd1234
# Author: Jane Smith <jane@example.com>
# Date:   Tue Dec 31 15:30:00 2024 +0000
#
#     fix: resolve CORS issue in API endpoints
#
# commit c3d4e5f6789012345678901234567890abcd12345678
# Author: John Doe <john@example.com>
# Date:   Mon Dec 30 10:15:00 2024 +0000
#
#     refactor: extract database connection logic
```

**One-line Format:**
```bash
git log --oneline -10
# Output:
a1b2c3d feat: add user authentication system
b2c3d4e fix: resolve CORS issue in API endpoints  
c3d4e5f refactor: extract database connection logic
d4e5f67 docs: update README with installation steps
e5f6789 test: add unit tests for validation functions
f678901 feat: implement file upload functionality
0123456 fix: handle edge case in date parsing
1234567 style: improve responsive design for mobile
2345678 feat: add email notification system
3456789 Initial commit
```

**Graph Format:**
```bash
git log --graph --oneline --all -10
# Output:
* a1b2c3d (HEAD -> main, origin/main) feat: add user authentication
* b2c3d4e fix: resolve CORS issue in API endpoints
| * c3d4e5f (feature/file-upload) feat: implement file upload
| * d4e5f67 test: add upload validation tests
|/  
* e5f6789 refactor: extract database connection logic
* f678901 docs: update README with installation
| * 0123456 (feature/notifications) feat: email notifications
| * 1234567 test: add notification tests
|/  
* 2345678 style: improve responsive design
* 3456789 Initial commit
```

**Statistical Information:**
```bash
git log --stat -3
# Output:
# commit a1b2c3d4e5f6 feat: add user authentication system
#  src/auth/index.js      | 45 +++++++++++++++++++++++++++++++++++++++++++++
#  src/auth/middleware.js | 23 +++++++++++++++++++++++
#  src/models/User.js     | 15 ++++++++++++---
#  package.json           |  2 ++
#  4 files changed, 82 insertions(+), 3 deletions(-)
#
# commit b2c3d4e5f6 fix: resolve CORS issue in API endpoints
#  src/server.js | 8 ++++++--
#  1 file changed, 6 insertions(+), 2 deletions(-)
```

**Custom Format Examples:**
```bash
# Short hash, author, relative date, subject
git log --pretty=format:"%h - %an, %ar : %s" -5
# Output:
# a1b2c3d - John Doe, 2 hours ago : feat: add user authentication system
# b2c3d4e - Jane Smith, 1 day ago : fix: resolve CORS issue in API endpoints
# c3d4e5f - John Doe, 3 days ago : refactor: extract database connection logic

# Detailed format with colors
git log --pretty=format:"%C(yellow)%h%C(reset) - %C(green)(%cr)%C(reset) %s %C(blue)<%an>%C(reset)" -5

# Show files changed
git log --name-only --pretty=format:"%h %s" -3
```

**Filtering Examples:**
```bash
# Commits by specific author
git log --author="john@example.com" --oneline

# Commits in last week
git log --since="1 week ago" --oneline

# Commits containing specific word in message
git log --grep="bug" --oneline

# Commits that modified specific file
git log --follow -- src/auth/index.js

# Commits between two dates
git log --since="2025-01-01" --until="2025-01-31" --oneline

# Commits between two commits
git log abc1234..def5678 --oneline

# Commits on current branch not in main
git log main..HEAD --oneline
```

**Visualization:**
```
Commit History Flow:

Time →
[A] ← [B] ← [C] ← [D] ← [E] (HEAD, main)
 ↑     ↑     ↑     ↑     ↑
old                   new

Each commit contains:
- Unique SHA-1 hash
- Parent commit reference(s)
- Author & committer info
- Timestamp
- Commit message
- Tree snapshot

git log traverses: E → D → C → B → A
```

### Branch Operations

#### `git branch`
**Purpose**: List, create, rename, or delete branches in your repository.

**What it does internally:**
- Reads branch references from `.git/refs/heads/`
- Creates new branch references pointing to current commit
- Updates or removes branch reference files
- Does not change working directory (unlike checkout/switch)

**When to use:**
- To see what branches exist
- To create new branches for features or experiments
- To clean up merged branches
- To rename branches for clarity

```bash
# List local branches (* indicates current branch)
git branch

# List all branches (local + remote)
git branch -a

# List remote branches only
git branch -r

# Create new branch (but don't switch to it)
git branch feature-login

# Create branch from specific commit
git branch feature-login abc1234

# Delete merged branch (safe)
git branch -d feature-login

# Force delete branch (even if not merged)
git branch -D feature-login

# Rename current branch
git branch -m new-branch-name

# Rename any branch
git branch -m old-name new-name

# Show last commit on each branch
git branch -v

# Show branches merged into current branch
git branch --merged

# Show branches not merged into current branch
git branch --no-merged

# Set upstream tracking branch
git branch -u origin/main
```

**Detailed Example:**
```bash
# Check current branches
git branch
# Output:
# * main
#   feature/user-auth
#   hotfix/login-bug

# Create new branch for a feature
git branch feature/shopping-cart

# Verify it was created
git branch -v
# Output:
# * main                  a1b2c3d Add authentication system
#   feature/user-auth     b2c3d4e Fix validation logic  
#   hotfix/login-bug      c3d4e5f Resolve login timeout
#   feature/shopping-cart a1b2c3d Add authentication system

# Show which branches are merged
git branch --merged
# Output:
#   hotfix/login-bug
# * main

# Delete the merged branch
git branch -d hotfix/login-bug
# Output: Deleted branch hotfix/login-bug (was c3d4e5f).

# Try to delete unmerged branch (will fail)
git branch -d feature/user-auth
# Output: error: The branch 'feature/user-auth' is not fully merged.

# Force delete if you're sure
git branch -D feature/user-auth
# Output: Deleted branch feature/user-auth (was b2c3d4e).
```

#### `git checkout`
**Purpose**: Switch branches, create branches, or restore files (legacy multi-purpose command).

**What it does internally:**
- Updates HEAD to point to target branch/commit
- Updates working directory files to match target
- Updates staging area to match target
- Can create new branches while switching

**When to use:**
- Legacy usage (prefer `git switch` and `git restore` for newer Git)
- When you need to checkout specific commits (detached HEAD)
- When working with older Git versions

```bash
# Switch to existing branch
git checkout feature-login

# Create and switch to new branch
git checkout -b new-feature

# Create branch from specific commit
git checkout -b bugfix abc1234

# Checkout specific commit (detached HEAD)
git checkout abc1234

# Checkout remote branch and track it
git checkout -b local-branch origin/remote-branch

# Restore file to last committed state (legacy)
git checkout -- filename.txt

# Restore file from specific commit
git checkout abc1234 -- filename.txt

# Checkout previous branch
git checkout -
```

**Detached HEAD Example:**
```bash
# Checkout specific commit
git checkout a1b2c3d
# Output:
# Note: switching to 'a1b2c3d'.
# 
# You are in 'detached HEAD' state. You can look around, make experimental
# changes and commit them, and you can discard any commits you make in this
# state without impacting any branches by switching back to a branch.

# Check status
git status
# Output:
# HEAD detached at a1b2c3d
# nothing to commit, working tree clean

# To save changes made in detached HEAD
git checkout -b save-my-changes
```

#### `git switch` (Git 2.23+)
**Purpose**: Modern, safer alternative to `git checkout` specifically for branch switching.

**What it does internally:**
- Updates HEAD to point to target branch
- Updates working directory and staging area
- Prevents accidental file restoration (unlike checkout)
- Clearer error messages and safer defaults

**When to use:**
- Preferred over `git checkout` for branch operations
- When you want clearer, safer branch switching
- In modern Git workflows (Git 2.23+)

```bash
# Switch to existing branch
git switch feature-login

# Create and switch to new branch
git switch -c new-feature

# Create branch from specific commit
git switch -c bugfix abc1234

# Switch to previous branch
git switch -

# Force switch (discard local changes)
git switch --force main

# Switch and merge uncommitted changes
git switch --merge feature-branch

# Restore working tree files (use git restore instead)
# git switch cannot restore files - use git restore
```

**Comparison Example:**
```bash
# Old way (checkout)
git checkout -b feature/new-ui

# New way (switch)
git switch -c feature/new-ui

# Both create and switch to new branch, but switch is:
# - More explicit about its purpose
# - Won't accidentally restore files
# - Has better error messages
```

**Branch Visualization:**
```
Repository Branch Structure:

main        [A] ← [B] ← [C] ← [D]
                   ↑         ↑
                   │    feature/auth
                   │    [E] ← [F] 
                   │
              hotfix/bug
              [G] ← [H]

Current branch indicators:
* main (HEAD -> main)
  feature/auth  
  hotfix/bug

After git switch feature/auth:
  main  
* feature/auth (HEAD -> feature/auth)
  hotfix/bug
```

**Branch Workflow Example:**
```bash
# Start from main
git switch main
git pull origin main

# Create feature branch
git switch -c feature/user-profile

# Work on feature...
echo "profile code" > profile.js
git add profile.js
git commit -m "Add user profile functionality"

# Switch back to main to pull latest changes
git switch main
git pull origin main

# Switch back to feature branch
git switch feature/user-profile

# When done, merge or create pull request
git switch main
git merge feature/user-profile

# Clean up
git branch -d feature/user-profile
```

---

## Intermediate Git Commands

### Remote Repository Operations

#### `git remote`
**Purpose**: Manage connections to remote repositories (like GitHub, GitLab, etc.).

**What it does internally:**
- Stores remote URLs in `.git/config` file
- Creates remote tracking branches references
- Manages authentication and connection settings
- Maintains mapping between local and remote branches

**When to use:**
- Setting up connection to GitHub/GitLab repositories
- Working with multiple remotes (origin, upstream, etc.)
- Changing remote URLs (HTTPS to SSH, etc.)
- Collaborating with different repositories

```bash
# List all remotes
git remote

# List remotes with URLs
git remote -v

# Add new remote
git remote add origin https://github.com/user/repo.git

# Add upstream remote (for forks)
git remote add upstream https://github.com/original/repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin old-origin

# Change remote URL
git remote set-url origin git@github.com:user/repo.git

# Show detailed remote info
git remote show origin

# Update remote branches info
git remote update

# Prune deleted remote branches
git remote prune origin
```

**Detailed Example:**
```bash
# Check current remotes
git remote -v
# Output:
# origin  https://github.com/myuser/myrepo.git (fetch)
# origin  https://github.com/myuser/myrepo.git (push)

# Add upstream for a forked repository
git remote add upstream https://github.com/originaluser/myrepo.git

# Verify new remote
git remote -v
# Output:
# origin    https://github.com/myuser/myrepo.git (fetch)
# origin    https://github.com/myuser/myrepo.git (push)
# upstream  https://github.com/originaluser/myrepo.git (fetch)
# upstream  https://github.com/originaluser/myrepo.git (push)

# Get detailed information about origin
git remote show origin
# Output:
# * remote origin
#   Fetch URL: https://github.com/myuser/myrepo.git
#   Push  URL: https://github.com/myuser/myrepo.git
#   HEAD branch: main
#   Remote branches:
#     main                    tracked
#     feature/authentication tracked
#   Local branches configured for 'git pull':
#     main merges with remote main
#   Local refs configured for 'git push':
#     main pushes to main (up to date)

# Change from HTTPS to SSH
git remote set-url origin git@github.com:myuser/myrepo.git
```

**Multi-Remote Workflow (Fork Scenario):**
```bash
# 1. Fork repository on GitHub, then clone your fork
git clone https://github.com/youruser/project.git
cd project

# 2. Add upstream remote (original repository)
git remote add upstream https://github.com/originaluser/project.git

# 3. Create feature branch
git switch -c feature/new-feature

# 4. Push to your fork
git push origin feature/new-feature

# 5. Keep your fork updated with upstream
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

**Visualization:**
```
Remote Repository Setup:

Your Fork (origin)         Original Repo (upstream)
github.com/you/repo   ←←   github.com/original/repo
        ↑ push                    ↑ fetch updates
        │                         │
    Local Repository
    [main, feature-branch]
        │
        ↓ clone
    Working Directory
```

#### `git fetch`
Download changes from remote repository without merging.

```bash
# Fetch from origin
git fetch origin

# Fetch all remotes
git fetch --all

# Fetch and prune deleted remote branches
git fetch --prune
```

#### `git pull`
Fetch and merge changes from remote repository.

```bash
# Pull from current branch's upstream
git pull

# Pull from specific remote and branch
git pull origin main

# Pull with rebase instead of merge
git pull --rebase

# Pull and allow unrelated histories
git pull --allow-unrelated-histories
```

#### `git push`
Upload local changes to remote repository.

```bash
# Push to upstream branch
git push

# Push and set upstream
git push -u origin main

# Push specific branch
git push origin feature-branch

# Force push (dangerous)
git push --force

# Safe force push
git push --force-with-lease
```

**Visualization:**
```
Local:   [A] ← [B] ← [C] ← [D]
                       ↓ push
Remote:  [A] ← [B] ← [C] ← [D]
```

### Merging and Rebasing

#### `git merge`
Combine branches together.

```bash
# Merge feature branch into current branch
git merge feature-branch

# Merge without fast-forward
git merge --no-ff feature-branch

# Merge with custom commit message
git merge -m "Merge feature X" feature-branch
```

**Visualization:**
```
Before merge:
main     [A] ← [B] ← [C]
              ↗
feature      [D] ← [E]

After merge:
main     [A] ← [B] ← [C] ← [F] (merge commit)
              ↗           ↗
feature      [D] ← [E] ←──┘
```

#### `git rebase`
Reapply commits on top of another base.

```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase (last 3 commits)
git rebase -i HEAD~3

# Continue after resolving conflicts
git rebase --continue

# Abort rebase
git rebase --abort
```

**Visualization:**
```
Before rebase:
main     [A] ← [B] ← [C]
              ↗
feature      [D] ← [E]

After rebase:
main     [A] ← [B] ← [C] ← [D'] ← [E']
                           ↑
                       feature
```

### Conflict Resolution

#### `git diff`
Show differences between commits, branches, or files.

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --cached

# Compare branches
git diff main feature-branch

# Compare specific commits
git diff abc123 def456

# Show only file names
git diff --name-only
```

#### `git merge-tool`
Launch graphical merge tool to resolve conflicts.

```bash
# Launch default merge tool
git mergetool

# Use specific tool
git mergetool --tool=vimdiff
```

---

## Advanced Git Commands

### History Manipulation

#### `git reset`
Reset current branch to a specific state.

```bash
# Soft reset (keep changes staged)
git reset --soft HEAD~1

# Mixed reset (unstage changes, default)
git reset HEAD~1

# Hard reset (discard all changes)
git reset --hard HEAD~1

# Reset specific file
git reset filename.txt
```

**Visualization:**
```
Before: [A] ← [B] ← [C] ← [D] (HEAD)
After:  [A] ← [B] ← [C] (HEAD)
        
--soft:  Changes from D remain staged
--mixed: Changes from D remain in working directory
--hard:  Changes from D are completely lost
```

#### `git revert`
Create new commits that undo previous commits.

```bash
# Revert last commit
git revert HEAD

# Revert specific commit
git revert abc1234

# Revert multiple commits
git revert HEAD~3..HEAD

# Revert without creating commit
git revert --no-commit HEAD
```

**Visualization:**
```
Before: [A] ← [B] ← [C] ← [D]
After:  [A] ← [B] ← [C] ← [D] ← [E] (reverts D)
```

#### `git cherry-pick`
Apply specific commits from other branches.

```bash
# Cherry-pick specific commit
git cherry-pick abc1234

# Cherry-pick multiple commits
git cherry-pick abc1234 def5678

# Cherry-pick without committing
git cherry-pick --no-commit abc1234
```

### Stashing

#### `git stash`
Temporarily save changes without committing.

```bash
# Stash current changes
git stash

# Stash with message
git stash save "WIP: working on feature X"

# List all stashes
git stash list

# Apply latest stash
git stash apply

# Apply and remove stash
git stash pop

# Apply specific stash
git stash apply stash@{2}

# Drop specific stash
git stash drop stash@{1}

# Show stash contents
git stash show -p
```

### Tagging

#### `git tag`
Create and manage tags for marking release points.

```bash
# List all tags
git tag

# Create lightweight tag
git tag v1.0.0

# Create annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag specific commit
git tag v0.9.0 abc1234

# Push tags to remote
git push origin --tags

# Delete tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

### Advanced Log and Inspection

#### `git reflog`
Show reference log (history of HEAD movements).

```bash
# Show reflog
git reflog

# Show reflog for specific branch
git reflog feature-branch

# Show reflog with dates
git reflog --date=relative
```

#### `git bisect`
Binary search to find the commit that introduced a bug.

```bash
# Start bisect session
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good abc1234

# Continue marking commits as good/bad
git bisect good  # or git bisect bad

# End bisect session
git bisect reset
```

#### `git blame`
Show who last modified each line of a file.

```bash
# Show blame for file
git blame filename.txt

# Show blame with commit info
git blame -c filename.txt

# Show blame for specific lines
git blame -L 10,20 filename.txt
```

---

## Command Comparisons

### `git checkout` vs `git switch` vs `git restore`

| Command | Purpose | Example |
|---------|---------|---------|
| `git checkout` | Multi-purpose (legacy) | `git checkout main` |
| `git switch` | Branch switching only | `git switch main` |
| `git restore` | File restoration only | `git restore file.txt` |

**When to use:**
- Use `git switch` for branch operations (cleaner, safer)
- Use `git restore` for file operations (more explicit)
- `git checkout` still works but is being phased out

### `git merge` vs `git rebase`

| Aspect | `git merge` | `git rebase` |
|--------|-------------|--------------|
| History | Preserves original history | Rewrites history |
| Commits | Creates merge commit | No merge commit |
| Safety | Safer (non-destructive) | Risky (destructive) |
| Use case | Public branches | Private branches |

```bash
# Merge approach
git checkout main
git merge feature-branch

# Rebase approach
git checkout feature-branch
git rebase main
git checkout main
git merge feature-branch  # fast-forward merge
```

### `git reset` vs `git revert`

| Command | Effect | History | Safety |
|---------|--------|---------|--------|
| `git reset` | Moves HEAD backward | Rewrites | Destructive |
| `git revert` | Creates new commit | Preserves | Safe |

**Use cases:**
- `git reset`: Undo local commits not yet pushed
- `git revert`: Undo commits that are already public

### `git fetch` vs `git pull`

| Command | Action | Risk |
|---------|--------|------|
| `git fetch` | Download only | Safe |
| `git pull` | Download + merge | Potential conflicts |

**Best practice:**
```bash
# Safer approach
git fetch origin
git log origin/main  # Review changes
git merge origin/main  # or git rebase origin/main

# Quick approach (when confident)
git pull
```

---

## Workflow Examples

### Feature Branch Workflow

```bash
# 1. Start from main branch
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b feature/user-auth

# 3. Make changes and commit
git add .
git commit -m "Add login form"
git commit -m "Add password validation"

# 4. Push feature branch
git push -u origin feature/user-auth

# 5. Create pull request (via GitHub/GitLab)

# 6. After review, merge and cleanup
git checkout main
git pull origin main
git branch -d feature/user-auth
```

### Gitflow Workflow

```bash
# Main branches: main, develop
# Supporting branches: feature/, release/, hotfix/

# Start new feature
git checkout develop
git checkout -b feature/shopping-cart

# Finish feature
git checkout develop
git merge --no-ff feature/shopping-cart
git branch -d feature/shopping-cart

# Start release
git checkout develop
git checkout -b release/1.2.0

# Finish release
git checkout main
git merge --no-ff release/1.2.0
git tag v1.2.0
git checkout develop
git merge --no-ff release/1.2.0
```

### Hotfix Workflow

```bash
# Emergency fix on production
git checkout main
git checkout -b hotfix/critical-bug

# Make fix
git add .
git commit -m "Fix critical security vulnerability"

# Deploy to production
git checkout main
git merge --no-ff hotfix/critical-bug
git tag v1.1.1

# Merge back to develop
git checkout develop
git merge --no-ff hotfix/critical-bug

# Cleanup
git branch -d hotfix/critical-bug
```

---

## Troubleshooting

### Common Issues and Solutions

#### Merge Conflicts
```bash
# When merge conflicts occur
git status                    # See conflicted files
# Edit files to resolve conflicts
git add conflicted-file.txt   # Mark as resolved
git commit                    # Complete merge
```

#### Undo Last Commit (Not Pushed)
```bash
# Keep changes
git reset --soft HEAD~1

# Discard changes
git reset --hard HEAD~1
```

#### Undo Last Commit (Already Pushed)
```bash
# Safe approach
git revert HEAD
git push origin main
```

#### Recover Lost Commits
```bash
# Find lost commit
git reflog

# Recover it
git checkout abc1234
git branch recovered-branch
```

#### Change Commit Message (Last Commit)
```bash
git commit --amend -m "New commit message"
```

#### Remove File from Git but Keep Locally
```bash
git rm --cached filename.txt
echo "filename.txt" >> .gitignore
git commit -m "Remove file from tracking"
```

### Useful Aliases

Add to your `~/.gitconfig`:

```ini
[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    ca = commit -am
    unstage = reset HEAD --
    last = log -1 HEAD
    visual = !gitk
    lg = log --oneline --graph --all --decorate
    amend = commit --amend --no-edit
    undo = reset --soft HEAD~1
    wip = commit -am "WIP"
```

### Git Configuration

```bash
# Global configuration
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main

# Repository-specific configuration
git config user.name "Work Name"
git config user.email "work.email@company.com"

# Useful settings
git config --global core.editor "code --wait"  # VS Code
git config --global merge.tool vimdiff
git config --global push.default current
git config --global pull.rebase true
```

---

## Best Practices

1. **Commit Often**: Make small, focused commits
2. **Write Good Messages**: Use clear, descriptive commit messages
3. **Use Branches**: Never work directly on main/master
4. **Review Before Push**: Always check `git status` and `git diff`
5. **Pull Before Push**: Always pull latest changes before pushing
6. **Use .gitignore**: Don't track generated files or secrets
7. **Test Before Merge**: Ensure code works before merging
8. **Clean History**: Use interactive rebase to clean up commits before sharing

## Quick Reference Card

| Task | Command |
|------|---------|
| Initialize repo | `git init` |
| Clone repo | `git clone <url>` |
| Check status | `git status` |
| Stage changes | `git add <file>` |
| Commit changes | `git commit -m "message"` |
| Push changes | `git push` |
| Pull changes | `git pull` |
| Create branch | `git switch -c <branch>` |
| Switch branch | `git switch <branch>` |
| Merge branch | `git merge <branch>` |
| View log | `git log --oneline` |
| Undo last commit | `git reset --soft HEAD~1` |
| Stash changes | `git stash` |
| Apply stash | `git stash pop` |

---

*This guide covers essential Git commands from basic to advanced levels. Practice these commands in a test repository to build confidence before using them in production projects.*