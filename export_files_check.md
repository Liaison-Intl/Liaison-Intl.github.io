---
layout: default
title: Export/Report Files check status
---

<!-- WARNING: This is an automatically generated file.  Do not modify directly.  See script/generate-docs. -->

<h2><a name="resource-export_files_check">Export/Report Files (check status)</a></h2>
<p>Stability: <code>production</code></p>
<p>Retrieve the status of a running export file initiated with the previous POST. Required parameters are the <strong>id</strong> of the export (e.g. export template) and the id of the running instance of that export (e.g. export file) that you wish to check the status of. You may continue to issue this call over a reasonable polling interval until the file becomes ready for download.  Once the status of the file becomes &quot;available&quot;, a download URL for the file will also be returned from the API.  This URL is secure and time-sensitive, expiring less than 30 seconds from when it is issued. It is the expectation that software using this API will immediately download the file once given the URL. The download URL can always be re-generated if it expires by re-calling this method – a new URL will be issued.</p>

<h3>Attributes</h3>
<table>
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>export_files:download_url</strong></td>
<td><em>string</em></td>
<td>This is a secure S3 URL that can be requested for downloading the generated file.</td>
<td><code>&quot;https://webadmit-production.s3.amazonaws.com/export_files/reports/000/074/780/d19d6c0a34b7062c4496530f3d5dbfb_original.txt?AWSAccessKeyId=AKIAIT7746URBGHSHEA&amp;Expires=1425359248&amp;Signature=y2jwr78kbVt44xz%2BfaEnp5dXKU%3D&amp;response-content-disposition=attachment%3B%20filename%3DTest-API-Export.csv&amp;response-content-type=text%2Fcsv%3Bcharset%3Dutf-8&quot;</code></td>
</tr>
<tr>
<td><strong>export_files:export_id</strong></td>
<td><em>integer</em></td>
<td>Unique identifier of the associated export.</td>
<td><code>86446</code></td>
</tr>
<tr>
<td><strong>export_files:href</strong></td>
<td><em>string</em></td>
<td>Hypertext reference to this resource.<br/> <strong>pattern:</strong> <code>/api/v1/exports/\d+/export_files/\d+</code></td>
<td><code>&quot;/api/v1/exports/86466/export_files/74780&quot;</code></td>
</tr>
<tr>
<td><strong>export_files:id</strong></td>
<td><em>integer</em></td>
<td>Unique identifier of this export file.</td>
<td><code>74780</code></td>
</tr>
<tr>
<td><strong>export_files:status</strong></td>
<td><em>string</em></td>
<td>Current status of this export file.<br/> <strong>one of:</strong><code>&quot;Initializing&quot;</code> or <code>&quot;Queued&quot;</code> or <code>&quot;In Progress&quot;</code> or <code>&quot;Available&quot;</code> or <code>&quot;Success With Errors&quot;</code> or <code>&quot;Empty List&quot;</code> or <code>&quot;Failed&quot;</code></td>
<td><code>&quot;Available&quot;</code></td>
</tr>
</tbody>
</table>
<h3><a name="link-GET-export_files_check-/api/v1/exports/:export_id/export_files/:export_file_id">Export/Report Files (check status) Show</a></h3>
<p>The response is the status of the running instance of the export the user is checking on, including the id of that export_file (the running instance), the export id (the export template), the status of the execution, and the actual (time-sensitive) URL to download the file if it is ready.</p>
<pre><code>GET /api/v1/exports/:export_id/export_files/:export_file_id
</code></pre>
<h4>Curl Example</h4>
<pre lang="bash"><code>$ curl -n https://api.webadmit.org/api/v1/exports/:export_id/export_files/:export_file_id \
  -H &quot;x-api-key: 0123456789abcdef0123456789abcdef&quot;
