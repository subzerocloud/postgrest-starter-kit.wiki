
## REST

At the heart of Sub0 sits [PostgREST](http://postgrest.com) and as such, the REST interface is actually the same as the one exposed by PostgREST.
What Sub0 does is put a proxy in front of PostgREST in order to be able to have control of the url prefix of the api, cache responses and provide a mechanism to restrict which columns are available for filtering plus a lot of other usefull features that are not the target of PostgREST. Other then that, anything describe in the PostgREST documentation, you can trust it's available in Sub0. Rather then maintaining duplicate documentation here, you can consult the [exelent docs](http://postgrest.com/en/v0.4/api.html) that PostgREST provides.
The only thing to remember is that whenever you see a url like `/people`, it's equivalent in a default Sub0 installation is `/rest/people` (but you can change that if you like)

Let's just check a few examples:

**Get the projects of a specific client and all the active tasks for them**
```sh
curl -s -G -X GET \
-H "Authorization: Bearer $JWT_TOKEN" \
http://localhost:8080/rest/projects \
--data-urlencode select="id,name,client_id,tasks{id,name}" \
--data-urlencode client_id="eq.1" \
--data-urlencode tasks.completed="eq.false"  | \
python -mjson.tool
```

**Add a client and return it's new id and created_on field**
```sh
curl -s -X POST \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
-d '{"name":"Google","address":"Mountain View, California, United States"}'  \
http://localhost:8080/rest/clients?select=id,created_on | \
python -mjson.tool
```

**Update a projects's name**
```sh
curl -s -X PATCH \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
-d '{"name":"Updated name"}'  \
"http://localhost:8080/rest/projects?select=id,name,created_on,updated_on&id=eq.1" | \
python -mjson.tool
```

**Delete a task**
```sh
curl -s -X DELETE \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
"http://localhost:8080/rest/tasks?select=id,created_on&id=eq.1" | \
python -mjson.tool
```

!!! info
    If you run the request above, you will get an error telling you: 

    `Key is still referenced from table "task_comments"`

    This is another example of a safetey net the database gives you when you leverage it's features, it will not let you corrupt your data by accident. We will have to be specific using `ON DELETE` what happens to related comments when a task is deleted. It might seem annoying at first but this strictness will save you a lot of headake in the long run.

