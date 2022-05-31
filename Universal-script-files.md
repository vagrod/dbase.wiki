<table><tr><td>
Universal scripts are needed so that when the system moves to another data source in the future, the vast majority of the scripts won't need any edits, but can be "rolled out" as-is to the new source.

Universal scripts will not replace regular scripts, but that's not why we need them in a first place. We need them for 

- Creating tables and fields in the database
- Modifying tables and fields in the database
- Basic data manipulation: simple insert/update/delete

Views, for example, are not supported in a universal format. For views and complex queries, you need to write classic scripts. However, these three cases can represent 90...99% of project's scripts.

Yaml is divided into two sections: `storage` and `data`. Each section contains commands -- over storage and data, respectively. 

Each command has an optional `order`: the order in which it is executed. The order is continuous for both sections. So, you can specify that first you want to add a field to the table, and then fill that field with data. Or change data first, and then rename the field -- etc.
If no order is specified, it is considered `0`, but in this case, dbase will prioritize schema modifications over data.
</td></tr></table>

If you want to quickly take a look at the script generated from the `yaml`, you can run the following command:

```
dbase -print "path/to/yaml/file.yaml" mssql | postgresql | config_name
```
You can pipe this or transfer generated script to a file.

