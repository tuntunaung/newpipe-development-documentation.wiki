# Submitting Documentation Changes

**Topic Type:** Task  

[← Back to Home](Home)  
[← Previous: Previewing Documentation Changes](Previewing-Documentation-Changes)

---

## Purpose
This page explains how to **submit your changes to the NewPipe documentation repository** via GitHub. Contributors will learn how to commit changes, push them to a branch, and create a pull request for review.

---

## Prerequisites
Before submitting changes:
- You have made and previewed edits locally
- MkDocs is installed and running
- You have a GitHub account with access to the repository

---

## Steps

### 1. Check Your Current Branch
- Open a terminal in the repository folder
- Check your branch with:
```bash
git branch
```
- If you are on `main`, create a new branch for your changes:
```bash
git checkout -b my-documentation-update
```

---

### 2. Stage Your Changes
- Stage all modified files:
```bash
git add .
```
- Or stage specific files:
```bash
git add docs/your-file.md
```

---

### 3. Commit Your Changes
- Commit your changes with a clear message:
```bash
git commit -m "Update Getting Started guide with setup instructions"
```

---

### 4. Push Your Branch to GitHub
```bash
git push origin my-documentation-update
```
- Replace `my-documentation-update` with your branch name

---

### 5. Create a Pull Request
- Go to your repository on GitHub
- You will see a notification to create a pull request (PR) for your branch
- Click **Compare & pull request**
- Add a descriptive title and summary
- Submit the PR for review by maintainers

---

## Notes / Tips
- Make sure your commit messages are **clear and concise**
- Always work on a separate branch, not `main`
- Double-check your changes using **MkDocs preview**
- Respond to reviewer comments in the PR to finalize changes

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Previewing Documentation Changes](Previewing-Documentation-Changes)  
- [Next: Concept Overview →](How-NewPipe-Documentation-Works) 