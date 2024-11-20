This document provides a simple guide to understanding and implementing routing in the TGV project. The routing system is built quite similar to ExpressJS concepts, designed to handle HTTP requests efficiently.

## What are Routes?

In TGV, routes are endpoints that process HTTP requests. Each route combines a path and a request method (e.g., GET, POST).

#### Route Path:
The route path determines how incoming URLs are matched. TGV converts these paths into regular expressions (regex) for flexibility and precision.

## Parsing Rules for Route Paths
TGV uses the following syntax rules for parsing route paths into regex expressions:

1. `*` (Wildcard)
     * Matches any value, including nested paths.
     * Example:\
       Route: `*`\
       Matches: `/`, `/path`, `/nested/path`
2. `:param` (Parameter Template)
    * Denotes a dynamic segment in the route.
    * The parameter name starts with `:`.
    * Matches any value and stores it as a parameter by name.
    * If the parameter is at the end of the string, it may also appear in the query string.
    * Example:\
Route: `/:userId`\
Matches: `/123`, `/user42`, `?userId=456`\
Captures: `userId = 123`, `userId = 42`, or `userId = 456`
3. string or regex Expression
    * Matches a specific string or regex pattern.
    * Useful for fixed segments or advanced pattern matching.
    * Example:\
Route: `/abc123`\
Matches: `/abc123`
    * Example with regex:\
Route: `/\\d+`\
Matches: `/123`, `/456` (digits only)

## Defining Routes

### Example 1: Fixed Path

```
app.Get("/hello", async (ctx, next, _) => {
    await ctx.Text("world");
});
```
* Matches `/hello`
* Sends `world` as the response.

### Example 2: Wildcard Route
```
app.Get("*", async (ctx, next, _) => {
    res.send("Catch-All Route");
});
```
* Matches any path (e.g., `/test`, `/random`) and sends `Catch-All Route`.

### Example 3: Parameterized Route with possible Query String Parameter
```
app.Get("/:username", async (ctx, next, _) => {
    var user = ctx.Parameters["username"]; // Captures the dynamic part of the route
    await ctx.Text($"Hello, {user}!");
});
```
* Matches `/john`, `/jane`, `/?username=james`
* Captures username and returns `Hello, [username]!`.












To achieve this App class introduces multiple methods:

# Route methods

### Get
```
app.Get('/users', async (ctx, next, err) => {
    await ctx.Json(allUsers.OrderBy(x => x.Name));
});
```


> GET /users HTTP/1.1


>> 200 OK
>>```
>>[
>>   {"Name": "User1" ...},
>>   ...
>>   {"Name": "UserLast" ...},
>>]
>>```
 
### Post | Put
```
async Task Handle(Context ctx, Action next, Exception? _)
{
   var user = await ctx.Body<User>();
    if (allUsers.Any(x => x.Id == user.Id) {
       await ctx.Send(HttpStatusCode.BadRequest);
       return;
    }
   allUsers.Add(user);
   await ctx.Send(HttpStatusCode.OK);
}

app.Post('/users/create', Handle);
app.Put('/users/create', Handle);
```


> POST /users/create HTTP/1.1

or

> PUT /users/create HTTP/1.1
>```
>{
>  Id: "123456-abcd-abcd-123456",
>  "Name": "John",
>}
>```

>> 200 OK

or 

>> 400 Bad Request

## Delete
_DELETE request does not contain body, so all the information should be passed through URL_
```
app.Delete('/users/delete/:id', async (ctx, next, err) => {
    var id = context.Parameters["id"];
    var user = allUsers.FirstOrDefault(x => x.Id == id);
    if (user == null) {
       await ctx.Send(HttpStatusCode.NotFound);
       return;
    }
   allUsers.Delete(user);
   await ctx.Send(HttpStatusCode.OK);
});
```

> DELETE /users/delete/123456-abcd-abcd-123456 HTTP/1.1

>> 200 OK

or 

>> 404 Not Found

### Patch
```
app.Patch('/users/rename/:id', async (ctx, next, err) => {
    var newName = await ctx.Body();
    var id = context.Parameters["id"];
    var user = allUsers.FirstOrDefault(x => x.Id == id);
    if (user == null) {
       await ctx.Send(HttpStatusCode.NotFound);
       return;
    }
   user.Name = newName;
   await ctx.Send(HttpStatusCode.OK);
});
```

> PATCH /users/delete/123456-abcd-abcd-123456 HTTP/1.1
> Edward

>> 200 OK

or 

>> 404 Not Found