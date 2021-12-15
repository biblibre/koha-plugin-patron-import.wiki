# Welcome to the Patron-import Koha plugin wiki!

Patron-import is a plugin for [Koha](https://koha-community.org/) allowing configurable, customizable and automated patrons import.

## Current versions
- 18.05-1.1 => Koha 18.05.xx, 18.11.xx and 19.05.xx
- 19.11-1.4 => Koha 19.11.xx
- 20.05-1.5 => Koha 20.05.xx
- 20.11-1.5 => Koha >= 20.11.xx

## Downloading
From the [release page](https://github.com/biblibre/koha-plugin-patron-import/releases), download the relevant *.kpz file

## Setup

Once the plugin is installed, you can access the plugin's configuration in the Koha's plugins home page.
- find the **Patron import** plugin in the table
- click on *Action -> configure*

Here you can add one or more **imports** and see existing ones.
Click on *New import* and fill the form as you need
- The *Import name* can be what you want
- There is 2 options in *Flow type* but only *CSV file* is currently usable
- All other form element are described

## Configuration
- [Create new import](https://github.com/biblibre/koha-plugin-patron-import/wiki/Create-new-import)
- [Define mapping](https://github.com/biblibre/koha-plugin-patron-import/wiki/Define-mapping)
    - [Field mappings](https://github.com/biblibre/koha-plugin-patron-import/wiki/Field-mappings)
    - [Value mappings](https://github.com/biblibre/koha-plugin-patron-import/wiki/Value-mappings)
    - [Transformation plugins](https://github.com/biblibre/koha-plugin-patron-import/wiki/Transformation-plugins)
    - Matching points
- Protected and erasables fields
- Default values
- Exclusions
- Deletions
- Debarments