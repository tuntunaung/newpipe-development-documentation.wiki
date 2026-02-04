<html><body>
<!--StartFragment--><html><head></head><body>
<h1>Adding Screenshots and Diagrams</h1>
<p><a>← Back to Home</a></p>
<hr>
<h2><strong>Concept</strong></h2>
<p><strong>Summary</strong>
This section explains the role of visuals in the NewPipe documentation and why they are used to enhance user understanding.</p>
<p><strong>Detailed Overview</strong>
Visual information, such as screenshots and diagrams, provides a clear representation of the user interface and system architecture. They are used to break up large blocks of text, making the content more engaging and helping readers follow complex instructions more easily.</p>
<p><strong>Example</strong>
A screenshot of the "Settings" menu allows a user to identify the correct button much faster than a textual description of its location.</p>
<hr>
<h2><strong>Task: How to Add Visuals to Documentation</strong></h2>
<p><strong>Summary</strong>
Follow these steps to prepare, store, and reference visual files within the documentation repository. Completing this task ensures that your images and diagrams render correctly on the site.</p>
<p><strong>Prerequisites</strong>
Before starting this task, ensure you have the following:</p>
<ul>
<li><strong>Local Repository:</strong> You must have the <code>newpipe-development-documentation</code> repository cloned locally.</li>
<li><strong>Visual Files:</strong> Your screenshot or diagram should be ready in <strong>PNG, JPG, or SVG</strong> format.</li>
<li><strong>Local Preview Tool:</strong> MkDocs should be installed to verify the result.</li>
</ul>
<p><strong>Steps</strong></p>
<ol>
<li><strong>Prepare the file:</strong> Rename your image to a descriptive, lowercase name (e.g., <code>setup-guide.png</code>) and ensure the file size is optimized for the web.</li>
<li><strong>Save the file:</strong> Place the image in the <code>docs/images/</code> directory within the repository.</li>
<li><strong>Reference in Markdown:</strong> Open the relevant <code>.md</code> file and insert the image using the following relative path syntax:
<code>![Alt text](images/filename.png)</code></li>
<li><strong>Create diagrams (Optional):</strong> If adding a diagram, export it from tools like draw.io or Figma as an SVG or PNG and follow the same storage steps.</li>
<li><strong>Preview changes:</strong> Run <code>mkdocs serve</code> in your terminal and navigate to <code>http://127.0.0.1:8000/</code> to verify the image appears correctly.</li>
</ol>
<p><strong>Result</strong>
After performing these steps, the image or diagram will be visible in the documentation exactly where you placed the Markdown reference.</p>
<p><strong>Example</strong>
To add a setup guide image, your file structure and Markdown code should look like this:</p>
<ul>
<li><strong>Path:</strong> <code>docs/images/setup-guide.png</code></li>
<li><strong>Markdown:</strong> <code>![Screenshot of the setup process](images/setup-guide.png)</code></li>
</ul>
<hr>
<h2><strong>Reference</strong></h2>
<p><strong>Summary</strong>
The following table provides a quick look-up for supported visual formats and accessibility requirements.</p>

Feature | Requirement / Format
-- | --
Supported Formats | PNG, JPG, SVG (SVG preferred for diagrams)
Naming Convention | Use lowercase and hyphens (e.g., my-new-image.png)
Accessibility | Always include descriptive alt text in the brackets ![...]
Storage Folder | Must be located within docs/images/


<hr>
<h2>Navigation</h2>
<ul>
<li><a>← Back to Home</a></li>
<li><a>Next: API Documentation Example →</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>