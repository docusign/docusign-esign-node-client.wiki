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
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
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
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>