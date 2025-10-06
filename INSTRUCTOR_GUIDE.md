# Instructor Guide - Git Workshop

## Overview
This workshop teaches Git fundamentals through hands-on exercises. Estimated time: 60 minutes.

## Preparation (Before Class)

1. **Initialize the Repository:**
   ```bash
   cd intro-to-git
   git init
   git add .
   git commit -m "Initial commit - Set up Git workshop materials"
   ```

2. **Optional: Push to GitHub/GitLab:**
   ```bash
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

3. **Test the exercises yourself** to ensure smooth delivery

## Workshop Structure (60 minutes)

### Introduction (5 minutes)
- Why Git? (Version control, collaboration, backup)
- Basic concepts: Repository, commit, branch
- Show the README structure

### Task 1: Configuration (5 minutes)
- **Live Demo:** Configure Git
- **Common Issues:**
  - Incorrect email format
  - Forgetting to set both name and email
- **Tip:** Use `git config --list` to verify

### Task 2: First Commit (5 minutes)
- **Live Demo:** Edit, stage, commit
- **Key Concepts:**
  - Working directory vs staging area vs repository
  - Commit messages best practices
- **Tip:** Show `git diff` before staging

### Task 3: Staging Area (10 minutes)
- **Live Demo:** Selective staging with `git add -p`
- **Key Concepts:**
  - Why staging area exists
  - Atomic commits
- **Common Issues:**
  - Students confused by patch mode
  - Alternative: Stage line by line in VS Code
- **Tip:** Show VS Code's Git GUI as alternative

### Task 4: Branches (10 minutes)
- **Live Demo:** Create branch, switch, commit
- **Key Concepts:**
  - Branches are lightweight pointers
  - HEAD points to current branch
- **Visualization:** Draw branch diagram on whiteboard
- **Tip:** Use `git log --graph --all --oneline`

### Task 5: Merging (10 minutes)
- **Live Demo:** Fast-forward merge
- **Key Concepts:**
  - Fast-forward vs three-way merge
  - When merges happen automatically
- **Tip:** Keep this simple; conflicts come next

### Task 6: Merge Conflicts (15 minutes)
- **Live Demo:** Create and resolve conflict
- **Key Concepts:**
  - Why conflicts happen
  - Conflict markers
  - Resolution strategies
- **Common Issues:**
  - Students forget to stage after resolving
  - Students commit conflict markers
- **Tip:** Show merge conflict resolution in VS Code
- **Interactive:** Have everyone create and resolve their own conflict

### Task 7: History (5 minutes)
- **Live Demo:** Various log formats
- **Key Concepts:**
  - Reading commit history
  - Finding information
- **Useful Commands:**
  - `git log --graph --oneline --all`
  - `git show <commit>`
  - `git blame <file>`

### Task 8: Undoing (10 minutes)
- **Live Demo:** Different undo scenarios
- **Key Concepts:**
  - Different stages require different undo commands
  - Destructive vs non-destructive operations
- **Common Issues:**
  - Confusion between restore, reset, revert
  - Fear of losing work
- **Tip:** Emphasize that uncommitted changes can be lost

### Wrap-up (5 minutes)
- Review key commands
- Q&A
- Share resources
- Encourage daily practice

## Teaching Tips

### For In-Person Workshops:
1. **Use a projector** with large font size
2. **Type commands slowly** and explain each flag
3. **Pause frequently** for students to catch up
4. **Walk around** to help with individual issues
5. **Use a whiteboard** for diagrams

### For Online Workshops:
1. **Share your screen** with full terminal view
2. **Record the session** for students to review
3. **Use chat** for questions
4. **Have breakout rooms** for practice sessions
5. **Use collaborative tools** like VS Code Live Share

### Common Student Questions:

**Q: When should I commit?**
A: Commit when you've completed a logical unit of work. Think of it as a save point.

**Q: What makes a good commit message?**
A: Clear, concise, in present tense. Describe *what* and *why*, not *how*.

**Q: Should I commit often or rarely?**
A: Often! Small, focused commits are better than large, monolithic ones.

**Q: What if I mess up?**
A: Git is very forgiving. Most operations are reversible. That's the beauty of version control!

**Q: How is Git different from GitHub?**
A: Git is the version control system. GitHub is a hosting service for Git repositories (with extra features).

## Troubleshooting

### "Git is not recognized as a command"
- Git not installed or not in PATH
- Solution: Install Git and restart terminal

### "Author identity unknown"
- Git config not set
- Solution: Run the config commands from Task 1

### "Merge conflict: Unable to merge"
- This is expected in Task 6!
- Solution: Follow the conflict resolution steps

### "Detached HEAD state"
- Checked out a specific commit instead of a branch
- Solution: `git checkout main`

## Extensions (If Time Permits)

1. **Remote Repositories:**
   - Create GitHub repo
   - `git remote add origin`
   - `git push`
   - `git pull`

2. **Collaboration:**
   - Forking
   - Pull requests
   - Code review

3. **Advanced Commands:**
   - `git stash`
   - `git rebase`
   - `git cherry-pick`

## Resources for Students

- [Pro Git Book](https://git-scm.com/book/en/v2) - Comprehensive and free
- [GitHub Learning Lab](https://lab.github.com/) - Interactive tutorials
- [Visualizing Git](https://git-school.github.io/visualizing-git/) - Visual tool
- [Oh Shit, Git!?!](https://ohshitgit.com/) - Fixing common mistakes

## Feedback

After the workshop, consider:
- Anonymous survey for feedback
- What worked well?
- What was confusing?
- Pacing appropriate?
- Use feedback to improve for next time

---

**Good luck with your workshop! Remember: The best way to learn Git is by doing.**
