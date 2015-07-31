## Load dump

You should un-zip the archive you've downloaded. Then you should load mysql dump file to your mysql database with:

    mysql -uahs -p < dump.sql

The password is 12345

Now you can run mysql queries on housing_survey database:

    mysql -uahs -p --databases housing_survey
    > select count(*) from ahs_newhouse;

## Tables description

for more detailed information see [2013](https://github.com/kiote/housing_survey/blob/master/docs/2013.md)

### System tables

Among "core" ahs tables there are two system tables, stores information about ahs tables and fields. Thus, tables has "meta information" about ahs tables. First table is ```ahs_service_datatype``` with table name, field name, field type rows and second table is ```ahs_service_datatype_year```, stores connection one-to-many from every ```ahs_service_datatype``` row to year, where this field exists.

#### Tables description

```
mysql> describe ahs_service_datatype;
+--------------+--------------+------+-----+---------+----------------+
| Field        | Type         | Null | Key | Default | Extra          |
+--------------+--------------+------+-----+---------+----------------+
| id           | int(11)      | NO   | PRI | NULL    | auto_increment |
| table_name   | varchar(120) | NO   | MUL | NULL    |                |
| field_name   | varchar(120) | NO   |     | NULL    |                |
| field_type   | varchar(120) | NO   |     | NULL    |                |
| extra_params | varchar(350) | NO   |     | NULL    |                |
+--------------+--------------+------+-----+---------+----------------+
```

```
mysql> describe ahs_service_datatype_year;
+----------------+----------------------+------+-----+---------+----------------+
| Field          | Type                 | Null | Key | Default | Extra          |
+----------------+----------------------+------+-----+---------+----------------+
| id             | int(11)              | NO   | PRI | NULL    | auto_increment |
| year           | smallint(5) unsigned | NO   |     | NULL    |                |
| table_field_id | int(11)              | YES  | MUL | NULL    |                |
+----------------+----------------------+------+-----+---------+----------------+
```

#### Example

We need to check, if field "CONTROL" exists in homimp table for both 2013 and 2011 year:

```SQL
select count(dt.id) from ahs_service_datatype as dt 
  join ahs_service_datatype_year as dy 
  on (dt.id = dy.table_field_id) 
  where table_name = 'homimp' 
    and field_name = 'CONTROL' 
    and (dy.year=2013 or dy.year=2011);
```

result:

```
+--------------+
| count(dt.id) |
+--------------+
|            2 |
+--------------+
1 row in set (0.01 sec)
```

where "2" means we have 2 records and yes, we have "control" field in both tables.

### Tables per year

| Table name/year | 2013 |  2011 | 2009 | 2007 | 2005 | 2003 | 2001 | 1999 |
|-----------------|------|-------|------|------|------|------|------|------|
| homimp          | +    | +     | +    | +    | +    | +    | +    | +    |
| mortg           | +    | +     | +    | +    | +    | +    | +    | +    |
| newhouse        | +    | +     | +    | +    | +    | +    | +    | -    |
| omov            | +    | -     | -    | -    | -    | -    | -    | -    |
| owner           | +    | +     | +    | +    | +    | +    | +    | +    |
| person          | +    | +     | +    | +    | +    | +    | +    | +    |
| ratiov          | +    | +     | +    | -    | +    | +    | +    | +    |
| repwgt          | +    | +     | +    | +    | -    | -    | -    | -    |
| rmov            | +    | +     | +    | +    | +    | +    | +    | +    |
| topical         | +    | -     | -    | -    | -    | -    | -    | -    |
| houshld         | -    | -     | -    | -    | -    | -    | -    | +    | 