Routing refers to how an application’s endpoints (URIs) respond to client requests.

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