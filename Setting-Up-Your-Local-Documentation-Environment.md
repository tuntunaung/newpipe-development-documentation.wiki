# Setting Up Your Local Documentation Environment

**Topic Type:** Task  

[← Back to Home](Home)

---

## Purpose
This page explains how to **set up your computer to contribute to the NewPipe documentation**. By the end of this guide, you will have a local copy of the documentation repository that you can safely edit and preview.

This setup is intended for developers, contributors, and open-source activists who want to improve NewPipe documentation.

---

## Steps

### 1. Install Git
Git is required to download and update the documentation repository.

- Download Git from: https://git-scm.com/downloads  
- Follow the installation instructions for your operating system (Windows, macOS, or Linux).  
- Verify that Git is installed by opening a terminal or command prompt and running:
```bash
git --version
```
You should see the installed Git version displayed.

---

### 2. Clone the Documentation Repository
- Open your terminal or command prompt.  
- Run the following command to download the documentation repository:
```bash
git clone https://github.com/TeamNewPipe/newpipe-development-documentation.git
```
- This command creates a folder named `newpipe-development-documentation` on your computer.

---

### 3. Navigate to the Repository Folder
- Move into the repository directory by running:
```bash
cd newpipe-development-documentation
```
This ensures you are working inside the correct project folder and ready to continue setup or make edits.

---

### 4. Check Python Installation
MkDocs requires **Python 3.6 or later**.

- Check whether Python is installed by running:
```bash
python --version
```
- If Python is not installed, download it from:
https://www.python.org/downloads/  
- Follow the installation instructions for your operating system.

---

## Notes / Tips
- Keep your local repository **up to date** by running:
```bash
git pull origin main
```
- Use a **dedicated folder** for this repository to avoid confusion with other projects.  
- After completing this setup, you are ready for the next step: **Installing MkDocs**.

---

## Navigation
- [← Back to Home](Home)  
- [Next: Installing MkDocs →](Installing-MkDocs)
