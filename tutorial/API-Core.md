## Schemas

### Data Schema

We'll start by creating all the tables that will hold the data and place them in a separate schema called `data`. There is no particular requirement to have the tables in the `data` schema nor do they all have to be in a single schema, this is just a convention which we think works out well, it will give us an understanding of how your models are decoupled from the API you expose.

Usually, you would create one file per table, but to make it easier to copy/paste the code, we'll add it all in a single file `db/src/data/tables.sql`

```sql

create table client (
  id           serial primary key,
  name         text not null,
  address      text,
  user_id      int not null references "user"(id),
  created_on   timestamptz not null default now(),
  updated_on   timestamptz
);
create index client_user_id_index on client(user_id);

create table project (
  id           serial primary key,
  name         text not null,
  client_id    int not null references client(id),
  user_id      int not null references "user"(id),
  created_on   timestamptz not null default now(),
  updated_on   timestamptz
);
create index project_user_id_index on project(user_id);
create index project_client_id_index on project(client_id);

create table task (
  id           serial primary key,
  name         text not null,
  completed    bool not null default false,
  project_id   int not null references project(id),
  user_id      int not null references "user"(id),
  created_on   timestamptz not null default now(),
  updated_on   timestamptz
);
create index task_user_id_index on task(user_id);
create index task_project_id_index on task(project_id);

create table project_comment (
  id           serial primary key,
  body         text not null,
  project_id   int not null references project(id),
  user_id      int not null references "user"(id),
  created_on   timestamptz not null default now(),
  updated_on   timestamptz
);
create index project_comment_user_id_index on project_comment(user_id);
create index project_comment_project_id_index on project_comment(project_id);

create table task_comment (
  id           serial primary key,
  body         text not null,
  task_id      int not null references task(id),
  user_id      int not null references "user"(id),
  created_on   timestamptz not null default now(),
  updated_on   timestamptz
);
create index task_comment_user_id_index on task_comment(user_id);
create index task_comment_task_id_index on task_comment(task_id);
```

We added `user_id` column on each table because it will help us later with enforcing access rights for each row with a simple rule (instead of doing complicated joins).
Having two separate tables for comments (task_comment, project_comment) is not the best schema design and it's a bit forced but it will be useful for this tutorial to showcase how the API can be decoupled from the underlying tables.


Change the last lines in `db/src/data/schema.sql` to look like this (the `...` are meant to signify there is something above)

```sql
-- ...
-- import our application models
\ir todo.sql
\ir tables.sql
```
*Note: the todo.sql definition came with the starter kit, we'll remove it later*

### Api Schema

This schema (`api`) will be the schema that we will be exposing for REST. It will contain only views and stored procedures.

Once again, we'll place all definitions in a single file called `db/src/api/views_and_procedures.sql`

```sql

create or replace view clients as
select id, name, address, created_on, updated_on from data.client;

create or replace view projects as
select id, name, client_id, created_on, updated_on from data.project;

create or replace view tasks as
select id, name, completed, project_id, created_on, updated_on from data.task;

create or replace view comments as
select 
  id, body, 'project'::text as parent_type, project_id as parent_id, 
  project_id, null as task_id, created_on, updated_on
from data.project_comment
union
select id, body, 'task'::text as parent_type, task_id as parent_id,
  null as project_id, task_id, created_on, updated_on
from data.task_comment;
```

Edit the last lines of `db/src/api/schema.sql` to look like this.

```sql
-- ...
-- our endpoints
\ir todos.sql
\ir views_and_procedures.sql
```

Notice how we were able to expose only the fields we wanted and only the tables we wanted. We could have renamed the columns also, for example maybe your front end devs turn their faces in disgust when they see something like `first_name`, no worries, you can make them happy and rename that column in the view to `firstName` and everything will work just fine.
We also inherited a `data` schema which has two separate tables to hold the comments but for the API, we were able to expose them using a single entity and hide the underlying tables. 

This is how you can decouple your implementation details (the underlying source tables) from the API you expose, using views or in more complex cases, stored procedures.

### Sample Data

It's no fun testing with empty tables, let's add some sample data.

