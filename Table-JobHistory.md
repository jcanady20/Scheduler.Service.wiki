<table>
<thead>
<tr>
<th>Column Name</th>
<th>Data Type</th>
<th>Nullable</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>Id</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>JobId</td>
  <td>uniqueidentifier (16)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>StepId</td>
  <td>int (4)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>StepName</td>
  <td>varchar (128)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>Message</td>
  <td>varchar (1024)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>RunStatus</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>RunDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>RunDuration</td>
  <td>time (5)</td>
  <td>Yes</td>
  <td></td>
</tr>
</tbody>
</table>