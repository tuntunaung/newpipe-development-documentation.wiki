<html><body>
<!--StartFragment--><html><head></head><body><p>Based on the software documentation template provided in the sources, this page is classified as a <strong>Task</strong> information type because it provides instructional information answering the question "<strong>How to do this?</strong>".</p>
<p>To align with the required structure, the page must be organized into five key sections: <strong>Summary, Prerequisites, Steps, Result, and Example</strong>.</p>
<hr>
<h1>Task: Submitting Documentation Changes</h1>
<p><a>← Back to Home</a>
<a>← Previous: Previewing Documentation Changes</a></p>
<hr>
<h2><strong>Summary</strong></h2>
<p>This page provides a <strong>brief summary</strong> of the procedure for submitting your documentation edits to the NewPipe repository via GitHub. By following these instructions, you will achieve a <strong>successfully submitted Pull Request (PR)</strong> that allows maintainers to review and merge your contributions into the live documentation.</p>
<h2><strong>Prerequisites</strong></h2>
<p>Before performing this task, ensure you have the following <strong>knowledge and artifacts</strong>:</p>
<ul>
<li><strong>Local Edits:</strong> You have successfully modified Markdown files and verified them using the local <strong>MkDocs preview</strong> server.</li>
<li><strong>Git Knowledge:</strong> Basic familiarity with Git command-line operations (staging, committing, and pushing).</li>
<li><strong>GitHub Account:</strong> An active account with the necessary permissions to create branches and pull requests on the repository.</li>
</ul>
<h2><strong>Steps</strong></h2>
<p>Perform the following <strong>exact steps</strong> to submit your changes:</p>
<ol>
<li><strong>Check and Switch Branches:</strong> Open your terminal in the repository folder. Ensure you are not on the <code>main</code> branch. Create a new branch for your update:
<code>git checkout -b my-documentation-update</code></li>
<li><strong>Stage Your Changes:</strong> Add your modified files to the staging area:
<code>git add .</code> (to stage all) or <code>git add docs/filename.md</code> (for specific files).</li>
<li><strong>Commit Your Changes:</strong> Save your changes locally with a descriptive message:
<code>git commit -m "Briefly describe your update here"</code></li>
<li><strong>Push to GitHub:</strong> Send your local branch to the remote repository:
<code>git push origin my-documentation-update</code></li>
<li><strong>Initialize the Pull Request:</strong> Navigate to the repository on GitHub. Click the <strong>"Compare &amp; pull request"</strong> button that appears near the top of the page.</li>
<li><strong>Finalize Submission:</strong> Provide a clear title and a summary of your changes in the PR description, then click <strong>"Create pull request."</strong></li>
</ol>
<h2><strong>Result</strong></h2>
<p>Once you perform these steps, a <strong>new Pull Request</strong> will be visible in the repository’s "Pull requests" tab. Maintainers will be notified to review your work, and you will receive feedback directly on the GitHub platform.</p>
<h2><strong>Example</strong></h2>
<p>Below is an <strong>example</strong> of performing these steps in a terminal session:</p>
<pre><code>user@machine:~/newpipe-docs$ git checkout -b fix-broken-links
user@machine:~/newpipe-docs$ git add docs/installation.md
user@machine:~/newpipe-docs$ git commit -m "Fixed broken hyperlinks in the installation guide"
user@machine:~/newpipe-docs$ git push origin fix-broken-links
</code></pre>
<p><em>After pushing, the user visits GitHub.com to complete Step 5 and 6 via the web interface.</em></p>
<hr>
<h2><strong>Reference</strong></h2>
<p><strong>Summary</strong>
This section provides additional lookup information regarding branch management and commit standards.</p>

Requirement | Best Practice
-- | --
Branching | Never work directly on the main branch; always create a feature branch.
Commit Messages | Keep messages concise and start with an action verb (e.g., "Add," "Fix," "Update").
Validation | Always respond to maintainer comments within the PR to finalize changes.


<hr>
<h2>Navigation</h2>
<ul>
<li><a>← Back to Home</a></li>
<li><a>← Previous: Previewing Documentation Changes</a></li>
<li><a>Next: How NewPipe Documentation Works →</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html>