*If you have a lot of models/tables it can get tediouse to generate a meaningfull dataset to test your api with, especially when you want to test the performance with a couple of millions of rows in the tables. You can try [datafiller](https://www.cri.ensmp.fr/people/coelho/datafiller.html) utility to generate some data.*


Add these statements at the end of `db/src/sample_data/data.sql`
```sql
-- ...
set search_path = data, public;
\echo # filling table client (2)
COPY client (id,name,address,user_id,created_on,updated_on) FROM STDIN (FREEZE ON);
1	Apple	address_1_	1	2017-07-18 11:31:12	\N
2	Microsoft	address_1_	1	2017-07-18 11:31:12	\N
3	Amazon	address_1_	2	2017-07-18 11:31:12	\N
\.

\echo # filling table project (4)
COPY project (id,name,client_id,user_id,created_on,updated_on) FROM STDIN (FREEZE ON);
1	MacOS	1	1	2017-07-18 11:31:12	\N
2	Windows	2	1	2017-07-18 11:31:12	\N
3	IOS	1	1	2017-07-18 11:31:12	\N
4	Office	2	1	2017-07-18 11:31:12	\N
\.

\echo # filling table task (5)
COPY task (id,name,completed,project_id,user_id,created_on,updated_on) FROM STDIN (FREEZE ON);
1	Design a nice UI	TRUE	1	1	2017-07-18 11:31:12	\N
2	Write some OS code	FALSE	1	1	2017-07-18 11:31:12	\N
3	Start aggressive marketing	TRUE	2	1	2017-07-18 11:31:12	\N
4	Get everybody to love it	TRUE	3	1	2017-07-18 11:31:12	\N
5	Move everything to cloud	TRUE	4	1	2017-07-18 11:31:12	\N
\.

\echo # filling table project_comment (2)
COPY project_comment (id,body,project_id,user_id,created_on,updated_on) FROM STDIN (FREEZE ON);
1	This is going to be awesome	1	1	2017-07-18 11:31:12	\N
2	We still have the marketshare, we should keep it that way  	2	1	2017-07-18 11:31:12	\N
\.

\echo # filling table task_comment (2)
COPY task_comment (id,body,task_id,user_id,created_on,updated_on) FROM STDIN (FREEZE ON);
1	Arn't we awesome?	1	1	2017-07-18 11:31:12	\N
2	People are going to love the free automated install when they see it in the morning	3	1	2017-07-18 11:31:12	\N
\.

-- 
ALTER SEQUENCE client_id_seq RESTART WITH 2;
ALTER SEQUENCE project_id_seq RESTART WITH 5;
ALTER SEQUENCE task_id_seq RESTART WITH 6;
ALTER SEQUENCE project_comment_id_seq RESTART WITH 3;
ALTER SEQUENCE task_comment_id_seq RESTART WITH 3;

-- 
ANALYZE client;
ANALYZE project;
ANALYZE task;
ANALYZE project_comment;
ANALYZE task_comment;
```

While we are at it, let's also change the `db/src/sample_data/reset.sql` file that is used when running tests

```sql
BEGIN;
\set QUIET on
\set ON_ERROR_STOP on
set client_min_messages to warning;
set search_path = data, public;
truncate todo restart identity cascade;
truncate user restart identity cascade;
truncate client restart identity cascade;
truncate project restart identity cascade;
truncate task restart identity cascade;
truncate project_comment restart identity cascade;
truncate task_comment restart identity cascade;
\ir data.sql
COMMIT;
```

Since we have some data in the tables let's see how far did we get.

```sh
curl -H "Authorization: Bearer $JWT_TOKEN" http://localhost:8080/rest/clients?select=id,name
```
```json
{"hint":null,"details":null,"code":"42501","message":"permission denied for relation clients"}
```

Believe it or not, this is a good thing :), we added a bunch of tables and views but this does not mean the API users can just access them, we need to explicitly state who can access what resource.

## Securing your API

### Access rights to API entities
Let's start by giving the authenticated API users the ability to access clients/projects/tasks endpoints. This means we need to grant them rights to the views in the api schema.

Add the following statements at the end of `db/src/authorization/privileges.sql` file

```sql
-- ...
grant select, insert, update, delete 
on api.clients, api.projects, api.tasks, api.comments
to webuser;
```

