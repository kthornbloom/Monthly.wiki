#All Options:

### General
<table class="rwd-table" width="100%">
	<tbody><tr>
		<td><b>Name</b></td>
		<td><b>Description</b></td>
		<td><b>Options</b></td>
		<td><b>Default</b></td>
	</tr>
	<tr>
		<td>weekStart</td>
		<td>What day should weeks start on?</td>
		<td>'Sun' or 'Mon'</td>
		<td>'Sun'</td>
	</tr>
	<tr>
		<td>mode</td>
		<td>Events mode or normal?</td>
		<td>'event' or 'picker'</td>
		<td>'event'</td>
	</tr>
        <tr>
		<td>stylePast</td>
		<td>Add style to days in the past</td>
		<td>true or false</td>
		<td>false</td>
	</tr>
        <tr>
		<td>maxWidth</td>
		<td>Sets a maximum width on the calendar</td>
		<td>EX: '300px' or false</td>
		<td>false</td>
	</tr>
</tbody>
</table>

### Event Options
<table width="100%">
<tbody>
<tr>
		<td><b>Name</b></td>
		<td><b>Description</b></td>
		<td><b>Options</b></td>
		<td><b>Default</b></td>
	</tr>
        <tr>
		<td>dataType</td>
		<td>Type of data file</td>
		<td>'xml' or 'json'</td>
		<td>'xml'</td>
	</tr>
	<tr>
		<td>xmlUrl</td>
		<td>Path to events XML file</td>
		<td>'path/to/events.xml'</td>
		<td>''</td>
	</tr>
        <tr>
		<td>jsonUrl</td>
		<td>Path to events JSON file</td>
		<td>'path/to/events.json'</td>
		<td>''</td>
	</tr>
	<tr>
		<td>target</td>
		<td>Element that will have its value set to selected date</td>
		<td>'#example'</td>
		<td>''</td>
	</tr>
	<tr>
		<td>eventList</td>
		<td>Show list of events after clicking a day.</td>
		<td>true or false</td>
		<td>true</td>
	</tr>
</tbody>
</table>

### Date Picker
<table width="100%">
<tbody>
<tr>
		<td><b>Name</b></td>
		<td><b>Description</b></td>
		<td><b>Options</b></td>
		<td><b>Default</b></td>
	</tr>
	<tr>
		<td>startHidden</td>
		<td>Hides calender until trigger is clicked.</td>
		<td>true or false</td>
		<td>false</td>
	</tr>
	<tr>
		<td>showTrigger</td>
		<td>Element that when clicked, shows calendar</td>
		<td>'#example'</td>
		<td>''</td>
	</tr>
	<tr>
		<td>disablePast</td>
		<td>Prevent clicking on past days (Date Picker mode only)</td>
		<td>true or false</td>
		<td>false</td>
	</tr>
</tbody></table>