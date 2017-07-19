## Overview

Most of us are used to building backend systems in a specific way. No matter the stack used, you usually have a web server in front that besides serving static content, routes all the requests to a collection of scripts that implement all the logic in the system (probably using some kind of framework to organize them). At the bottom of the stack sits the database that is only responsible for storing the data. This of course works but is not the only way to build systems and not necessarily the best way. The edges of this system (web server/database) are very powerful tools with a ton of functionality embedded in them and when properly leveraged, can result in a dramatic reduction of code complexity, performance gains and an increase in iteration speed. Just because your logic is in a single language/place does not mean the system is *[simpler](https://www.youtube.com/watch?v=rI8tNMsozo0)*. This starter kit takes a holistic approach when implementing an API and tries to leverage all features of the underlying components to achieve a particular goal.

Try to think of these components, not as separate processes (or even worse, distinct hardware) within your system but rather think of them as modules in your code. Just like in a traditional system control flows through a bunch of modules, an API request flows through these components and at each step you can take certain actions based on the current request. Just like in a traditional stack you would not implement caching in your auth module, or your "active record" module, it's the same here, you do not implement caching in the database but in front of it, even before the request hits the database. You do not send emails from within a stored procedure in the database, you send the email with a separate system that is only triggered by a database event.

## Mutations on complex views

A lot of the times your views will be mostly a "mirror" of your underlying tables, maybe you'll rename or exclude a few columns, have some computed ones. In such cases, they automatically become "updatable views", meaning PostgreSQL knows how to handle an insert/update/delete on the view. However, there are cases when you create views that are a bit more complex like we did with `comments`. In such cases, you have to help out the database and tell it how to handle mutations on the view.

First, we'll create our own function that knows how to route the data to the appropriate table. Since this function has to go in some schema, let's create one called `util`. We don't want to put it in the `api` schema since it will look like an endpoint that clients could call and we also don't want it in the `data` schema because it's a good idea to keep just table definitions there (probably it would be a good idea to move the `data.set_updated_on` function here too)

```sh
mkdir -p db/src/libs/util
echo "drop schema if exists util cascade;" >> db/src/libs/util/schema.sql
echo "create schema util;" >> db/src/libs/util/schema.sql
echo "set search_path = util, public;" >> db/src/libs/util/schema.sql
```
now create this file

```sql
-- db/src/libs/util/mutation_comments_view.sql
create or replace function mutation_comments_view() returns trigger as $$
declare
    c record;
    parent_type text;
begin
    if (tg_op = 'DELETE') then
        if old.parent_type = 'task' then
            delete from data.task_comment where id = old.id;
            if not found then return null; end if;
        elsif old.parent_type = 'project' then
            delete from data.project_comment where id = old.id;
            if not found then return null; end if;
        end if;
        return old;
    elsif (tg_op = 'UPDATE') then
        if (new.parent_type = 'task' or old.parent_type = 'task') then
            update data.task_comment 
            set 
                body = coalesce(new.body, old.body),
                task_id = coalesce(new.task_id, old.task_id)
            where id = old.id
            returning * into c;
            if not found then return null; end if;
            return (c.id, c.body, 'task'::text, c.task_id, null::int, c.task_id, c.created_on, c.updated_on);
        elsif (new.parent_type = 'project' or old.parent_type = 'project') then
            update data.project_comment 
            set 
                body = coalesce(new.body, old.body),
                project_id = coalesce(new.project_id, old.project_id)
            where id = old.id
            returning * into c;
            if not found then return null; end if;
            return (c.id, c.body, 'project'::text, c.project_id, c.project_id, null::int, c.created_on, c.updated_on);
        end if;
    elsif (tg_op = 'INSERT') then
        if new.parent_type = 'task' then
            insert into data.task_comment (body, task_id)
            values(new.body, new.task_id)
            returning * into c;
            return (c.id, c.body, 'task'::text, c.task_id, null::int, c.task_id, c.created_on, c.updated_on);
        elsif new.parent_type = 'project' then
            insert into data.project_comment (body, project_id)
            values(new.body, new.project_id)
            returning * into c;
            return (c.id, c.body, 'project'::text, c.project_id, c.project_id, null::int, c.created_on, c.updated_on);
        end if;
        
    end if;
    return null;
end;
$$ security definer language plpgsql;
```

Remember to include this function in the schema file

```sh
echo "\ir mutation_comments_view.sql;" >> db/src/libs/util/schema.sql
```

Include the `util` schema as a dependency in the `db/src/init.sql` file.
```sql
-- add this line just below the place where rabbitmq lib is included
\ir libs/util/schema.sql
```

and the last step is to attach the function to the view as a trigger in `db/src/api/views_and_procedures.sql`

```sql
-- ...
create trigger comments_mutation
instead of insert or update or delete on comments
for each row execute procedure util.mutation_comments_view();
```

Now the view looks just like another table with which we can work as usual.
A different way to handle this would be to expose distinct stored procedures like `insert_comment` `update_comment` or even more specific like `add_task_comment`.

Let's try an insert

```sh
curl -s -X POST \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-H "Accept: application/vnd.pgrst.object+json" \
-H 'Prefer: return=representation' \
-d '{"body": "Hi there!","parent_type": "task","task_id":1}'  \
http://localhost:8080/rest/comments| \
python -mjson.tool
```

and an update now

```sh
curl -s -X PATCH \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-H "Accept: application/vnd.pgrst.object+json" \
-H 'Prefer: return=representation' \
-d '{"body":"This is going to be awesome!"}'  \
"http://localhost:8080/rest/comments?id=eq.1&parent_type=eq.project" | \
python -mjson.tool
```


## Restricting filtering capabilities

By default, PostgREST will allow the client to filter by all columns and different operators. When your tables are small and you do not have a lot of users, this is not a problem but it can become one if you allow filtering on a text column using `like` operator for a table that has hundreds of thousands of rows, especially if you do not have an index on that column. As a general rule, you should not allow filtering by a column if that column is not part of an index. Let's see how we can accomplish this task. 

```lua
-- lua/user_module.lua
-- Hook function to remove the undesired filter capabilities from nodes
local function argument_filter(parent_entity, entity, column, operator)
    local parent = parent_entity or 'root'
    local blacklist = {
        root_comments_name_like = true,
        root_tasks_name_like = true,
        projects_comments_name_like = true
    }
    if blacklist[ parent .. '_' .. entity .. '_' .. column .. '_' .. operator ] then
        return false
    end
    return true
end
```

## Reacting to database events

!!! tip "The dirty secret: We’re all just building CRUD apps."
    [@iamdevloper](https://twitter.com/iamdevloper/status/455409190505562112)

Whether we admit it or not, most of the time, 90% of what an API does is CRUD, enforce access rights and validate input, and that is OK :)! Up to this point, we've shown how you can do all that. If it mostly concerns the actual data, PostgreSQL is very flexible and allows you to easily interact with it, PostgREST provides the bridge from HTTP to SQL and OpenResty acts as a router in front of everything and it gives you the possibility to inspect and alter HTTP requests and responses that are in-flight. 

However, even the most simple APIs usually have a couple of "paths" that need to interact with some other system and not only the specific data stored in the database. A classic example is sending an email on signup. The first thought is usually that you will have to do it inside a database trigger and actually you [can do that](http://brandolabs.com/pgmail), send an actual email. This shows just how versatile Postgres is. But you shouldn't, talking to remote systems is slow and you will be blocking for a good amount of time one database connection/process. Unless you are building a system with only a handful of users, avoid talking to remote systems from functions running in the database. Another possible way to implement this is by leveraging OpenResty and the ability to run custom logic at different stages of a HTTP request. In this specific case, before we send back the response to the client when he accesses `signup` endpoint, we could look at the response the database sent (and PostgREST forwarded) and if it was a success, we could run our custom function that sends the "welcome" email.

!!! info
    It's important to remember that when in the Lua land running inside OpenResty/Nginx, you have complete freedom, you can do whatever you could have done in Node/PHP/Ruby, you can talk to other systems, run additional queries, make requests to other APIs.

If you only have a handful of these type of cases then doing it in OpenResty, before or after the request reaches the database, is the path you should choose. It's just less moving parts.

But there is a 3rd way! This method allows far greater flexibility, decoupling and separation of concern. When you have to react to all kinds of database events and implement custom logic that talks to other systems or maybe execute some long running computation, you can use this pattern to decouple the main task from additional work that needs to happen. The trick here is to first recognize that the expensive computation you need to run (generate report, talk to remote system) is a thing that can be executed asynchronously from the main request, you don't need to actually send the email to the user before you reply to the request with "signup success", you can send the email a fraction of a second later. If you look carefully, you will notice that this pattern comes up often, a lot of the tasks you need to perform do not have to necessarily be executed before you respond to the API request. This is exactly where a [Message queue](https://en.wikipedia.org/wiki/Message_queue) is useful. Whenever an event occurs in your system (a user just signed up for your service), you send a message to this queue and let a completely separate system (usually a simple script) take care or performing the additional tasks.

While this sounds complicated and fragile it's actually neither. For most of the systems, this pattern can be easily implemented using an `events` table. Your triggers will insert rows in this table whenever an even occurs triggered by an API request. Another script will read rows one by one from this table and do the additional work. Here is an [article](https://blog.2ndquadrant.com/what-is-select-skip-locked-for-in-postgresql-9-5/) explaining how reliably do this using a table as a queue. You'll often hear that using the database as a queue is bad but this exact method [is used by Stripe](https://brandur.org/postgres-queues) and it works well for loads up to 100 events/s and most of the time that's all you need.

For simple things like sending emails the *table as a queue* works great and does not require additional components and if you can get away with it, don't complicate things, use it. But we all know that everyone wants live updates these days. It is next to impossible to do this with an `events` table. It would mean that every mutation in your database would have to be mirrored in this table. This is where the final piece of the puzzle comes in. 

I am going to do a magic trick now and pull a [RabbitMQ](https://www.rabbitmq.com/) our of my hat. Just like the other components in our stack (OpenResty/PostgREST/PostgreSQL), it's an immensely powerful, flexible and battle tested piece of tech. It will give us yet another integration point and among other things will completely solve the "real-time updates" problem for us. 

Before we get into that, we have not actually sent that "welcome" email yet? Let's do that.

Starter Kit already has everything in place to make sending messages from Postgres to RebbitMQ easy.
All we need to do now is to attach triggers to tables for which we want to monitor events/changes.

```sql
-- sql/data/users.sql
...
create trigger send_change_event
after insert or update or delete on data.users
for each row execute procedure rabbitmq.on_row_change();
```

Let's look at what that function is doing

```sql
-- sql/rabbitmq/on_row_change.sql
create or replace function rabbitmq.on_row_change() returns trigger as $$
  declare
    routing_key text;
    row record;
  begin
    routing_key := 'row_change'
                   '.table|'::text || TG_TABLE_NAME::text || 
                   '.event|'::text || TG_OP::text ||
                   '.user|'::text  || util.app_user_id()::text;
    if (TG_OP = 'DELETE') then
        row := old;
    elsif (TG_OP = 'UPDATE') then
        row := new;
    elsif (TG_OP = 'INSERT') then
        row := new;
    end if;
    perform rabbitmq.send_app_message('app_events', routing_key, row_to_json(row));
    return null;
  end;
$$ stable language plpgsql;
```

So whenever something happens to a row, this function will look take the row, turn it into JSON and generate a new message that will enter RabbitMQ. Before we look at where exactly that message ends up, we need to take a look at the `routing_key` since this is a very important part of what happens to the message when it is received by RMQ.

!!! info
    If you are completely new to the concept of *message brokers* and how they work, you can check out [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)

When a new signup event will occur, this will generate an event that will go through the message broker and every interested party can react to it. The message will look something like

```
row_change.table|users.event|INSERT.user|null
{
    "id":1,
    "firstname":"John",
    "lastname":"Smith",
    "email":"john.smith@gmail.com",
    "password":"encryptedpasshere",
    "user_type":"webuser",
    "created_on":"2017-02-20 08:56:44+00",
    "updated_on":null
}
```

The routing key tells us exactly what happened (a row got inserted in the users table) and the message payload contains that actual row.
This message will enter a topic exchange called `app_events`. As you can imagine, all kind of events will flow through that exchange. When we write a script that wants to send emails on signup, it does not mean that this script will receive every event and have logic to ignore the ones that do not matter to this script. Your script (message consumer) can tell a message broker what type of messages you are interested in and it will send you only the ones that match your specification. In this particular case we are interested only when rows are added to the users table, so we `bind` to this exchange using the following routing key

```
row_change.table|users.event|INSERT.#
```

If we wanted to monitor all events that happen on the users table, the binding key can be
```
#.table|users.#
```

or maybe we want to inspect all the events that were triggered by a specific user, in this case, the binding key would be

```
#.user|10
```

!!! info
    It is important to understand that the format of the routing key is not something hard coded. You are free to change it to suit your needs. You are also free to send the events to any exchange you like.

So at this stage, we have the logic in place so that whenever someone signs up, this will trigger an event that will result in a message entering RabbitMQ. Let's see how we can actually send the email.

You can implement this script in any language you like but just to show how simple this can be, we'll do it using a shell script, just because we can. We could cheat and use something like [Mailgun](https://www.mailgun.com/) but instead, we'll actually send the email using our own Gmail account.

```bash
#!/bin/bash

# requires the following command line executables to be installed
# https://github.com/rmt/amqptools
# http://caspian.dotconf.net/menu/Software/SendEmail/
# https://stedolan.github.io/jq/

BASEDIR=`realpath $(dirname $(realpath $0))/../`
source $BASEDIR/.env

GMAIL_USER=john.smith@gmail.com
GMAIL_PASSWORD=supperlongpassword
GMAIL_FROM="John Smith <john.smith@gmail.com>"

echo "starting"
amqpspawn -h localhost -u $RABBITMQ_DEFAULT_USER -p $RABBITMQ_DEFAULT_PASS \
    app_events "row_change.table|users.event|INSERT.#" --foreground | \
    while read routing_key file; do ( 

        FIRST_NAME=$(cat $file | jq -c -r '."firstname"')
        LAST_NAME=$(cat $file | jq -c -r '."lastname"')
        EMAIL=$(cat $file | jq -c -r '."email"')
        
        sendEmail -o tls=yes \
        -xu $GMAIL_USER \
        -xp $GMAIL_PASSWORD \
        -s smtp.gmail.com:587 \
        -f "$GMAIL_FROM" \
        -t "${FIRST_NAME} ${LAST_NAME} <${EMAIL}>" \
        -u "Welcome to our service" \
        -m "We hope you enjoy it"
        
        rm $file
    ) done
echo "done"

```

RPC CALL HERE TO SIGNUP

Did we just create a *microservice* :)? This script can run on completely separate hardware, decoupled from your main system. Another nice benefit is that event if the script is stopped or the hardware crashes because we specified `-q signup_events --durable`, RabbitMQ will hold on to all the signup events that happened in the meantime so when we restart the script, it will process the events retroactively.

## When all else fails, take full control

PostgREST and this starter kit will take you 95% of the way when building your API. You will get there in no time and with an almost trivial amount of code. However, there are situations when it's hard to implement some use-cases within the constraints of a PostgREST based project. This is a general problem with systems that try to automate API creation, there are cases when it feels like you are fighting the tool and not solving your problem. You don't have to make that sacrifice here. It is possible to take full control of the flow.

An example when an automated API creation tool does not quite provide the flexibility needed is the case of integrating a payment processor. Usually, these types of systems provide their own SDKs that you have to use and they generate quite a lot of back and forth with a remote system. Some services embed in their core code integrations with specific well know 3rd party systems (slack, stripe, etc.) but you don't have the freedom to integrate with anything you want, you are limited to maybe triggering a few webhooks here and there. 

Let's get back to our example. We've built our API (and frontend) and users are happy with it, it's time to get paid for our hard work. We'll charge our customers a one-time fee of $99 and we'll use Stripe for that. Our frontend uses REST for communicating with the backend, however when integrating with Stripe is convenient to use it's recommended flow and that basically means you have to process a form submission.

Your frontend will display a page with a button like described in the [Stripe docs](https://stripe.com/docs/quickstart#checkout). Once the user goes through the process of entering his credit card, Stripe will hand over control our system where based on a token, we create the customer and charge his credit card.

Now comes the interesting part, we hijack this a URL and handle the request ourselves instead of letting it reach PostgREST and the database.
```
-- nginx/conf/includes/charge_customer.conf
location /rest/rpc/charge_customer {
    content_by_lua_file charge_customer.lua
}

```


!!! tip
    I will be using lua directly to implement this custom endpoint but you are free you route this URL to any stack you chose. You can use your traditional stack alongside PostgREST to handle a few tricky bits and to your users, it will be indistinguishable.


Here is a script (which could use some error handling) that will accomplish the task.
Since we are taking over, we are responsible for checking the user is authenticated before making any additional work.


```lua
-- lua/charge_customer.lua

local jwt = require 'resty.jwt'
local ck = require 'resty.cookie'
local cjson = require 'cjson'

local jwt_secret = os.getenv('POSTGREST_JWT_SECRET')
local stripe_key = 'sk_test_xxxxxxxxxxxxxxxx'
local stripe_endpoint = 'https://api.stripe.com/v1'
local stripe_auth_header = 'Basic ' .. ngx.encode_base64(stripe_key ..':')

-- check the request to the endpoint is made by an authenticated user
local cookie = ck:new()
local session_cookie = cookie:get('SESSIONID')
local authorization = ngx.var.http_authorization
local token = session_cookie or ( authorization and authorization:gsub('Bearer ', ''))

local jwt_obj = jwt:verify(jwt_secret, token)
if jwt_obj and jwt_obj.valid then

    local user_id = jwt_obj.payload.user_id
    ngx.req.read_body()
    local args = ngx.req.get_post_args()
    local stripe_token = args.stripeToken
    
    -- interact with stripe
    -- we could have used a nicer lua lib https://github.com/leafo/lua-payments
    local http = require "resty.http"
    local httpc = http.new()

    -- save the customer in stripe
    local res = httpc:request_uri(stripe_endpoint .. '/customers', {
       method = "POST",
       headers = {
            ['Authorization'] = stripe_auth_header,
       },
       body = ngx.encode_args({
           ['metadata[user_id]'] = user_id,
           source = stripe_token
       })
    })
    local stripe_customer_id = cjson.decode(res.body)['id']
    --- local stripe_customer_id = 'cus_xxxxxxxxxxx'
    
    -- charge the client
    local res = httpc:request_uri(stripe_endpoint .. '/charges', {
        method = "POST",
        headers = {
            ['Authorization'] = stripe_auth_header,
        },
        body = ngx.encode_args({
            amount = 9900,
            currency = 'usd',
            description = 'Khumbu Icefall Service',
            customer = stripe_customer_id
        })
    })

    ngx.say('true')
else
    -- if the user is not authenticated, this page does not exist
    ngx.status = ngx.HTTP_NOT_FOUND
    ngx.exit(ngx.HTTP_NOT_FOUND)
end
``` 

You don't have to fight PostgREST and jump through hoops to accomplish complicated flows, you can just sidestep it completely in a few specific cases and write your own custom code.
