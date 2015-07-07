## Tables description

for more detailed information see [2013](https://github.com/kiote/housing_survey/blob/master/docs/2013.md)

## [Installation process](https://github.com/kiote/housing_survey/wiki/Installation-process)

## Run MySQL inside of VM

```
mysql -uahs -p12345
```

### System tables

Among "core" ahs tables there are two system tables, stores information about ahs tables and fields. Thus, tables has "meta information" about ahs tables. First table is ```ahs_service_datatype``` with table name, field name, field type rows and second table is ```ahs_service_datatype_year```, stores connection one-to-many from every ```ahs_service_datatype``` row to year, where this field exists.
