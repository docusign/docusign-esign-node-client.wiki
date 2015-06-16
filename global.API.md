<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Global</h1>
<section>
<header>
<h2>
</h2>
</header>
<article>
<div class="container-overview">
<dl class="details">
</dl>
</div>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="async"><span class="type-signature"></span>async<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>For working with folders, mostly for searching for envelopes</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js">components/folders.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js#L5">lineno 5</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="async"><span class="type-signature"></span>async<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Wrapper for envelope APIs</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L6">lineno 6</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="dsUtils"><span class="type-signature"></span>dsUtils<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Wrappers for User APIs</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js">components/users.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js#L6">lineno 6</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="dsUtils"><span class="type-signature"></span>dsUtils<span class="type-signature"> :exports</span></h4>
</dt>
<dd>
<div class="description">
<p>Handles administration of given organization's DocuSign account</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">exports</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js">components/admin.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L8">lineno 8</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="fs"><span class="type-signature"></span>fs<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Utility functions used across DocuSign NPM package</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js">dsUtils.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js#L7">lineno 7</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="querystring"><span class="type-signature"></span>querystring<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Wrapper for authentication needs including user login info and token handling.</p>
<p>NOTE: Does not provide protection of token.  Tokens need to be stored carefully by the consumer
of these methods.  We do not offer encryption or key handling here.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js">components/auth.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js#L9">lineno 9</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="streamifier"><span class="type-signature"></span>streamifier<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Wrapper dealing with DS views APIs</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js">components/envelopes.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js#L6">lineno 6</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="util"><span class="type-signature"></span>util<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>File for combining modules into the main docusign object before exporting.</p>
</div>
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
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="_getTokenEndpoint"><span class="type-signature"></span>_getTokenEndpoint<span class="signature">(baseUrl, action)</span><span class="type-signature"> &rarr; {*}</span></h4>
</dt>
<dd>
<div class="description">
<p>Constructs the URL necessary for token management. Internal function that should not be called.</p>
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
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>action</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Action for API calls.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js">components/auth.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js#L162">lineno 162</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">*</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="addUsers"><span class="type-signature"></span>addUsers<span class="signature">(apiToken, baseUrl, usersToAdd, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L93">lineno 93</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="deleteUsers"><span class="type-signature"></span>deleteUsers<span class="signature">(apiToken, baseUrl, usersToDelete, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DS API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DS API base URL.</p></td>
</tr>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L129">lineno 129</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="generateNewGuid"><span class="type-signature"></span>generateNewGuid<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Creates guids for use with when creating new users</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js">dsUtils.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js#L29">lineno 29</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getAPIToken"><span class="type-signature"></span>getAPIToken<span class="signature">(email, password, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>getAPIToken wraps both getLoginInformation and getOauthToken to return a single object
containing the oAuth Token and baseUrl for future calls.  This is mostly a
convenience function.</p>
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
<td class="name"><code>email</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Email address of the DocuSign user.</p></td>
</tr>
<tr>
<td class="name"><code>password</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Password of the DocuSign user.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(err, response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js">components/auth.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js#L87">lineno 87</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getApiUrl"><span class="type-signature"></span>getApiUrl<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Provides an environment specific URL for the highest level API calls</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js">dsUtils.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js#L42">lineno 42</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getConsoleUrl"><span class="type-signature"></span>getConsoleUrl<span class="signature">(apiToken, baseUrl, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets a list of envelopes starting from the designated date backwards</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js">components/envelopes.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js#L37">lineno 37</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getEnvelopeInfo"><span class="type-signature">&lt;private> </span>getEnvelopeInfo<span class="signature">(apiToken, baseUrl, envelopeId, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get information about the specified Envelope.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>envelopeId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>ID of envelope to get documents from.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the envelope information in a JSON object. Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L45">lineno 45</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>(response)</p>
</div>
</dd>
<dt>
<h4 class="name" id="getEnvelopeList"><span class="type-signature"></span>getEnvelopeList<span class="signature">(apiToken, baseUrl, fromDate, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets a list of envelopes that have been created starting from the designated date to the present.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>fromDate</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Date string.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(err, response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js">components/envelopes.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js#L57">lineno 57</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getEnvelopes"><span class="type-signature"></span>getEnvelopes<span class="signature">(apiToken, baseUrl, envelopeType, doFullRetrieval, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js#L33">lineno 33</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getHeaders"><span class="type-signature"></span>getHeaders<span class="signature">(token)</span><span class="type-signature"> &rarr; {Object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Formats and return an authorization header with the given oAuth token</p>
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
<td class="name"><code>token</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js">dsUtils.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js#L53">lineno 53</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getInfo"><span class="type-signature"></span>getInfo<span class="signature">(apiToken, baseUrl, userId, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get user info for a given user.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>userId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign userId.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js">components/users.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js#L31">lineno 31</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getLoginInfo"><span class="type-signature"></span>getLoginInfo<span class="signature">(email, password, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets login information for the default account/organization.</p>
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
<td class="name"><code>email</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Email address of the DocuSign user.</p></td>
</tr>
<tr>
<td class="name"><code>password</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Password of the DocuSign user.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(err, response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js">components/auth.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getOauthToken"><span class="type-signature"></span>getOauthToken<span class="signature">(email, password, baseUrl, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets an oAuth Token for given username &amp; password that can be used to access
the DocuSign API on subsequent calls instead of using the password repeatedly.</p>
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
<td class="name"><code>email</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Email address of the DocuSign user.</p></td>
</tr>
<tr>
<td class="name"><code>password</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Password of the DocuSign user.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(err, response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js">components/auth.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js#L55">lineno 55</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getOrgAccountInfo"><span class="type-signature"></span>getOrgAccountInfo<span class="signature">(accountId, apiToken, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>accountId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign AccountId.</p></td>
</tr>
<tr>
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L42">lineno 42</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getPlan"><span class="type-signature"></span>getPlan<span class="signature">(apiToken, baseUrl, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L186">lineno 186</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getRecipients"><span class="type-signature"></span>getRecipients<span class="signature">(apiToken, baseUrl, envelopeId, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get a list of recipients for a given <code>envelopeId</code>.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>envelopeId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>ID of envelope to get list of recipients from.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the list of recipients in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L242">lineno 242</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSignature"><span class="type-signature"></span>getSignature<span class="signature">(apiToken, baseUrl, userId, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the user signature.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>userId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign UserId.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(err, response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js">components/users.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js#L56">lineno 56</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSignedDocuments"><span class="type-signature"></span>getSignedDocuments<span class="signature">(apiToken, baseUrl, envelopeId, encoding, attachCertificate, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get all the signed documents that were in the given envelope.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>envelopeId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>ID of envelope to get documents from.</p></td>
</tr>
<tr>
<td class="name"><code>encoding</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Node.js buffer encoding for the returned value.
Pass <code>null</code> for binary or <code>base64</code> for Base64 encoding.</p></td>
</tr>
<tr>
<td class="name"><code>attachCertificate</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"><p>A flag to decide whether or not to
attach the Certificate of Completion (CoC) into the returned PDF.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the PDF file buffer in the given <code>encoding</code>. Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L74">lineno 74</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSignerView"><span class="type-signature"></span>getSignerView<span class="signature">(apiToken, baseUrl, userId, clientUserId, envelopeId, returnUrl, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Get the URL for the Embedded Signing View.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>userId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign userId.</p></td>
</tr>
<tr>
<td class="name"><code>clientUserId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>This is required if the signer is an offline signer.</p></td>
</tr>
<tr>
<td class="name"><code>envelopeId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>ID of envelope to get documents from.</p></td>
</tr>
<tr>
<td class="name"><code>returnUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>URL you want the Embedded View to return to after you have signed the envelope.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the PDF file buffer in the given <code>encoding</code>. Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L102">lineno 102</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSocialConnection"><span class="type-signature"></span>getSocialConnection<span class="signature">(apiToken, baseUrl, userId, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Gets social connection details for a given user.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>userId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign UserId.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js">components/users.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/users.js#L80">lineno 80</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getTemplates"><span class="type-signature"></span>getTemplates<span class="signature">(apiToken, baseUrl, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L157">lineno 157</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getTemplateView"><span class="type-signature"></span>getTemplateView<span class="signature">(apiToken, baseUrl, templateId, returnUrl, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Creates an envelope from a template, and then obtains a view of the newly created envelope
for the envelope sender.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>templateId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>ID of template you wish to create an envelope from.</p></td>
</tr>
<tr>
<td class="name"><code>returnUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>URL you want the Embedded View to return to after you have tagged the envelope.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the Embedded Sending View created from the template. Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L183">lineno 183</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getUserList"><span class="type-signature"></span>getUserList<span class="signature">(apiToken, baseUrl, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/admin.js#L64">lineno 64</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getView"><span class="type-signature"></span>getView<span class="signature">(apiToken, baseUrl, action, fullName, email, files, returnUrl, event, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Wrapper function that is designed for high convenience scenario
where you have all information up front about what action user wants to do
with the documents, the list of documents &amp; their buffers, etc</p>
<p>Pass all of that in this convenience function and the API handles both creating the
envelope and getting the embedUrl for the DocuSign envelope configuration view of the document</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>action</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The DS process to use. Valid values are:
<code>sign</code> - Only the user signs the envelope.
<code>send</code> - Recipients selected by the user sign the envelope.
<code>both</code> - The user and selected recipients sign the envelope.</p></td>
</tr>
<tr>
<td class="name"><code>fullName</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The full name of the user.</p></td>
</tr>
<tr>
<td class="name"><code>email</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The email address of the user.</p></td>
</tr>
<tr>
<td class="name"><code>files</code></td>
<td class="type">
<span class="param-type">object[]</span>
</td>
<td class="description last"><p>A list of file objects to be uploaded into DS.</p>
<h6>Properties</h6>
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
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The name of the file.</p></td>
</tr>
<tr>
<td class="name"><code>extension</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The extension of the file (e.g. <code>pdf</code>).</p></td>
</tr>
<tr>
<td class="name"><code>url</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The URL to download from.</p></td>
</tr>
<tr>
<td class="name"><code>base64</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The base64-encoded buffer of the file.
contents (<code>files[].url</code> does not need to be set).</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>returnUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The URL to be redirected to after the
DS process is done.</p></td>
</tr>
<tr>
<td class="name"><code>event</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>An object with values concerning what happens
after the DS process is done (e.g. webhook registration). Can be <code>null</code>.</p>
<h6>Properties</h6>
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
<td class="name"><code>platform</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The name of the calling app.</p></td>
</tr>
<tr>
<td class="name"><code>recipients</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>Mirrors DS API Recipients structure
(note that <code>recipientId</code> will be filled in by this function).</p></td>
</tr>
<tr>
<td class="name"><code>showSignAndReturn</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"><p>A flag to control whether
or not to show the Sign &amp; Return popup after the user signs.</p></td>
</tr>
<tr>
<td class="name"><code>eventNotification</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>This object mirrors the
structure of the event notification request in the DS API.</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the response body from DS API
(this also includes an additional <code>envelopeId</code> field). Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js">components/envelopes.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js#L202">lineno 202</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="makeRequest"><span class="type-signature"></span>makeRequest<span class="signature">(apiName, options, logResponse, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Helper function for making web requests to DocuSign</p>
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
<td class="name"><code>apiName</code></td>
<td class="type">
</td>
<td class="description last"><p>name of the API to be requested</p></td>
</tr>
<tr>
<td class="name"><code>options</code></td>
<td class="type">
</td>
<td class="description last"><p>options for the request</p></td>
</tr>
<tr>
<td class="name"><code>logResponse</code></td>
<td class="type">
</td>
<td class="description last"><p>flag indicating whether the response object should be echoed to the logs</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js">dsUtils.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js#L67">lineno 67</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="revokeOauthToken"><span class="type-signature"></span>revokeOauthToken<span class="signature">(token, baseUrl, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Revoke the given DocuSign OAuth2 <code>token</code>.</p>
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
<td class="name"><code>token</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The DocuSign OAuth2 token to revoke.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returned in the form of function(err, response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js">components/auth.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/auth.js#L134">lineno 134</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="searchThroughEnvelopes"><span class="type-signature"></span>searchThroughEnvelopes<span class="signature">(apiToken, baseUrl, searchTerm, callback)</span><span class="type-signature"></span></h4>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL..</p></td>
</tr>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/folders.js#L76">lineno 76</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sendEnvelope"><span class="type-signature"></span>sendEnvelope<span class="signature">(apiToken, baseUrl, recipients, emailSubject, files, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Request a Signature on a Document.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>recipients</code></td>
<td class="type">
<span class="param-type">JSON</span>
</td>
<td class="description last"><p>JSON object with recipient information. For more information on how to construct
a recipient object please visit: <a>https://www.docusign.com/p/RESTAPIGuide/RESTAPIGuide.htm#REST%20API%20References/Recipient Parameter.htm</a></p></td>
</tr>
<tr>
<td class="name"><code>emailSubject</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Subject of the email sent for the envelope created.</p></td>
</tr>
<tr>
<td class="name"><code>files</code></td>
<td class="type">
<span class="param-type">object[]</span>
</td>
<td class="description last"><p>A list of file objects to be uploaded into DS.</p></td>
</tr>
<tr>
<td class="name"><code>files[].name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The name of the file.</p></td>
</tr>
<tr>
<td class="name"><code>files[].extension</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The extension of the file (e.g. <code>pdf</code>).</p></td>
</tr>
<tr>
<td class="name"><code>files[].url</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The URL to download from.</p></td>
</tr>
<tr>
<td class="name"><code>files[].base64</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The base64-encoded buffer of the file</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns the PDF file buffer in the given <code>encoding</code>. Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js">components/envelopes.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelopes.js#L92">lineno 92</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sendMultipart"><span class="type-signature"></span>sendMultipart<span class="signature">(mpUrl, mpHeaders, parts, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This function constructs and sends a multipart request.</p>
<p><code>mpUrl</code> is a string containing the URL where the multipart request
will be made to.</p>
<p><code>mpHeaders</code> is an object that contains HTTP headers for the whole
request. These will be combined with the appropriate Content-Type (CT)
header, so providing the CT header is not required.</p>
<p><code>parts</code> is a list of objects of structure { headers, body }
-&gt; where <code>headers</code> is an object of HTTP headers and values.
-&gt; where <code>body</code> is a string or Node.js stream object.</p>
<p>Returns into <code>callback</code> with the expected <code>request</code> parameters of
structure { error, request, body }.</p>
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
<td class="name"><code>mpUrl</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>mpHeaders</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>parts</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js">dsUtils.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/dsUtils.js#L145">lineno 145</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sendTemplate"><span class="type-signature"></span>sendTemplate<span class="signature">(apiToken, baseUrl, emailSubject, templateId, templateRoles, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Request Signature via Template.</p>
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
<td class="name"><code>apiToken</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API OAuth2 access token.</p></td>
</tr>
<tr>
<td class="name"><code>baseUrl</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>DocuSign API base URL.</p></td>
</tr>
<tr>
<td class="name"><code>emailSubject</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>The Email Subject of the Envelope created from the Template you wish to send.</p></td>
</tr>
<tr>
<td class="name"><code>templateId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>ID of template you wish to create an envelope from.</p></td>
</tr>
<tr>
<td class="name"><code>templateRoles</code></td>
<td class="type">
<span class="param-type">array</span>
</td>
<td class="description last"><p>Array of JSON objects of templateRoles. For more information please visit:
https://www.docusign.com/p/RESTAPIGuide/RESTAPIGuide.htm#REST API References/Send an Envelope from a Template.htm%3FTocPath%3DREST%2520API%2520References%7C<strong>_</strong>39</p></td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="description last"><p>Returns JSON object with envelope information. Returned in the form of function(response).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js">components/envelope.js</a>
<span>, </span>
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L145">lineno 145</a>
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