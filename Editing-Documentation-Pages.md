# Editing Documentation Pages

**Topic Type:** Task  

[← Back to Home](Home)  
[← Previous: Documentation Repository Structure](Documentation-Repository-Structure)

---

## Purpose
This page explains how to **edit existing documentation pages** in the NewPipe documentation repository. It guides contributors through making safe, clear edits using Markdown and preparing content for preview.

---

## Prerequisites
Before editing documentation pages, make sure that:
- You have completed the local setup
- MkDocs is installed and working
- You understand the basic repository structure

If not, review the previous pages before continuing.

---

## Steps

### 1. Locate the Page You Want to Edit
- Open the `docs/` directory in the repository
- Find the Markdown (`.md`) file corresponding to the page you want to update
- Open the file in a text editor (for example: VS Code, Atom, or Notepad++)

---

### 2. Understand Basic Markdown Syntax
NewPipe documentation is written in **Markdown**, a lightweight formatting language.

Common examples:
```markdown
# Heading 1
## Heading 2

**Bold text**
*Italic text*

- Bullet list item
- Another item
```

---

### 3. Make Your Changes
- Edit the text carefully
- Keep language clear and concise
- Follow existing tone and formatting
- Avoid removing headings or sections unless necessary

Save the file after making your changes.

---

### 4. Add Links to Other Pages
Link related documentation pages to improve navigation.

Example:
```markdown
[Installing MkDocs](Installing-MkDocs)
```

Use relative links and match the Wiki page name exactly.

---

### 5. Add Images (Optional)
If your changes require visuals:
- Place image files inside the appropriate `docs/` subfolder
- Reference the image in Markdown:
```markdown
![Example Screenshot](images/example.png)
```

Make sure images are clear and relevant.

---

## Notes / Tips
- Make small, focused changes when possible
- Use preview mode to check formatting
- Follow the project’s writing style and terminology
- Avoid copying content directly from external sources

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Documentation Repository Structure](Documentation-Repository-Structure)  
- [Next: Previewing Documentation Changes →](Previewing-Documentation-Changes) 