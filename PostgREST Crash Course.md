# PostgREST Crash Course
Assuming you have the stack up and running, here are the basic api calls.
For more in-depth reference check PostgREST [tutorials](https://postgrest.com/en/stable/tutorials/tut0.html) and the [api reference] (https://postgrest.com/en/stable/api.html)

**Note**: by default in the starter kit, we have a uri prefix `/rest` compared to the PostgREST docs

Get one item
```bash
curl http://localhost:8080/rest/items/1
```

Get a filtered list of items
```bash
curl http://localhost:8080/rest/items?id=gt.1
```

Specify the list of columns to return
```bash
curl http://localhost:8080/rest/items?id=eq.1&select=id,name
```

Embed related entities
```bash
curl http://localhost:8080/rest/items?id=eq.1&select=id,name,subitems(id,name)
```

Apply filters to the embedded items (the filters work on the second level, i.e the list of items returned won't be afected by filters applied to subitems)
```bash
curl http://localhost:8080/rest/items?id=eq.1&select=id,name,subitems(id,name)&subitems.name=like.%subitem%
```

Insert one item and return it's id
```bash
curl -s -X POST \
-H 'Prefer: return=representation' \
-d '{"name":"New Item"}'  \
http://localhost:8080/rest/items?select=id
```

Usually requests will need to be authenticated so you'll also need to send the needed header
```bash
-H "Authorization: Bearer $JWT_TOKEN" 
```

Update one item (as an authenticated user)
```bash
curl -s -X PATCH \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
-d '{"name":"Updated name"}'  \
"http://localhost:8080/rest/items/id?select=id,name"
```

Delete one item (and get back it's details before deleting it)
```bash
curl -s -X DELETE \
-H "Authorization: Bearer $JWT_TOKEN" \
-H 'Prefer: return=representation' \
"http://localhost:8080/rest/tasks?id=eq.1&select=id,name"
```

Notice how this time we used `id=eq.1` instead of `/items/1`, they are equivalent.
