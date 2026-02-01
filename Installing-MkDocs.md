# Installing MkDocs

**Topic Type:** Task  

[← Back to Home](Home)  
[← Previous: Setting Up Your Local Documentation Environment](Setting-Up-Your-Local-Documentation-Environment)

---

## Purpose
This page explains how to **install MkDocs**, the static site generator used to build and preview the NewPipe documentation locally.

After completing this task, you will be able to run the documentation site on your own computer and preview changes before submitting them.

---

## Prerequisites
Before starting, make sure you have completed the following:

- Git is installed
- Python 3.6 or later is installed
- The `newpipe-development-documentation` repository is cloned locally

If not, complete the previous setup steps first.

---

## Steps

### 1. Install MkDocs Using pip
MkDocs is installed using Python’s package manager, **pip**.

- Open your terminal or command prompt
- Run the following command:
```bash
pip install mkdocs
```

If the installation is successful, MkDocs will be installed globally on your system.

---

### 2. Verify MkDocs Installation
To confirm that MkDocs is installed correctly, run:
```bash
mkdocs --version
```

You should see the installed MkDocs version displayed in the terminal.

---

### 3. Install Required Plugins (If Any)
Some documentation projects use additional MkDocs plugins.

- Check the repository for a `requirements.txt` file
- If present, install dependencies with:
```bash
pip install -r requirements.txt
```

This ensures your local setup matches the project’s documentation environment.

---

### 4. Navigate to the Documentation Repository
If you are not already inside the project folder, move into it:
```bash
cd newpipe-development-documentation
```

---

### 5. Start the Local Documentation Server
Run the following command to preview the documentation:
```bash
mkdocs serve
```

MkDocs will start a local web server.

- Open a browser
- Go to: http://127.0.0.1:8000/

You should now see the NewPipe documentation site running locally.

---

## Notes / Tips
- Keep the terminal window open while previewing the site.
- Changes to Markdown files will automatically reload in the browser.
- If a command is not recognized, try using:
```bash
python -m mkdocs --version
```

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Setting Up Your Local Documentation Environment](Setting-Up-Your-Local-Documentation-Environment)  
- [Next: Documentation Repository Structure →](Documentation-Repository-Structure) 