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
  <td>JobId</td>
  <td>uniqueidentifier (16)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>RunSource</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>Status</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>LastExecutedStep</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>LastStepExecutedDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>LastStepDuration</td>
  <td>time (5)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>QueuedDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>StartDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>CompletedDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>NextRunDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>LastRunOutCome</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>LastOutComeMessage</td>
  <td>varchar (1024)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>LastRunDateTime</td>
  <td>datetime (8)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>LastRunDuration</td>
  <td>time (5)</td>
  <td>Yes</td>
  <td></td>
</tr>
</tbody>
</table>