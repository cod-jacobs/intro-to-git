# Introduction to Git - Hands-On Workshop

Welcome! This repository contains a series of hands-on tasks designed to teach you the fundamentals of Git in about one hour.

## Prerequisites
- Git installed on your computer
- A text editor (VS Code, Sublime, Vim, etc.)
- A terminal/command line

## Workshop Overview

This workshop covers the essential Git commands and workflows:
1. **Basic Git Setup** - Configure Git
2. **Making Commits** - Track changes
3. **Branching** - Work on features in isolation
4. **Merging** - Combine changes from different branches
5. **Resolving Conflicts** - Handle merge conflicts
6. **Viewing History** - Understand your project's evolution
7. **Undoing Changes** - Fix mistakes
8. **Collaboration with Pull Requests** - Fork, push, and create pull requests

---

## Getting Started

### Step 0: Clone this Repository
```bash
# If you haven't already, clone this repo
git clone <repository-url>
cd intro-to-git

# Or if you're already here, verify git is working
git status
```

---

## Task 1: Configure Git (5 minutes)

Before we start, let's configure Git with your identity.

### Instructions:
```bash
# Set your name and email
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify your configuration
git config --global user.name
git config --global user.email

# Optional: Set your default branch name to 'main'
git config --global init.defaultBranch main
```

✅ **Checkpoint:** Run `git config --list` to see your configuration.

---

## Task 2: Making Your First Commit (5 minutes)

Let's make changes and commit them to the repository.

### Instructions:
1. Open the file `tasks/task2-commits.txt`
2. Add your name and favorite programming language
3. Save the file
4. Stage and commit your changes:

```bash
# Check what changed
git status

# Stage the file
git add tasks/task2-commits.txt

# Commit with a message
git commit -m "Add my name and favorite language"

# View your commit
git log --oneline
```

✅ **Checkpoint:** Run `git log` and you should see your commit!

---

## Task 3: Understanding the Staging Area (10 minutes)

Learn the difference between working directory, staging area, and repository.

### Instructions:
1. Open `tasks/task3-staging.txt`
2. Add three different facts about yourself (one per line)
3. **Stage only the first line:**
   ```bash
   # Stage part of the file using interactive mode
   git add -p tasks/task3-staging.txt
   # Press 'y' for the first change, 'n' for others
   ```
4. Commit the staged change:
   ```bash
   git commit -m "Add first fact about myself"
   ```
5. Now stage and commit the remaining changes:
   ```bash
   git add tasks/task3-staging.txt
   git commit -m "Add more facts about myself"
   ```

✅ **Checkpoint:** Run `git log --oneline` - you should see two separate commits.

---

## Task 4: Creating and Switching Branches (10 minutes)

Branches let you work on features without affecting the main code.

### Instructions:
1. Create a new branch for a feature:
   ```bash
   git branch feature/add-bio
   git checkout feature/add-bio
   # Or use the shorthand: git checkout -b feature/add-bio
   ```

2. Open `tasks/task4-branches.txt` and add a short bio about yourself

3. Commit your changes:
   ```bash
   git add tasks/task4-branches.txt
   git commit -m "Add personal bio"
   ```

4. Switch back to main:
   ```bash
   git checkout main
   ```

5. Look at `tasks/task4-branches.txt` - your changes aren't there!

6. View all branches:
   ```bash
   git branch -a
   ```

✅ **Checkpoint:** You should see both `main` and `feature/add-bio` branches.

---

## Task 5: Merging Branches (10 minutes)

Now let's merge your feature branch back into main.

### Instructions:
1. Make sure you're on the main branch:
   ```bash
   git checkout main
   ```

2. Merge your feature branch:
   ```bash
   git merge feature/add-bio
   ```

3. Check that your changes are now in main:
   ```bash
   cat tasks/task4-branches.txt
   ```

4. Delete the feature branch (optional):
   ```bash
   git branch -d feature/add-bio
   ```

✅ **Checkpoint:** Your bio should now appear in the file on the main branch.

---

## Task 6: Handling Merge Conflicts (15 minutes)

This is one of the most important skills - resolving conflicts when Git can't automatically merge.

### Instructions:
1. Create two branches:
   ```bash
   git checkout -b branch-a
   ```

2. Edit `tasks/task6-conflicts.txt` - change the first line to something about your hometown

3. Commit on branch-a:
   ```bash
   git add tasks/task6-conflicts.txt
   git commit -m "Update hometown info"
   ```

4. Switch to main and create another branch:
   ```bash
   git checkout main
   git checkout -b branch-b
   ```

5. Edit `tasks/task6-conflicts.txt` - change the first line to something different

6. Commit on branch-b:
   ```bash
   git add tasks/task6-conflicts.txt
   git commit -m "Update with different info"
   ```

7. Merge branch-a into main:
   ```bash
   git checkout main
   git merge branch-a
   ```

8. Try to merge branch-b (this will create a conflict):
   ```bash
   git merge branch-b
   ```

9. Open `tasks/task6-conflicts.txt` - you'll see conflict markers:
   ```
   <<<<<<< HEAD
   (content from branch-a)
   =======
   (content from branch-b)
   >>>>>>> branch-b
   ```

10. Resolve the conflict by editing the file to keep what you want

11. Stage and commit the resolution:
    ```bash
    git add tasks/task6-conflicts.txt
    git commit -m "Resolve merge conflict"
    ```

✅ **Checkpoint:** Run `git log --graph --oneline` to see the merge history.

---

## Task 7: Viewing History (5 minutes)

