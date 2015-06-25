<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Namespace: Admin</h1>
<section>
<header>
<h2>
Admin
</h2>
</header>
<article>
<div class="container-overview">
<div class="description"><p>Public API for DocuSign Admin API</p></div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/docusign.js">docusign.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/docusign.js#L6">lineno 6</a>
</li>
</ul></dd>
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="addUsers"><span class="type-signature">&lt;static> </span>addUsers<span class="signature">(usersToAdd, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Creates a set of new users in DocuSign for the Org associated to the base URL</p>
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
<td class="name"><code>usersToAdd</code></td>
<td class="type">
<span class="param-type">object[]</span>
</td>
<td class="description last"><p>Array of Objects with account creation information.</p></td>
</tr>
<tr>
<td class="name"><code>usersToAdd[].first</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>First Name</p></td>
</tr>
<tr>
<td class="name"><code>usersToAdd[].last</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Last Name</p></td>
</tr>
<tr>
<td class="name"><code>usersToAdd[].email</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Email Address</p></td>
</tr>
<tr>
<td class="name"><code>usersToAdd[].password</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Password</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L50">lineno 50</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="deleteUsers"><span class="type-signature">&lt;static> </span>deleteUsers<span class="signature">(usersToDelete, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Deletes a set of users from DocuSign</p>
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
<td class="name"><code>usersToDelete</code></td>
<td class="type">
<span class="param-type">array</span>
</td>
<td class="description last"><p>Collection of users in the form of {userId: userId}</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L63">lineno 63</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getOrgAccountInfo"><span class="type-signature">&lt;static> </span>getOrgAccountInfo<span class="signature">(callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the account info for the given org accountId</p>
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
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getPlan"><span class="type-signature">&lt;static> </span>getPlan<span class="signature">(callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get the billing plan info for DS account with the given <code>apiToken</code>.</p>
<p>Adds custom properties to plan object before sending it to the callback
envelopesLeft - calculated
name - shortcut for planName which is redundant plan.planName. :)</p>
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
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L92">lineno 92</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getTemplates"><span class="type-signature">&lt;static> </span>getTemplates<span class="signature">(callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the templates for a given account</p>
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
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L75">lineno 75</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getUserList"><span class="type-signature">&lt;static> </span>getUserList<span class="signature">(callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Returns a list of users for the organization in the base URL</p>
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
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L33">lineno 33</a>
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