`field_name: data_type_alias( |,)[required( |,)[fk [schema.]table_name.field_name( |,)]][key][( |,)desc description]`

where `data_type_alias` is one of:

<table>
<tr><td>Alias</td><td>Description</td><td>MSSQL</td><td>PostgreSQL</td></tr>
<tr><td>uuid</td><td>Guid</td><td>uniqueidentifier</td><td>uuid</td></tr>
<tr><td>big</td><td>Big integer</td><td>bigint</td><td>bigint</td></tr>
<tr><td>string</td><td>String without size restrictions</td><td>nvarchar(max)</td><td>text</td></tr>
<tr><td>string-N</td><td>String with size restrictions, where N=number</td><td>nvarchar(N)</td><td>varchar(N)</td></tr>
<tr><td>int</td><td>Integer</td><td>int</td><td>integer</td></tr>
<tr><td>float</td><td>Floating point number</td><td>float</td><td>decimal(10, 4)</td></tr>
<tr><td>bool</td><td>Boolean flag</td><td>bit</td><td>boolean</td></tr>
<tr><td>date</td><td>Date without time</td><td>datetime</td><td>date</td></tr>
<tr><td>datetime</td><td>Date and time</td><td>datetime</td><td>time</td></tr>
<tr><td>binary</td><td>Binary data</td><td>image</td><td>bytea</td></tr>
</table>

If alias is unknown, `string` will be used by default.

- `required` -- if set, the field will be declared as `not null`
- `ordinal` -- if set, the field will be treated as identity (applicable only for `int` and `big`)
- `key` -- if set, the field will become the primary key (PK)
- `desc` -- custom field comment one-liner (description). If set, must be the last keyword
- `fk` -- link to a different table (foreign key). After the space, you must specify the link, in a `[schema.]table.field` format

Some examples:

``` yaml
UserId: uuid, fk Users.Id required
OrderGuid: uuid fk data.Orders.Guid
Guid: uuid, key
Id: big key desc Employee key
ExternalKey: uuid, required
UniqueNumber: int unique ordinal, required
Name: string-500, desc Object display name
Comment: string
```