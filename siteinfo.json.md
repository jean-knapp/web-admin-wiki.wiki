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

  * **password**<br/>
The database password.

  * **database**<br/>
The database name.

  * **port** _(optional)_<br/>
The database port.


* **layout** _(optional)_<br/>
Contains the layout file names. These are the layout files used globally. These are overwritten by parameters set in a [[page.json]]. If the parameter isn't set, it will use the default layout-main files.

  * **css** _(optional)_<br/>
The name of the [[CSS Layout File]], with no extension, under /layout. If the parameter isn't set, it will use layout-main-css.

  * **body** _(optional)_<br/>
The name of the [[Body Layout File]], with no extension, under /layout. If the parameter isn't set, it will use layout-main-body.

  * **js** _(optional)_<br/>
The name of the [[JS Layout File]], with no extension, under /layout. If the parameter isn't set, it will use layout-main-js.

* **styles** _(optional)_<br/>
Lists css files to be loaded on all pages.

* **scripts** _(optional)_<br/>
Lists js files to be loaded on all pages.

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
	},
	"layout": {
		"css": "layout-header-only-css",
		"body": "layout-header-only-body",
		"js": "layout-header-only-js"
	},
	"styles": {
		"style1.css",
		"style2.css",
		"style3.css"
	},
	"scripts": {
		"script1.js",
		"script2.js",
		"script3.js"
	}

}
```