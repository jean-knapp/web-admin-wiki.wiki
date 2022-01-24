This file contains the name of the folder of the [[site]] to be accessed when no arguments are specified. It should be the main site.

If the first argument of the url corresponds to a site folder, this argument will not be added to <a href='../$GLOBALS["args"]'>$GLOBALS["args"]</a> and replace the **site** parameter.

## Parameters

* **site**<br/>
The site folder name, without the leading underscore (_).

## Example file
```
{
	"site": "sitetemplate"
}
```