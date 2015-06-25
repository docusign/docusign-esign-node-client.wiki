<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Namespace: Folders</h1>
<section>
<header>
<h2>
Folders
</h2>
</header>
<article>
<div class="container-overview">
<div class="description"><p>Public API for DocuSign Folders API</p></div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/docusign.js">docusign.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/docusign.js#L16">lineno 16</a>
</li>
</ul></dd>
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="getEnvelopes"><span class="type-signature">&lt;static> </span>getEnvelopes<span class="signature">(envelopeType, doFullRetrieval, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get information about envelopes for the account with the given <code>apiToken</code>.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>envelopeType</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The type of envelope to get.
Valid values are 'all', 'awaiting_my_signature', 'out_for_signature',
'completed', and 'drafts'.</p></td>
</tr>
<tr>
<td class="name"><code>doFullRetrieval</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"><p>If true, retrieve all envelopes of
the given <code>envelopeType</code>. Otherwise, only get the first 50 most recent
envelopes.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns envelope info that is in
<code>response.folderItems</code>.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js">components/folders.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js#L23">lineno 23</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="searchThroughEnvelopes"><span class="type-signature">&lt;static> </span>searchThroughEnvelopes<span class="signature">(searchTerm, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Search DS envelopes with the given <code>searchTerm</code>.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>searchTerm</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The term that the DS API should search for.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the list of envelopes matching the
search term.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js">components/folders.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js#L36">lineno 36</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>