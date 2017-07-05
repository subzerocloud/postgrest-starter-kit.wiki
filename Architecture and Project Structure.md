# Architecture and Project Structure

From the architecture point of view, this setup tries to leverage the powerful features already present in the stack instead of implementing everything on one particular place (and in one particular language). You might ask your self "who does that, why the headache of multiple languages in one stack" but it'll say ... "you do, you've been doing that for a while and actually liking it" :)

Think of how you usually implement a web page, you start with some HTML and define an overall structure, then you add some CSS to style it, then you bring in Javascript to add interactivity. How would the amount of work you need to do change (how much more complicated the code would be) if you for example tried to style everything in HTML or what if you tried to do everything in Javascript, create dom nodes and style them, it wouldn't be very nice, would it? :) (I do know that React ecosystem is actually trying to do that, and there is a logic there, but they still had to invent JSX)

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


