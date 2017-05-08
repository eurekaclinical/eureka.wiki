Here are some things we learned while adding PostgreSQL support to Eureka. Eureka uses JPA for its persistence layer and liquibase changelogs to create and update its database schemas. Even though we were careful to avoid JPA annotations and liquibase changelogs that are not cross-platform, we still ran into significant issues. JPA remains a leaky abstraction, unfortunately.

# The @Lob annotation
The @Lob annotation is required by Oracle for CLOB and BLOB fields, but when used with PostgreSQL, SELECT statements that access those fields must be wrapped in an explicit transaction. If you don't you get:
```
org.hibernate.HibernateException: Unable to access lob stream
```
and then
```
org.postgresql.util.PSQLException: Large Objects may not be used in auto-commit mode.
```
Hence, the oddly placed `@Transactional` annotations in Eureka that don't seem to be needed because no database entities are modified.

# Schema validation and Hibernate versions < 5
In PostgreSQL, there is no concept of privileges to access a schema's DDL. If you have a user account on the database, you can view the DDL of every schema in that database. This impacts older versions of Hibernate. During table validation, it used to pick the first schema it found with that table. If you have multiple schemas with the same table name, there's a chance it would pick the wrong table and cause a validation failure. Hibernate version 5 adheres to the user's default schema, which is set client-side with the `currentSchema` JDBC URL parameter.

# Temporary tables
It seems every major database system handles temporary tables differently. Oracle makes you create the table in your DDL up front, but it's always there even across database shutdowns (it gets cleared out either at the end of a session or a transaction, and each session or transaction has its own instance of the table). H2 makes you create the table anew every time you start the database. PostgreSQL makes you create the table anew at the start every session, and it vanishes at the end of the session. To the application developer targeting multiple of these databases, this means you have to sprinkle temp table creation statements all over the place.

# Boolean columns
PostgreSQL has a boolean column type. Oracle doesn't. In our CAS module, we use the built-in JDBC account repository, for which you specify a hand-crafted SQL statement to fetch a user's password. We originally targeted Oracle, and part of the WHERE clause checked if the user is active, like `WHERE ACTIVE = 1`. This clause doesn't parse in PostgreSQL because `1` is not 'truthy'. PostgreSQL wants `true` or `false` there. We ended up implementing a custom bean that checks the database product name/driver name and uses a different SQL statement if a PostgreSQL database is found.

# Optimization
See https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server for optimizing a Postgresql installation.