Let's try that request again

```sh
curl -H "Authorization: Bearer $JWT_TOKEN" http://localhost:8080/rest/clients?select=id,name
```
```json
[{"id":1,"name":"Apple"},{"id":2,"name":"Microsoft"},{"id":3,"name":"Amazon"}]
```
Look at that :)!

So we have our API, nice and decoupled, but as things stand now, anyone (that can login) is able to modify the existing data and see all of it (Amazon is not the client of our currently logged in user `alice`). I would not want to use a system where everyone can see all my clients and projects. We will fix that but before we get to it, an interlude.

### The magic "webusers" role and the mystery $JWT token

You are probably wondering "What's up with that, where does that role come from and why this hard coded `$JWT` token just works on my system? It does not seem very secure to me.".

Well, there is nothing magic about it, the `webuser` role is created in [roles.sql](db/src/authorization/roles.sql#L37) based on the definition or the [user_role](db/src/data/schema.sql#L7) type. It can be a simple `create role ...` statement but we are using the functionality of the [auth lib](https://github.com/subzerocloud/postgrest-starter-kit/tree/master/db/src/libs/auth) so we use it's functionality to create the database roles used by our application. For this tutorial, the default suits us just fine, we only need to differentiate between logged-in users (webuser) and the rest (anonymous). Although you can use specific roles to mean specific users (alice, bob) you'll probably use database roles to mean groups of users (admin, employee, customer). Notice how in the `users` table we have a column `user_type` and its value is `webuser`, this is the value that will also be reflected in the JWT payload under the key `role`.

Now about the mystery `JWT` token. I was only able to generate a valid token (that does not expire) because I knew the secret with which PostgREST is started (which is `secret` and is defined in `.env`). Head over to [jwt.io](http://jwt.io) site and paste in the token

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJyb2xlIjoid2VidXNlciJ9.vAN3uJSleb2Yj8RVPRsb1UBkokqmKlfl6lJ2bg3JfFg
```
You will see it's payload decoded

```
{
  "user_id": 1,
  "role": "webuser"
}
```

We use the information in the JWT payload to see who is making the request.
It's important to understand that anyone can look at the JWT payload, it's just a base64 encoded string (so don't put sensitive data inside it) but they can not alter its payload without knowing the secret.
The JWT's can be easily generated, even inside the database, check out the login function `db/src/libs/auth/api/login.sql`, look at how simple and clear is that code.

### Row Level Security

We left things in the state of every logged-in user having access to all the data rows in the main tables (through views).

So let's fix that. For this, we'll use a feature introduced in PostgreSQL 9.5 called "Row Level Security", RLS for short.

Before we start defining policies for each of the tables, because the users are accessing the data in the tables through views in the `api` schema, we will need to explicitly specify the owner of the view.
This is needed because when someone accesses a table with policies through a view, the `current_user` switches from the (database) logged-in role to the role of the view owner.

Add these lines at the end of `db/src/api/views_and_procedures.sql`

```sql
-- ...
alter view clients owner to api;
alter view projects owner to api;
alter view tasks owner to api;
alter view comments owner to api;
```

Just as with the `webuser`, `api` is a simple role defined [here](db/src/api/schema.sql#L9)

Now we get to the interesting part, defining the policies for each table and we'll use the information contained in the JWT token to restrict the rows a user can access.

Let's open the `db/authorization/privileges.sql` file and add the following policies 

```sql
-- ...
set search_path = data, public;

alter table client enable row level security;
grant select, insert, update, delete on client to api;
create policy access_own_rows on client to api
using ( request.user_role() = 'webuser' and request.user_id() = user_id )
with check ( request.user_role() = 'webuser' and request.user_id() = user_id);


alter table project enable row level security;
grant select, insert, update, delete on project to api;
create policy access_own_rows on project to api
using ( request.user_role() = 'webuser' and request.user_id() = user_id )
with check ( request.user_role() = 'webuser' and request.user_id() = user_id);


alter table task enable row level security;
grant select, insert, update, delete on task to api;
create policy access_own_rows on task to api
using ( request.user_role() = 'webuser' and request.user_id() = user_id )
with check ( request.user_role() = 'webuser' and request.user_id() = user_id);


alter table project_comment enable row level security;
grant select, insert, update, delete on project_comment to api;
create policy access_own_rows on project_comment to api
using ( request.user_role() = 'webuser' and request.user_id() = user_id )
with check ( request.user_role() = 'webuser' and request.user_id() = user_id);

alter table task_comment enable row level security;
grant select, insert, update, delete on task_comment to api;
create policy access_own_rows on task_comment to api
using ( request.user_role() = 'webuser' and request.user_id() = user_id )
with check ( request.user_role() = 'webuser' and request.user_id() = user_id);
```
Now that we have the policies set, let's try the last request again

```sql
curl -H "Authorization: Bearer $JWT_TOKEN" http://localhost:8080/rest/clients?select=id,name
```
And the result is

```sql
[{"id":1,"name":"Apple"},{"id":2,"name":"Microsoft"}]
```
Much better!

Now, for this to work when new data is inserted, we need to give a default value for the `user_id` column in each table.

Have this column definition for all tables in the `data` schema look like this

```sql
user_id      int not null references "user"(id) default request.user_id(),
```

### Authentication
Ok, so now everything is set up, everyone can get to his data and change it, but how do they get their foot in the door, how do they signup, how do they log in.
This is where the stored procedures come into play, and by that I mean any stored procedure defined in the `api` schema.
Whenever you have to implement something that can not be expressed using a single query, i.e. it's a sequential process, you would use a stored procedure like this. There is always a temptation to design your whole API as a set of stored procedures, it seems you have greater/more targeted control but you will be putting yourself in the corner and you will have to write a new function for each new feature. Try sticking to views whenever possible and make them as general as possible then let the clients select from them with additional filters.
If you can, write those functions in PL/pgSQL (but you can also use other languages), it does not have a shiny syntax and it can be weird in places but because of it's close relation to the database and SQL, it can express some problems very neatly and concise, even if you've never looked at this language before, you'll get it's meaning instantly. Here, I'll show you

Check out `sql/api/login.sql`

```sql
...
create or replace function api.login(email text, password text) returns api.me as $$
declare
  usr data.users;
begin
    select * into usr
    from data.users as u
    where u.email = $1 and u.password = crypt($2, u.password);

    if not found then
      raise exception 'invalid email/password';
    else
      return (usr.id, usr.firstname, usr.lastname, usr.email, usr.created_on, usr.updated_on,
        pgjwt.sign(
          json_build_object(
            'role', usr.user_type,
            'user_id', usr.id,
            'exp', extract(epoch from now())::integer + 3600 -- token expires in 1 hour
          ),
          util.env_var('postgrest.jwt_secret')
        ));
    end if;
end
$$ stable security definer language plpgsql;
...
```

Let's try and call it

```sh
curl -i \
-d '{"email":"user.1@email.com","password":"pass"}' \
http://localhost:8080/rest/rpc/login?select=firstname,lastname,email
```
```json
HTTP/1.1 200 OK
Server: openresty
Date: Wed, 15 Feb 2017 08:43:32 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive
Set-Cookie: SESSIONID=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIiA6ICJ3ZWJ1c2VyIiwgInVzZXJfaWQiIDogMSwgImV4cCIgOiAxNDg3MTUxODEzfQ.7lUPxyfee02Ur5GCgwt-XXnrVlYEgXbhyYFJkqaqrlg; Expires=Wed, 15 Feb 2017 09:43:33 GMT; Max-Age=3601; Path=/; HttpOnly
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Engine: "nginx"
Method: POST
Request-Time: 0.020

{"lastname":"eyeaeesvnr","email":"user.1@email.com","firstname":"ueecansuae"}
```




## Input Validation

Back in the old days, the DB was the gatekeeper, it made sure who had access to what and most importantly it did not let any bad data get it (assuming the DBA knew what he was doing). It did not matter how you accessed the database and from what language, you could not write `asdf` in a field that was supposed to hold a phone number. Well, we are going to bring that back again, we are going to make databases great again :) and we are going to do that by using constraints.
No more validators all over the place that check the user input (and that you always forget to implement in your new shiny client that accesses the database).
By placing a constraint on a field, no one can bypass it, even if he really wants to.

You can read more about constraints [here](http://nathanmlong.com/2016/01/protect-your-data-with-postgresql-constraints/) but for our case, I'll just paste the new table definitions and notice how nice the syntax is. You can use in constraint definitions any valid sql expression that returns a `bool`, even custom functions defined by you.

Here are a few examples of constraints one might choose to set up

```sql
create table users (
  ...
  check (length(firstname)>2),
  check (length(lastname)>2),
  check (updated_on is null or updated_on > created_on),
  check (email ~* '^[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+[.][A-Za-z]+$')
);

create table clients (
  ...
  check( length(name)>2 and length(name)<100 ),
  check (updated_on is null or updated_on > created_on)
);

create table projects (
  ...
  check(length(name)>2),
  check (updated_on is null or updated_on > created_on)
);

create table tasks (
  ...
  check(length(name)>2),
  check (updated_on is null or updated_on > created_on)
);

create table task_comments (
  ...
  check(length(body)>2),
  check (updated_on is null or updated_on > created_on)
);

create table project_comments (
  ...
  check(length(body)>2),
  check (updated_on is null or updated_on > created_on)
);

```

Let's check if the rules are applied

```sh
curl \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
-d '{"name":"A"}'  \
http://localhost:8080/rest/clients
```
```json
{"hint":null,"details":null,"code":"42501","message":"permission denied for sequence clients_id_seq"}
```

Woops :) again, a good thing :) the database is very specific and strict about access rights.

Let's fix that

```sql
-- sql/data/clients.sql
...
grant usage on sequence data.clients_id_seq to webuser;

-- sql/data/projects.sql
...
grant usage on sequence data.projects_id_seq to webuser;

-- sql/data/tasks.sql
...
grant usage on sequence data.tasks_id_seq to webuser;

-- sql/data/task_comments.sql
...
grant usage on sequence data.task_comments_id_seq to webuser;

-- sql/data/project_comments.sql
...
grant usage on sequence data.project_comments_id_seq to webuser;

```

Now the request again

```sh
curl \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
-d '{"name":"A"}'  \
http://localhost:8080/rest/clients
```
```json
{"hint":null,"details":null,"code":"23514","message":"new row for relation \"clients\" violates check constraint \"clients_name_check\""}
```

```sh
curl \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
-d '{"name":"AAA"}'  \
http://localhost:8080/rest/clients
```
```json
{"id":8,"name":"AAA","address":null,"created_on":"2017-02-15T08:32:55.165262+00:00","updated_on":null}
```

## Progress

Let's stop for a second and see how much we've accomplished so far.

```sh
curl -s -G \
-H "Authorization: Bearer $JWT_TOKEN" \
http://localhost:8080/rest/clients \
--data-urlencode select="id,name,projects{id,name,comments{body},tasks{id,name,comments{body}}}" | \
python -mjson.tool
```
What you see above is a query that will return all the clients and their projects and for each project, we ask also for tasks and comments. All that in a single request. At the same time, the access to those entities is checked and only the right rows are returned.

Let's see how much code we had to write for that.

```
$ cloc --exclude-dir=sample_data --include-lang=SQL sql/api/ sql/data/
      16 text files.
      16 unique files.                              
       1 file ignored.

http://cloc.sourceforge.net v 1.64  T=0.08 s (190.1 files/s, 3397.5 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
SQL                             16             34             30            222
-------------------------------------------------------------------------------
SUM:                            16             34             30            222
-------------------------------------------------------------------------------
```


In just about 200 LOC, out of which about half are table definitions, we implemented a REST API. We have an authorization mechanism and we can make sure each user sees only what he is supposed to see (his data). We've decoupled our `api` from our underlying `data` model by using a separate schema that has only views and stored procedures in it. We do our user input validation using constraints and for any process that is more complex and takes few steps to complete (login/signup) we can use stored procedures in all the languages supported by PostgreSQL. To do all this we did not have to write a single line of imperative logic, we only defined our data and the rules controlling the access.

And that is all, we have the core of our API ready, the part that deals strictly with the data inside our database.
It's time to take a break from all that coding and click around a bit and check out that API
