# Contributing to the Git Workshop

Thank you for completing the workshop! This guide will help you submit your completion via pull request.

## Task 9: Contributing Your Completion

### Step 1: Fork the Repository
1. Navigate to the workshop repository on GitHub
2. Click the **"Fork"** button in the top right
3. This creates a copy under your GitHub account

### Step 2: Clone Your Fork
```bash
# Clone YOUR fork (not the original)
git clone https://github.com/YOUR-USERNAME/intro-to-git.git
cd intro-to-git
```

### Step 3: Add Upstream Remote
```bash
# Add the original repo as "upstream"
git remote add upstream [ORIGINAL_REPO_URL]

# Verify your remotes
git remote -v
# You should see:
#   origin    https://github.com/YOUR-USERNAME/intro-to-git.git (your fork)
#   upstream  [original repo URL] (the original)
```

### Step 4: Create a Feature Branch
```bash
# Create and switch to a new branch
git checkout -b add-my-completion

# Or use your name
git checkout -b add-[yourname]
```

### Step 5: Make Your Changes
1. Open `tasks/task9-pull-requests.txt`
2. Add your completion info using this format:

```
**Name:** Your Name
**Date Completed:** October 6, 2025
**One Thing I Learned:** Your insight here
---
```

### Step 6: Commit Your Changes
```bash
# Stage the file
git add tasks/task9-pull-requests.txt

# Commit with a descriptive message
git commit -m "Add completion info for [Your Name]"
```

### Step 7: Push to Your Fork
```bash
# Push your branch to YOUR fork (origin)
git push origin add-my-completion

# If this is your first push on this branch
git push -u origin add-my-completion
```

### Step 8: Create Pull Request
1. Go to **your fork** on GitHub
2. You'll see a banner: **"Compare & pull request"** - click it
3. Fill out the PR template:
   - **Base repository:** [original repo] / **base:** main
   - **Head repository:** YOUR-USERNAME/intro-to-git / **compare:** add-my-completion
   - **Title:** "Add completion info for [Your Name]"
   - **Description:** Use the template provided
4. Click **"Create Pull Request"**

### Step 9: Wait for Review
- Your instructor will review your PR
- They may request changes or ask questions
- Once approved, they'll merge it!

---

## Pull Request Guidelines

### DO:
✅ Create a descriptive branch name  
✅ Only modify `tasks/task9-pull-requests.txt`  
✅ Write a clear commit message  
✅ Fill out the PR template completely  
✅ Follow the format in the file  
✅ Be patient waiting for review  

### DON'T:
❌ Modify other task files  
❌ Push directly to main branch  
❌ Submit multiple PRs for the same completion  
❌ Include unrelated changes  
❌ Forget to add your information  

---

## Troubleshooting

### "Permission denied" when pushing
**Problem:** You're trying to push to the original repo  
**Solution:** Make sure you cloned YOUR fork and are pushing to `origin`

### "Your branch is behind"
**Problem:** Your fork is out of date  
**Solution:** Sync your fork:
```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

### "Merge conflicts"
**Problem:** Someone else edited the same lines  
**Solution:** 
```bash
# Update your branch
git checkout add-my-completion
git fetch upstream
git merge upstream/main

# Resolve conflicts in tasks/task9-pull-requests.txt
# Keep both your entry and others' entries

git add tasks/task9-pull-requests.txt
git commit -m "Resolve merge conflict"
git push origin add-my-completion
```

### Can't find the "Create Pull Request" button
**Problem:** Not on GitHub or looking in wrong place  
**Solution:** Go to YOUR fork on GitHub, not the original repo

### "No changes to commit"
**Problem:** You didn't save the file or didn't make changes  
**Solution:** Make sure to edit and save `tasks/task9-pull-requests.txt`

---

## After Your PR is Merged

Congratulations! 🎉 Your contribution is now part of the workshop history.

### Keep Your Fork Updated
```bash
# Switch to main branch
git checkout main

# Fetch and merge from upstream
git fetch upstream
git merge upstream/main

# Push to your fork
git push origin main
```

### Optional: Clean Up
```bash
# Delete your feature branch locally
git branch -d add-my-completion

# Delete your feature branch on GitHub
git push origin --delete add-my-completion
```

---

## Best Practices for Future Contributions

1. **Always create a new branch** for each contribution
2. **Keep branches focused** - one feature or fix per branch
3. **Write clear commit messages** - explain what and why
4. **Test your changes** before pushing
5. **Keep your fork in sync** with the original repository
6. **Be respectful** in PR discussions
7. **Respond to feedback** promptly

---

## Additional Resources

- [GitHub Docs: Forking](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [GitHub Docs: Creating a PR](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [GitHub Docs: Syncing a Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

---

**Questions?** Ask in the discussion board or during office hours!
