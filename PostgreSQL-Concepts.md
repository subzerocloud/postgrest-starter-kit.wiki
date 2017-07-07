If you haven't figured out by now, we've basically tricked you into being a DBA :). 90% of th work you'll do will be in the database, defining things there, as such, you need a good understanding of concepts and how they a levereged to create the API.

Your reference in this case will almost always start with [PostgreSQL Manual](https://www.postgresql.org/docs/current/static/index.html).
It isn't a bad idea to read the entire manual from top to bottom, like a good novel. Don't worry about undertanding everything, just get an overview of what's possible.

Here is an overview of the core concepts and how they a levereged in PostgREST based projects.
We assume here you have a basic understanding of SQL and are comfortable with basic SELECT/INSERT/UPDATE/DELETE/JOIN.

### Tables
This is the cornerstone of all databases, this is where your data is stored and you will define your data model with tables.
Start with [Table Basics](https://www.postgresql.org/docs/current/static/ddl-basics.html), [Data Types](https://www.postgresql.org/docs/current/static/datatype.html) and [CREATE TABLE](https://www.postgresql.org/docs/current/static/sql-createtable.html) statement.

### Constraints
Once you have your data model defined with tables, you need to make sure the data in those tables follows some rules, is clean and consistent.
This is where [constraints](https://www.postgresql.org/docs/current/static/ddl-constraints.html) come in. If a constraint is set on a table, no one can insert bad data, no matter the privileges (well, assuming he does not have the privilege to delete the constraint.)
Constraints are not jsut making sure a value is a int or a string, they can be much more complex and useful. Check out the article [Protect Your Data with PostgreSQL Constraints](http://nathanmlong.com/2016/01/protect-your-data-with-postgresql-constraints/)

### Triggers
In some situations, whenever some data in changed in a table, you need to also reflect that change in another table, or maybe you need to send out event to notify other components in the stack about this change (real time updates, sending emails). This is where [triggers](https://www.postgresql.org/docs/current/static/triggers.html) come in. The allow you to do additional work whenever someone executes and INSERT/UPDATE/DELETE (and some other events in addition to that).
This is also the place where you'll first encounter PostgreSQL procedural languages for (database) [server programming](https://www.postgresql.org/docs/current/static/server-programming.html). 

### Roles, Grants and Row Level Security
The database as a rich role system able to express concepts such as users and groups. When leverages properly, you can define complex authorization policies with the granularity down to a cell (intersection of a column with a row).
Start with an [overview](https://www.postgresql.org/docs/role/static/user-manag.html), then check out [CREATE ROLE](https://www.postgresql.org/docs/current/static/sql-createrole.html) and [GRANT](https://www.postgresql.org/docs/current/static/sql-grant.html) statements.
Once a user has access to a particular set of tables and columns in the database, you can restrict his access even more to only a subset of rows within those tables using a concept called [Row Level Security](https://www.postgresql.org/docs/current/static/ddl-rowsecurity.html).
With the above explanation it might seem that you will need your application users to also be defined as database users, and while you can do that if you have a very limited number of users accessing the application, there is a particular method you can use to avoid having to do that. You can still have your application users in a table like you are used to and be able to define database level access policies for them.
Check out [this](https://blog.2ndquadrant.com/application-users-vs-row-level-security/) article that explains the method.

### Views
One [common objection](https://news.ycombinator.com/item?id=9927771#9928436) to PostgREST in discussions is that it's a bad pattern to couple your API to your data model. While on it's own that statement makes sense, it's ignoring the fact that the database is capable of defining abstractions through [views](https://www.postgresql.org/docs/current/static/sql-createview.html). This is a powerful way to decouple your data model from your api. When creating PostgREST based apis you will always expose schemas containing only views (and stored procedures), even if those views in the beginning are only "mirrors" of the source tables. This will give you all the flexibility you need like hiding internal columns, renaming some, or even add some new ones which are computed in some way. If those views are not some kind of aggregates, PostgreSQL is smart enough to make them [updatable](https://www.postgresql.org/docs/current/static/sql-createview.html). This means you can execute INSERT/UPDATE/DELETE against them and that will be routed to the underlying table, thus removing the need for you to write custom triggers in most of the cases.


### Stored Procedures
In some specific cases, there processes that you can not define in single query, most commonly because you need to change and analyze multiple tables before you can decide what to do. This is the time when [stored procedures](https://www.postgresql.org/docs/current/static/server-programming.html) are useful. When writing functions, either to be exposed as api endpoints or as a way to extract some logic in one place in order to use it in multiple parts of the system (utility functions), try to first see if it's possible to implement it in [SQL](https://www.postgresql.org/docs/current/static/xfunc-sql.html) because PostgreSQL might be able to extract that logic and inline it when running the query (making it faster). If the logic is more complex, you can choose whatever feels more comfortable (but give [PL/pgSQL](https://www.postgresql.org/docs/current/static/plpgsql.html) a good look, it's a bit faster then the others and good enough for writing a few reasonably complex functions). When you need extreme performance, know that you can even drop [down to C](https://www.postgresql.org/docs/current/static/xfunc-c.html) to write your functions.
