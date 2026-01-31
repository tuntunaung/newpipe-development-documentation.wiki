# Setting Up Your Local Documentation Environment

**Topic Type:** Task

[← Back to Home](Home)

---

## Purpose
This page explains how to **prepare your computer to contribute to the NewPipe documentation**. By the end of this guide, you will have a local copy of the repository ready to edit and preview.

---

## Steps

### 1. Install Git
---
- Download Git from [https://git-scm.com/downloads](https://git-scm.com/downloads).  
- Follow installation instructions for your OS (Windows, Mac, Linux).  
- Verify installation by running in terminal/command prompt:  
---
```bash
git --version

### 2. Clone the Documentation Repository

* Open your terminal or command prompt.

* Run the following command to create a local copy of the documentation repository:

git clone https://github.com/TeamNewPipe/newpipe-development-documentation.git

* This will create a folder named newpipe-development-documentation on your computer.

### 3. Navigate to the Repository Folder

cd newpipe-development-documentation

This ensures you are inside the local repository folder and ready to perform further setup or editing.

### 3. Navigate to the Repository Folder

cd newpipe-development-documentation

This ensures you are inside the local repository folder and ready to perform further setup or editing.

4. Check Python Installation

* MkDocs requires Python 3.6 or later.

* Check your Python version:

python --version

* If Python is not installed, download it from https://www.python.org/downloads/
and install it following the instructions for your operating system.

## Notes / Tips

* Keep your local repository up-to-date with:

git pull origin main

* Use a dedicated folder for this repository to avoid confusion with other projects.

* After completing this setup, you are ready for the next step: Installing MkDocs.