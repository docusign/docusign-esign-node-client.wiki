<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Namespace: Public</h1>
<section>
<header>
<h2>
Public
</h2>
</header>
<article>
<div class="container-overview">
<div class="description"><p>Public DocuSign API</p></div>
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
<h4 class="name" id="getEnvelopeInfo"><span class="type-signature">&lt;static> </span>getEnvelopeInfo<span class="signature">(envelopeId, callback)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getRecipients"><span class="type-signature">&lt;static> </span>getRecipients<span class="signature">(envelopeId, callback)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L93">lineno 93</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSignedDocuments"><span class="type-signature">&lt;static> </span>getSignedDocuments<span class="signature">(envelopeId, encoding, attachCertificate, callback)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L37">lineno 37</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSignerView"><span class="type-signature">&lt;static> </span>getSignerView<span class="signature">(userId, clientUserId, envelopeId, returnUrl, callback)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L52">lineno 52</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getTemplateView"><span class="type-signature">&lt;static> </span>getTemplateView<span class="signature">(templateId, returnUrl, callback)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L82">lineno 82</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sendTemplate"><span class="type-signature">&lt;static> </span>sendTemplate<span class="signature">(emailSubject, templateId, templateRoles, callback)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/docusign/DocuSign-Node-Client/blob/master/components/envelope.js#L68">lineno 68</a>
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