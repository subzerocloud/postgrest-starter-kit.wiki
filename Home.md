# WORK IN PROGRESS


# Overview

So what is this? Isn't PostgREST supposed to be just a binary that you connect to your database and you instantly get a REST api? Why the starter kit?
Yes, that is all true, and for simple usecases, particularly in cases where you want to expose some data for reading, but if you want completely replace your backend stack then things are a little more complicated. 

Just after the immediate excitement for all the great things PostgREST brings, you are immidateley faced with a big list of questions that you are not really sure how to solve (and you did know the answer for them in your old MVC stack). For this reason, many people just assume that PostgREST is only good for prototyping, I assure you it's not just for that, it's a very strong candidate for production. Here are the list of things this starter kit will solve for you if you decide to use PostgREST

- Easy to setup dev environment using docker
- Standardized directory structure
- Debugging and live code reloading
- Authentication/authorization flow that is easy to adapt
- Unit and integration tests infrastructure
- Reverse proxy configuration with predefined hooks in lua where you can add custom logic at every step of the HTTP request
- Scripts and tools to setup a CI/CD pipeline

Any project that aims to go for production will eventually need all these things (and i bet sooner then later) so it's better to just start with a setup that has this.

Since this starter kit packs a lot of functionality, it's obvious that it's a little bit more complicated then a promise of a single binary but the upside is that this can completely cover your backend needs. However, the biggest production boost this setup gives you (on top of what PostgREST already does) is the ability to work with code that lives in the database (tables/views/stored procedures/rules) just as you work with scripts in other interpreted languages, you just save a file and then you can just check the result.


# Installation

