Tutorial Link: [Web API tutorial](https://dotnet.microsoft.com/apps/aspnet/apis)

ASP.Net project template is aliased by webapi creates the basic structure:
* **Controllers**: Classes with public functions exposed as HTTP endpoints
* Program.cs - Main function
* Startup.cs - services and HTTP request pipeline

You can use httprepl to chech the API-s endpoint and you can call them:
`httprepl <url>, ls, cd, get, post...`

## Controller
Is a public class with public methods called actions. You have to use `[APIController]` annotation for marking the class as controller. You can specify the route with `Route(api/[controller])` like annotation where the `[controller]` token is replaced by class name.

## Model 
Is a basic class with `{ get; set; }` functions and member variables.

## Service
Is a static class. In c# the static class can not be instantiated (can not use the `new` word for that type of class). Static methods can not access non static members in class.