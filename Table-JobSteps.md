<table>
<thead>
     <tr>
         <th colspan="4">JobSchedules</th>
     </tr>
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
  <td>uniqueidentifier (16)</td>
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
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>Enabled</td>
  <td>bit (1)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>Name</td>
  <td>varchar (128)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>Subsystem</td>
  <td>varchar (40)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>Command</td>
  <td>nvarchar (-1)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>DatabaseName</td>
  <td>varchar (128)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>UserName</td>
  <td>varchar (128)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>Password</td>
  <td>varbinary (500)</td>
  <td>Yes</td>
  <td></td>
</tr>
<tr>
  <td>IsUserDefined</td>
  <td>bit (1)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>DataSource</td>
  <td>varchar (250)</td>
  <td>Yes</td>
  <td></td>
</tr>
</tbody>
</table>