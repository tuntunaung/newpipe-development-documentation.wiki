<html><body>
<h1>How NewPipe Documentation Works</h1>
<p><a>← Back to Home</a>
<a>← Previous: Submitting Documentation Changes</a></p>
<hr>
<h2><strong>Concept</strong></h2>
<h3><strong>Summary</strong></h3>
<p>This page provides a <strong>brief summary</strong> of the internal workflow and organizational structure of NewPipe documentation. It is designed to help contributors understand the underlying technology and the lifecycle of a contribution before they begin writing or editing content.</p>
<h3><strong>Detailed Overview</strong></h3>
<p>The NewPipe documentation is built using <strong>MkDocs</strong>, a static site generator that transforms Markdown files into a structured website. This section provides a <strong>deep dive</strong> into the key components and the contribution process:</p>
<ul>
<li>
<p><strong>Core Components:</strong></p>
<ul>
<li><strong>Markdown Files:</strong> Each <code>.md</code> file serves as an individual documentation page.</li>
<li><strong>Navigation Control:</strong> The <code>mkdocs.yml</code> file acts as the central configuration for site menus and metadata.</li>
<li><strong>Visual Identity:</strong> Themes and plugins define the appearance and functional features of the rendered site.</li>
<li><strong>Media Assets:</strong> Images and diagrams are stored in specific asset folders and referenced using relative paths in Markdown.</li>
</ul>
</li>
<li>
<p><strong>The Contribution Workflow:</strong>
To maintain quality, all documentation follows a standard lifecycle. Contributors first <strong>clone the repository</strong> to make local edits. They then <strong>preview</strong> those changes using a local server before <strong>submitting a Pull Request</strong>. Once maintainers <strong>review and approve</strong> the request, the changes are merged into the live site.</p>
</li>
</ul>
<h3><strong>Example</strong></h3>
<p>The following <strong>specific example</strong> of the repository's file flow helps illustrate how individual files contribute to the overall site structure:</p>
<pre><code>newpipe-development-documentation/
├── docs/
│   ├── index.md                &lt;-- Home page
│   ├── getting-started.md      &lt;-- Content page
│   └── contributing/           &lt;-- Category folder
│       ├── editing-pages.md
│       └── submitting-changes.md
├── mkdocs.yml                  &lt;-- Site configuration
└── README.md                   &lt;-- Repository overview
</code></pre>
<hr>
<h2><strong>Reference</strong></h2>
<h3><strong>Summary</strong></h3>
<p>This section provides <strong>additional reference information</strong> and best practices for contributors to ensure consistency across the project.</p>

Area | Guideline
-- | --
Styling | Follow the existing page style and formatting for all new content.
Structure | Keep headings consistent across pages to maintain a logical hierarchy.
Linking | Use relative links for cross-page navigation to avoid broken paths.
Validation | Always preview changes locally using the mkdocs serve command before submission.


<hr>
<h2>Navigation</h2>
<ul>
<li><a>← Back to Home</a></li>
<li><a>← Previous: Submitting Documentation Changes</a></li>
<li><a>Next: Reference Page →</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>