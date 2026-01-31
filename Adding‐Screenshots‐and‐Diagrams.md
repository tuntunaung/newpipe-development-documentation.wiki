# Adding Screenshots and Diagrams

**Topic Type:** Task  

[← Back to Home](Home)  
[← Previous: Reference Page](Reference-Page)

---

## Purpose
This page explains how to **add screenshots and diagrams** to the NewPipe documentation. Visuals help readers understand instructions and make your content more engaging.

---

## Steps

### 1. Prepare Your Image
- Use PNG, JPG, or SVG format  
- Name the file descriptively (e.g., `setup-guide.png`)  
- Keep file sizes reasonable for faster loading

---

### 2. Place the Image in the Repository
- Open the `docs/` folder or an appropriate subfolder (e.g., `docs/images/`)  
- Copy your image file into this folder

Example structure:
```
docs/
├── images/
│   └── setup-guide.png
└── getting-started.md
```

---

### 3. Reference the Image in Markdown
- Open the Markdown file where the image should appear  
- Add the image using relative paths:
```markdown
![Setup Guide](images/setup-guide.png)
```
- Optional: Add a short caption below the image

---

### 4. Add Diagrams (Optional)
- Create diagrams using tools like:
  - draw.io
  - Lucidchart
  - Figma
- Export as PNG or SVG
- Save in the same `images` folder
- Reference in Markdown the same way as screenshots

---

### 5. Preview Your Changes
- Run the local MkDocs server:
```bash
mkdocs serve
```
- Open http://127.0.0.1:8000/ and check that images and diagrams appear correctly

---

## Notes / Tips
- Keep images **clear and uncluttered**  
- Use **consistent naming conventions** for all visuals  
- Include **alt text** for accessibility:
```markdown
![Screenshot showing setup process](images/setup-guide.png)
```

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Reference Page](Reference-Page)  
- [Next: API Documentation Example →](API-Documentation-Example)