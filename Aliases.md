Aliases (custom variables) configuration is done via the `-aliases config_name` command.

It will start alias wizard routine where you can add, edit and remove aliases for the particular server.

You can edit aliases by hand in `config.yaml`, inside the `aliases`section:

``` yaml
    aliases:
      var1: somevalue
      var2: somevalue 2
```

## How they applied

If you want to use alias inside your script file, just do it like so:
 `$(alias_name)` 


If you use [universal scripts](https://github.com/vagrod/dbase/wiki/Universal-script-files), aliases will be replaced by their values after the yaml is translated into the sql code.