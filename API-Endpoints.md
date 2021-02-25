* # Get project and project-related database data

<table>

<tr>
<th>Endpoint</th>
<th>Status</th>
<th>Description</th>
<th>Request</th>
<th>Response</th>
</tr>

<tr>
<td>/projects</td>
<td><b>Not Started</b></td>
<td>Get all the promoted projects that aren't archived</td>
<td>Maybe a filter query?</td>
<td>An array of <code>Project</code> objects</td>
</tr>

<tr>
<td>/proposals</td>
<td><b>Not Started</b></td>
<td>Get all project proposals</td>
<td>Maybe a filter query?</td>
<td>An array of <code>Proposal</code> objects</td>
</tr>

<tr>
<td>/archive</td>
<td><b>Not Started</b></td>
<td>Get all the archived projects</td>
<td>Maybe a filter query?</td>
<td>An array of <code>Archive</code> objects</td>
</tr>

<tr>
<td>/allitems</td>
<td><b>Not Started</b></td>
<td>Get all projects, proposals, and archived projects</td>
<td>Maybe a filter query?</td>
<td>A JSON object as follows:
<pre>
{
    "projects": [Project],
    "proposals": [Proposal],
    "archived": [Archive]
}
</pre>
</td>
</tr>

<tr>
<td>/</td>
<td><b>Finished</b></td>
<td>Landing Page</td>
<td></td>
<td></td>
</tr>


<tr>
<td>/login</td>
<td></td>
<td>Login Page</td>
<td></td>
<td></td>
</tr>

<tr>
<td>/project-view</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>/create</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>/edit</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>