# Field mappings

Field mapping consists of moving the content of incoming data field into the koha patron field.
Basically, it means that we will tells Patron-import: *put the content of the incoming field "Name" into the Koha patron field "surname"*.

### Accessing mappings page
Once you [created your import](https://github.com/biblibre/koha-plugin-patron-import/wiki/Create-new-import), you can see it in the plugin configuration home page. In here, click on "mappings" link.

### Add new field mapping
To add a field mapping, enter a field name in the left side od the table (column Source field), that should correspond to an existing field in your source data, and select the koha field to map with. Click on add button.

![Field mapping](img/field-mapping.jpg)
	
### Implicit mappings

If your source field's name match a koha field name, you do not have to explicitly create the mapping. The plugin will implicitly made it.
I.e surname => surname is not necessary except if you have to apply [value mappings](https://github.com/biblibre/koha-plugin-patron-import/wiki/Value-mappings) or [transformation plugins](https://github.com/biblibre/koha-plugin-patron-import/wiki/Transformation-plugins).