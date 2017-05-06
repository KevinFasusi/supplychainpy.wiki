The database aims for 3rd form normalisation and not the star schema. The project places more value in data integrity and small storage requirements than in the possible speed increase offered by a star schema. Since the resulting database will likely reside on the analyst's workstation, storage constraints are an important consideration.

[[images/schema.png]]


The suite uses an SQLite database for the backend by default. There are plans to allow the user to change their preferred database. However, SQLite is robust and durable. Also, the file generated can be easily relocated or sent via email.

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
        <td>Components of forecast calculation.</td>
   </tr>
   	<tr>
        <td>forecast_statistics</td>
        <td>
        	<ul style="list-style: none;">
        		<li>id INTEGER (auto increment)</li>
        		<li>analysis_id FOREIGN KEY INTEGER</li>
        		<li>forecast_type_id FOREIGN KEY INTEGER</li>
        		<li>slope FLOAT</li>
        		<li>p_vaule FLOAT</li>
        		<li>test_statitics FLOAT</li>
        		<li>slope_standard_error FLOAT</li>
        		<li>intercept FLOAT</li>
        		<li>standard_residuals FLOAT</li>
        		<li>trending BOOLEAN</li>
        		<li>mape FLOAT</li>
        		<li>optimal_alpha FLOAT</li>
        		<li>optimal_gamma FLOAT</li>
        	</ul>
        </td>
        <td>Statical components used to generate the forecast.</td>
   </tr>
   	<tr>
        <td>forecast_type</td>
        <td>
        	<ul style="list-style: none;"> 
        		<li>id INTEGER (auto increment)</li>
        		<li>type VARCHAR (10)</li>
        	</ul>
        	</td>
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


# Tables

This section describes the fields and relationships for each table and their use in the reporting UI. The SQLite command line or the [SQLite client](http://sqlitebrowser.org/) can be used to explore the `reporting.db` created by running the analysis process. To use the command line with the database created from running the report download [sqlite](https://www.sqlite.org/download.html), and run the following command:

`$ sqlite3 reporting.db`

`sqlite> .tables` 


## Currency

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
 </table>

The `currency` table contains currency codes for various denominations. The field `symbol` stores the HTML code for the currency symbol. The other fields are self-explanatory. Executing the following SQL code will retrieve all the DISTINCT codes stored in this table:

```sql
SELECT
	id,
	currency_code,
	country,
	symbol,
FROM currency;
```
The currency table has a simple relationship with the `inventory_analysis` table. The `currency.id` is a `FOREIGN KEY` in the `inventory_analsis` table.

The `currency.id` refers to the currency used in the analysis. Retrieving the distinct currency codes for a particular transaction (the very first report as indicated by the value 1 in the `WHERE` clause) from the `inventory_analysis` table would require:

```sql
SELECT DISTINCT cur.currency_code
FROM inventory_analysis AS ia
INNER JOIN currency AS cur ON (ia.currency_id == cur.id)
INNER JOIN transaction_log AS tlg ON (ia.transaction_log_id == tlg.id)
WHERE (tlg.id == 1);
```

The SKU, Dashboard and Raw Data views all use the currency table, for example:

```python
@dashboard_blueprint.route('/sku_detail', methods=['GET'])
@dashboard_blueprint.route('/sku_detail/<string:sku_id>', methods=['GET'])
def sku(sku_id: str = None):
	# removed code
	cur = db.session.query(Currency).all()
return flask.render_template('dashboard/sku.html', currency=cur)
``` 

The currency code itself is retrieved in the jinja2 template, for exapmple page `supplychainpy/supplychainpy/reporting/blueprints/dashboard/templates/dashboard/sku.html`:

```html
{% for sku in inventory %}
                <tr>
                    <th>Economic Order (qty):</th>
                    <td>{{sku.economic_order_quantity}}</td>
                </tr>
                {% for cur in currency if (cur.id == sku.currency_id) %}
                {% autoescape false %}
                {% set sym = cur.symbol %}
                <tr>
                    <th>Retail Price</th>
                    <td>{{sym}}{{"{:,.2f}".format(sku.retail_price)}}</td>
                </tr>
                <tr>
                ...
```

The reuslt can be seen in the UI:


[[images/currency.png]]
