# How NewPipe Documentation Works

**Topic Type:** Concept  

[← Back to Home](Home)  
[← Previous: Submitting Documentation Changes](Submitting-Documentation-Changes)

---

## Purpose
This page explains the **internal workflow and structure of NewPipe documentation**. Understanding how the documentation works helps contributors **write, edit, and organize content efficiently** while ensuring consistent formatting and navigation.

---

## Overview
The NewPipe documentation is built using **MkDocs**, which converts Markdown files into a static website.

Key aspects include:

1. **Markdown Files** – Each `.md` file represents a documentation page.
2. **Navigation** – The `mkdocs.yml` file controls the site menu.
3. **Themes and Plugins** – MkDocs themes and plugins determine the appearance and functionality of the documentation.
4. **Assets** – Images, diagrams, and other media are stored in dedicated folders and referenced in Markdown.

---

## How Contributions Are Processed
1. Contributors clone the repository locally.
2. Changes are made to Markdown files using the workflow:
   - Edit → Preview → Submit via Pull Request
3. Maintainers review the Pull Request.
4. Approved changes are merged, updating the live documentation site.

---

## File Flow Example
```
newpipe-development-documentation/
├── docs/
│   ├── index.md
│   ├── getting-started.md
│   └── contributing/
│       ├── editing-pages.md
│       └── submitting-changes.md
├── mkdocs.yml
└── README.md
```

- **Markdown files** become web pages
- **mkdocs.yml** configures site navigation and themes
- **README.md** provides a high-level overview

---

## Tips for Contributors
- Follow the **existing page style** and formatting
- Keep headings consistent across pages
- Use **relative links** for cross-page navigation
- Preview your changes locally before submitting

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Submitting Documentation Changes](Submitting-Documentation-Changes)  
- [Next: Reference Page →](Reference-Page) 