Learn to navigate your project's history.

### Instructions:
```bash
# View commit history
git log

# View compact history
git log --oneline

# View history with graph
git log --graph --oneline --all

# View changes in a specific commit
git show <commit-hash>

# View changes in a file
git log -p tasks/task2-commits.txt

# Find who changed what
git blame tasks/task2-commits.txt
```

✅ **Checkpoint:** Try different log formats and find your earliest commit.

---

## Task 8: Undoing Changes (10 minutes)

Learn how to fix mistakes safely.

### Instructions:

**Scenario 1: Undo changes in working directory**
1. Edit `tasks/task8-undo.txt` but don't stage it
2. Undo the changes:
   ```bash
   git checkout -- tasks/task8-undo.txt
   # Or in newer Git versions: git restore tasks/task8-undo.txt
   ```

**Scenario 2: Unstage a file**
1. Edit `tasks/task8-undo.txt` and stage it:
   ```bash
   git add tasks/task8-undo.txt
   ```
2. Unstage it:
   ```bash
   git reset HEAD tasks/task8-undo.txt
   # Or: git restore --staged tasks/task8-undo.txt
   ```

**Scenario 3: Amend the last commit**
1. Make a commit with a typo in the message:
   ```bash
   echo "test" >> tasks/task8-undo.txt
   git add tasks/task8-undo.txt
   git commit -m "Add tets"
   ```
2. Fix it:
   ```bash
   git commit --amend -m "Add test"
   ```

✅ **Checkpoint:** Run `git status` - your working directory should be clean.

---

## Task 9: Forking and Pull Requests (15 minutes)

**Note:** This task requires a GitHub/GitLab account and the repository to be hosted remotely.

Learn how to contribute to projects using the fork and pull request workflow.

### Instructions:

#### Part A: Fork the Repository
1. **On GitHub/GitLab:** Navigate to the workshop repository
2. Click the "Fork" button to create your own copy
3. Clone YOUR fork to your local machine:
   ```bash
   git clone <your-fork-url>
   cd intro-to-git
   ```

4. Add the original repository as "upstream":
   ```bash
   git remote add upstream <original-repo-url>
   git remote -v
   ```

#### Part B: Make Your Contribution
1. Create a new branch for your contribution:
   ```bash
   git checkout -b add-my-completion
   ```

2. Open `tasks/task9-pull-requests.txt` and add your information:
   - Your name
   - Date completed
   - One thing you learned

3. Commit your changes:
   ```bash
   git add tasks/task9-pull-requests.txt
   git commit -m "Add completion info for [Your Name]"
   ```

#### Part C: Push to Your Fork
1. Push your branch to YOUR fork:
   ```bash
   git push origin add-my-completion
   ```

2. If this is your first push, you may need to set upstream:
   ```bash
   git push -u origin add-my-completion
   ```

#### Part D: Create a Pull Request
1. Go to your fork on GitHub/GitLab
2. You should see a prompt to "Create Pull Request" - click it
3. Fill out the PR template:
   - **Title:** "Add completion info for [Your Name]"
   - **Description:** Briefly describe what you added
4. Click "Create Pull Request"
5. Wait for the instructor to review and merge!

#### Part E: Keep Your Fork Updated (Optional)
After your PR is merged, update your fork:
```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

### Understanding Pull Requests
**Why use PRs?**
- Code review before merging
- Discussion and feedback
- Quality control
- Documentation of changes

**Best Practices:**
- Create descriptive branch names
- Write clear commit messages
- Keep PRs focused and small
- Respond to review feedback
- Test before submitting

✅ **Checkpoint:** You should see your pull request in the original repository's PR list!

---

## 🎉 Congratulations!

You've completed the Git basics workshop! You now know how to:
- ✅ Configure Git
- ✅ Make commits and use the staging area
- ✅ Create and switch branches
- ✅ Merge branches
- ✅ Resolve merge conflicts
- ✅ View project history
- ✅ Undo changes
- ✅ Fork repositories and create pull requests

## Next Steps

1. **Practice:** The best way to learn Git is to use it regularly
2. **Explore:** Try `git stash`, `git rebase`, `git cherry-pick`
3. **Collaborate:** Learn about remote repositories (GitHub, GitLab, Bitbucket)
4. **Resources:**
   - [Pro Git Book](https://git-scm.com/book/en/v2) (Free)
   - [GitHub Learning Lab](https://lab.github.com/)
   - [Visualizing Git](https://git-school.github.io/visualizing-git/)

## Cheat Sheet

```bash
# Configuration
git config --global user.name "Name"
git config --global user.email "email"

# Basic Commands
git init                    # Initialize a repo
git status                  # Check status
git add <file>             # Stage changes
git commit -m "message"    # Commit changes
git log                    # View history

# Branching
git branch                 # List branches
git branch <name>          # Create branch
git checkout <branch>      # Switch branch
git checkout -b <branch>   # Create and switch
git merge <branch>         # Merge branch

# Remote Repositories
git clone <url>            # Clone a repository
git remote add <name> <url> # Add remote
git remote -v              # List remotes
git fetch <remote>         # Fetch changes
git pull                   # Fetch and merge
git push <remote> <branch> # Push changes
git push -u origin <branch> # Push and set upstream

# Undoing
git restore <file>         # Discard changes
git restore --staged <file> # Unstage
git commit --amend         # Modify last commit

# History
git log --oneline          # Compact log
git log --graph --all      # Visual graph
git show <commit>          # Show commit details
git diff                   # Show changes
```

---

**Made with ❤️ for learning Git**
