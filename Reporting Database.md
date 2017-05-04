[[images/schema.png]]


The reporting database that supports the reporting suite is documented below. The suite uses an SQLite database for the backend by default. There are plans to allow the user to change their preferred database. However, SQLite is robust and durable. Also, the file generated can be easily relocated or sent via email.

<table>
	<tr>
        <td><strong>Table</strong></td>
        <td><strong>Fields</strong></td>
        <td colspan="2"><strong>Description</strong></td>
   </tr>
   	<tr>
        <td>currency</td>
        <td> 
        	<ul style="list-style: none;">
        		<li>id INTEGER (auto increment)</li>
        		<li>currency_code VARCHAR (3)</li>
        		<li>country VARCHAR (255)</li>
        		<li>symbol VARCHAR (255)</li>
        	</ul>
        </td>
        <td>Currency Codes for the reports. </td>
   </tr>
   	<tr>
        <td>forecast</td>
        <td>
        	<ul style="list-style: none;">
        		<li>id INTEGER (auto increment)</li>
        		<li>forecast_quantity FOREIGN KEY INTEGER</li>
        		<li>forecast_type_id INTEGER </li>
        		<li>period INTEGER</li>
        		<li>create_date DATETIME</li>
        	</ul>
        </td>
        <td> Next periods forecast.</td>
   </tr>
   	<tr>
        <td>forecast_breakdown</td>
        <td>
        	<ul style="list-style: none;">
        		<li>id INTEGER (auto increment)</li>
        		<li>period INTEGER</li>
        		<li>analysis_id FOREIGN KEY INTEGER </li>
        		<li>forecast_type_id FOREIGN KEY INTEGER</li>
				<li>level_estimates FLOAT</li>
        		<li>trend FLOAT</li>
        		<li>one_step_forecast FLOAT</li>
        		<li>forecast_error FLOAT</li>
        	  	<li>squared_error FLOAT</li>
       	  	<li>regression FLOAT</li>
        	</ul>
        </td>
        <td>Forecast components used to calculate</td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
   	<tr>
        <td> </td>
        <td> </td>
        <td> </td>
   </tr>
</table>