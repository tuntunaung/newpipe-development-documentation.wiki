<html><body>
<h1>Documentation Repository Structure</h1>
<p><a>← Back to Home</a>
<a>← Previous: Installing MkDocs</a></p>
<hr>
<h2><strong>Concept</strong></h2>
<h3><strong>Summary</strong></h3>
<p>This page provides a high-level overview of the <strong>organizational structure of the NewPipe documentation repository</strong>. It identifies where content, configuration files, and assets are stored, helping contributors understand how their local files are transformed into the final documentation website.</p>
<h3><strong>Detailed Overview</strong></h3>
<p>The NewPipe documentation is built using <strong>MkDocs</strong>, a static site generator that converts Markdown files into a web-based format. To maintain a clean and manageable project, the repository is organized into specific directories:</p>
<ul>
<li><strong>The <code>docs/</code> Directory:</strong> This is the primary location for all documentation content. Each Markdown (<code>.md</code>) file within this folder corresponds to a single page on the website. Subfolders are used here to group related topics and define the site's navigation hierarchy.</li>
<li><strong><code>mkdocs.yml</code> (Configuration):</strong> This file acts as the "brain" of the site. It defines the menu structure, theme settings, and metadata. Most contributors only interact with this file when they need to change the order of pages in the navigation menu.</li>
<li><strong><code>README.md</code>:</strong> Located at the root, this provides an overview of the repository itself for GitHub visitors, rather than serving as content for the documentation site.</li>
<li><strong>Assets and Graphics:</strong> Images, screenshots, and diagrams are stored in dedicated folders (typically <code>docs/images/</code>). Using visuals helps users deep dive into complex concepts or technical workflows.</li>
</ul>
<p><strong>Repository Structure Visual:</strong>
--Image of: --Repository Structure Diagram
<em>Figure: Visual representation of how files are organized within the repository.</em></p>
<p><strong>Why This Structure Matters:</strong>
Understanding this layout ensures that contributors add new pages in the correct location and avoid breaking the site's navigation. It also defines the URL structure; for instance, the folder hierarchy in the repository is mirrored in the website's web address.</p>
<h3><strong>Example</strong></h3>
<p>A specific example of how the file structure translates to the final website is shown below:</p>
<ul>
<li><strong>File Path:</strong> <code>docs/contributing/editing-pages.md</code></li>
<li><strong>Resulting Web URL:</strong> <code>https://[site-url]/contributing/editing-pages/</code></li>
</ul>
<p>This example demonstrates how organizing files into subfolders (like <code>/contributing/</code>) automatically groups relevant content for the end user.</p>
<hr>
<h2><strong>Reference</strong></h2>
<p><strong>Summary</strong>
This section provides a quick look-up for the roles of key files within the repository.</p>

File / Folder | Role | Contributor Action
-- | -- | --
docs/ | Content Storage | Add or edit Markdown files here.
mkdocs.yml | Site Settings | Modify only to update navigation or themes.
docs/images/ | Visual Assets | Store all PNG, JPG, and SVG files here.
requirements.txt | Dependencies | Used during installation to set up plugins.


<hr>
<h2>Navigation</h2>
<ul>
<li><a>← Back to Home</a></li>
<li><a>← Previous: Installing MkDocs</a></li>
<li><a>Next: Editing Documentation Pages →</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>