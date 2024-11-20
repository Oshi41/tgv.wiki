# Static File Serving Middleware

This guide explains how to use the static file serving middleware in the TGV project, implemented in C# with ExpressJS-like functionality. Follow this step-by-step manual to configure and use the middleware effectively.

---

## **Purpose**
The static file serving middleware enables your application to serve static files (like `.html`, `.css`, `.js`, or log files) from a specified directory. It ensures secure access to files only within the given folder and its subfolders. Available on [NuGet](https://www.nuget.org/packages/tgv-serve-static/).

---

## **Usage**

```
using tgv_serve_static;
using tgv;

var app = new App();
app.ServeStatic(new StaticFilesConfig("C:/server/www/static"));
```

## Serving Default File
If a URL doesn't specify a file, the middleware serves index.html:

```
http://localhost:3000/ -> C:/server/www/static/index.html
http://localhost:3000/info.html -> C:/server/www/static/info.html
```
