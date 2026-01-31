# Previewing Documentation Changes

**Topic Type:** Task  

[← Back to Home](Home)  
[← Previous: Editing Documentation Pages](Editing-Documentation-Pages)

---

## Purpose
This page explains how to **preview documentation changes locally** using MkDocs. Previewing allows contributors to verify formatting, links, and content before sharing or submitting updates.

---

## Prerequisites
Before previewing documentation changes, ensure that:
- MkDocs is installed
- You are inside the `newpipe-development-documentation` repository
- You have made at least one change to a Markdown file

---

## Steps

### 1. Open a Terminal in the Repository Folder
- Open your terminal or command prompt
- Navigate to the documentation repository:
```bash
cd newpipe-development-documentation
```

---

### 2. Start the MkDocs Development Server
Run the following command:
```bash
mkdocs serve
```

MkDocs will build the site and start a local web server.

---

### 3. Open the Documentation in a Browser
- Open a web browser
- Go to:
```
http://127.0.0.1:8000/
```

You should now see the documentation site running locally.

---

### 4. Review Your Changes
- Navigate to the page you edited
- Check for formatting issues
- Verify links work correctly
- Confirm images display properly

MkDocs automatically reloads the page when you save changes.

---

### 5. Fix Issues as Needed
If you notice problems:
- Return to the Markdown file
- Make corrections
- Save the file and refresh the browser if needed

Repeat until the page looks correct.

---

## Common Issues
- **Broken links:** Check page names and spelling
- **Formatting errors:** Ensure correct Markdown syntax
- **Images not showing:** Verify image paths and filenames

---

## Notes / Tips
- Keep the terminal open while previewing
- Use a modern browser for best results
- Preview all affected pages, not just the one you edited

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Editing Documentation Pages](Editing-Documentation-Pages)  
- [Next: Submitting Documentation Changes →](Submitting-Documentation-Changes) 