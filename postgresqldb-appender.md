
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

To enable database logging, add the following in profiles.clj (under :dev :env)
```
  :logdb true
  :database-url "postgresql://dbuser:dbpass@dbserver:5432/dblog"
```
To create database table for logging, run the following command:
```
  lein migratus migrate
```
