
Assume we have a Postgresql database with the following information:

- host: dbserver
- port number: 5432
- schema/database: dblog
- username: dbuser
- password: dbpass

The corresponding database url will be:
```
  postgresql://dbuser:dbpass@dbserver:5432/dblog
```

You can test database connection as the following:
```
psql -h dbserver -p 5432 -U dbuser -W
```
