This file contains the data for the a page with the same name in the same directory.

## Parameters

* **layout** _(optional)_<br/>
Contains the layout file names. These are the layout files used in the page. These overwrite by parameters set in the [[siteinfo.json]]. If the parameter isn't set, it will use the default files.

  * **css** _(optional)_<br/>
The name of the [[CSS Layout File]], with no extension, under /layout.

  * **body** _(optional)_<br/>
The name of the [[Body Layout File]], with no extension, under /layout.

  * **js** _(optional)_<br/>
The name of the [[JS Layout File]], with no extension, under /layout.


* **styles** _(optional)_<br/>
Lists css files to be loaded on this page.

* **scripts** _(optional)_<br/>
Lists js files to be loaded on this page.

## Example file
```
{
	"layout": {
		"css": "layout-header-only-css",
		"body": "layout-header-only-body",
		"js": "layout-header-only-js"
	},
	"styles": [
		"style1.css",
		"style2.css",
		"style3.css"
	],
	"scripts": [
		"script1.js",
		"script2.js",
		"script3.js"
	]
}
```