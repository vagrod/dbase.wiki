It is recommended to configure the utility through cli commands.
The logic here is as follows: there are a number of description of "servers" in the config file, and for each server must be specified its type (MSSQL or PostgreSQL), connection options and backup settings (if necessary).

Then, when you execute the `-run` command, you specify the server configuration name, the name of the database on that server, and the path to the files (or one file) of update scripts. And these scripts will be executed on that database.

## Adding a new configuration

Execute
`dbase -add-server config-name`

You will be asked to choose server type

Next, answer all the wizard questions -- and save this confiuration.
It will be saved into the `config.yaml` file located in the same directory as `dbase` executable.

Note that for `mssql`, `DATA / LOG` folder and `backup folder` paths are relative to the database server machine, not the machine `dbase` is running on. Thou they can be same of course.

## Changing configuration

`dbase -edit-server config-name`

Will start the wizard, similar to the previous one.

## Removing configuration

`dbase -remove-server config-name`

## Configuration file format

``` yaml
servers:   
  - configurationName: testMSSQL
    dnsName: some.site.com
    type: mssql
    databaseUser: user
    password: 123
    strictVersioning: true
    backupFolder: C:\Public\Temp
    options:
      dataPath: C:\SQLData
      noPreprocessing: true
    aliases:
      var1: somevalue
    
  - configurationName: testPostgreSQL
    dnsName: localhost
    port: 5432
    type: postgresql
    databaseUser: postgres
    password:
    backupFolder: /home/user/backups
```

The `options` section contains properties custom to the specific processor. For example, `options.dataPath` exists only for *MSSQL*.

If `backupFolder` is not set, database won't be backed up before execution of scripts and restored in a case of error.

`noPreprocessing` works the same for *MSSQL* and *PostgreSQL*. If `options.noPreprocessing` is not set, or is set to `false`, every script will be split into the N smaller scripts by the "GO" ("COMMIT") keywords. These pieces after that will be wrapped into a new transaction and wil be executed inside it. If `noPreprocessing` is `true`, the script will be executed as-is.

`strictVersioning` flag tells if [restricted versioning](https://github.com/vagrod/dbase/wiki) will be applied for this server.