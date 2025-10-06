# Setup Instructions

## For Instructors

### Initial Repository Setup

1. **Initialize the Git repository:**
   ```bash
   cd intro-to-git
   git init
   git add .
   git commit -m "Initial commit - Set up Git workshop materials"
   ```

2. **Optional - Host on GitHub/GitLab:**
   ```bash
   # Create a new repository on GitHub/GitLab first, then:
   git remote add origin <your-repo-url>
   git branch -M main
   git push -u origin main
   ```

3. **Share with students:**
   - If using GitHub/GitLab: Share the clone URL
   - If local only: Students can copy the directory

---

## For Students

### Prerequisites

**Check if Git is installed:**
```bash
git --version
```

If not installed:
- **Windows:** Download from [git-scm.com](https://git-scm.com/download/win)
- **Mac:** `brew install git` or download from [git-scm.com](https://git-scm.com/download/mac)
- **Linux:** `sudo apt-get install git` (Ubuntu/Debian) or `sudo dnf install git` (Fedora)

### Getting the Workshop Materials

**Option 1: Clone from remote repository (if available)**
```bash
git clone <repository-url>
cd intro-to-git
```

**Option 2: Use local copy**
```bash
# Navigate to the workshop directory
cd intro-to-git

# Verify Git is initialized
git status
```

### Verify Setup

Run these commands to ensure everything is working:
```bash
# Should show Git version
git --version

# Should show the repository status
git status

# Should show workshop files
ls -la
```

If all commands work, you're ready to start! Open `README.md` for the workshop tasks.

---

## Troubleshooting

### "Git is not recognized"
- Git is not installed or not in your PATH
- Reinstall Git and restart your terminal

### "Not a git repository"
- You're not in the correct directory
- Run `git init` if the repository wasn't initialized

### Permission Issues
- On Linux/Mac, you might need to run: `chmod +x <file>`
- Make sure you have write permissions in the directory

---

## Editor Recommendations

While you can use any text editor, we recommend:
- **VS Code** - Great Git integration, visual merge conflict resolution
- **Sublime Text** - Lightweight and fast
- **Vim/Nano** - If you're comfortable with terminal editors

---

Ready? Open `README.md` and start with Task 1!
