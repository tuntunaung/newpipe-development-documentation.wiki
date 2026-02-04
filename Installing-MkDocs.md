<html><body>
<hr>
<h1>Task: Installing MkDocs</h1>
<p><a>← Back to Home</a>
<a>← Previous: Setting Up Your Local Documentation Environment</a></p>
<h2><strong>Summary</strong></h2>
<p>This page provides instructional information on how to <strong>install MkDocs</strong> and its dependencies. By following these steps, you will be able to build and run a local instance of the NewPipe documentation site to preview changes in real-time.</p>
<h2><strong>Prerequisites</strong></h2>
<p>Before performing this task, ensure you have the following <strong>knowledge and artifacts</strong>:</p>
<ul>
<li><strong>Python:</strong> Version 3.6 or later must be installed on your system.</li>
<li><strong>Git:</strong> Installed and configured.</li>
<li><strong>Repository:</strong> The <code>newpipe-development-documentation</code> repository must be cloned to your local machine.</li>
</ul>
<h2><strong>Steps</strong></h2>
<p>Follow these exact steps to install the environment:</p>
<ol>
<li><strong>Open your terminal</strong> or command prompt.</li>
<li><strong>Install MkDocs</strong> globally using Python’s package manager by running:
<code>pip install mkdocs</code></li>
<li><strong>Verify the installation</strong> to ensure the tool is recognized:
<code>mkdocs --version</code></li>
<li><strong>Navigate to the project folder</strong> using the command line:
<code>cd newpipe-development-documentation</code></li>
<li><strong>Install project-specific plugins</strong> (if a <code>requirements.txt</code> file exists) by running:
<code>pip install -r requirements.txt</code></li>
<li><strong>Launch the server</strong> to preview the site:
<code>mkdocs serve</code></li>
</ol>
<h2><strong>Result</strong></h2>
<p>Once you have performed these steps, MkDocs will start a local web server. You can access the documentation site by navigating to <strong><code>http://127.0.0.1:8000/</code></strong> in your web browser. The site will now automatically reload whenever you save changes to your Markdown files.</p>
<h2><strong>Example</strong></h2>
<p>Below is an example of the terminal output you should see when the task is performed successfully:</p>
<pre><code>user@machine:~/newpipe-docs$ mkdocs serve
INFO    -  Building documentation...
INFO    -  Cleaning site directory
INFO    -  Documentation built in 0.20 seconds
INFO    -  [12:00:00] Serving on http://127.0.0.1:8000/
</code></pre>
<hr>
<h2><strong>Reference</strong></h2>
<p><strong>Summary</strong>
This section provides additional reference values and troubleshooting commands for MkDocs.</p>

Command | Description
-- | --
mkdocs serve | Starts the local live-reload server.
python -m mkdocs --version | Alternative command to verify installation if mkdocs is not in your PATH.
pip install -r requirements.txt | Installs all specific plugins and themes required for this repository.


<hr>
<h2>Navigation</h2>
<ul>
<li><a>← Back to Home</a></li>
<li><a>← Previous: Setting Up Your Local Documentation Environment</a></li>
<li><a>Next: Documentation Repository Structure →</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>