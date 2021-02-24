# Project and Similar
## Project

<table>
<tbody>
<tr>
<th>fieldname</th>
<th>datatype</th>
<th>description</th>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>title of the project</td>
</tr>
<tr>
<td>description</td>
<td>string</td>
<td>long text description of the project</td>
</tr>
<tr>
<td>flags</td>
<td>
<table>
<tbody>
<tr>
<th>fieldname</th>
<th>dataype</th>
<th>description</th>
</tr>
<tr>
<td>isNew</td>
<td>bool</td>
<td>true if project was promoted within one week of the time of viewing</td>
</tr>
<tr>
<td>isRecruiting</td>
<td>bool</td>
<td>true if the project owner or group has marked that they are allowing new members</td>
</tr>
<tr>
<td>isStarted</td>
<td>bool</td>
<td>true if work has begun on this project</td>
</tr>
<tr>
<td>isPaused</td>
<td>bool</td>
<td>true if the team has marked the project paused</td>
</tr>
<tr>
<td>isStopped</td>
<td>bool</td>
<td>true if the team has marked the project stopped</td>
</tr>
</tbody>
</table>
</td>
<td>single nested object</td>
</tr>
<tr>
<td>tags</td>
<td>[string]</td>
<td>list of tags</td>
</tr>
<tr>
<td>ownerEUID</td>
<td>string</td>
<td>EUID of the owner</td>
</tr>
<tr>
<td>ownerName</td>
<td>string</td>
<td>Full name of the owner</td>
</tr>
<tr>
<td>ownerEmail</td>
<td>string</td>
<td>UNT email of the owner</td>
</tr>
<tr>
<td>contributors</td>
<td>
<p>Array of the following object type</p>
<table>
<tbody>
<tr>
<th>fieldname</th>
<th>dataype</th>
<th>description</th>
</tr>
<tr>
<td>contributorEUID</td>
<td>string</td>
<td>euid of this contributior</td>
</tr>
<tr>
<td>contributorName</td>
<td>string</td>
<td>full name of this contributor</td>
</tr>
<tr>
<td>contributorEmail</td>
<td>string</td>
<td>unt email of this contributor (input by user who created the project)</td>
</tr>
</tbody>
</table>
</td>
<td>array of nested objects, one for each contributor. This can be empty</td>
</tr>
<tr>
<td>sponsors</td>
<td>
<p>Array of the following object type</p>
<table>
<tbody>
<tr>
<th>fieldname</th>
<th>dataype</th>
<th>description</th>
</tr>
<tr>
<td>sponsorEUID</td>
<td>string</td>
<td>euid of this sponsor</td>
</tr>
<tr>
<td>sponsorName</td>
<td>string</td>
<td>full name of this sponsor</td>
</tr>
<tr>
<td>sponsorEmail</td>
<td>string</td>
<td>unt email of this sponsor (input by user who added this sponsor)</td>
</tr>
</tbody>
</table>
</td>
<td>array of nested objects, one for each sponsor. This can be empty</td>
</tr>
<tr>
<td>dateProposed</td>
<td>date</td>
<td>timestamp of the date the proposal which was promoted into this project was submitted</td>
</tr>
<tr>
<td>datePromoted</td>
<td>date</td>
<td>timestamp of when this project was created from it's previous proposal self</td>
</tr>
<tr>
<td>datePaused</td>
<td>date</td>
<td>timestamp of when this project was marked paused (null if never pasued)</td>
</tr>
<tr>
<td>dateStopped</td>
<td>date</td>
<td>timestamp of when this project was marked stopped (null if never stopped)</td>
</tr>
<tr>
<td>dateRestarted</td>
<td>date</td>
<td>timestamp of when this project was marked started after having been previously paused(null if never pasued and then unpaused)</td>
</tr>
</tbody>
</table>

## Proposal
## Archive