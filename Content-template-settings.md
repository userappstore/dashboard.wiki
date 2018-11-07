
# Content template settings
Dashboard content is served by combining a template that defines the header and navigation bar, and an iframe for the page content.  Page content is placed in the &lt;IFRAME srcdoc&gt; attribute to serve everything within one request.

Page content can specify configuration and additional head tags for the template:

##### &lt;HTML&gt; attributes

1) auth="false" allows guest access to a page

2) template="false" serves your content directly, without the template or iframe

3) navbar="/path/to/the/navbar.html" inserts the file contents

##### &lt;HEAD&gt; additions

1) &lt;TITLE&gt; will be transferred to the template
2) &lt;TEMPLATE id="head"&gt; for CSS, JS or any other HTML to be transferred to the template
3) &lt;TEMPLATE id="navbar"&gt; links for the navigation bar or via &lt;HTML navbar=""&gt;