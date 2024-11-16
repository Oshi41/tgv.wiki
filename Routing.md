Routing refers to how an application’s endpoints (URIs) respond to client requests.

To achieve this App class introduces multiple methods:

# Redirecting methods

### Get
Simple example below send users sorted by Name in JSON fomat
```
app.Get('/users', async (ctx, next, err) => {
    await ctx.Json(allUsers.OrderBy(x => x.Name));
});
```

GET /users HTTP/1.0

```
[
  {"Name": "User1" ...},
   ...
  {"Name": "UserLast" ...},
]
```
 