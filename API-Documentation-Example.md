<html><body>
<h1>Task: Documenting API Endpoints with Swagger</h1>
<p><a>← Back to Home</a>
<a>← Previous: Adding Screenshots and Diagrams</a></p>
<hr>
<h2><strong>Summary</strong></h2>
<p>This page provides instructional information on how to <strong>document NewPipe API endpoints using Swagger</strong>. By following these steps, contributors will achieve a standardized, machine-readable description of API endpoints, parameters, and responses that can be easily referenced by other developers.</p>
<h2><strong>Prerequisites</strong></h2>
<p>Before you begin documenting the API, ensure you have the following <strong>knowledge and tools</strong>:</p>
<ul>
<li><strong>Knowledge:</strong> Basic understanding of <strong>YAML or JSON</strong> syntax.</li>
<li><strong>Tools:</strong> Access to the online Swagger Editor or a local installation via <strong>npm</strong>.</li>
<li><strong>Repository Access:</strong> A local clone of the NewPipe documentation repository to save your progress.</li>
</ul>
<h2><strong>Steps</strong></h2>
<p>Perform the following exact steps to document an endpoint:</p>
<ol>
<li><strong>Open the Swagger Editor:</strong> Navigate to <a href="https://editor.swagger.io/">https://editor.swagger.io/</a> or launch your local version using the command <code>swagger-editor</code>.</li>
<li><strong>Initialize the Project:</strong> Create a new file and define the <strong>OpenAPI version (3.0.1)</strong>, site info, and server URL.</li>
<li><strong>Define Endpoints:</strong> Under the <code>paths:</code> section, add the endpoint URL (e.g., <code>/videos/{id}</code>).</li>
<li><strong>Describe Operations:</strong> Add the HTTP method (GET, POST, etc.), a brief summary, and the necessary parameters.</li>
<li><strong>Specify Responses:</strong> Define at least one successful response (200) and one error response (404 or 400).</li>
<li><strong>Validate:</strong> Check the editor's right-hand panel for real-time validation errors and resolve any highlighted warnings.</li>
<li><strong>Save and Commit:</strong> Export the final YAML/JSON file to the <code>docs/api/</code> folder in your local repository.</li>
</ol>
<h2><strong>Result</strong></h2>
<p>Once these steps are performed, you will have a <strong>validated Swagger specification file</strong> that generates an interactive API explorer. This allows developers to test endpoints and view data structures directly in the browser.</p>
<h2><strong>Example</strong></h2>
<p>Below is an <strong>example</strong> of how a single endpoint (Get Video Info) should look in your YAML file to achieve the expected result:</p>
<pre><code>/videos/{id}:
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
</code></pre>
<hr>
<h2><strong>Reference</strong></h2>
<p><strong>Summary</strong>
This section provides a quick look-up table for common Swagger parameters and best practices for clear documentation.</p>

Field | Description | Requirement
-- | -- | --
summary | A short explanation of what the endpoint does. | Required
parameters | List of inputs (path, query, or header). | Optional
responses | List of possible HTTP status codes. | Required
schema | Defines the data type (string, integer, object). | Required


<p><strong>Best Practices:</strong></p>
<ul>
<li>Keep descriptions <strong>concise and clear</strong>.</li>
<li>Use <strong>relative links</strong> if you are cross-referencing other documentation pages.</li>
<li>Always validate your syntax before saving to avoid build errors.</li>
</ul>
<hr>
<h2>Navigation</h2>
<ul>
<li><a>← Back to Home</a></li>
<li><a>← Previous: Adding Screenshots and Diagrams</a></li>
<li><a>Next: Optional Video Tutorial →</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>