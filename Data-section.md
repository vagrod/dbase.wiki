Describes action upon storage data (insert, update, delete)

## Available action

## add

**Add new data.**

- `storage`: storage (table) name. Can contain schema (`data.table_1`).
- `order`: optional execution order.
- `fields`: list of fields which data must be set.

``` yaml
fields:
  Number: 42
  String: '''Some string data'''
```
String data (as well as uuids) must be wrapped in a triple-single-quotes.


Some examples:

``` yaml
  add:
  - storage: table_1
    fields:
      Number: 42
      Comment: ```New record```
      UserId: ```59121b7b-930f-417c-8cf7-b5dda52c6935```
```

## alter

**Altering storage data.**

- `storage`: storage (table) name. Can contain schema (`data.table_1`).
- `order`: optional execution order.
- `fields`: list of fields which data must be altered. Same as in `add`.
- `clause`: filtering conditions. It will be passed as-is to the *mssql* and *postgresql*. So, it's recommended to write table name before the field name, like

```
clause: Orders.Order > 5
```
and not just
```
clause: Order > 5
```

Some examples:

``` yaml
  alter:
  - storage: table_1
    fields:
      Number: 42
      Comment: ```Changed record```
      UserId: ```59121b7b-930f-417c-8cf7-b5dda52c6935```
    clause: table_1.Order > 5
```

## remove

**Remove data from the storage (table).**

- `storage`: storage (table) name. Can contain schema (`data.table_1`).
- `order`: optional execution order.
- `clause`: filtering conditions. Same as in `alter`.

Some examples:

``` yaml
  remove:
  - storage: table_1
    clause: table_1.EmployeeId = '59121b7b-930f-417c-8cf7-b5dda52c6935'
```
