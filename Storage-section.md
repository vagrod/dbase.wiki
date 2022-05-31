Describes actions upon the database schema (tables, fields).

## Available actions

### add

**Add new storage (table).**

- `name`: table name. Can contain schema (`data.table_1`). If schema does not exist, it will be created at this point.

```
name: [schema.]table_name[( |,)desc description]
```

Can contain table comment (one-liner). Write `desc`, and after a space -- your description text:

``` yaml
  add:
  - name: table_1 desc My cool table
```
``` yaml
  add:
  - name: table_1, desc Can use comma here
```

- `order`: optional execution order.
- `fields`: fields list. Every field must be declaread as described in [this article](https://github.com/vagrod/dbase/wiki/Field-declaration).

 Some examples:

``` yaml
  add:
  - name: data.table_1                                 desc Table description
    fields:
      Guid: uuid, key
      EmployeeId: uuid required, fk data.Employees.Id  desc Link to an employee
      OrderId: big, fk Orders.Id
      Contents: binary
```

### remove

**Remove the storage (table)**

- `name`: table name. Can contain schema (`data.table_1`).
- `order`: optional execution order.

 Some examples:

``` yaml
  remove:
  - name: table_1
```

### alter

**Change the storage (table).**

- `name`: table name. Can contain schema (`data.table_1`). 
- `new-name`: new table name, optional. If set, table will be renamed. 
- `order`: optional execution order.
- `fields`: list of fields that must be changed in some way. Action is described in the following manner:

<table>
<tr><td>Action</td><td>Синтаксис</td></tr>
<tr><td>Remove the field</td><td>remove</td></tr>
<tr><td>Add a new field</td><td>add + <a href="https://github.com/vagrod/dbase/wiki/Field-declaration">field declaration syntax</a><br /><strong>Restrictions: </strong>cannot use <strong>key</strong> and <strong>ordinal</strong> keywords here</td></tr>
<tr><td>Renaming field</td><td>rename-to new_name</td></tr>
</tr>
</table>

 Some examples:

``` yaml
  alter:
  - name: table_1
    new-name: table_2
    fields:
      EmployeeId: add uuid, required
      OrderDescription: remove
      UserGuid: rename-to UserId
      OrderId: add uuid required, fk Orders.Id, desc Link to an order
    order: 3
```