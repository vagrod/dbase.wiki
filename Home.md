[Configuring dbase](https://github.com/vagrod/dbase/wiki/Configuring-dbase)\
└── [Use of aliases](https://github.com/vagrod/dbase/wiki/Aliases)\
[Initializing database to work with dbase](https://github.com/vagrod/dbase/wiki/Initializing-database-to-work-with-dbase)\
[Running patches on a database](https://github.com/vagrod/dbase/wiki/Running-patches-on-a-database)

[Universal script files](https://github.com/vagrod/dbase/wiki/Universal-script-files)\
├── [Field declaration syntax](https://github.com/vagrod/dbase/wiki/Field-declaration)\
├── [Storage section](https://github.com/vagrod/dbase/wiki/Storage-section)\
└── [Data section](https://github.com/vagrod/dbase/wiki/Data-section)

# About
Dbase is a tool for keeping a remote server data storage (mssql, postgresql. etc.) up to date with versioned script files. Scripts can be either in a native to your server format, or in dbase universal scripts format.

`Dbase` utility is a cross-platform console application that relies on its configuration file to work. The configuration file can be edited manually or you can use `cli` commands designed to do so.

Each update script with a specific version is called a patch. You can tell the utility to run a folder of patches or one individual patch on any configured source (server and database). `MS SQL` and `PostgreSQL` are supported. The utility can be extended to work with any data source, even a file system if you want to be weird like that :)

The patch can have any extension in the filename.

The `-help` command will show brief instructions.

When `dbase` starts, it will always show its version number (except the `-print` command).

# Strict versioning

If a folder with patches is specified, the utility will take those whose version is larger than the version that was last applied to a database. Thus, the processing speed does not depend on the number of files in the folder -- because those which had been already applied, will be "cut off" before processing. 
If the version of the first patch does not pass validation with the current database version, an error will be returned. If versions of any two adjacent patches do not pass the same test, an error will be returned.
The validation is as follows (using examples):

<table>
<tr>
<td>Version 1</td>
<td>Version 2</td>
<td>Validation result</td>
</tr>
<tr>
<td>1.0</td>
<td>1.1</td>
<td>✅</td>
</tr>
<tr>
<td>1.0</td>
<td>1.2</td>
<td>🔴</td>
</tr>
<tr>
<td>1.6</td>
<td>2.0</td>
<td>✅</td>
</tr>
<tr>
<td>1.6</td>
<td>3.0</td>
<td>🔴</td>
</tr>
<tr>
<td>1.8</td>
<td>1.7</td>
<td>🔴</td>
</tr>
</table>

# Lazy versioning

The utility always takes the entire patch array for processing. If the patch version is not in the database history, it will run it. If there is, it will skip it. Patches can be of any version. Patches will be applied in the order of their versions. 
So, the more patches in the folder, the slower it will work.

# Patch file names

Patch file name must contain version information, as follows:

<table>
<tr>
<td>File name</td>
<td>Can be used</td>
</tr>
<tr>
<td>01.02.sql</td>
<td>✅</td>
</tr>
<tr>
<td>01-02.sql</td>
<td>✅</td>
</tr>
<tr>
<td>01_02.sql</td>
<td>✅</td>
</tr>
<tr>
<td>script-01.02.yaml</td>
<td>✅</td>
</tr>
<tr>
<td>script.01.02.sql</td>
<td>✅</td>
</tr>
<tr>
<td>script.01_02-script.yaml</td>
<td>✅</td>
</tr>
<tr>
<td>01.02.script.yaml</td>
<td>✅</td>
</tr>
<tr>
<td>01.02-script.sql</td>
<td>✅</td>
</tr>
<tr>
<td>01.02_script.sql</td>
<td>✅</td>
</tr>
<tr>
<tr>
<td>01a.02.sql</td>
<td>🔴</td>
</tr>
<tr>
<td>01.02script.yaml</td>
<td>🔴</td>
</tr>
<tr>
<td>script01.02.sql</td>
<td>🔴</td>
</tr>
<tr>
<td>script_01.script_02.sql</td>
<td>🔴</td>
</tr>
<tr>
<td>01_02script.sql</td>
<td>🔴</td>
</tr>
</table>