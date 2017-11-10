# Postgre SQL

The more used open source database for web applications.

# Remember

Default Password: ```572600```

# Shell Console Commands

Log into postgre special unix account: ```sudo -i -u postgres```  
Enter postgre console (always in the postgre unix user): ```psql```  
Enter postgre console: ```psql -d db_name```  
Create a new Role (in the postgre unix user): ```createuser --interactive```  
Create a OS user for a Role: ```sudo adduser user_name```  
Create a database (in the postgre unix user): ```createdb db_name```  
Enter Homestead postgre: ```psql -h 192.168.33.10 -U postgres -W``` pass: secret  

# Postgre Console Commands

List databases: ```\l```  
Go to database: ```\c database_name```  
List schemas: ```\dn```  
Set schema: ```SET search_path = scheme_name_1, scheme_name_2;```  
List tables: ```\d```  
Get information about user logged and currently database: ```\conninfo```  
Delete schema: ```DROP schema scheme_name CASCADE;```  
Create schema: ```CREATE SCHEMA schema_name;```

# About Sequence
Exibir todas as sequences: ```\ds```  
Último valor: ```SELECT last_value FROM schema_name.tabla_name_id_seq;```  
Alterar Sequence ```ALTER SEQUENCE schema_name.tabla_name_id_seq RESTART WITH 1;```  


# File config

In local enviroment use:

```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
host    all             all             all                     trust
# IPv6 local connections:
host    all             all             ::1/128                 trust
```

### File Location

On CentOS : /var/lib/pgsql/data/pg_hba.conf

# Usefull Links

Terminal:  
<https://pt.wikibooks.org/wiki/PostgreSQL_Pr%C3%A1tico/Ferramentas/psql>

Config SETs:  
<https://www.postgresql.org/docs/9.1/static/sql-set.html>

# Basic Queries

```
ALTER SEQUENCE schema_name.table_name_id_seq RESTART WITH 1;
```

```
INSERT INTO schema_name.table_name(name,price) VALUES ('iphone',289.54);
```

```
UPDATE schema_name.table_name SET name='iphone', price=389.65 WHERE id=666;
```

# Secure Backup

```
pg_dump
    --host rds.host_name.com.br
    --port 5432
    --username "password"
    --no-password
    --format plain
    --no-owner
    --inserts
    --column-inserts0
    --verbose
    --file "/path/to/file.sql"
    --schema "scheme_name" "database_name"
```

