Welcome to the Scheduler.Service wiki!

Database Schema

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
  <td>Unique identifier for the schedule</td>
</tr>
<tr>
  <td>JobId</td>
  <td>uniqueidentifier (16)</td>
  <td>No</td>
  <td>The unique identifier for the associated Job</td>
</tr>
<tr>
  <td>Name</td>
  <td>varchar (60)</td>
  <td>No</td>
  <td>Name of the Schedule</td>
</tr>
<tr>
  <td>Enabled</td>
  <td>bit (1)</td>
  <td>No</td>
  <td>Status of the job schedule. <br /> 0 = Not enabled. <br /> 1 = Enabled.</td>
</tr>
<tr>
  <td>Type</td>
  <td>int (4)</td>
  <td>No</td>
  <td>
      How frequently a job runs for this schedule.
      <br />
      1 = One time only <br />
      4 = Daily <br />
      8 = weekly <br />
      16 = Monthly <br />
      32 = Monthly, relative to Interval <br />
      64 = Runs when the Scheduler Starts <br />
  </td>
</tr>
<tr style="vertical-align: top;">
  <td>Interval</td>
  <td>int (4)</td>
  <td>No</td>
  <td>
  Days that the job is executed. Depends on the value of Type. the default value is 0, which indicates that the interval is unused.
<table>
<thead>
<tr>
<th>Value of Type</th>
<th>Effect on Interval</th>
</tr>
</thead>
<tbody>
<tr>
<td>1(once)</td>
<td>Interval is unused (0)</td>
</tr>
<tr>
<td>4(daily</td>
<td>Every Interval days</td>
</tr>
<tr>
<td>8(weekly)</td>
<td>
Interval is one or more of the following:<br />
1 = Sunday <br />
2 = Monday<br />
4 = Tuesday<br />
8 = Wednesday<br />
16 = Thursday<br />
32 = Friday<br />
64 = Saturday
</td>
</tr>
<tr>
<td>16(monthly)</td>
<td>On the Interval day of the Month</td>
</tr>
<tr>
<td>32(monthly, relative)</td>
<td>
Interval is one of the following<br />
0 = Unused<br />
1 = Sunday<br />
2 = Monday<br />
4 = Tuesday<br />
8 = Wednesday<br />
16 = Thursday<br />
32 = Friday<br />
64 = Saturday<br />
127 = Day<br />
62 = Weekday<br />
65 = Weekend day<br />
</td>
</tr>
<tr>
<td>64 (starts when the service starts</td>
<td>Interval is unused (0)</td>
</tr>
</tbody>
</table>
  </td>
</tr>
<tr>
  <td>SubdayType</td>
  <td>int (4)</td>
  <td>No</td>
  <td>
  Units for the subdayInterval. Can be one of the following values.
  <table>
  <thead>
  <tr>
    <th>Value</th>
    <th>Description</th>
  </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>At the specified time</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Minutes</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Hours</td>
    </tr>
  </tbody>
  </table>
  </td>
</tr>
<tr>
  <td>SubdayInterval</td>
  <td>int (4)</td>
  <td>No</td>
  <td></td>
</tr>
<tr>
  <td>RelativeInterval</td>
  <td>int (4)</td>
  <td>No</td>
  <td>
     When Interval occurs in each month, if Interval is 32 (monthly relative). Can be one of the following values:
     0 = Unused <br />
     1 = First <br />
     2 = Second <br />
     4 = Third <br />
     8 = Fourth <br />
     16 = Last <br />
  </td>
</tr>
<tr>
  <td>RecurrenceFactor</td>
  <td>int (4)</td>
  <td>No</td>
  <td>Number of weeks or months between the scheduled execution of a job. RecurrenceFactor is used only if Type is 8, 16, 32. If this column contains 0 RecurrenceFactor is unused.</td>
</tr>
<tr>
  <td>StartDate</td>
  <td>datetime (8)</td>
  <td>No</td>
  <td>The Date on which execution of the job can start</td>
</tr>
<tr>
  <td>StartTime</td>
  <td>time (5)</td>
  <td>No</td>
  <td>Time on any day between StartDate and EndDate that the job begins executing.</td>
</tr>
<tr>
  <td>EndDate</td>
  <td>date (3)</td>
  <td>No</td>
  <td>The date on which the job stops executing.</td>
</tr>
<tr>
  <td>EndTime</td>
  <td>time (5)</td>
  <td>No</td>
  <td>Time on any day between StartDate and EndDate that the job stops executing.</td>
</tr>
<tr>
  <td>LastRunDateTime</td>
  <td>datetime (8)</td>
  <td>No</td>
  <td>The last Date and Time that the job was executed</td>
</tr>
</tbody>
</table>

Scheduler

Configuration

Creating Plugins