</code></pre>
<h4>Response Example</h4>
<pre><code>HTTP/1.1 200 OK
</code></pre>
<pre lang="json"><code>{
  &quot;export_files&quot;: {
    &quot;id&quot;: 74780,
    &quot;href&quot;: &quot;/api/v1/exports/86466/export_files/74780&quot;,
    &quot;export_id&quot;: 86446,
    &quot;status&quot;: &quot;Available&quot;,
    &quot;download_url&quot;: &quot;https://webadmit-production.s3.amazonaws.com/export_files/reports/000/074/780/d19d6c0a34b7062c4496530f3d5dbfb_original.txt?AWSAccessKeyId=AKIAIT7746URBGHSHEA&amp;Expires=1425359248&amp;Signature=y2jwr78kbVt44xz%2BfaEnp5dXKU%3D&amp;response-content-disposition=attachment%3B%20filename%3DTest-API-Export.csv&amp;response-content-type=text%2Fcsv%3Bcharset%3Dutf-8&quot;
  }
}
</code></pre>
<h3>Instructions to open the CSV file</h3>
<p><img src="./img/utf-8-ref.png" alt="Reference screenshot for UTF-8 CSV import in Excel" /></p>
<ul>
<li>Open a blank Excel workbook.</li>
<li>Go to the Data tab.</li>
<li>In the Get &amp; Transform Data group, click From Text/CSV.</li>
<li>Navigate to your UTF-8 CSV file, select it, and click Import.</li>
<li>In the preview dialog, find the File Origin dropdown and select 65001: Unicode (UTF-8).</li>
<li>Verify that the delimiter and data preview look correct.</li>
<li>Click Close &amp; Load to import the data into your worksheet.</li>
</ul>
<h3>Multi Row In Progress Report</h3>
<p>The Multi Row In Progress Report is available in both CSV and XLS. When you retrieve the file using the instructions above, you will receive the file in CSV. To get the file in XLS, adjust your call.</p>
<pre lang="json"><code>GET /api/v1/exports/:export_id/export_files/:export_file_id?file_format=xls
</code></pre>
<h4>Curl Example</h4>
<pre lang="json"><code>$ curl -n https://api.webadmit.org/api/v1/exports/:export_id/export_files/:export_file_id?file_format=xls \
-H &quot;x-api-key: 0123456789abcdef0123456789abcdef&quot;
</code></pre>
<h4>Response Example</h4>
<pre lang="json"><code>HTTP/1.1 200 OK
</code></pre>
<pre lang="json"><code>}
  {
  &quot;export_files&quot;: {
    &quot;id&quot;: 74780,
    &quot;href&quot;: &quot;/api/v1/exports/86466/export_files/74780&quot;,
    &quot;export_id&quot;: 86446,
    &quot;status&quot;: &quot;Available&quot;,
    &quot;download_url&quot;: &quot;https://webadmit-production.s3.amazonaws.com/l3sc30gaap9dsis3cfg71k3jb8mx?response-content-disposition=attachment%3B%20filename%3D%22In-Progress-Applicants.xls?%22&amp;Expires=1425359248&amp;response-content-type=application%2Fxls&amp;X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=AKIAW6YGEJKFYEJIXVGH%2F20261105%2Fus-east-1%2Fs3%2Faws4_request&amp;X-Amz-Date=20261105T153756Z&amp;X-Amz-Expires=30&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=ca7ed1b76f2913e49f106e7ca60fe20417f14ef3de36a4ff7c5d5c16c22f89fc&quot;
  }
}
</code></pre>
<p>If you attempt to retrieve other reports that are not available in XLS using the additional command ‘?file_format=xls,' the system will return an error message letting you know that format is not available.</p>
<h4>Invalid Format Response Example</h4>
<pre lang="json"><code>{
  &quot;message&quot;: &quot;'file_format' parameter is only supported for Multi Row In Progress Reports. Please review the documentation and try again.&quot;
}
</code></pre>
<h3>Not Found</h3>
<h4>Specific error messages</h4>
<p>When the user_identity is not found</p>
<pre lang="json"><code>{
  &quot;message&quot;: &quot;User identity '999' not found.&quot;
}
</code></pre>
<p>When the program is not found</p>
<pre lang="json"><code>{
  &quot;message&quot;: &quot;Program '99999999999' not found.&quot;
}
</code></pre>
<p>When the applicant is not found</p>
<pre lang="json"><code>{
  &quot;message&quot;: &quot;Applicant '99999999999' not found.&quot;
}
</code></pre>
<p>When the custom field is not found</p>
<pre lang="json"><code>{
  &quot;message&quot;: &quot;CustomeField '99999999999' not found.&quot;
}
</code></pre>
<p>While these error messages are most often associated with resources that don't exist when making a <code>GET</code> request, please note that the same messages are also the response during <code>POST</code>, <code>PUT</code>, and <code>PATCH</code> requests if any resources specified by parameters cannot be found.</p>
<h4>Generic error message (legacy error)</h4>
<pre><code>HTTP/1.1 404 Not Found
</code></pre>
<pre lang="json"><code>{
  &quot;message&quot;: &quot;Not Found&quot;
}
</code></pre>
<p>Liaison is currently phasing out this error message in favor of more descriptive messages.  If you encounter this message, please contact your Liaison representative with a detail description of the API request you made and one of our engineers will update the API.</p>
<h3>Unauthorized</h3>
<h4>Response Example</h4>
<pre><code>HTTP/1.1 401 Unauthorized
</code></pre>
<p>(Empty response body.)</p>

