This file contains the textual data for the [[site]].

## Parameters

* **title**<br/>
The site name to be displayed on the top bar, favorite links, etc.

* **url**<br/>
The root url of the site. For servers with multiple sites, add the folder name as the first argument. The **url** should have a trailing slash.

* **engine_relative_dir** _(optional)_<br/>
The directory of the engine folder, relative to the **url**. For single sites, the string should be empty. For multiple sites, it should be relative to the site folder ("../").

* **sql**<br/>
Contains the data to connect to a mysql database.

  * **hostname**<br/>
The url of the database.

  * **username**<br/>
The database username.

  * **username**<br/>
The database password.

  * **database**<br/>
The database name.

  * **port** _(optional)_<br/>
The database port.

## Example file
```
{
	"title": "My website template",
	"url": "http://localhost/web-admin-6/",
	"engine_relative_dir": "",
	"sql": {
		"hostname": "localhost",
		"username": "root",
		"password": "",
		"database": "web-admin-6"
	}
}
```