# Define mapping

Defining mapping is the basis of importing patrons from external sources.
When you [created your import](https://github.com/biblibre/koha-plugin-patron-import/wiki/Create-new-import), you chose a *flow type* which is the source type of your data.
Whatever the source type you are importing from, Patron-import will tranform the source data to tabular data. These tabular data are called here **incoming** data. Mappings apply to incoming data in order to create à Koha patron.

This data transformation has different optional steps:
- [Field mappings](https://github.com/biblibre/koha-plugin-patron-import/wiki/Field-mappings)
- [Value mappings](https://github.com/biblibre/koha-plugin-patron-import/wiki/Value-mappings)
- [Transformation plugins](https://github.com/biblibre/koha-plugin-patron-import/wiki/Transformation-plugins)
- Matching points

> Currently, Patron-import only handle CSV source type