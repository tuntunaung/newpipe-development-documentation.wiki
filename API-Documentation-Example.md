# API Documentation Example

**Topic Type:** Task  

[← Back to Home](Home)  
[← Previous: Adding Screenshots and Diagrams](Adding-Screenshots-and-Diagrams)

---

## Purpose
This page explains how to **document NewPipe API endpoints** using Swagger. Contributors will learn how to describe endpoints, parameters, and responses clearly for other developers.

---

## Steps

### 1. Open Swagger Editor
- Go to the online Swagger Editor: [https://editor.swagger.io/](https://editor.swagger.io/)  
- Or install locally via npm:
```bash
npm install -g swagger-editor
swagger-editor
```

---

### 2. Create a New API Project
- Start a new YAML or JSON file for your API
- Include the basic structure:
```yaml
openapi: 3.0.1
info:
  title: NewPipe API
  description: API endpoints for NewPipe features
  version: 1.0.0
servers:
  - url: https://api.newpipe.org
paths: {}
```

---

### 3. Document Two Example Endpoints
#### Example 1: Get Video Info
```yaml
/videos/{id}:
  get:
    summary: Retrieve information about a video
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
    responses:
      '200':
        description: Video information returned successfully
      '404':
        description: Video not found
```

#### Example 2: Search Videos
```yaml
/search:
  get:
    summary: Search for videos by query
    parameters:
      - name: q
        in: query
        required: true
        schema:
          type: string
    responses:
      '200':
        description: List of matching videos
```

---

### 4. Validate Your API Documentation
- Use Swagger Editor’s built-in validation  
- Check that all endpoints have summaries, parameters, and responses  
- Fix errors or warnings highlighted in the editor

---

### 5. Save and Share
- Save the YAML/JSON file in a folder inside the repository (e.g., `docs/api/`)  
- Include a link in your documentation pages for contributors to reference

---

## Notes / Tips
- Keep descriptions **concise and clear**  
- Use consistent formatting for parameters and responses  
- Always validate your YAML/JSON to avoid build errors in Swagger

---

## Navigation
- [← Back to Home](Home)  
- [← Previous: Adding Screenshots and Diagrams](Adding-Screenshots-and-Diagrams)  
- [Next: Optional Video Tutorial →](Video-Tutorial)