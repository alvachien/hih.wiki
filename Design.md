# Design Overview
In a nutshell, HIH a C/S application.
In the client side, HIH built on the Angular JS framework, with more than 30 views;
In the sever side, HIH built with the pure PHP with MySQL supporting, no framework is using.

HIH follows the principle that "As Simple As Possible", then HIH splits the Client and Server side like RESTful though there are lots of difference actually. 


***

# Key Design
## Communication between Client and Server
As learned from RESTful framework, HIH also try best to keep the Client side and Server side independent. 
The communication between Client and Server is via a simple file: hihsrv.php.
The communication format is JSON, it's the only format.
There is a mandatory field must be provided: objecttype.

The client part code looks like (in JavaScript):

`$http.post('script/hihsrv.php',`

`{ objecttype: 'GETFINANCEDOCUMENTITEMLIST_BYDOC', docid: docid})`

`.then(function() { ... } )`

The server part will distinguish the operations by the objecttype accordingly.

## Session
The PHP session was enabled in HIH.
The session holds the current logon user information. Anonymous access (the access without necessary information in PHP session) will be rejected by server side by thrown errors.

## Lock mechanism
The Lock mechanism is using the MySQL the row locking. And it is the Optimistic Locking actually.

## Authorizations
Currently all registered users own the same authorities.
The detail design on authorization profile is a To-Do.

## Performance
As HIH designed for home-wide usage, the performance will not be a bottleneck.
Anyhow, the max connection number has been set to 10. It shall be enough for more than 100 live users. The Buffer mechanism also introduced in Client part for performance point of view.

## Buffer in Client side
To increase the performance, there is a buffer mechanism introduced in the Client side. That means, the Client will not trigger a DB selection each time.

### Where is storage of the buffer?
To keep as simple as possible, the buffer is stored in the root Scope. 
### When will trigger a backend data loading (or DB selection) then?
There are two scenarios will trigger a real backend data exchange:
- Edit an object will force a reloading of the data to avoid the dirty data; This scenario was performed automatically.
- Refresh on List View will trigger a backend data exchange manually.

## Redirection in Client side
It is impossible to go to a specified URL directly. There will be redirection in client side which leads to the login page. 

## Model concept in Client side (via JavaScript)
### Base Model
The base model defines the core properties which will inherited by other models.
In HIH, the core properties defined as following:
`hih.Model = function() {`

`   this.CreatedAt = new Date();`

`   this.CreatedBy = {};`

`};`

Besides the properties, there are also several methods defined also on base model's prototype:

`hih.Model.prototype.setContent = function(objJSON) {`

`// Method: Translate the fields from server side to client side (properties inside current instance). `

`// Parameter: objJSON is JSON formatted object.`

`// Return: None.`

`};`

`hih.Model.prototype.Verify = function ($translate) {`

`// Method: Verify the content in Client part; `

`// Parameter: $translate is an optional parameter which only used for translation purpose;`

`// Return: Returns an array of error strings;`

`};`

`hih.Model.prototype.ToJSONObject = function() {`

`// Method: Translate the current object to a simplified JSON object by removing the runtime information`

`// Parameter: None.`

`// Return: An object;`

`};`

`hih.Model.prototype.ToJSON = function() {`

`// Method: Translate the current object to JSON based string, for the communication purpose.`

`// Parameters: None.`

`// Return: A JSON-formatted string.`

`    var forJSON = this.ToJSONObject();`

`    if (forJSON) {`

`        return JSON && JSON.stringify(forJSON) || $.toJSON(forJSON);`

`    }`

`    return JSON && JSON.stringify(this) || $.toJSON(this);`

`};`

### CRUD support

### Message handling

### Edit list
## Others?

***

# Decision List in Scope/Design/Development phrase
- 2015.7.1, Switch from native BootStrap CSS to component UI Bootstrap;
- 2015.7.2, Switch from Baidu CDN to Bootcss CDN, because of the number of the components included;
- 2015.7.15, Switch from Modal dialog to Sweet Alert. The dialog in HIH only for Message/Warn/Error; 
- 2015.7.22, Switch from Smart-Table to UI-Grid, because of the amazing column footer feature;
- 2015.7.29, Switch for ng-i18next to Angular Translate because UI-Grid integer it;
- 2015.8.2, It's **DECIDED** that the switch from ngJstree to UI-Grid tree mode suspended;
- 2015.8.4. It's **DECIDED** that all non-operatable (search, edit) using the native table not the UI-grid. First batch: User Detail, User List, Document Type List, Transaction Type List, Currency List, Account Category List;
- 2015.8.22, It's **DECIDED** that using promise concept($q) for asynchronously data loading;
- 2015.9.3， It's **DECIDED** that displaying all error messages during the input validation;
- 2015.9.15, It's **DECIDED** that exchange rate stands for the rate between the currency in use and the local currency; and the value is:
	- Formula for Rate: **1 Foreign Currency in use = 1 Local Currency * Rate**;
	- Formula for calculating local currency: **Local Currency = Foreign Currency / Rate**;
- 2015.9.17, It's **DECIDED** that using auglar-selectize instead of ui-select, because its requires .selected on the attribute which causes it is not easy to use ng-model directly on other controls;
- 2015.10.20, It's **DECIDED** that the stored procedure in DB layer only conver simple CREATE/UPDATE/DELETE operation no others. The reason we need stored procedure is  that
	- We need LAST_INSERT_ID() in Creation case; [?] <= However, via mysqli->insert_id can anyway get the new insert ID out!
	- We need transaction in any case; [?] <= It can also achieve in PHP layer!
- 2015.11.3, It's **DECIDED** that the HIH using 'yyyy.MM.dd' as the default UI format for date for now. The customizing the date formatting waiting for next version. The ISO format 'yyyy-MM-dd' for database storage is no change.
- 2015.11.4, Switch from UI-Grid to Smart-Table, because the unstable of UI-Grid as well as the performance. Customer plugin (directrive) created for Smart-Table to simulate the column footer.
- 2015.12.7, It's **DECIDED** that using Asset Flag in Account Category to distinguish between the accounts. The allowed the value of Asset Flag as following:
	- 1: For Asset;
	- 0: For Liability;
	- 2: For Outgoing Downpayment;
	- 3: For Incoming Downpayment;  
- To be continued.
