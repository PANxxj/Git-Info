# Complete Git Guide: From Beginner to Expert

> **A comprehensive, visual guide to mastering Git with real-world examples and use cases**

## 📚 Table of Contents

### 🌱 **Beginner Level (Start Here!)**
- [What is Git?](#what-is-git)
- [Git vs Other Systems](#git-vs-other-systems)
- [Setting Up Git](#setting-up-git)
- [Basic Concepts & Architecture](#basic-concepts--architecture)
- [Your First Repository](#your-first-repository)
- [Basic File Operations](#basic-file-operations)

### 🌿 **Intermediate Level**
- [Working with Branches](#working-with-branches)
- [Remote Repositories](#remote-repositories)
- [Collaboration Basics](#collaboration-basics)
- [Handling Conflicts](#handling-conflicts)
- [Git History & Navigation](#git-history--navigation)

### 🌳 **Advanced Level**
- [Advanced Branching Strategies](#advanced-branching-strategies)
- [Rewriting History](#rewriting-history)
- [Advanced Collaboration](#advanced-collaboration)
- [Git Hooks & Automation](#git-hooks--automation)
- [Performance & Troubleshooting](#performance--troubleshooting)

### 🚀 **Expert Level**
- [Git Internals](#git-internals)
- [Custom Workflows](#custom-workflows)
- [Enterprise Git](#enterprise-git)

---

# 🌱 Beginner Level

## What is Git?

Git is like a **time machine** for your code. Imagine you're writing a story and want to:
- Save different versions as you write
- Go back to earlier versions if you mess up
- Work with friends on the same story
- See who wrote what and when
- Merge different ideas together

That's exactly what Git does for your code!

### Visual Comparison

```
❌ Without Git:
project/
├── app.js
├── app-backup.js
├── app-final.js
├── app-final-FINAL.js
├── app-final-FINAL-v2.js
└── app-working-copy.js

✅ With Git:
project/
├── app.js  ← One file, many versions tracked
└── .git/   ← Git's magic folder
```

## Git vs Other Systems

### Centralized vs Distributed

```
CENTRALIZED (SVN, Perforce):
    Developer A ←→ Central Server ←→ Developer B
                      ↑
               Single point of failure

DISTRIBUTED (Git):
    Developer A ←→ Remote Server ←→ Developer B
        ↑              ↑              ↑
    Full backup    Full backup    Full backup
```

**Why Git Wins:**
- ✅ Work offline
- ✅ Multiple backups automatically
- ✅ Faster operations (everything local)
- ✅ Better branching and merging
- ✅ No single point of failure

## Setting Up Git

### First Time Setup
```bash
# Set your identity (this appears in commits)
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"

# Set default branch name
git config --global init.defaultBranch main

# Set default editor
git config --global core.editor "code --wait"  # VS Code
git config --global core.editor "nano"         # Nano (simple)

# Check your settings
git config --list
```

### Configuration Levels
```bash
# System-wide (all users)
git config --system user.name "Name"

# User-wide (your account)
git config --global user.name "Name"  

# Repository-specific (current repo only)
git config user.name "Work Name"
```

**Visual Configuration Hierarchy:**
```
System Config (/etc/gitconfig)
    ↓ (overrides)
Global Config (~/.gitconfig) 
    ↓ (overrides)
Local Config (.git/config)    ← Most specific wins
```

## Basic Concepts & Architecture

### The Three Areas of Git

Git works with three main areas. Think of them like editing a document:

```
📁 Working Directory  →  📋 Staging Area  →  📚 Repository
   (your files)           (draft changes)      (saved history)
      
   You edit files    →   You select what   →   You save permanently
   like normal            to save next          with git commit
```

### Visual Flow

```
Working Directory     Staging Area        Repository (.git)
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  app.js ✏️      │   │                 │   │                 │
│  style.css ✏️   │   │                 │   │    Commit A     │
│  README.md      │   │                 │   │    Commit B     │
│                 │   │                 │   │    Commit C     │
└─────────────────┘   └─────────────────┘   └─────────────────┘
         │                       │                     │
      git add                git commit            git push
         │                       │                     │
         ▼                       ▼                     ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  app.js         │   │  app.js ✅      │   │                 │
│  style.css      │   │  style.css ✅   │   │  Remote Repo    │
│  README.md      │   │                 │   │  (GitHub/etc)   │
│                 │   │                 │   │                 │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

### File States in Git

Every file can be in one of these states:

```
📄 File States:

🆕 Untracked    → New files Git doesn't know about
📝 Modified     → Changed files in working directory  
✅ Staged       → Changes ready to be committed
💾 Committed    → Changes saved in Git history
🔒 Ignored      → Files Git should never track
```

## Your First Repository

### Use Case 1: Starting a New Project

**Scenario**: You're building a personal website

```bash
# 1. Create project folder
mkdir my-website
cd my-website

# 2. Initialize Git repository
git init
# Output: Initialized empty Git repository in /path/to/my-website/.git/
```

**What just happened?**
```
Before git init:
my-website/
└── (empty)

After git init:
my-website/
├── .git/           ← Git's database (don't touch!)
│   ├── objects/    ← Where commits are stored
│   ├── refs/       ← Where branches are stored
│   ├── HEAD        ← Points to current branch
│   └── config      ← Repository settings
└── (ready for your files)
```

### Use Case 2: Getting an Existing Project

**Scenario**: You want to contribute to a popular open-source project

```bash
# Clone React.js repository
git clone https://github.com/facebook/react.git

# What this does:
# 1. Downloads ALL project history
# 2. Sets up remote connection to GitHub
# 3. Creates local working directory
# 4. Switches to main branch
```

**Visual Representation:**
```
GitHub (Remote)                     Your Computer (Local)
┌─────────────────┐                ┌─────────────────┐
│  facebook/react │    git clone   │   react/        │
│                 │  ────────────► │   ├── src/      │
│  📚 Full history│                │   ├── .git/     │
│  🌳 All branches│                │   └── README.md │
│  🏷️  All tags   │                │                 │
└─────────────────┘                └─────────────────┘
```

### Use Case 3: Different Clone Options

```bash
# Clone only specific branch
git clone -b feature-branch https://github.com/user/repo.git

# Shallow clone (only recent history - faster)
git clone --depth 1 https://github.com/user/repo.git

# Clone to custom directory name
git clone https://github.com/user/repo.git my-project-name
```

## Basic File Operations

### Adding and Committing Files

Let's build that website step by step:

```bash
# Create your first files
echo "<h1>Welcome to My Website</h1>" > index.html
echo "body { font-family: Arial; }" > style.css
echo "# My Website Project" > README.md
```

### Understanding `git status`

```bash
git status
```

**Output Explanation:**
```
On branch main                    ← Current branch
No commits yet                    ← Empty repository

Untracked files:                  ← Files Git doesn't know about
  (use "git add <file>..." to include in what will be committed)
        README.md
        index.html
        style.css

nothing added to commit but untracked files present (use "git add" to track)
```

### Visual Status Representation

```
Working Directory    Staging Area         Repository
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ 🆕 index.html   │  │                 │  │                 │
│ 🆕 style.css    │  │                 │  │   (empty)       │
│ 🆕 README.md    │  │                 │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘
       │                      │                     │
    git add                   │                     │
       │                      │                     │
       ▼                      ▼                     │
┌─────────────────┐  ┌─────────────────┐            │
│ 📄 index.html   │  │ ✅ index.html   │            │
│ 📄 style.css    │  │ ✅ style.css    │            │
│ 📄 README.md    │  │ ✅ README.md    │            │
└─────────────────┘  └─────────────────┘            │
                              │                      │
                         git commit                  │
                              │                      │
                              ▼                      ▼
                     ┌─────────────────┐  ┌─────────────────┐
                     │                 │  │   Commit #1     │
                     │    (clean)      │  │   📄 3 files    │
                     │                 │  │   💬 "Initial"  │
                     └─────────────────┘  └─────────────────┘
```

### Adding Files (Staging)

```bash
# Add specific file
git add index.html

# Check status
git status
# Now shows:
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#         new file:   index.html
# 
# Untracked files:
#         README.md
#         style.css
```

### Different Ways to Add Files

```bash
# Add specific files
git add index.html style.css

# Add all files in current directory
git add .

# Add all files in repository
git add -A

# Add all modified files (not new files)
git add -u

# Interactive adding (pick what to add)
git add -i
```

### Use Case: Selective Staging

**Scenario**: You've fixed two different bugs but want separate commits

```bash
# You modified both files
echo "// Bug fix 1" >> app.js
echo "// Bug fix 2" >> utils.js

# Add them separately
git add app.js
git commit -m "Fix authentication bug"

git add utils.js
git commit -m "Fix date parsing bug"
```

### Your First Commit

```bash
# Commit with message
git commit -m "Initial website structure

- Add homepage with welcome message
- Add basic CSS styling
- Add project README"
```

**Commit Message Best Practices:**
```
✅ Good:
"Add user authentication feature"
"Fix login button alignment on mobile"
"Update README with installation instructions"

❌ Bad:
"stuff"
"fixed it"
"changes"
"asdf"
```

### Commit Message Structure

```
<type>: <short description>

<optional longer explanation>

<optional footer>

Examples:
feat: add shopping cart functionality
fix: resolve payment processing error
docs: update API documentation
style: improve responsive design for tablets
refactor: extract validation logic to separate module
test: add unit tests for user registration
```

### Visual Commit History

After several commits, your history looks like this:

```
Repository History:
Time ──────────────────────────────►

Commit A          Commit B          Commit C
(Initial)         (Add login)       (Fix bugs)
┌─────────┐       ┌─────────┐       ┌─────────┐
│ abc1234 │ ◄──── │ def5678 │ ◄──── │ 789abcd │ ◄── HEAD
│         │       │         │       │         │
│ 3 files │       │ 2 files │       │ 1 file  │
│ +50     │       │ +23 -5  │       │ +2 -1   │
└─────────┘       └─────────┘       └─────────┘
```

Each commit contains:
- 🆔 Unique ID (SHA hash)
- 👤 Author information
- 📅 Timestamp
- 💬 Commit message
- 📁 Complete project snapshot
- 🔗 Parent commit reference

### Viewing Your History

```bash
# Simple log
git log --oneline
# Output:
# 789abcd Fix login validation bug
# def5678 Add user authentication
# abc1234 Initial website structure

# Detailed log
git log
# Shows full commit details

# Visual graph
git log --graph --oneline --all
# Shows branch structure
```

### Use Case Examples

#### Use Case 1: Personal Blog
```bash
mkdir my-blog
cd my-blog
git init

# Create first post
echo "# My First Blog Post" > post1.md
git add post1.md
git commit -m "Add first blog post"

# Add styling
echo "h1 { color: blue; }" > style.css
git add style.css
git commit -m "Add basic styling"

# View history
git log --oneline
# Output:
# def5678 Add basic styling
# abc1234 Add first blog post
```

#### Use Case 2: School Project
```bash
git init homework-project

# Add assignment files gradually
echo "print('Hello World')" > main.py
git add main.py
git commit -m "Start Python assignment"

echo "# Test cases" > tests.py
git add tests.py
git commit -m "Add test framework"

echo "# Assignment 1 - Python Basics" > README.md
git add README.md
git commit -m "Add project documentation"
```

#### Use Case 3: Open Source Contribution
```bash
# Fork and clone a project
git clone https://github.com/youruser/awesome-project.git
cd awesome-project

# Make your contribution
echo "// Your improvement" >> main.js
git add main.js
git commit -m "Improve error handling in main function

- Add try-catch blocks for better error handling
- Include descriptive error messages
- Fixes issue #123"
```

---

# 🌿 Intermediate Level

## Working with Branches

### What are Branches?

Think of branches like **parallel universes** for your code:

```
Main Timeline (main branch):
A ─── B ─── C ─── D ─── E
      │
      └── F ─── G ─── H    ← Feature Branch
                      │
                      └── I ─── J    ← Bug Fix Branch
```

Each branch is an independent line of development where you can:
- Experiment with new features
- Fix bugs without breaking main code
- Work on multiple features simultaneously
- Collaborate without conflicts

### Visual Branch Concepts

```
🌳 Branch Analogy:

Main Branch (trunk):     Feature Branches (branches):
      │                        🌿 feature/login
      │                       ╱
      │                      ╱
      ●────●────●────●     ╱ 🌿 feature/dashboard  
      │    │    │    │    ╱
   commit commit commit merge
      A    B    C    D
                      ╲
                       ╲
                        ╲ 🌿 hotfix/security
```

### Creating and Using Branches

#### Use Case 1: Adding a New Feature

**Scenario**: Adding a user login system to your website

```bash
# Check current branch
git branch
# Output: * main

# Create and switch to new branch
git switch -c feature/user-login
# or: git checkout -b feature/user-login

# Verify you're on the new branch
git branch
# Output:
#   main
# * feature/user-login
```

**What Happened Internally:**
```
Before (only main branch):
Repository:
main ──● abc123 (HEAD -> main)

After creating feature/user-login:
Repository:
main ──● abc123 
       │
       └─● abc123 (HEAD -> feature/user-login)
```

#### Working on the Feature Branch

```bash
# Add login functionality
echo "<form>Login Form</form>" > login.html
echo ".login { border: 1px solid; }" > login.css
echo "function login() { return true; }" > login.js

# Stage and commit changes
git add .
git commit -m "Add basic login functionality

- Create login form HTML
- Add login form styling  
- Implement basic login function"
```

**Branch State After Commit:**
```
main ──────────● abc123
               │
feature/login ─└● def456 (HEAD -> feature/user-login)
                 "Add basic login functionality"
```

#### Use Case 2: Emergency Bug Fix

**Scenario**: Critical bug found in production, needs immediate fix

```bash
# Switch back to main branch
git switch main

# Create hotfix branch from main
git switch -c hotfix/critical-security-fix

# Fix the bug
echo "// Security fix applied" >> security.js
git add security.js
git commit -m "Fix critical security vulnerability

- Patch XSS vulnerability in user input
- Add input sanitization
- Resolves security issue #456"
```

**Visual Representation:**
```
                    ● def456 feature/user-login
                   ╱
main ─────────────●─────────● 789xyz hotfix/critical-security-fix
                abc123     (HEAD -> hotfix/critical-security-fix)
```

### Branch Management Commands

```bash
# List all branches
git branch
# Output:
#   feature/user-login
#   hotfix/critical-security-fix  
# * main

# List branches with last commit info
git branch -v
# Output:
#   feature/user-login          def456 Add basic login functionality
#   hotfix/critical-security-fix 789xyz Fix critical security vulnerability
# * main                        abc123 Initial website structure

# List remote branches
git branch -r

# List all branches (local + remote)
git branch -a
```

### Switching Between Branches

```bash
# Switch to existing branch
git switch main
git switch feature/user-login

# Switch to previous branch
git switch -

# Create new branch and switch
git switch -c feature/new-dashboard

# Switch with uncommitted changes (will fail if conflicts)
git switch main  # Error if you have uncommitted changes

# Force switch (lose uncommitted changes)
git switch --force main

# Switch and merge uncommitted changes
git switch --merge main
```

### Branch Visualization Tools

```bash
# Visual representation of branches
git log --graph --oneline --all

# Example output:
# * 789xyz (hotfix/critical-security-fix) Fix critical security vulnerability
# | * def456 (feature/user-login) Add basic login functionality
# |/
# * abc123 (main) Initial website structure
```

### Merging Branches

#### Fast-Forward Merge

**Scenario**: Your feature branch is directly ahead of main

```bash
# Switch to main branch
git switch main

# Merge feature branch
git merge feature/user-login
```

**Visual Fast-Forward Merge:**
```
Before merge:
main ─────────● abc123
              │
feature/login └● def456 ─● ghi789

After merge:
main ─────────● abc123 ─● def456 ─● ghi789 (HEAD -> main)
```

#### Three-Way Merge

**Scenario**: Both branches have new commits

```bash
# Situation: main has moved forward, feature has new commits
git switch main
git merge feature/user-login
```

**Visual Three-Way Merge:**
```
Before merge:
main ──────────● abc123 ─● jkl012
               │
feature/login ─└● def456 ─● ghi789

After merge:
main ──────────● abc123 ─● jkl012 ─● mno345 (merge commit)
               │                   ╱
feature/login ─└● def456 ─● ghi789 ╱
```

The merge commit `mno345` has two parents: `jkl012` (from main) and `ghi789` (from feature).

### Real-World Branching Strategies

#### Git Flow Model

```
🌳 Git Flow Branches:

main ─────●────●────●────●    (Production releases)
          │    │    │    │
develop ──●────●────●────●    (Integration branch)
          │         │
feature ──┴●──●──●──┘         (New features)
             │
hotfix ──────┴●──●            (Emergency fixes)
```

#### Feature Branch Workflow

**Complete Example - Building an E-commerce Site:**

```bash
# Start with main branch
git switch main
git pull origin main

# Feature 1: Product Catalog
git switch -c feature/product-catalog
echo "Product listing code" > products.js
git add products.js
git commit -m "Add product catalog functionality"
git push origin feature/product-catalog
# Create pull request, get reviewed, merge

# Feature 2: Shopping Cart (parallel development)
git switch main
git pull origin main  # Get latest changes
git switch -c feature/shopping-cart
echo "Shopping cart code" > cart.js
git add cart.js
git commit -m "Add shopping cart functionality"

# Feature 3: User Authentication (another developer)
git switch main
git switch -c feature/user-auth
echo "Authentication code" > auth.js
git add auth.js
git commit -m "Add user authentication"
```

**Timeline Visualization:**
```
Week 1:    Week 2:    Week 3:    Week 4:
main ──●────●────●────●────●
       │    │    │    │    │
f/cat ─┴●─●─┘    │    │    │
       f/cart ───┴●─●─┘    │
       f/auth ──────────●─●┘
```

### Branch Naming Conventions

```bash
# Feature branches
feature/user-authentication
feature/shopping-cart
feature/payment-integration

# Bug fix branches  
fix/login-validation
fix/cart-calculation
bugfix/mobile-responsive

# Hotfix branches (urgent production fixes)
hotfix/security-patch
hotfix/payment-gateway-fix

# Release branches
release/v1.2.0
release/2024-q1

# Experimental branches
experiment/new-ui-framework
spike/performance-optimization
```

### Use Cases and Examples

#### Use Case 1: Team Development

**Scenario**: 3 developers working on different features

```bash
# Developer A: Authentication
git switch -c feature/auth
# ... work on auth
git commit -m "Complete user authentication system"

# Developer B: Payment System  
git switch main
git switch -c feature/payment
# ... work on payment
git commit -m "Integrate Stripe payment processing"

# Developer C: Email System
git switch main  
git switch -c feature/email-notifications
# ... work on emails
git commit -m "Add email notification system"
```

**Branch Timeline:**
```
                   ● feature/auth (Dev A)
                  ╱
main ────────────●
                  ╲
                   ● feature/payment (Dev B)
                    ╲
                     ● feature/email-notifications (Dev C)
```

#### Use Case 2: Release Management

**Scenario**: Preparing for version 2.0 release

```bash
# Create release branch from develop
git switch develop
git switch -c release/v2.0

# Final preparations
git commit -m "Update version numbers to 2.0"
git commit -m "Update changelog for v2.0"

# Merge to main for release
git switch main
git merge release/v2.0
git tag v2.0

# Merge back to develop
git switch develop
git merge release/v2.0

# Clean up
git branch -d release/v2.0
```

#### Use Case 3: Experimental Features

**Scenario**: Testing a risky new feature

```bash
# Create experimental branch
git switch -c experiment/ai-recommendations

# Try out the new feature
echo "AI recommendation engine" > ai.js
git add ai.js
git commit -m "Initial AI recommendation prototype"

# If successful, merge to develop
# If failed, just delete the branch
git switch main
git branch -D experiment/ai-recommendations  # Delete without merging
```

---

## Remote Repositories

### Understanding Remotes

Remote repositories are versions of your project hosted elsewhere (GitHub, GitLab, etc.). Think of them as **shared storage** for your team.

```
🏠 Your Local Machine    ☁️ Remote Server (GitHub)
┌─────────────────────┐   ┌─────────────────────┐
│   Local Repository  │   │  Remote Repository  │
│   ├── main          │◄──│  ├── main           │
│   ├── feature-a     │──►│  ├── feature-a      │
│   └── feature-b     │   │  └── feature-b      │
└─────────────────────┘   └─────────────────────┘
          ▲                          ▲
          │ git pull/fetch            │ git push
          ▼                          ▼
┌─────────────────────┐   ┌─────────────────────┐
│   Working Directory │   │    Other Developers │
│   ├── app.js       │   │    Collaborators     │
│   ├── style.css    │   │    CI/CD Systems     │
│   └── README.md    │   │    Deployment       │
└─────────────────────┘   └─────────────────────┘
```

### Setting Up Remotes

#### Adding Your First Remote

```bash
# Add remote origin (conventional name for main remote)
git remote add origin https://github.com/username/my-project.git

# Check remotes
git remote -v
# Output:
# origin  https://github.com/username/my-project.git (fetch)
# origin  https://github.com/username/my-project.git (push)
```

#### Multiple Remotes Setup

**Use Case**: Contributing to open-source project

```bash
# 1. Fork the project on GitHub
# 2. Clone your fork
git clone https://github.com/youruser/awesome-project.git
cd awesome-project

# 3. Add upstream remote (original project)
git remote add upstream https://github.com/original-user/awesome-project.git

# Check all remotes
git remote -v
# Output:
# origin    https://github.com/youruser/awesome-project.git (fetch)
# origin    https://github.com/youruser/awesome-project.git (push)  
# upstream  https://github.com/original-user/awesome-project.git (fetch)
# upstream  https://github.com/original-user/awesome-project.git (push)
```

**Visual Remote Setup:**
```
Original Project (upstream)
github.com/original-user/awesome-project
                ▲
                │ fork
                ▼
Your Fork (origin)              Your Local Copy
github.com/youruser/awesome-project ◄─── git clone ──── your-computer
                ▲                                           │
                │ git push origin                           │
                └───────────────────────────────────────────┘
```

### Fetching vs Pulling

#### `git fetch` - Download Without Merging

```bash
# Download updates from remote
git fetch origin

# Download from specific remote
git fetch upstream

# Download all remotes
git fetch --all
```

**What `git fetch` does:**
```
Before fetch:
Local:     main ──● A ──● B
Remote:    main ──● A ──● B ──● C ──● D

After fetch:
Local:     main ──────────● A ──● B
           origin/main ──● A ──● B ──● C ──● D
                         (downloaded but not merged)
```

#### `git pull` - Download and Merge

```bash
# Equivalent to: git fetch + git merge
git pull origin main

# Pull with rebase instead of merge
git pull --rebase origin main
```

**What `git pull` does:**
```
Before pull:
Local:     main ──● A ──● B
Remote:    main ──● A ──● B ──● C ──● D

After pull:
Local:     main ──● A ──● B ──● C ──● D
           (automatically merged)
```

### Pushing Changes

#### Basic Push Operations

```bash
# Push current branch to origin
git push origin main

# Push and set upstream tracking
git push -u origin feature-branch

# Push all branches
git push origin --all

# Push tags
git push origin --tags
```

#### Force Push (Dangerous!)

```bash
# Dangerous - overwrites remote history
git push --force origin main

# Safer - only push if no one else pushed
git push --force-with-lease origin main
```

**Visual Push Operation:**
```
Before push:
Local:  main ──● A ──● B ──● C (new commits)
Remote: main ──● A ──● B

After push:
Local:  main ──● A ──● B ──● C
Remote: main ──● A ──● B ──● C (updated)
```

### Real-World Collaboration Scenarios

#### Scenario 1: Daily Team Workflow

**Morning routine:**
```bash
# Start each day by getting latest changes
git switch main
git pull origin main

# Create feature branch
git switch -c feature/user-dashboard
```

**End of day:**
```bash
# Push your work for backup and sharing
git push origin feature/user-dashboard
```

**When feature is complete:**
```bash
# Update main and rebase your feature
git switch main
git pull origin main
git switch feature/user-dashboard
git rebase main

# Push updated feature branch
git push origin feature/user-dashboard

# Create pull request on GitHub
```

#### Scenario 2: Open Source Contribution

```bash
# 1. Keep your fork updated
git fetch upstream
git switch main
git merge upstream/main
git push origin main

# 2. Create feature branch
git switch -c feature/improve-documentation

# 3. Make your changes
echo "Better documentation" >> README.md
git add README.md
git commit -m "Improve installation instructions

- Add troubleshooting section
- Include examples for different OS
- Fix typos and formatting"

# 4. Push to your fork
git push origin feature/improve-documentation

# 5. Create pull request to upstream
```

**Visual Open Source Flow:**
```
Original Repo (upstream)
     main ──● A ──● B ──● C
              ▲           │
              │ pull      │ pull request
              │ request   ▼
Your Fork (origin)
     main ──● A ──● B    │
              │          │
         feature ──● D ──● E
                          ▲
                          │ push
                          │
                    Your Local
                    feature ──● D ──● E
```

#### Scenario 3: Handling Push Conflicts

**Situation**: Someone else pushed while you were working

```bash
# Your push fails
git push origin main
# Output:
# ! [rejected] main -> main (non-fast-forward)
# error: failed to push some refs to 'origin'
# hint: Updates were rejected because the tip of your current branch is behind

# Solution 1: Pull and merge
git pull origin main
git push origin main

# Solution 2: Pull with rebase (cleaner history)
git pull --rebase origin main  
git push origin main
```

**Visual Conflict Resolution:**
```
Conflict Situation:
Your Local:   main ──● A ──● B ──● C (your commits)
Remote:       main ──● A ──● B ──● D (someone else's commits)

After pull --rebase:
Your Local:   main ──● A ──● B ──● D ──● C' (your commits rebased)
Remote:       main ──● A ──● B ──● D

After push:
Your Local:   main ──● A ──● B ──● D ──● C'
Remote:       main ──● A ──● B ──● D ──● C' (updated)
```

### Advanced Remote Operations

#### Managing Multiple Remotes

```bash
# Add multiple remotes
git remote add gitlab https://gitlab.com/user/project.git
git remote add bitbucket https://bitbucket.org/user/project.git

# Push to multiple remotes
git push origin main
git push gitlab main
git push bitbucket main

# Or create a push-all remote
git remote set-url origin --push --add https://github.com/user/project.git
git remote set-url origin --push --add https://gitlab.com/user/project.git
# Now 'git push origin' pushes to both
```

#### Changing Remote URLs

```bash
# Switch from HTTPS to SSH
git remote set-url origin git@github.com:user/project.git

# Add separate URLs for fetch and push
git remote set-url origin --push git@github.com:user/project.git
git remote set-url origin https://github.com/user/project.git
```

### Troubleshooting Remote Issues

#### Authentication Problems

```bash
# Check current remote URLs
git remote -v

# Test SSH connection (for SSH URLs)
ssh -T git@github.com

# Use credential helper (for HTTPS)
git config --global credential.helper store
```

#### Sync Issues

```bash
# Reset local branch to match remote exactly
git fetch origin
git reset --hard origin/main

# Clean up tracking branches for deleted remotes
git remote prune origin

# See what would be deleted
git remote prune origin --dry-run
```

---

## Collaboration Basics

### Understanding Collaborative Workflows

When multiple people work on the same project, Git helps coordinate their efforts. Here are the main collaboration patterns:

#### Centralized Workflow
```
Developer A ←→ Central Repository ←→ Developer B
              (GitHub/GitLab)

Simple but limited - everyone works on main branch
```

#### Feature Branch Workflow  
```
Central Repository (main branch)
        ↑     ↓
   Feature    Feature    Feature
   Branch A   Branch B   Branch C
        ↑         ↑         ↑
    Dev A      Dev B      Dev C

Better isolation - each feature gets its own branch
```

#### Git Flow Workflow
```
       main ──●────●────●    (Production)
              │    │    │
    develop ──●────●────●    (Integration)  
              │         │
    feature ──┴●──●──●──┘    (New features)
    hotfix ────────●──●      (Emergency fixes)

Structured approach with defined branch purposes
```

### Pull Requests / Merge Requests

Pull Requests are the primary way teams collaborate. Think of them as **formal proposals** to merge your changes.

#### Creating a Pull Request

**Complete Example - Adding a Search Feature:**

```bash
# 1. Start from updated main
git switch main
git pull origin main

# 2. Create feature branch
git switch -c feature/search-functionality

# 3. Implement the feature
cat > search.js << 'EOF'
function search(query) {
    return items.filter(item => 
        item.name.toLowerCase().includes(query.toLowerCase())
    );
}

function displayResults(results) {
    const container = document.getElementById('search-results');
    container.innerHTML = results
        .map(item => `<div class="result">${item.name}</div>`)
        .join('');
}
EOF

# 4. Add search form to HTML
cat >> index.html << 'EOF'
<div class="search-container">
    <input type="text" id="search-input" placeholder="Search...">
    <button onclick="performSearch()">Search</button>
    <div id="search-results"></div>
</div>
EOF

# 5. Commit your work
git add .
git commit -m "Add search functionality

Features implemented:
- Text-based search filtering
- Real-time result display
- Case-insensitive matching
- Clean, responsive UI

Resolves #234"

# 6. Push to remote
git push origin feature/search-functionality

# 7. Create Pull Request on GitHub
```

#### Pull Request Structure

**Good Pull Request Title:**
```
Add search functionality to product catalog
```

**Good Pull Request Description:**
```markdown
## 🎯 Purpose
This PR adds search functionality to help users find products quickly.

## 🚀 Changes
- ✅ Add search input and button to homepage
- ✅ Implement case-insensitive text filtering
- ✅ Add real-time result display
- ✅ Include responsive styling for mobile

## 🧪 Testing
- [x] Search works with various queries
- [x] Empty search shows all items
- [x] No results message appears when appropriate
- [x] Mobile layout looks correct

## 📷 Screenshots
[Include before/after images]

## 🔗 Related Issues
Closes #234

## 📋 Checklist
- [x] Code follows project style guide
- [x] Added unit tests
- [x] Updated documentation
- [x] Tested on multiple browsers
```

### Code Review Process

#### Being a Good Reviewer

**What to Look For:**
```bash
# Check out the PR branch locally
git fetch origin
git switch feature/search-functionality

# Test the functionality
npm start  # or your project's start command

# Review the code changes
git diff main...feature/search-functionality
```

**Review Comments Examples:**

```javascript
// ✅ Good feedback
function search(query) {
    return items.filter(item => 
        item.name.toLowerCase().includes(query.toLowerCase())
    );
}
// 💬 Consider adding input validation for empty queries
// 💬 Performance: for large datasets, consider debouncing

// ❌ Poor feedback
// "This is wrong"
// "Use better variable names"

// ✅ Better feedback  
// "Consider using `query.trim()` to handle whitespace"
// "What happens if `items` is undefined? Should we add a guard clause?"
```

#### Responding to Review Feedback

```bash
# Make requested changes
echo "// Added input validation" >> search.js
git add search.js
git commit -m "Add input validation per review feedback

- Check for empty/whitespace queries
- Add guard clause for undefined items array
- Improve error handling"

# Push updates
git push origin feature/search-functionality
# PR automatically updates with new commits
```

### Handling Merge Conflicts

#### What Causes Conflicts?

Conflicts happen when two people modify the same lines of code:

```
Scenario:
Person A changes line 5: "color: blue"
Person B changes line 5: "color: red"  
Git can't decide which one to keep!
```

#### Visual Conflict Example

```
File state before both developers start:
app.css line 5: color: black;

Developer A changes to:        Developer B changes to:
app.css line 5: color: blue;  app.css line 5: color: red;

When B tries to merge A's changes:
CONFLICT! Git doesn't know which color to use.
```

#### Resolving Conflicts Step by Step

```bash
# Situation: Trying to merge feature branch
git switch main
git merge feature/user-profile
# Output:
# Auto-merging styles.css
# CONFLICT (content): Merge conflict in styles.css
# Automatic merge failed; fix conflicts and then commit the result.

# Check which files have conflicts
git status
# Output:
# On branch main
# You have unmerged paths.
#   (fix conflicts and run "git commit")
#   (use "git merge --abort" to abort the merge)
# 
# Unmerged paths:
#   (use "git add <file>..." to mark resolution)
#         both modified:   styles.css
```

#### What Conflicts Look Like

When you open the conflicted file:

```css
/* styles.css */
.header {
    font-size: 24px;
<<<<<<< HEAD
    color: blue;
    background: white;
=======
    color: red;
    background: gray;
>>>>>>> feature/user-profile
    padding: 10px;
}
```

**Conflict Markers Explained:**
- `<<<<<<< HEAD` - Start of your current branch's version
- `=======` - Separator between versions
- `>>>>>>> feature/user-profile` - End of the merging branch's version

#### Resolution Process

```bash
# Option 1: Edit manually
# Open styles.css and choose what to keep:
.header {
    font-size: 24px;
    color: red;        /* Keep from feature branch */
    background: white; /* Keep from main branch */
    padding: 10px;
}

# Option 2: Use a merge tool
git mergetool
# Opens visual merge tool (like VS Code, Beyond Compare, etc.)

# Mark conflict as resolved
git add styles.css

# Complete the merge
git commit -m "Merge feature/user-profile

Resolved conflicts in styles.css:
- Used red color from feature branch
- Kept white background from main branch"
```

#### Avoiding Conflicts

**Best Practices:**

```bash
# 1. Keep branches up to date
git switch feature/my-branch
git fetch origin
git rebase origin/main  # Apply your changes on top of latest main

# 2. Make smaller, focused commits
git commit -m "Add header styling"      # Good - specific
git commit -m "Update styles and fix bugs" # Bad - too broad

# 3. Communicate with your team
# Before working on a file, check who else might be modifying it

# 4. Pull frequently
git pull origin main  # Do this several times per day
```

### Team Collaboration Workflows

#### Daily Workflow Example

**Team of 4 developers working on e-commerce site:**

```bash
# Morning standup decisions:
# Alice: Work on user authentication
# Bob: Add shopping cart functionality  
# Carol: Implement payment processing
# Dave: Design responsive layout

# Alice's workflow:
git switch main
git pull origin main
git switch -c feature/auth-system
# ... work on authentication ...
git commit -m "Add login and registration forms"
git push origin feature/auth-system
# Create PR: "Add user authentication system"

# Bob's workflow (same pattern):
git switch main  
git pull origin main
git switch -c feature/shopping-cart
# ... work on cart ...
git commit -m "Implement add to cart functionality"
git push origin feature/shopping-cart

# Later that day - Alice's PR gets approved and merged
# Bob needs to update his branch:
git switch main
git pull origin main  # Get Alice's changes
git switch feature/shopping-cart
git rebase main       # Apply Bob's changes on top of Alice's
```

**Visual Team Timeline:**
```
Day 1:
main ──●────●────●────● (Alice's auth merged)
       │    │    │    │
   Alice ──┴●─●─┘    │
   Bob ─────────●─●──┘ (rebased on Alice's work)
   Carol ──────────●─● (will rebase later)
   Dave ────────────●─●
```

#### Feature Integration Process

```bash
# Complete feature branch lifecycle:

# 1. Plan and create branch
git switch main
git pull origin main
git switch -c feature/email-notifications

# 2. Develop incrementally
git commit -m "Add email template structure"
git commit -m "Implement SMTP configuration"  
git commit -m "Add user notification preferences"
git commit -m "Create email sending service"

# 3. Keep updated with main
git fetch origin
git rebase origin/main
git push --force-with-lease origin feature/email-notifications

# 4. Create comprehensive PR
# Include: description, screenshots, testing checklist

# 5. Address review feedback
git commit -m "Fix email template formatting per review"
git push origin feature/email-notifications

# 6. Merge when approved
# GitHub/GitLab merges automatically

# 7. Clean up
git switch main
git pull origin main
git branch -d feature/email-notifications
```

#### Release Coordination

**Preparing for Version 2.0 Release:**

```bash
# Release manager creates release branch
git switch main
git switch -c release/v2.0

# Team stops adding new features to main
# Focus on bug fixes in release branch

# Bug fix example:
git switch release/v2.0
git switch -c fix/login-redirect
# ... fix the bug ...
git commit -m "Fix login redirect issue"
git switch release/v2.0
git merge fix/login-redirect

# When ready, tag and merge to main
git switch main
git merge release/v2.0
git tag -a v2.0 -m "Version 2.0 release"
git push origin main --tags

# Merge back to develop if using Git Flow
git switch develop
git merge release/v2.0
```

---

# 🌳 Advanced Level

## Advanced Branching Strategies

### Git Flow in Detail

Git Flow is a branching model that defines specific roles for different branches and how they interact.

#### Branch Types and Their Roles

```
🌳 Complete Git Flow Structure:

main ─────●─────●─────●─────●     (Production releases: v1.0, v1.1, v2.0)
          │     │     │     │
develop ──●─────●─────●─────●─    (Next release development)
          │           │     │
feature/a ┴●─●─●─┘     │     │    (Individual features)
feature/b ──────●─●─●─┘     │
release/v2.0 ────────────●─●┘     (Release preparation)
hotfix/critical ──────────●─●     (Emergency production fixes)
```

#### Detailed Git Flow Commands

**Starting a New Feature:**
```bash
# Start from develop (not main!)
git switch develop
git pull origin develop

# Create feature branch
git switch -c feature/user-dashboard
# Work on feature...
git commit -m "Add dashboard layout"
git commit -m "Implement user statistics"
git commit -m "Add data visualization charts"

# When complete, merge back to develop
git switch develop
git pull origin develop  # Get latest changes
git merge feature/user-dashboard
git push origin develop
git branch -d feature/user-dashboard
```

**Preparing a Release:**
```bash
# Create release branch from develop
git switch develop
git pull origin develop
git switch -c release/v1.5.0

# Release preparation work
git commit -m "Bump version to 1.5.0"
git commit -m "Update CHANGELOG.md"
git commit -m "Fix release documentation"

# When ready, merge to both main and develop
git switch main
git merge release/v1.5.0
git tag -a v1.5.0 -m "Release version 1.5.0"

git switch develop  
git merge release/v1.5.0
git push origin main develop --tags
git branch -d release/v1.5.0
```

**Emergency Hotfix:**
```bash
# Create hotfix from main (production)
git switch main
git pull origin main
git switch -c hotfix/security-patch

# Fix critical issue
git commit -m "Fix SQL injection vulnerability"

# Merge to both main and develop
git switch main
git merge hotfix/security-patch  
git tag -a v1.4.1 -m "Hotfix: security patch"

git switch develop
git merge hotfix/security-patch
git push origin main develop --tags
git branch -d hotfix/security-patch
```

### GitHub Flow (Simpler Alternative)

For teams that need simpler process:

```
🌿 GitHub Flow:

main ─────●─────●─────●─────●     (Always deployable)
          │     │     │     │
feature/a ┴●─●─┘│     │     │     (Short-lived feature branches)
feature/b ───────●─●─┘     │
feature/c ─────────────●─●─┘

Rules:
1. main branch is always deployable
2. Create feature branches from main
3. Use Pull Requests for all changes
4. Deploy immediately after merge
```

**GitHub Flow Example:**
```bash
# Every feature follows the same pattern
git switch main
git pull origin main
git switch -c feature/improve-search

# Work and push frequently
git commit -m "Add search filters"
git push origin feature/improve-search

# Create PR when ready
# After approval, merge and deploy immediately
# Delete feature branch
```

### Advanced Merging Techniques

#### Squash and Merge

Convert multiple commits into one clean commit:

```bash
# Before squash merge:
feature/login ──● "Add form" ──● "Fix validation" ──● "Update styling"

# After squash merge:
main ──● "Add complete login functionality"
```

**When to use squash merge:**
- Feature branch has many small commits
- Want clean, linear history
- Commits are not meaningful individually

**How to squash merge:**
```bash
# Option 1: Using GitHub/GitLab interface
# Select "Squash and merge" when merging PR

# Option 2: Manual squashing
git switch main
git merge --squash feature/login
git commit -m "Add complete login functionality

- Implement login form with validation
- Add password strength requirements
- Style components to match design system
- Include comprehensive error handling"
```

#### Rebase and Merge

Creates linear history without merge commits:

```bash
# Before rebase merge:
main ─────●─────●
          │
feature ──┴●─●─●

# After rebase merge:  
main ─────●─────●─●─●─●
```

**Interactive Rebase for Clean History:**
```bash
git switch feature/user-profile
git rebase -i main

# Interactive rebase editor opens:
pick a1b2c3d Add user model
pick b2c3d4e Fix validation bug  
pick c3d4e5f Update tests
pick d4e5f6g Fix typo in comment

# You can:
# - pick: keep commit as-is
# - reword: change commit message
# - edit: stop and modify commit
# - squash: combine with previous commit
# - fixup: like squash but discard message
# - drop: delete commit entirely
```

**Example Interactive Rebase:**
```bash
# Change to:
pick a1b2c3d Add user model
squash b2c3d4e Fix validation bug
reword c3d4e5f Update tests  
drop d4e5f6g Fix typo in comment

# Result: 2 clean commits instead of 4 messy ones
```

### Cherry-Picking

Apply specific commits from one branch to another:

```bash
# Scenario: Need specific bug fix from feature branch
git switch main
git cherry-pick c3d4e5f

# Cherry-pick multiple commits
git cherry-pick a1b2c3d b2c3d4e

# Cherry-pick without committing (to modify first)
git cherry-pick --no-commit c3d4e5f
```

**Visual Cherry-Pick:**
```
feature ──●─────●─────●─────●
         abc    def   ghi   jkl
                 ↓ (cherry-pick)
main ────●─────●─────●'────●
                    def'
```

**Use Cases for Cherry-Picking:**
- Apply hotfix to multiple branches
- Backport features to older versions  
- Extract specific commits from experimental branches

### Handling Complex Merge Conflicts

#### Three-Way Merge Conflicts

When Git can't automatically merge, you'll see:

```bash
git merge feature/redesign
# CONFLICT (content): Merge conflict in styles.css
# CONFLICT (add/add): Merge conflict in config.json
# CONFLICT (modify/delete): header.html deleted by them and modified by us
```

**Different Conflict Types:**

**Content Conflict (both modified same lines):**
```css
/* styles.css */
.header {
<<<<<<< HEAD
    background: linear-gradient(blue, navy);
    color: white;
=======
    background: #f0f0f0;
    color: #333;
>>>>>>> feature/redesign
}
```

**Add/Add Conflict (both added same file differently):**
```json
/* config.json */
{
<<<<<<< HEAD
    "theme": "dark",
    "layout": "grid"
=======
    "theme": "light", 
    "layout": "list",
    "animations": true
>>>>>>> feature/redesign
}
```

**Modify/Delete Conflict:**
```bash
# One branch modified file, other deleted it
# You must choose: keep modified version or delete entirely
git add header.html  # Keep the file
git rm header.html   # Delete the file
```

#### Advanced Conflict Resolution

**Using External Merge Tools:**
```bash
# Configure merge tool
git config --global merge.tool vimdiff
# or: code, meld, kdiff3, beyond-compare

# Launch merge tool for conflicts
git mergetool
```

**Manual Resolution Strategy:**
```bash
# 1. Understand the conflict
git log --oneline --graph feature/redesign...main

# 2. See what each side changed
git show HEAD:styles.css        # Your version
git show feature/redesign:styles.css # Their version  

# 3. Resolve thoughtfully
# Combine best of both versions
# Test the resolution
# Commit with descriptive message
```

### Branch Protection and Policies

#### Setting Up Branch Protection

**GitHub Branch Protection Rules:**
```yaml
# Example branch protection for main
Protection Rules:
  - Require pull request reviews (2 reviewers)
  - Dismiss stale reviews when new commits pushed
  - Require review from CODEOWNERS
  - Require status checks to pass
    - Continuous Integration
    - Security scan
    - Code coverage > 80%
  - Require branches to be up to date
  - Restrict pushes to admins only
  - Allow force pushes: No
  - Allow deletions: No
```

#### Pre-commit and Pre-push Hooks

```bash
# Example pre-commit hook (.git/hooks/pre-commit)
#!/bin/bash
echo "Running pre-commit checks..."

# Run linting
npm run lint
if [ $? -ne 0 ]; then
    echo "❌ Linting failed. Please fix errors before committing."
    exit 1
fi

# Run tests
npm test
if [ $? -ne 0 ]; then
    echo "❌ Tests failed. Please fix failing tests before committing."
    exit 1
fi

echo "✅ All pre-commit checks passed!"
```

### Monorepo Strategies

#### Managing Multiple Projects in One Repository

```
monorepo/
├── packages/
│   ├── frontend/
│   │   ├── src/
│   │   └── package.json
│   ├── backend/
│   │   ├── src/
│   │   └── package.json
│   └── shared/
│       ├── utils/
│       └── package.json
├── tools/
│   └── build-scripts/
└── package.json (workspace config)
```

**Branching Strategy for Monorepos:**
```bash
# Feature affects only frontend
git switch -c feature/frontend/new-ui

# Feature affects multiple packages  
git switch -c feature/cross-package/authentication

# Package-specific hotfix
git switch -c hotfix/backend/database-connection
```

**Selective Path-Based Operations:**
```bash
# See changes only in specific directory
git log -- packages/frontend/

# Create branch for specific package
git subtree push --prefix=packages/frontend origin frontend-only

# Sparse checkout (only download specific directories)
git config core.sparseCheckout true
echo "packages/frontend/*" > .git/info/sparse-checkout
git read-tree -m -u HEAD
```

---

## Rewriting History

### When and Why to Rewrite History

**⚠️ Golden Rule**: Never rewrite history that has been shared (pushed) with others!

**Safe scenarios for history rewriting:**
- ✅ Local commits not yet pushed
- ✅ Feature branches only you work on
- ✅ Cleaning up before creating PR

**Dangerous scenarios:**
- ❌ main/master branch
- ❌ Shared feature branches  
- ❌ Published releases
- ❌ Commits others have based work on

### Interactive Rebase Deep Dive

Interactive rebase is your most powerful history editing tool:

```bash
# Edit last 3 commits
git rebase -i HEAD~3

# Edit commits since branching from main
git rebase -i main
```

#### Complete Interactive Rebase Example

**Starting situation:**
```bash
git log --oneline
# f1e2d3c Add user profile page
# a9b8c7d Fix styling bugs  
# 5e4d3c2 WIP: profile work
# 1a2b3c4 Add navigation
# 9z8y7x6 Initial commit
```

**Starting interactive rebase:**
```bash
git rebase -i HEAD~4
```

**Editor opens with:**
```bash
pick 1a2b3c4 Add navigation
pick 5e4d3c2 WIP: profile work  
pick a9b8c7d Fix styling bugs
pick f1e2d3c Add user profile page

# Rebase 9z8y7x6..f1e2d3c onto 9z8y7x6 (4 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
```

**Let's clean this up:**
```bash
pick 1a2b3c4 Add navigation
squash 5e4d3c2 WIP: profile work
fixup a9b8c7d Fix styling bugs  
reword f1e2d3c Add user profile page
```

**What happens:**
1. Keep "Add navigation" as-is
2. Combine next 3 commits into one  
3. Fix styling bugs gets absorbed (fixup)
4. Change final commit message

**Final result:**
```bash
git log --oneline  
# g2f3e4d Complete user profile implementation
# 1a2b3c4 Add navigation  
# 9z8y7x6 Initial commit
```

#### Advanced Rebase Operations

**Splitting a Commit:**
```bash
git rebase -i HEAD~1
# Change 'pick' to 'edit' for the commit to split

# When rebase stops:
git reset HEAD^
# Now you have uncommitted changes

# Stage and commit parts separately:
git add user-model.js
git commit -m "Add user data model"

git add user-controller.js  
git commit -m "Add user API endpoints"

git add user-views.js
git commit -m "Add user interface components"

# Continue rebase
git rebase --continue
```

**Editing Old Commits:**
```bash
git rebase -i HEAD~5
# Mark commit to edit with 'edit'

# When rebase stops at that commit:
# Make your changes
echo "// Better implementation" >> file.js
git add file.js
git commit --amend --no-edit

# Continue rebase  
git rebase --continue
```

**Reordering Commits:**
```bash
# Original order:
pick abc123 Add feature A
pick def456 Add feature B  
pick ghi789 Fix feature A bug

# Reorder to:
pick abc123 Add feature A
pick ghi789 Fix feature A bug
pick def456 Add feature B
```

### Amending Commits

#### Simple Amending

```bash
# Just committed but forgot a file
echo "forgotten content" > forgotten-file.txt
git add forgotten-file.txt
git commit --amend --no-edit

# Change the last commit message
git commit --amend -m "Better commit message"

# Amend and edit message in editor
git commit --amend
```

#### Amending with New Changes

```bash
# Last commit had a typo
git show HEAD
# commit abc123 "Add user athentication"  <- typo!

# Fix the typo in code AND commit message
sed -i 's/athentication/authentication/g' auth.js
git add auth.js
git commit --amend -m "Add user authentication"
```

**Visual Amending:**
```
Before amend:
main ──● A ──● B ──● C (wrong)
                    ↑ HEAD

After amend:
main ──● A ──● B ──● C' (corrected)
                    ↑ HEAD
```

### Using `git reset` Safely

#### The Three Types of Reset

**Soft Reset** (keep changes staged):
```bash
git reset --soft HEAD~1
```
```
Before:  Working ── Staging ── Repository
         [clean]   [clean]    [A─B─C] ← HEAD

After:   Working ── Staging ── Repository  
         [clean]   [C-changes] [A─B] ← HEAD
```

**Mixed Reset** (default, unstage changes):
```bash
git reset HEAD~1
# or: git reset --mixed HEAD~1
```
```
Before:  Working ── Staging ── Repository
         [clean]   [clean]    [A─B─C] ← HEAD

After:   Working ── Staging ── Repository
         [C-changes] [clean]  [A─B] ← HEAD
```

**Hard Reset** (discard all changes):
```bash
git reset --hard HEAD~1
```
```
Before:  Working ── Staging ── Repository
         [clean]   [clean]    [A─B─C] ← HEAD

After:   Working ── Staging ── Repository
         [clean]   [clean]    [A─B] ← HEAD
```

#### Practical Reset Scenarios

**Scenario 1: Uncommit Last Commit (Keep Changes)**
```bash
# Made commit but realized it should be split
git reset --soft HEAD~1
# Now the changes are staged, ready to be re-committed properly
git add specific-file.js
git commit -m "Add specific feature"
git add other-files.js  
git commit -m "Add other feature"
```

**Scenario 2: Undo Staging**
```bash
# Accidentally staged wrong files
git add .
git status
# On branch main
# Changes to be committed:
#   secret-config.txt  ← Oops! Don't want to commit this
#   main-feature.js

git reset HEAD secret-config.txt
# Now secret-config.txt is unstaged
```

**Scenario 3: Complete Undo**
```bash
# Completely messed up, want to go back
git reset --hard HEAD~3
# Goes back 3 commits, loses all changes

# But wait! Git keeps a safety log:
git reflog
# 0d1d7fc (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3  
# 4e3d2c1 HEAD@{1}: commit: Messy experimental work
# 9f8e7d6 HEAD@{2}: commit: More experimental stuff
# 2c1b0a9 HEAD@{3}: commit: Bad implementation

# Can recover if needed:
git reset --hard HEAD@{1}  # Go back to before the reset
```

### Reflog: Git's Safety Net

The reflog keeps track of where HEAD has been:

```bash
git reflog
# Example output:
# a1b2c3d (HEAD -> main) HEAD@{0}: commit: Add new feature
# 4d5e6f7 HEAD@{1}: rebase finished: returning to refs/heads/main
# 4d5e6f7 HEAD@{2}: rebase: Add user authentication  
# 9g8h7i6 HEAD@{3}: rebase: Add login form
# 2j3k4l5 HEAD@{4}: rebase: checkout main
# 5m6n7o8 HEAD@{5}: commit: WIP: authentication work
```

#### Recovering "Lost" Commits

```bash
# Accidentally did hard reset
git reset --hard HEAD~5
git log --oneline
# Only shows old commits - recent work seems gone!

# But reflog remembers everything
git reflog
# Shows all recent HEAD positions

# Recover your work
git reset --hard HEAD@{1}  # Go back to before the destructive reset
```

#### Cleaning Up Reflog

```bash
# Reflog expires old entries automatically (default: 90 days)
# But you can clean up manually:

# Delete reflog entries older than 30 days  
git reflog expire --expire=30.days refs/heads/main

# Delete unreachable commits
git gc --prune=now
```

### Filter-Branch and BFG for Repository Cleanup

#### Removing Sensitive Data

**Using BFG Cleaner (recommended for large repos):**
```bash
# Download BFG from https://rtyley.github.io/bfg-repo-cleaner/
java -jar bfg.jar --delete-files passwords.txt my-repo.git
java -jar bfg.jar --strip-blobs-bigger-than 50M my-repo.git
```

**Using git filter-branch:**
```bash
# Remove file from all history
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch secrets.txt' \
  --prune-empty --tag-name-filter cat -- --all

# Remove all files larger than 10MB
git filter-branch --force --index-filter \
  'git ls-files -z | xargs -0 du -k | awk '\''$1 > 10240'\'' | cut -f2 | xargs git rm --cached' \
  --prune-empty --tag-name-filter cat -- --all
```

#### Rewriting Author Information

```bash
# Change author for all commits
git filter-branch --env-filter '
  if [ "$GIT_COMMITTER_EMAIL" = "wrong@email.com" ]
  then
    export GIT_COMMITTER_NAME="Correct Name"
    export GIT_COMMITTER_EMAIL="correct@email.com"
  fi
  if [ "$GIT_AUTHOR_EMAIL" = "wrong@email.com" ]
  then
    export GIT_AUTHOR_NAME="Correct Name"  
    export GIT_AUTHOR_EMAIL="correct@email.com"
  fi
' --tag-name-filter cat -- --branches --tags
```

---

# 🚀 Expert Level

## Git Internals

### Understanding Git's Object Model

Git stores everything as objects in the `.git/objects/` directory. There are four types of objects:

#### Object Types

**1. Blob Objects** (file contents)
```bash
# Create a blob
echo "Hello, Git!" | git hash-object -w --stdin
# Output: ce013625030ba8dba906f756967f9e9ca394464a

# View blob content  
git cat-file -p ce01362
# Output: Hello, Git!

# Check object type
git cat-file -t ce01362
# Output: blob
```

**2. Tree Objects** (directory structure)
```bash
# View tree object
git cat-file -p HEAD^{tree}
# Output:
# 100644 blob a1b2c3d4... README.md
# 100644 blob e5f6g7h8... main.js
# 040000 tree i9j0k1l2... src/

# Tree represents directory structure
src/
├── README.md (blob a1b2c3d4)
├── main.js   (blob e5f6g7h8)  
└── src/      (tree i9j0k1l2)
```

**3. Commit Objects** (snapshots with metadata)
```bash
git cat-file -p HEAD
# Output:
# tree a1b2c3d4e5f6789012345678901234567890abcd
# parent 9876543210fedcba0987654321098765432109ba
# author John Doe <john@example.com> 1672531200 +0000
# committer John Doe <john@example.com> 1672531200 +0000
#
# Add user authentication system
```

**4. Tag Objects** (annotated tags)
```bash
git cat-file -p v1.0
# Output:
# object 1234567890abcdef1234567890abcdef12345678
# type commit
# tag v1.0
# tagger John Doe <john@example.com> 1672531200 +0000
#
# Version 1.0 release
```

#### Visual Object Relationships

```
Commit Object (abc123):
┌─────────────────────┐
│ tree: def456        │────┐
│ parent: ghi789      │    │
│ author: John Doe    │    │
│ message: "Fix bug"  │    │
└─────────────────────┘    │
                           │
                           ▼
                    Tree Object (def456):
                    ┌─────────────────────┐
                    │ blob a1b2c3 app.js  │──┐
                    │ blob d4e5f6 test.js │  │
                    │ tree g7h8i9 src/    │  │
                    └─────────────────────┘  │
                                             │
                                             ▼
                                      Blob Object (a1b2c3):
                                      ┌─────────────────┐
                                      │ function main() │
                                      │   return true;  │
                                      │ }               │
                                      └─────────────────┘
```

### References and Symbolic References

#### Understanding References

```bash
# References are just pointers to commits
cat .git/refs/heads/main
# Output: 1234567890abcdef1234567890abcdef12345678

# HEAD is a symbolic reference
cat .git/HEAD  
# Output: ref: refs/heads/main

# Tags point to commits (or tag objects)
cat .git/refs/tags/v1.0
# Output: abcdef1234567890abcdef1234567890abcdef12
```

#### The Index (Staging Area)

```bash
# View the index
git ls-files --stage
# Output:
# 100644 a1b2c3d4... 0	README.md
# 100644 e5f6g7h8... 0	main.js
# 100644 i9j0k1l2... 0	package.json

# The index is a binary file
file .git/index
# Output: .git/index: Git index, version 2, 3 entries
```

### Pack Files and Compression

When Git has many objects, it creates pack files for efficiency:

```bash
# Manually trigger packing
git gc

# View pack files
ls .git/objects/pack/
# Output:
# pack-a1b2c3d4e5f6789012345678901234567890abcd.idx
# pack-a1b2c3d4e5f6789012345678901234567890abcd.pack

# Inspect pack file
git verify-pack -v .git/objects/pack/pack-*.idx
```

**Pack File Benefits:**
- Delta compression (stores differences)
- Reduced disk usage (90% reduction common)
- Faster network operations
- Automatic creation during push/pull

### Advanced Configuration

#### Global vs Local vs System Configuration

```bash
# System-wide (/etc/gitconfig)
git config --system core.editor nano

# User-wide (~/.gitconfig or ~/.config/git/config)  
git config --global user.name "John Doe"

# Repository-specific (.git/config)
git config user.email "john@company.com"

# View all config and where it comes from
git config --list --show-origin
```

#### Advanced Configuration Options

```bash
# Performance settings
git config core.preloadindex true
git config core.fscache true  
git config gc.auto 256

# Network settings
git config http.postBuffer 524288000
git config http.lowSpeedLimit 1000
git config http.lowSpeedTime 600

# Diff and merge settings
git config diff.algorithm histogram
git config merge.tool vimdiff
git config mergetool.vimdiff.path vim

# Security settings
git config transfer.fsckObjects true
git config receive.fsckObjects true
git config fetch.fsckObjects true
```

### Custom Git Commands

#### Creating Git Aliases

```bash
# Simple aliases
git config --global alias.co checkout
git config --global alias.br branch  
git config --global alias.ci commit
git config --global alias.st status

# Complex aliases
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual '!gitk'

# Advanced aliases with shell commands
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

#### Creating Custom Git Scripts

**Example: git-cleanup script**
```bash
#!/bin/bash
# Save as ~/bin/git-cleanup (make executable)

echo "Cleaning up Git repository..."

# Delete merged branches (except main/master)
git branch --merged | grep -v "\* main\|master" | xargs -n 1 git branch -d

# Clean up remote tracking branches
git remote prune origin

# Garbage collect
git gc --prune=now

# Show status
git status
```

**Usage:**
```bash
chmod +x ~/bin/git-cleanup
git cleanup  # Git automatically finds git-* scripts in PATH
```

### Git Hooks Deep Dive

#### Client-Side Hooks

**pre-commit hook example:**
```bash
#!/bin/sh
# .git/hooks/pre-commit

# Check for JavaScript syntax errors
if git diff --cached --name-only | grep -q '\.js$'; then
    echo "Checking JavaScript files..."
    for file in $(git diff --cached --name-only | grep '\.js$'); do
        if [ -f "$file" ]; then
            node -c "$file"
            if [ $? -ne 0 ]; then
                echo "❌ Syntax error in $file"
                exit 1
            fi
        fi
    done
fi

# Run tests
echo "Running tests..."
npm test
if [ $? -ne 0 ]; then
    echo "❌ Tests failed"
    exit 1
fi

echo "✅ Pre-commit checks passed"
```

**commit-msg hook example:**
```bash
#!/bin/sh
# .git/hooks/commit-msg

# Check commit message format
if ! head -1 "$1" | grep -qE "^(feat|fix|docs|style|refactor|test|chore)(\(.+?\))?: .{1,}$"; then
    echo "❌ Invalid commit message format!"
    echo "Format: type(scope): description"
    echo "Example: feat(auth): add login validation"
    exit 1
fi

echo "✅ Commit message format valid"
```

#### Server-Side Hooks

**pre-receive hook example:**
```bash
#!/bin/sh
# hooks/pre-receive (on server)

while read oldrev newrev refname; do
    # Prevent force pushes to main
    if [ "$refname" = "refs/heads/main" ]; then
        if [ "$oldrev" != "0000000000000000000000000000000000000000" ]; then
            if ! git merge-base --is-ancestor "$oldrev" "$newrev"; then
                echo "❌ Force pushes to main branch are not allowed"
                exit 1
            fi
        fi
    fi
    
    # Check that all commits are signed
    for commit in $(git rev-list "$oldrev".."$newrev"); do
        if ! git verify-commit "$commit" 2>/dev/null; then
            echo "❌ Commit $commit is not signed"
            exit 1
        fi
    done
done

echo "✅ All checks passed"
```

### Performance Optimization

#### Large Repository Optimization

**Partial Clone (Git 2.19+):**
```bash
# Clone without downloading all blobs
git clone --filter=blob:none https://github.com/large/repo.git

# Clone with limited depth
git clone --depth 1 https://github.com/large/repo.git

# Sparse checkout (only specific directories)
git clone --filter=blob:none --no-checkout https://github.com/large/repo.git
cd repo
git sparse-checkout init --cone
git sparse-checkout set src/ docs/
git checkout main
```

**Optimizing Existing Repository:**
```bash
# Aggressive garbage collection
git gc --aggressive --prune=now

# Repack with better compression
git repack -Ad

# Clean up unreferenced objects
git fsck --full --dangling
git prune --expire=now

# Remove reflog entries
git reflog expire --expire-unreachable=now --all
```

#### Git LFS (Large File Storage)

For repositories with large binary files:

```bash
# Install Git LFS
git lfs install

# Track large file types
git lfs track "*.psd"
git lfs track "*.zip"  
git lfs track "*.mp4"

# Commit the tracking file
git add .gitattributes
git commit -m "Add LFS tracking"

# Add large files normally
git add large-video.mp4
git commit -m "Add promotional video"
git push origin main
```

**LFS Storage Structure:**
```
Repository stores:      LFS server stores:
├── .gitattributes     ├── actual-file-content-hash1
├── video.mp4 (pointer) ├── actual-file-content-hash2  
└── image.psd (pointer) └── actual-file-content-hash3

Pointer file content:
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a214614ab2935c943f9e0ff69d22eadbb8f32b1258daaa5e2ca24d17e2393
size 12345
```

### Security and Signing

#### GPG Commit Signing

**Setup GPG signing:**
```bash
# Generate GPG key
gpg --full-generate-key

# List keys  
gpg --list-secret-keys --keyid-format=long

# Configure Git to use GPG key
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
git config --global gpg.program gpg

# Sign specific commit
git commit -S -m "Signed commit"

# Verify signatures
git log --show-signature
```

#### SSH Commit Signing (Git 2.34+)

```bash
# Generate SSH key for signing
ssh-keygen -t ed25519 -f ~/.ssh/git_signing_key

# Configure Git
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/git_signing_key.pub
git config --global commit.gpgsign true

# Add to GitHub/GitLab as signing key
```

### Troubleshooting and Recovery

#### Repository Corruption

**Check repository integrity:**
```bash
# Check object database
git fsck --full
# Output shows any corruption or missing objects

# Check index corruption  
git read-tree HEAD
```

**Recovery from corruption:**
```bash
# If index is corrupted
rm .git/index
git reset

# If references are corrupted
git update-ref refs/heads/main HEAD^

# Nuclear option - rebuild from working directory
rm -rf .git
git init
git add .
git commit -m "Rebuild repository"
```

#### Advanced Recovery Scenarios

**Recover from accidental branch deletion:**
```bash
# Even after deleting branch, reflog remembers
git reflog show feature-branch
# Shows: deleted: refs/heads/feature-branch

# Recreate branch from reflog
git branch feature-branch feature-branch@{1}
```

**Recover from corrupted remote:**
```bash
# If remote repository is corrupted
git fsck --full --dangling
git prune --expire=now

# Re-clone from another source if available
git remote add backup https://github.com/backup/repo.git  
git fetch backup
git reset --hard backup/main
```

This completes the comprehensive Git guide from beginner to expert level. Each section builds upon the previous ones, providing both theoretical understanding and practical examples for real-world usage.