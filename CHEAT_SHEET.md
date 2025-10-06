# Git Command Cheat Sheet

Quick reference for the most common Git commands used in this workshop.

---

## Configuration
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --list                    # View all settings
```

---

## Starting a Repository
```bash
git init                            # Initialize a new repo
git clone <url>                     # Clone an existing repo
```

---

## Basic Workflow
```bash
git status                          # Check status of files
git add <file>                      # Stage a specific file
git add .                           # Stage all changes
git add -p                          # Stage interactively (patch mode)
git commit -m "message"             # Commit with message
git commit                          # Commit with editor for message
git commit --amend                  # Modify last commit
```

---

## Viewing Changes & History
```bash
git diff                            # Show unstaged changes
git diff --staged                   # Show staged changes
git log                             # Show commit history
git log --oneline                   # Compact log
git log --graph --all --oneline     # Visual graph of all branches
git show <commit>                   # Show details of a commit
git blame <file>                    # Show who changed each line
```

---

## Branching
```bash
git branch                          # List local branches
git branch <name>                   # Create new branch
git branch -d <name>                # Delete branch (safe)
git branch -D <name>                # Force delete branch
git checkout <branch>               # Switch to branch
git checkout -b <name>              # Create and switch to branch
git switch <branch>                 # Switch branch (newer command)
git switch -c <name>                # Create and switch (newer command)
```

---

## Merging
```bash
git merge <branch>                  # Merge branch into current branch
git merge --abort                   # Abort merge (if conflicts)
```

---

## Undoing Changes
```bash
# Discard changes in working directory
git checkout -- <file>              # Old way
git restore <file>                  # New way (Git 2.23+)

# Unstage files
git reset HEAD <file>               # Old way
git restore --staged <file>         # New way (Git 2.23+)

# Undo commits
git reset --soft HEAD~1             # Keep changes, undo commit
git reset --mixed HEAD~1            # Unstage changes, undo commit
git reset --hard HEAD~1             # Discard changes, undo commit (DANGEROUS)
git revert <commit>                 # Create new commit that undoes changes
```

---

## Remote Repositories
```bash
git remote add origin <url>         # Add remote repository
git remote -v                       # List remotes
git push origin <branch>            # Push to remote
git push -u origin <branch>         # Push and set upstream
git pull                            # Fetch and merge from remote
git fetch                           # Download from remote (no merge)
```

---

## Stashing (Temporary Storage)
```bash
git stash                           # Save changes temporarily
git stash list                      # List stashed changes
git stash apply                     # Apply most recent stash
git stash pop                       # Apply and remove most recent stash
git stash drop                      # Delete most recent stash
```

---

## Useful Flags & Options
```bash
-m          # Message (for commits)
-a          # All (stage all tracked files)
-p          # Patch (interactive mode)
--oneline   # Compact output
--graph     # Visual graph
--all       # Include all branches
-v          # Verbose (more details)
-f          # Force
```

---

## Conflict Resolution
When you see conflict markers in a file:
```
<<<<<<< HEAD
Your current changes
=======
Incoming changes
>>>>>>> branch-name
```

1. Edit the file to resolve conflicts
2. Remove the conflict markers
3. Stage the resolved file: `git add <file>`
4. Complete the merge: `git commit`

---

## Getting Help
```bash
git help <command>                  # Open manual page
git <command> --help                # Open manual page
git <command> -h                    # Quick help in terminal
```

---

## Tips & Best Practices

1. **Commit Often:** Small, focused commits are better than large ones
2. **Write Good Messages:** Clear, concise, present tense ("Add feature" not "Added feature")
3. **Pull Before Push:** Always pull latest changes before pushing
4. **Branch for Features:** Use branches for new features or experiments
5. **Review Before Committing:** Use `git diff` and `git status` before committing
6. **Don't Commit Secrets:** Never commit passwords, API keys, or sensitive data

---

## Common Workflows

### Feature Branch Workflow
```bash
git checkout -b feature/new-feature  # Create feature branch
# Make changes and commits
git checkout main                    # Switch to main
git merge feature/new-feature        # Merge feature
git branch -d feature/new-feature    # Delete feature branch
```

### Fix a Mistake in Last Commit
```bash
# Fix the file
git add <file>
git commit --amend                   # Updates last commit
```

### Undo Last Commit (Keep Changes)
```bash
git reset --soft HEAD~1              # Undo commit, keep changes staged
```

---

**Remember:** Git is forgiving! Most operations can be undone. Don't be afraid to experiment!