Install [Docker](https://www.docker.com/community-edition) for you platform.

Clone the repo and launch the app:

```bash
git clone --single-branch https://github.com/subzerocloud/postgrest-starter-kit example-api
cd example-api                  # Change current directory to the newly created one
docker-compose up -d            # Launch Docker containers
```

The API server will become available at [http://localhost:8080/rest](http://localhost:8080/rest).
Try a simple request

```bash
curl http://localhost:8080/rest/items?id=eq.1
```

Now install the developer tools that help you in your development process
Find the [latest release](https://github.com/subzerocloud/devtools/releases/) version.<br />
Download the binary and place it in your `$PATH`<br />
Sample commands for Mac with the release v0.0.9
```bash
  wget https://github.com/subzerocloud/devtools/releases/download/v0.0.9/subzero_devtools-macos-v0.0.9.gz
  gunzip subzero_devtools-macos-v0.0.9.gz
  chmod +x subzero_devtools-macos-v0.0.9
  mv subzero_devtools-macos-v0.0.9 /usr/local/bin/
  ln -s /usr/local/bin/subzero_devtools-macos-v0.0.9 /usr/local/bin/sz
```

In the root folder of your project run the command
```
sz
```

You should see a screen like this
![DevTools](https://github.com/subzerocloud/devtools/blob/master/screenshot.png?raw=true "DevTools")

From now one, we'll always have this running when iterating on our project

# Architecture and Project Structure

From the architecture point of view, this setup tries to leverage the powerful features already present in the stack instead of implementing everything on one particular place (and in one particular language). You might ask your self "who does that, why the headache of multiple languages in one stack" but it'll say ... "you do, you've been doing that for a while and actually liking it" :)

Think of how you usually implement a web page, you start with some HTML and define an overall structure, then you add some CSS to style it, then you bring in Javascript to add interactivity. How would the amount of work you need to do change (how much more complicated the code would be) if you for example tried to style everything in HTML or what if you tried to do everything in Javascript, create dom nodes and style them, it wouldn't be very nice, would it? :)

This unfortunately is how things are on the backend. People chose one language/framework and then implement everything there.

Why not leverage the capabilities of Nginx as an integration point and use it for routing requests based on custom runtime logic or have it handle caching or rate limiting?

Why not use PostgreSQL more then a dumb data store, need to ask a complicated question of your data, create a view or a stored procedure. Need to take an action like sending an email on signup, have a trigger add a message to a (RabbitMQ) queue to later process it. Need to define complicated rules for who can access what data ... isn't this a core database feature? Why not use the database role system to define those rules with simple semantics that are consistently enforced no matter the access path. It might sound complicated but the reduction in boiler plate code is dramatic. The reduction of potential bugs is also very substantial, not only there is much less code for bugs to hind in, the remaining code is mostly declarative in nature. You'll be defining your api and not writing them, subtle but important difference.

Let's now look at the directory layout of a project

```bash
.
├── docker-compose.yml        # Defines Docker services, networks and volumes
├── .env                      # Project configurations
├── openresty                 # Reverse proxy configurations and Lua code
│   ├── lualib                
│   │   └── user_code         # Application Lua code
│   ├── nginx                 # Nginx files
│   │   ├── conf              # Configuration files
│   │   └── html              # Static frontend files
│   ├── tests                 # Mocha based integration tests
│   │   ├── rest              # REST interface tests
│   │   └── common.js         # Helper functions
│   ├── Dockerfile            # Dockerfile definition for production
│   └── entrypoint.sh         # Custom entrypoint
├── postgrest                 # PostgREST 
│   └── tests                 # Simple bash based integration tests
└── db                        # Database schema source files and tests
    ├── src                   # Schema definition
    │   ├── data              # Definition of source tables that hold the data
    │   ├── api               # Api entities avaiable as REST endpoints    
    │   ├── libs              # A set of useful functions
    │   ├── roles             # Application level roles and their privileges
    │   ├── sample_data       # A few sample rows
    │   └── init.sql          # Schema definition entry point
    └── tests                 # pgTap tests

```

The first thing to look at is the docker-compose.yaml file, it's the place where all components in the stack and relations between them are defined.
You'll notice that each component also has a top level directory where you'll find everything related to the configuration of that component and the code that lives within it. 
The components here are also listed in the order of how a request flows through them (openresty -> postgrest -> db).
Each component has a `test` directory where tests specific to them are placed.

#### OpenResty
There are a few interesting directories here, `nginx/html` has the most obvious purpose, that is where you put your the static assets for your frontend. Then you have `lualib/user_code`. This is where you'll place your lua code that that will run in the proxy. This code will be very lightweight, simple functions that implement some actions before or after the request goes to the database. `nginx\conf` is the more "heavy" of the bunch. If you look inside it you'll see a lot of files in a nested structure. Don't worry, you won't have to touch them, they are already setup to be enough for 90% of applications but whenever you need something custom, the full configuration is there. All of the nginx configuration could have been implemented in a single file but we've chosen to break it up into separate files to allow for easy merging of changes from the upstream (this project). When you want to add custom configurations, you add your file (and not change an existing one) and this eliminates merge conflicts. If you are curious, you can take a more careful look at the config, but you don't really need to for now to be productive.

#### PostgREST
The only thing inside the this component directory are the tests since besides the configuration which is done through env vars in the docker-config.yml file, there is not much PostgREST needs. Tests are also very lightweight and implemented in bash, just to show that you don't need complicated setup to run a few simple tests for it (we do however implement more heavy tests in opneresty and db components).

#### PostgreSQL (db)
This is where the bulk of your logic will be. The sql (or any other upported language) will be executed using `psql`, thus we have at our disposal it's meta commands, specifically we leverage the `\ir` (include relative) to break up our code into multiple files. The entrypoint is the `init.sql` file, it includes all other (top level) modules. The `init.sh` can be used to add custom configuration to PostgreSQL instance at boot time. We use it to configure detailed query logging.

Since the entrypoint is one script and the order in which code is included and executed is driven by `\ir` commands, the folder structure here is completely up to you. We think that this structure works quite well. 
First you have your `data` directory and usually you have a corresponding schema in the database to match the directory. This is where you will place the definitions of your tables and indexes. These is the sensitive area where you need to be careful when doing migrations (we'll look at it later) that's why we think it's better to separate these definitions in their own directory and schema.
Every other directory/schema will have just code/logic comprised of views, stored procedures, roles and their privileges, code that can be safeley deleted and recreated (almost like uploading new version of the files) without the risk of damaging the main data.
Then there is the `api` directory (with the matching schema).
This is the schema that we'll be exposing as http endpoints. Every entity in this schema will be available as an HTTP endpoint. Although it's possible to define here tables directly you want to decouple your internal models from the api, that's why we have the `data` schema where we store our tables and then we have views in the `api` schema that draw data from those tables, even though most of them are "mirrors" of those tables.
Through out your view/stored procedures definitions you'll find cases where you can extract particular logic in a separate function.
Those functions belong in the `libs` directory. You'll also want to namespace them using schemas. 



# HTTP Request Flow
A picture worth a thousand words

The first component in that stack that an HTTP request reaches is OpenResty (Nginx + Lua).
The main job of openresty is to route requests and give you the possibility to alter the shape of the request (and response on the way back) while it's in flight between the browser and PostgREST. Within Openresty, the request flows through a few subcomponents, don't worry, all of this happens in memory and is very efficient.
Assuming the request is a api call, it first reaches the `/rest` location. The only thing this subcomponent does is to set the CORS headers if needed and then route the request to `/internal/rest`. This is however the place where you would place additional custom configuration like rate limiting, access control and other check you want to run before the request is sent for processing. You can do that by adding the custom configuration in a new file that is placed in `openresty/nginx/conf/includes/http/server/locations/rest/` directory.
Once request passes the first location, it ends up in `/internal/rest`. This is where the most work inside openresty happens. On the way to the database, withing this location we make a call to `hooks.on_rest_request()` lua function. You can find it's definition in `openresty/lualib/user_code/hooks.lua` and it's being called in `openresty/lualib/user_code/internal_rest_rewrite_phase.lua`.
You can use this hook to execute complex logic against the current request. For example you can check that a particular endpoint is called only by authenticated users (instead of letting it reach the database in anonymous state and waste a few cpu cycles) or you can make sure that you accept delete/update calls only to single rows using the primary key (because by default postgrest allows you to delete multiple/all rows in a table). You can even call external systems or run queries against your db if you need to.
After the request passes through the `/internal/rest` location it's handed to `upstream postgrest` subcomponent that is responsible of forwarding it to PostgREST. In the upstream configuration it's possible to tune connection parameters between openresty and postgrest, for example the number of concurrent connections to keep alive for better efficiency.

Once the request leaves OpenResty, it reaches PostgREST. There is not much you can configure here not much to explain except this is the component that will translate the HTTP request to a SQL query and execute it against the database. This is not to say that it's a less important part of the stack, it's arguably the component that allows the possibility of this stack existing.
Each HTTP call that reaches PostgREST will result in SQL query that is executed within a transaction. Before running that query, PostgREST will set some context like the current authenticated users so that the database knows which policies to enforce and also set some database variables with some header values so that you can use them in your stored procedures/triggers/views if you need to have custom logic based on that (for example log the ip of each call).

While PostgREST is the component that enables this architecture, the power-horse that does all the heavy lifting (or should i say power elephant) is PostgreSQL.
The main query that PostgREST sent over will be against one of the entities in the `api` schema. Even before doing any work, the database will check if the current user even has rights to run that query and access the api entity. Assuming he has those privileges set, the definition of the view (which is basically a query) in the api schema will be executed to request the data from the underlying source tables that live in the `data` schema. At this point the Row Level Security (RLS) policies kick in and make sure the users sees only the rows he is supposed to see and not the entire table. Although all the rows live in the same table, to the use it will seem as if he has his own table with his private rows. Then those rows are handed over to the view and then the additional filters the the original HTTP request sent will be applied.
After this explanation, you might think that this is very inefficient, all the those stages between the api entity and the source tables. However this is only a mental model, how to think about the way the query is executed in the database. This is not they way it actually happens. PostgreSQL query planer/optimizer will take all those steps, grants, query conditions, view condition , RLS rules, combine them all together and basically make one single query and execute it in one step, it's smart like that :).
Once the all the rows are in memory (again, mental model, not strictly true) the rows will be encoded as JSON and returned to PostgREST.
PostgREST, will just take that reply from the database and forward it back to OpenResty.
On the way back to the client, the response will flow back mostly the same way the request came in, it will go through the upstream subcomponent then end up in `/internal/rest` location.
We've defined a lua hook here to give you the chance to interact with the response on the way back.
Again you can make any call to an external system here, you can add additional headers to the response in the `hooks.before_rest_response()`.
Also within that hook, you can decide if you want to even alter the response body (json payload).

This was the last step, after you've had the chance to interact with the response, it's sent back to the client (the browser).



# PostgREST Crash Course
# Iterative Development Workflow
# Athentication / Authorization Flow
