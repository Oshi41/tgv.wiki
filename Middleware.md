# TGV Middleware Guide  

This document explains how middleware works in the **TGV project**, a C# ExpressJS-inspired framework. Middleware functions are central to TGV applications, enabling you to handle requests, responses, and errors efficiently.  

---

## What is Middleware?  

Middleware is a **function** that:  
- **Processes** the incoming request (`ctx`).  
- **Performs** an operation or modification.  
- **Optionally calls** the next middleware function (`next`) to continue processing the request.  
- **Handles exceptions** (`e`, `ex`, or `_`) during error stages.  

---

## Middleware Structure  

A middleware function in TGV follows this structure:  
```
public delegate Task Handle(Context context, Action next, Exception? e = null);
```

# Tasks Middleware Can Perform  

### 1. Execute Code  
Add logic or perform operations, such as authentication or logging.  

### 2. Modify Request or Response  
Update headers, add properties to the request (`ctx`), or send custom responses.  

### 3. End the Request-Response Cycle  
If your middleware sends a response, it must **not call `next()`**, as it ends processing.  

### 4. Pass Control  
Call `next()` to pass control to the next middleware. Without it, the request will sent default response.  

---

# Types of Middleware  

### 1. Application-Level Middleware  
Applies to all requests in the application.  

**Example:**  
```
app.Use(async (ctx, next, _) => {
    Console.WriteLine($"Request to: {ctx.Request.Path}");
    await next();
});
```

### 2. Router-Level Middleware  

Router-level middleware applies to a **specific router**.  

**Example:**  
```
var userRouter = new Router();
userRouter.Use(async (ctx, next) => {
    Console.WriteLine("Middleware for user routes");
    await next();
});
```

### 3. Path-Level Middleware

Applies to a specific endpoint.

**Example:**  

```
app.Get("/profile", async (ctx, next, _) => {
    ctx.Response.Headers["Custom-Header"] = "MyValue";
    await next();
});
```

### 4. Error-Handling Middleware

Handles errors when `ctx.Stage == HttpMethodExtensions.Error`. The `e` parameter contains the exception

**Example:**  
```
app.Error(async (ctx, next, e) => {
     Console.WriteLine($"Error: {e}");
     await ctx.Send(HttpStatusCode.InternalServerError);
});

```

### 5. Completing Middleware

Append handler to the special last queue. The queue uses following order: `Use()` => `METHOD()` => `After()` 

**Example:**  
```
app.After(async (ctx, next, _) => {
     Console.WriteLine($"Error: {e}");
     await ctx.Send(HttpStatusCode.InternalServerError);
});

```

### 6. Third-party middleware

Use third-party middleware to add functionality to TGV apps.

**Example:**  

```
using tgv_serve_static;
using tgv;


var app = new App();
app.ServeStatic(new StaticFilesConfig("C:/logs"));

```

Third-party middleware distributed via Nuget and may combine any of middleware above. Example below shows usage of static file serving for TGV app 

