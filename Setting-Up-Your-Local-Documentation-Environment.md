<html><body>
<!--StartFragment--><html><head></head><body><p>You can copy and paste the following Markdown-formatted text directly into your GitHub Wiki. This version is organized according to the <strong>Task</strong>, <strong>Concept</strong>, and <strong>Reference</strong> information types defined in the sources,.</p>
<hr>
<h1>Setting Up Your Local Documentation Environment</h1>
<h2>Concept</h2>
<p><strong>Summary</strong>
This section provides a brief overview of the local documentation environment used for NewPipe. This allows you to understand the tools involved before beginning the setup.</p>
<p><strong>Detailed Overview</strong>
The NewPipe development documentation is built using <strong>Hugo</strong>, a static site generator, and the <strong>Doks</strong> theme. To preview your changes locally exactly as they will appear on GitHub, you must run a local Hugo server. This environment ensures that formatting, links, and styling (SCSS/SASS) are correctly rendered before you commit your work to the repository.</p>
<p><strong>Example</strong>
Instead of pushing multiple small commits to GitHub to see how a table looks, you can view the live changes instantly on your own machine at a local web address.</p>
<hr>
<h2>Task: How to Configure the Local Environment</h2>
<p><strong>Summary</strong>
Follow these instructions to set up your machine to preview and edit the NewPipe documentation. Completing this task will result in a functioning local development server.</p>
<p><strong>Prerequisites</strong>
Before starting, ensure you have the following knowledge and tools:</p>
<ul>
<li><strong>Git:</strong> Installed and configured on your system.</li>
<li><strong>Hugo Extended Version:</strong> You <strong>must</strong> install the "extended" version of Hugo to support the SCSS/SASS requirements of the Doks theme.</li>
<li><strong>Repository:</strong> A local clone of the <code>newpipe-development-documentation</code> repository.</li>
<li><strong>Knowledge:</strong> Basic understanding of using a terminal or command prompt.</li>
</ul>
<p><strong>Steps</strong></p>
<ol>
<li><strong>Open your terminal</strong> and navigate to the folder where you cloned the documentation repository.</li>
<li><strong>Verify your Hugo version</strong> by running <code>hugo version</code>. Ensure it says "extended".</li>
<li><strong>Install dependencies</strong> (if applicable to your specific branch) using <code>npm install</code>.</li>
<li><strong>Start the local server</strong> by entering the following command:
<code>hugo server -D</code>.</li>
</ol>
<p><strong>Result</strong>
Once you perform these steps, the terminal will provide a local URL (typically <code>http://localhost:1313/</code>). You can now view the documentation in your browser, and any files you save will automatically trigger a refresh of the page.</p>
<p><strong>Example</strong>
When the task is successful, your terminal output should look similar to this:</p>
<pre><code>Start building sites …
hugo v0.120.0+extended_linux
Watching for changes in /home/user/newpipe-docs/{archetypes,content,data,layouts,static,themes}
Watching for config changes in /home/user/newpipe-docs/config.toml
Environment: "development"
Serving pages from memory
Running at http://localhost:1313/
Press Ctrl+C to stop
</code></pre>
<hr>
<h2>Reference</h2>
<p><strong>Summary</strong>
This section provides a quick look-up table for common Hugo commands and flags used in this project.</p>

Command | Description
-- | --
hugo server | Starts the local development server for live previews.
-D | Includes content specifically marked as "draft" in the preview.
-F | Includes content with a future publication date.
--minify | Optimizes the site files for faster loading (used for final builds).
hugo version | Checks the installed version and confirms if it is the "extended" edition.

</body></html><!--EndFragment-->
</body>
</html>