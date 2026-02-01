# Documentation Repository Structure

**Topic Type:** Concept  

[← Back to Home](Home)  
[← Previous: Installing MkDocs](Installing-MkDocs)

---

## Purpose
This page explains the **overall structure of the NewPipe documentation repository**. Understanding how the repository is organized helps contributors know **where to find files**, **where to add new content**, and **how changes affect the final documentation site**.

---

## Overview
The NewPipe documentation is built using **MkDocs**, which converts Markdown files into a static website. Each Markdown file usually corresponds to **one documentation topic** and becomes a page on the site.

The repository is structured to separate:
- Documentation content
- Configuration files
- Supporting assets (images and diagrams)

---

## Key Directories and Files

### 1. `docs/` Directory
This is the **most important folder** for documentation contributors.

- Contains all Markdown (`.md`) files
- Each file becomes a page on the documentation website
- Subfolders are used to organize related topics

Example:
```
docs/
├── index.md
├── getting-started.md
├── contributing/
│   ├── editing-pages.md
│   └── submitting-changes.md
```

---

### 2. `mkdocs.yml`
This file controls how the documentation site is built.

- Defines site navigation (menu structure)
- Configures themes and plugins
- Sets site metadata (title, description)

Contributors usually **do not need to edit this file** unless they are updating navigation or structure.

---

### 3. `README.md`
The `README.md` file provides a **high-level overview** of the project.

- Explains the purpose of the documentation
- Gives quick setup instructions
- Links to contribution guidelines

This file is mainly for visitors to the GitHub repository.

---

### 4. Assets (Images and Diagrams)
Images used in documentation are stored in dedicated folders, typically under `docs/`.

- Common formats: PNG, JPG, SVG
- Images are referenced in Markdown files

![Repository Structure Diagram](https://github.com/tuntunaung/newpipe-development-documentation/blob/main/docs/images/repo-structure-diagram.png)
*Figure: Visual representation of the NewPipe documentation repository structure*
```

---

## How Pages Become Website Content
- Each Markdown file = one documentation page
- File names become URLs
- Folder structure affects navigation and grouping

For example:
```
docs/contributing/editing-pages.md
```
Becomes:
```
/contributing/editing-pages/
```

---

## Why This Structure Matters
Understanding the repository structure helps contributors:
- Add new pages in the correct location
- Avoid breaking navigation
- Keep documentation consistent and easy to maintain

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Installing MkDocs](Installing-MkDocs)  
- [Next: Editing Documentation Pages →](Editing-Documentation-Pages) 