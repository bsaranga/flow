# Flow

**A function-oriented, HTML-native, HTMX-first web application framework for .NET.**

Flow challenges the conventional architecture of web applications by removing unnecessary abstractions between HTTP requests, application logic, and HTML responses.

> A web application is a collection of composable functions. HTTP requests invoke functions, functions invoke other functions, and functions return HTTP responses or HTML representations of application state.

There are no controllers, page models, view models, template engines, or frontend component frameworks. You write ordinary C# functions and ordinary HTML files.

## Why Flow

| Conventional stack | Flow |
|---|---|
| Controllers & action methods | Functions (`Handler` delegates) |
| Razor / template languages | Plain HTML files + explicit DOM binding |
| Client-side SPA frameworks | HTMX for server-driven interactions |
| Kestrel / ASP.NET Core | Watson Webserver (replaceable via adapter) |
| Middleware class hierarchies | Function composition |

## Core principles

1. **Functions are the universal abstraction.** Routes, middleware, and reusable behavior are functions.
2. **HTML is the view.** HTML files define structure and presentation; they remain valid, previewable HTML.
3. **No templating language.** No Razor, no JSX, no custom syntax in HTML.
4. **No controller architecture.** HTTP routes map directly to executable functions.
5. **Server-driven interactions.** The server owns application state and produces HTML.
6. **HTMX is first-class.** The framework understands HTMX request and response semantics natively.
7. **Minimal abstractions.** Solve real infrastructure problems without inventing concepts.
8. **No mandatory ASP.NET Core dependency.** Works without ASP.NET Core or Kestrel.
9. **Explicit over magical.** Binding and composition are easy to understand and debug.
10. **Progressive enhancement.** Every app works with normal HTTP navigation, without HTMX.

## Intended API (target)

```csharp
using Flow;

var app = FlowApp.Create();

app.StaticFiles("/assets", "Public");

app.Get("/", Home);
app.Get("/users/{id}", UserProfile);
app.Post("/users", CreateUser);

app.Run();
```

A handler is just a function:

```csharp
static async ValueTask<Response> Home(Request request, CancellationToken ct)
{
    var user = await CurrentUser(request, ct);
    var page = Views.LoadDocument("Home.html");

    page["#content"].ReplaceWith(Dashboard(user));

    return Results.Html(page);
}
```

Components are ordinary HTML fragments bound from C#:

```html
<!-- Views/UserCard.html -->
<article class="user-card">
    <h2 data-field="name"></h2>
    <p data-field="email"></p>
</article>
```

```csharp
static HtmlFragment UserCard(User user)
{
    var html = Views.LoadFragment("UserCard.html");
    html.Bind(new { name = user.Name, email = user.Email });
    return html;
}
```

Middleware is function composition — no special base classes:

```csharp
Handler RequireAuthentication(Handler next) => async (request, ct) =>
{
    var user = await Authenticate(request, ct);
    return user is null
        ? Results.Redirect("/login")
        : await next(request.WithUser(user), ct);
};

app.Get("/dashboard", RequireAuthentication(Dashboard));
```

## Technology

| Area | Choice |
|---|---|
| Runtime | .NET 10 |
| Language | C# |
| Default HTTP server | [Watson Webserver](https://github.com/jchristn/WatsonWebserver) (replaceable adapter) |
| HTML parsing | [AngleSharp](https://anglesharp.github.io/) |
| Browser interaction | [HTMX 2.x](https://htmx.org/) |
| Testing | xUnit |

Application code never references Watson types. Servers plug in through a small `IHttpServerAdapter` contract, so swapping transports does not change routes, handlers, HTML, or HTMX code.

## Project status

**Proposed — ready for initial implementation.** No runtime code has been written yet.

The full technical design, programming model, security requirements, milestones, and definition of done live in **[ADR.md](./ADR.md)** — the single architectural source of truth for this project.

Planned milestones:

1. Foundation (Request/Response/Handler, routing, Watson adapter)
2. Function composition & pipelines
3. HTML engine (documents, fragments, templates, binding)
4. Declarative data binding
5. HTMX integration
6. Static files & production readiness
7. TodoApp reference application

## Repository layout (planned)

```text
Flow/
├── src/
│   ├── Flow/                    # Public facade
│   ├── Flow.Core/               # Request, Response, Handler, Router, Pipeline
│   ├── Flow.Html/               # HTML documents, fragments, binding
│   ├── Flow.Htmx/               # HTMX request/response support
│   ├── Flow.Server.Abstractions/
│   └── Flow.Server.Watson/
├── tests/
├── samples/                     # HelloWorld, TodoApp, FunctionComposition
└── docs/
```

## Non-goals

Flow is not an MVC framework, a React/Vue/Angular replacement, a JSON-first API framework, an ORM, a DI container, or a general-purpose templating engine. See [ADR.md](./ADR.md) for the full non-goals list.

## License

MIT (recommended).
