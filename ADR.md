# Flow — Unified Architecture Decision Record & Implementation Proposal

**Project codename:** Flow  
**Status:** Proposed — Ready for initial implementation  
**Target runtime:** .NET 10  
**Language:** C#  
**Primary paradigm:** Function composition  
**Default HTTP server:** Watson Webserver (replaceable via adapter)  
**HTML parser:** AngleSharp  
**Frontend interaction:** HTMX 2.x  
**License recommendation:** MIT

> This document is the single architectural source of truth for Flow. It merges the original technical proposal with the HTTP server architecture decision (formerly a separate ADR) into one unified ADR.

---

# 1. Project vision

Flow is a lightweight, function-oriented web application framework for .NET.

It challenges the conventional architecture of web applications by removing unnecessary abstractions between HTTP requests, application logic, and HTML responses.

The central premise is:

> A web application is a collection of composable functions. HTTP requests invoke functions, functions invoke other functions, and functions return HTTP responses or HTML representations of application state.

Flow does not introduce controllers, page models, view models, template engines, or frontend component frameworks.

Instead, it provides a small set of primitives that allow developers to build complete web applications using:

- C# functions for application logic.
- Ordinary HTML files for views and components.
- HTML attributes and IDs for data binding.
- HTMX for server-driven browser interactions.
- HTTP as the application communication protocol.
- Function composition for middleware, authentication, authorization, and execution pipelines.

## 1.1 Core principles

1. **Functions are the universal abstraction.** Routes, middleware, application operations, and reusable behavior are functions.
2. **HTML is the view.** HTML files define the structure and presentation of the application.
3. **No templating language.** HTML files must remain valid, independently usable HTML.
4. **No controller architecture.** HTTP routes map directly to executable functions.
5. **Server-driven interactions.** The server owns application state and produces HTML representations.
6. **HTMX is a first-class citizen.** The framework understands HTMX requests and response semantics natively.
7. **Minimal abstractions.** The framework should solve real infrastructure problems without introducing unnecessary concepts.
8. **No mandatory dependencies on ASP.NET Core.** Flow must work independently of ASP.NET Core and Kestrel.
9. **Explicit over magical.** Binding and function composition should be easy to understand and debug.
10. **Progressive enhancement.** Every application must remain usable through normal HTTP navigation without requiring HTMX.

# 2. Non-goals

Flow is not intended to be:

- An MVC framework.
- A replacement for React, Vue, or Angular as a client-side application framework.
- A JSON-first API framework.
- A replacement for Entity Framework or other database technologies.
- A dependency injection container.
- A general-purpose HTML templating engine.
- A full-stack JavaScript framework.
- A frontend build system.

JSON APIs, WebSockets, SSE, authentication providers, and database integrations may be supported through optional extensions.

The initial implementation should prioritize server-rendered HTML applications.

# 3. Technology choices

| Area | Technology | Reason |
|---|---|---|
| Runtime | .NET 10 | Current LTS baseline |
| Language | C# | Primary application language |
| Default HTTP server | Watson Webserver | Open-source, managed .NET HTTP server; replaceable via adapter |
| HTML parsing | AngleSharp | HTML5-compliant DOM implementation |
| Browser interaction | HTMX 2.x | HTML-driven server interactions |
| Async model | Task / ValueTask | Native .NET asynchronous execution |
| Testing | xUnit | Unit and integration testing |
| Logging | Microsoft.Extensions.Logging abstractions, optional | Interoperability without requiring ASP.NET Core |

The framework must not reference Microsoft.AspNetCore.* packages.

Microsoft.Extensions.* packages may be used selectively where they provide useful general-purpose abstractions without introducing an ASP.NET Core runtime dependency.

## 3.1 HTTP server architecture

Flow must not be coupled to a particular HTTP server implementation.

The framework ships with **Watson Webserver as its default HTTP server**, but the server implementation must be replaceable through a small, well-defined adapter interface.

This allows users to run the same Flow application on Watson or integrate another HTTP server implementation without changing routes, handlers, HTML composition, or application logic.

### Design principles

- Watson Webserver is the default, out-of-the-box server.
- No dependency on Kestrel or ASP.NET Core.
- HTTP server-specific code lives in a dedicated adapter package.
- The core framework only understands Flow's own HTTP request and response abstractions.
- Alternative server implementations can be provided by the framework or third parties.
- Switching servers must require configuration changes, not application rewrites.

All application functionality must remain independent of Watson-specific types.

Introduce an internal HTTP server adapter interface:

```csharp
internal interface IHttpServerAdapter : IAsyncDisposable
{
    Task StartAsync(
        Func<IncomingRequest, CancellationToken,
            ValueTask<OutgoingResponse>> handler,
        ServerOptions options,
        CancellationToken cancellationToken);

    Task StopAsync(CancellationToken cancellationToken);
}
```

The adapter is responsible for:

- Accepting incoming HTTP connections.
- Translating HTTP requests into Flow's `IncomingRequest`.
- Invoking the Flow request pipeline.
- Writing Flow's `OutgoingResponse` to the underlying connection.
- Handling connection lifecycle and cancellation.
- Exposing server configuration such as host, port, TLS and request limits where supported.

It must not contain routing, application logic, HTML rendering, HTMX handling, or other framework-level behavior.

### Default implementation: Watson Webserver

`Flow.Server.Watson` is the default server adapter.

A standard Flow application should work without the developer having to select or configure a server implementation explicitly.

Conceptually:

```csharp
var app = FlowApp.Create();

app.Get("/", Home);

await app.RunAsync();
```

The default server is Watson Webserver.

The framework should also allow explicit server selection:

```csharp
var app = FlowApp.Create();

app.UseServer<WatsonServerAdapter>();

app.Get("/", Home);

await app.RunAsync();
```

The exact public API should be finalized after validating the selected Watson Webserver package and its current APIs.

Keep all Watson-specific code inside `Flow.Server.Watson`. The application and core packages must not reference Watson.

The adapter must be integration-tested independently.

### Supporting alternative servers

Alternative adapters should be independently implementable.

For example, a third-party developer should be able to create a package such as:

```text
Flow.Server.Custom
```

and implement the server adapter contract without modifying Flow.Core.

Potential implementations include:

- Watson Webserver — default implementation.
- A custom lightweight HTTP server.
- Other open-source .NET HTTP server implementations.
- An adapter for an existing hosting environment, if it can satisfy the transport contract.

The framework should not assume that every server supports every optional capability. Features such as TLS termination, WebSockets, HTTP/2, or advanced connection management may differ between implementations. The adapter contract and capability model should make such differences explicit.

### Dependency boundaries

```text
                 Flow Application
                        |
                        v
                   Flow.Core
                        |
                        v
              HTTP Server Abstractions
                        |
             +----------+----------+
             |          |          |
             v          v          v
          Watson     Custom     Other
          Adapter    Adapter    Adapter
             |          |          |
             v          v          v
          Watson     Custom     Other
          Webserver  Server     Server
```

Flow.Core must never reference Watson or any other concrete server package.

Only the corresponding adapter package may reference its underlying server implementation.

This separation is an architectural requirement, not merely an implementation convenience.

# 4. Solution architecture

Create a multi-project .NET solution:

```text
Flow/
│
├── src/
│   │
│   ├── Flow/
│   │   └── Public application facade
│   │
│   ├── Flow.Core/
│   │   ├── Request.cs
│   │   ├── Response.cs
│   │   ├── Handler.cs
│   │   ├── Route.cs
│   │   ├── Router.cs
│   │   ├── Pipeline.cs
│   │   └── RequestContext.cs
│   │
│   ├── Flow.Html/
│   │   ├── HtmlDocument.cs
│   │   ├── HtmlFragment.cs
│   │   ├── HtmlTemplate.cs
│   │   ├── HtmlBinding.cs
│   │   ├── HtmlComposer.cs
│   │   ├── HtmlRenderer.cs
│   │   └── HtmlTemplateCache.cs
│   │
│   ├── Flow.Htmx/
│   │   ├── HtmxRequest.cs
│   │   ├── HtmxResponse.cs
│   │   ├── HtmxHeaders.cs
│   │   └── HtmxExtensions.cs
│   │
│   ├── Flow.Server.Abstractions/
│   │   ├── IHttpServerAdapter.cs
│   │   ├── IncomingRequest.cs
│   │   └── OutgoingResponse.cs
│   │
│   └── Flow.Server.Watson/
│       └── WatsonServerAdapter.cs
│
├── tests/
│   ├── Flow.Core.Tests/
│   ├── Flow.Html.Tests/
│   ├── Flow.Htmx.Tests/
│   └── Flow.Integration.Tests/
│
├── samples/
│   ├── HelloWorld/
│   ├── TodoApp/
│   └── FunctionComposition/
│
├── docs/
│
├── Directory.Build.props
└── Flow.sln
```

Avoid creating additional packages until a concrete need exists.

The `Flow` package should provide the convenient developer-facing facade and reference the necessary initial runtime components.

# 5. Fundamental programming model

Flow should expose a very small number of fundamental concepts.

## 5.1 Handler

The universal HTTP execution primitive:

```csharp
public delegate ValueTask<Response> Handler(
    Request request,
    CancellationToken cancellationToken);
```

A handler receives a request and returns a response.

A handler may:

- Execute business logic.
- Invoke another handler.
- Read request data.
- Call database functions.
- Authenticate a user.
- Compose HTML.
- Return JSON.
- Return redirects.
- Return errors.

There is no requirement to introduce controllers, services, or repositories.

Those remain optional application-level organizational patterns.

## 5.2 Request

The request abstraction represents an incoming HTTP request.

Proposed API:

```csharp
public sealed class Request
{
    public HttpMethod Method { get; }

    public Uri Url { get; }

    public string Path { get; }

    public HeaderCollection Headers { get; }

    public RouteValues RouteValues { get; }

    public CancellationToken Aborted { get; }

    public bool IsHtmx { get; }

    public HtmxRequest Htmx { get; }

    public ClaimsPrincipal? User { get; }

    public ValueTask<Stream> Body();

    public ValueTask<FormCollection> Form(
        CancellationToken cancellationToken = default);

    public ValueTask<T?> Json<T>(
        CancellationToken cancellationToken = default);

    public T Route<T>(string name);

    public Request WithUser(ClaimsPrincipal user);
}
```

Implementation requirements:

- Request headers must be case-insensitive.
- Query parameters must be accessible through a dedicated query abstraction.
- Request bodies must be streamed where possible.
- Form parsing must support URL-encoded and multipart form submissions.
- Request cancellation must propagate to downstream operations.
- The request must not expose transport-specific objects.

Avoid eagerly buffering request bodies.

## 5.3 Response

Response is the universal HTTP output primitive.

Proposed API:

```csharp
public sealed class Response
{
    public int StatusCode { get; }

    public HeaderCollection Headers { get; }

    public Stream? Body { get; }
}
```

Provide factories:

```csharp
Results.Html(html);
Results.Text(text);
Results.Json(value);
Results.Empty();
Results.Redirect(url);
Results.Status(code);
Results.File(path);
```

Convenient application-facing aliases may be exposed:

```csharp
Html(html);
Json(value);
Empty();
Redirect(url);
```

Requirements:

- Correct content types.
- Correct character encoding.
- Proper content-length handling when known.
- Streaming response support.
- Cancellation support.
- No mandatory JSON serialization dependency beyond the chosen .NET serializer.

Do not conflate an empty response with a null response.

# 6. Routing

Routes map HTTP methods and URL patterns directly to handlers.

Proposed API:

```csharp
var app = FlowApp.Create();

app.Get("/", Home);

app.Get("/users", Users);

app.Get("/users/{id}", UserProfile);

app.Post("/users", CreateUser);

app.Put("/users/{id}", UpdateUser);

app.Patch("/users/{id}", PatchUser);

app.Delete("/users/{id}", DeleteUser);
```

The routing implementation must support:

- HTTP method matching.
- Static paths.
- Named route parameters.
- Optional route parameters.
- Query parameters.
- URL decoding.
- Trailing slash policy.
- 404 responses.
- 405 responses.
- Route conflict detection.

Route matching should be compiled or optimized during application startup rather than repeatedly parsing patterns on every request.

Route parameters must be safely convertible to common .NET types.

Example:

```csharp
app.Get("/users/{id}", async (request, ct) =>
{
    var id = request.Route<int>("id");

    var user = await FindUser(id, ct);

    if (user is null)
        return Results.Status(404);

    return Results.Html(UserProfile(user));
});
```

Support both named handler methods and inline lambdas.

The public API should favor direct function registration.

# 7. Function composition and pipelines

Function composition is a fundamental architectural feature.

Middleware must not be implemented as a mandatory class hierarchy.

Provide a composition model where a handler can wrap another handler.

Example:

```csharp
Handler RequireAuthentication(Handler next)
{
    return async (request, ct) =>
    {
        var user = await Authenticate(request, ct);

        if (user is null)
            return Results.Redirect("/login");

        return await next(
            request.WithUser(user),
            ct
        );
    };
}
```

Usage:

```csharp
app.Get(
    "/dashboard",
    RequireAuthentication(Dashboard)
);
```

Support multiple layers:

```csharp
app.Get(
    "/admin",
    RequireAuthentication(
        RequireRole("Admin")(
            AdminDashboard
        )
    )
);
```

Provide a small utility for composing handlers in a readable order:

```csharp
app.Get(
    "/admin",
    Pipeline.Compose(
        RequireAuthentication,
        RequireRole("Admin"),
        AdminDashboard
    )
);
```

The execution order must be explicitly documented and tested.

Composition requirements:

- Preserve request cancellation.
- Preserve request-scoped context.
- Allow short-circuiting.
- Support exception propagation to a centralized error boundary.
- Avoid unnecessary allocations where practical.
- Do not require a global dependency injection container.

# 8. HTML architecture

This is the defining feature of Flow.

HTML files are the only view and component definition format.

There is no Razor, templating syntax, JSX, or custom HTML language.

An HTML file is an ordinary HTML document or fragment that can be opened and previewed independently.

## 8.1 HTML files as components

Example:

`Views/UserCard.html`

```html
<article class="user-card">
    <h2 id="name">User name</h2>
    <p id="email">user@example.com</p>
    <span id="role">Role</span>
</article>
```

C#:

```csharp
static HtmlFragment UserCard(User user)
{
    var html = Views.LoadFragment("UserCard.html");

    html["#name"].Text(user.Name);
    html["#email"].Text(user.Email);
    html["#role"].Text(user.Role);

    return html;
}
```

HTML structure belongs to the HTML file.

Application behavior and data binding belong to C#.

## 8.2 HTML files as complete documents

Example:

`Views/Home.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1">

    <title id="page-title">Application</title>

    <link rel="stylesheet" href="/assets/app.css">

    <script src="/assets/htmx.min.js" defer></script>
</head>

<body>
    <header>
        <nav id="navigation"></nav>
    </header>

    <main id="content"></main>

    <footer>
        <p>Application footer</p>
    </footer>
</body>
</html>
```

C#:

```csharp
static async ValueTask<Response> Home(
    Request request,
    CancellationToken ct)
{
    var user = await CurrentUser(request, ct);

    var page = Views.LoadDocument("Home.html");

    page["#page-title"].Text("Dashboard");
    page["#navigation"].ReplaceWith(Navigation(user));
    page["#content"].ReplaceWith(Dashboard(user));

    return Results.Html(page);
}
```

## 8.3 HTML parser

Use AngleSharp as the HTML parsing and DOM manipulation engine.

Do not use regular expressions or string replacement to modify HTML.

The HTML subsystem must support:

- HTML5 parsing.
- CSS selectors.
- DOM traversal.
- Attribute manipulation.
- Text manipulation.
- Element insertion and replacement.
- Element removal.
- Template cloning.
- HTML serialization.

The public Flow API must not expose AngleSharp interfaces directly.

AngleSharp is an implementation dependency, not part of the application's programming model.

## 8.4 Template caching

HTML templates must be cached.

Recommended lifecycle:

1. Load an HTML file.
2. Parse it once.
3. Cache the immutable parsed representation.
4. Clone it for each request.
5. Apply request-specific mutations to the clone.
6. Serialize the resulting document.
7. Return the response.

Never share mutable DOM instances between requests.

The cache must support:

- Production caching.
- Development file-change invalidation.
- Explicit cache clearing.
- Configurable template root.
- Path traversal protection.

Development hot reload must not affect production behavior.

# 9. HTML binding API

Binding is explicit C# code operating on HTML selectors.

IDs are the primary binding mechanism for unique elements.

`data-field` is the primary binding mechanism for repeated structures and declarative field mapping.

## 9.1 Selector-based binding

Example HTML:

```html
<section id="profile">
    <h1 id="name"></h1>
    <p id="email"></p>
    <a id="website">Website</a>
</section>
```

C#:

```csharp
var html = Views.LoadFragment("Profile.html");

html["#name"].Text(user.Name);
html["#email"].Text(user.Email);

html["#website"]
    .Attribute("href", user.Website);
```

Provide selector access through a convenient indexer.

Also support:

```csharp
html.Select("#name");
html.SelectAll(".user");
html.ById("name");
```

Selector access must return a predictable result.

A missing selector should throw a descriptive binding exception by default.

An optional `TrySelect` API should be available for conditional binding.

Do not silently ignore missing selectors.

## 9.2 Supported binding operations

Initial binding operations:

```csharp
element.Text(value);

element.Html(trustedHtml);

element.Attribute(name, value);

element.RemoveAttribute(name);

element.AddClass("active");

element.RemoveClass("active");

element.ToggleClass("active", condition);

element.Show();

element.Hide();

element.Remove();

element.ReplaceWith(fragment);

element.Append(fragment);

element.Prepend(fragment);

element.ReplaceChildren(fragments);
```

All operations must work on actual DOM nodes.

## 9.3 Text safety

`Text()` must always insert text as text content.

It must never interpret user-provided strings as HTML.

Example:

```csharp
html["#name"].Text(user.Name);
```

If `user.Name` contains HTML markup, it must be displayed as text.

Raw HTML insertion must require an explicit trusted HTML type or API.

Example:

```csharp
element.Html(TrustedHtml.FromSanitized(input));
```

Do not provide an ambiguous `Html(string)` method that accepts arbitrary strings.

## 9.4 Declarative data binding

Support a small, fixed vocabulary of binding attributes.

Example:

```html
<article id="profile">
    <h1 data-field="name"></h1>

    <p data-field="email"></p>

    <a data-attr-href="website">
        Visit website
    </a>

    <input data-value="name"
           name="name">

    <span data-class-active="isActive">
        Active
    </span>

    <section data-visible="isAdmin">
        Administrative content
    </section>
</article>
```

C#:

```csharp
html.Bind(new
{
    name = user.Name,
    email = user.Email,
    website = user.Website,
    isActive = user.IsActive,
    isAdmin = user.IsAdmin
});
```

Binding semantics:

| Attribute | Meaning |
|---|---|
| `data-field` | Set element text content |
| `data-attr-href` | Set the href attribute |
| `data-attr-src` | Set the src attribute |
| `data-value` | Set form control value |
| `data-class-active` | Toggle the active CSS class |
| `data-visible` | Control visibility |

Binding attributes are metadata interpreted by Flow on the server.

They must not introduce a client-side binding engine.

The implementation must use a consistent mapping from property names to binding keys.

For the initial version, use exact case-insensitive key matching and document the behavior.

Unknown binding keys must produce descriptive errors in development mode.

## 9.5 Repeated elements

Use the native HTML `<template>` element.

Example:

```html
<div id="users"></div>

<template id="user-template">
    <article class="user">
        <h2 data-field="name"></h2>
        <p data-field="email"></p>
        <span data-field="role"></span>
    </article>
</template>
```

C#:

```csharp
html["#users"].Repeat(
    html.Template("user-template"),
    users,
    (item, user) =>
    {
        item.Bind(new
        {
            name = user.Name,
            email = user.Email,
            role = user.Role
        });
    }
);
```

Requirements:

- Clone the template for every item.
- Bind each clone independently.
- Remove the original template from the final output unless explicitly requested.
- Support empty collections.
- Preserve element attributes and nested structure.
- Avoid duplicate IDs.
- Support an optional empty-state fragment.

Do not add loop syntax to HTML.

## 9.6 HTML composition

A component is simply an HTML fragment.

Example:

```csharp
static HtmlFragment Navigation(User user)
{
    var html = Views.LoadFragment("Navigation.html");

    html.Bind(new
    {
        name = user.Name
    });

    return html;
}
```

Another function may receive that fragment and insert it into another document.

```csharp
page["#navigation"].ReplaceWith(Navigation(user));
```

There is no special component lifecycle.

There are no component classes.

There is no component compiler.

A fragment is just a reusable HTML representation.

## 9.7 Layout composition

Provide a minimal document composition mechanism.

A page may contain a designated slot:

```html
<body>
    <header id="header"></header>

    <main id="content"></main>

    <footer id="footer"></footer>
</body>
```

C# fills the slots explicitly.

Do not introduce:

- Razor sections.
- Template inheritance.
- Custom placeholder syntax.
- Embedded C# expressions.

Composition must use normal DOM operations.

# 10. HTMX integration

HTMX is a first-class framework capability.

Flow must understand HTMX request and response semantics without requiring developers to manually parse headers.

The framework should target HTMX 2.x initially.

The JavaScript library itself should remain a static browser asset rather than being embedded into the server runtime.

## 10.1 HTMX request detection

Expose:

```csharp
request.IsHtmx
```

And:

```csharp
request.Htmx.IsBoosted

request.Htmx.Target

request.Htmx.Trigger

request.Htmx.TriggerName

request.Htmx.CurrentUrl

request.Htmx.IsHistoryRestore
```

Use the actual request headers.

Do not infer HTMX requests merely from the HTTP method or content type.

## 10.2 Full-document versus fragment responses

Support one convenience API:

```csharp
return request.Representation(
    full: () => Results.Html(fullDocument),
    fragment: () => Results.Html(fragment)
);
```

Rules:

- Normal browser navigation receives a complete HTML document.
- Ordinary HTMX requests receive the intended HTML fragment.
- HTMX history restoration receives the complete document.
- Explicitly selected response modes override automatic negotiation.

The framework must handle the `HX-History-Restore-Request` header correctly.

Provide the recommended browser configuration:

```html
<meta name="htmx-config"
      content='{"historyRestoreAsHxRequest":false}'>
```

This ensures history restoration can be distinguished from ordinary fragment requests.

Where responses vary according to HTMX headers, emit an appropriate `Vary` header to prevent intermediary caches from mixing full documents and fragments.

## 10.3 HTMX response helpers

Provide:

```csharp
Results.Htmx.Html(fragment);

Results.Htmx.Redirect(url);

Results.Htmx.Location(url);

Results.Htmx.Refresh();

Results.Htmx.PushUrl(url);

Results.Htmx.ReplaceUrl(url);

Results.Htmx.Trigger("taskCreated");

Results.Htmx.Retarget("#notifications");

Results.Htmx.Reswap("outerHTML");
```

These helpers must map to the correct HTMX response headers.

Also support multiple triggered events and event payloads.

Do not implement browser-side HTMX functionality in C#.

## 10.4 HTMX empty responses

Support:

```csharp
return Results.Empty();
```

A successful deletion can return an empty response.

The application developer controls the target and swap behavior through HTML attributes.

Document the interaction between empty responses and HTMX's default response handling.

## 10.5 HTMX forms

Ordinary HTML forms must work without JavaScript.

HTMX attributes enhance their behavior.

Example:

```html
<form hx-post="/tasks"
      hx-target="#task-list"
      hx-swap="outerHTML">

    <input type="text"
           name="title"
           required>

    <button type="submit">
        Add task
    </button>
</form>
```

C#:

```csharp
app.Post("/tasks", async (request, ct) =>
{
    var form = await request.Form(ct);

    await CreateTask(
        form["title"],
        ct
    );

    var tasks = await GetTasks(ct);

    return Results.Html(TaskList(tasks));
});
```

No special form model or controller action is required.

## 10.6 HTMX errors

The framework must not automatically treat every non-2xx response as a successful HTML swap.

Define explicit response handling conventions for:

- Validation errors.
- Unauthorized requests.
- Forbidden requests.
- Not-found responses.
- Server errors.

Support returning HTML validation fragments and HTMX response headers.

Document that authentication redirects for HTMX requests should generally use `HX-Redirect` when a full browser navigation is intended, rather than relying on a normal HTTP redirect.

## 10.7 HTMX security

Never trust HTMX request headers as evidence of authorization.

They are ordinary client-supplied headers.

All authorization decisions must be performed server-side.

CSRF protection must apply to state-changing HTMX requests just as it does to ordinary forms.

# 11. Static files

Provide first-class static file serving.

Proposed API:

```csharp
app.StaticFiles("/assets", "Public");
```

Support:

- CSS.
- JavaScript.
- Images.
- Fonts.
- SVG.
- Downloadable files.

Requirements:

- MIME type detection.
- Content length.
- Last-Modified.
- ETag where practical.
- Conditional GET.
- HEAD requests.
- Configurable cache policies.
- Directory traversal protection.
- Correct URL decoding.
- Optional compression through the server adapter.

Do not expose application source files or view directories through static file serving unless explicitly configured.

Static files should be handled efficiently without loading the entire file into memory.

# 12. Authentication and authorization

Authentication should be composable.

The initial framework should provide the primitives required to implement authentication but should not attempt to become a full identity provider.

Support:

- ClaimsPrincipal.
- Authentication handler composition.
- Cookie-based authentication extension.
- Role-based authorization.
- Policy-based authorization.
- Secure cookie options.
- Expiration.
- Sign-in and sign-out helpers.

Example:

```csharp
app.Get(
    "/dashboard",
    RequireAuthentication(Dashboard)
);
```

The authentication implementation must not assume ASP.NET Core authentication middleware.

Do not implement custom cryptography.

Use established .NET cryptographic and security APIs.

# 13. Request-scoped context

Avoid introducing mandatory dependency injection.

However, applications need a safe way to share request-scoped objects.

Provide a small request context mechanism.

Example:

```csharp
var database = request.Context.Get<AppDatabase>();
```

Or an equivalent strongly typed API.

Requirements:

- One context per incoming request.
- Async-safe access.
- Disposal of scoped resources.
- No mutable global request state.
- Explicit application-level service registration as an optional convenience.

Do not create a new general-purpose dependency injection framework.

Consider interoperability with Microsoft.Extensions.DependencyInjection through an optional adapter rather than requiring it.

# 14. Error handling and diagnostics

Provide a centralized error boundary.

Example:

```csharp
app.Use(HandleErrors);
```

The error boundary should:

- Catch unhandled application exceptions.
- Log the exception.
- Return a safe 500 response.
- Avoid exposing stack traces in production.
- Support custom HTML error pages.
- Preserve cancellation semantics.
- Distinguish client disconnects from application failures.

Development mode should provide useful diagnostics.

Production mode must not leak:

- Stack traces.
- Internal file paths.
- Database connection strings.
- Secrets.
- Internal exception details.

Provide structured logging hooks without requiring a specific logging provider.

# 15. Security requirements

Security is part of the framework, not an optional afterthought.

Initial security requirements:

1. HTML text and attribute encoding.
2. Explicit trusted HTML handling.
3. CSRF protection.
4. Secure cookie defaults.
5. Request size limits.
6. Header size limits.
7. Multipart upload limits.
8. Path traversal prevention.
9. Request cancellation and timeouts.
10. Safe error responses.
11. Security header support.
12. Authentication and authorization composition.
13. No trust in client-supplied HTMX metadata.
14. Protection against unsafe URL schemes in URL-valued attributes where applicable.

Provide configurable defaults.

Document reverse-proxy deployment and trusted proxy handling.

Do not blindly trust forwarded headers from arbitrary clients.

# 16. Performance and memory management

Flow should be lightweight, but performance must not compromise correctness.

Key requirements:

- Compile routes at startup.
- Cache parsed HTML templates.
- Clone templates per request.
- Avoid repeated HTML parsing.
- Avoid unnecessary string concatenation.
- Support streamed response bodies.
- Support cancellation throughout the execution pipeline.
- Avoid global mutable state.
- Reuse immutable configuration and route metadata.
- Avoid unnecessary object allocations in hot paths.

The HTML subsystem should initially use AngleSharp's DOM.

Do not prematurely create a custom HTML parser or serializer.

Benchmark the implementation before considering lower-level optimizations.

Potential future optimization: introduce a direct HTML writer for specialized output scenarios, but do not make this part of the initial public API.

# 17. Public developer API

The following is the intended programming experience.

This is a target API, not a requirement to match every signature exactly before validating implementation feasibility.

## Application startup

```csharp
using Flow;

var app = FlowApp.Create();

app.Configure(options =>
{
    options.Environment = FlowEnvironment.Development;
    options.ViewsRoot = "Views";
    options.StaticRoot = "Public";
});

app.StaticFiles("/assets", "Public");

app.Get("/", Home);

app.Get("/users", Users);

app.Get("/users/{id}", UserProfile);

app.Post("/users", CreateUser);

app.Run();
```

## Complete document

```csharp
static async ValueTask<Response> Home(
    Request request,
    CancellationToken ct)
{
    var user = await CurrentUser(request, ct);

    var page = Views.LoadDocument("Home.html");

    page["#content"].ReplaceWith(
        Dashboard(user)
    );

    return Results.Html(page);
}
```

## Reusable component

```csharp
static HtmlFragment Dashboard(User user)
{
    var html = Views.LoadFragment("Dashboard.html");

    html.Bind(new
    {
        name = user.Name,
        email = user.Email
    });

    return html;
}
```

## HTMX interaction

```csharp
app.Post("/tasks", async (request, ct) =>
{
    var form = await request.Form(ct);

    await CreateTask(form["title"], ct);

    var tasks = await GetTasks(ct);

    return Results.Html(TaskList(tasks));
});
```

## Authentication

```csharp
app.Get(
    "/admin",
    RequireAuthentication(
        RequireRole("Admin")(
            AdminDashboard
        )
    )
);
```

The objective is that a developer can understand the entire application by following ordinary C# functions and inspecting ordinary HTML files.

# 18. Configuration

Provide sensible defaults and avoid configuration ceremony.

Proposed options:

```csharp
public sealed class FlowOptions
{
    public string ViewsRoot { get; set; } = "Views";

    public string StaticRoot { get; set; } = "Public";

    public bool Development { get; set; }

    public bool EnableTemplateCache { get; set; } = true;

    public bool EnableDetailedErrors { get; set; }

    public int MaxRequestBodySize { get; set; }

    public TimeSpan RequestTimeout { get; set; }
}
```

Server configuration:

```csharp
app.Server(options =>
{
    options.Host = "127.0.0.1";
    options.Port = 8080;
});
```

Actual TLS and protocol support must be determined by the selected server adapter.

Production deployments should support reverse-proxy hosting.

# 19. Testing strategy

Every package must have independent tests.

## Flow.Core.Tests

Test:

- Route registration.
- Route matching.
- Parameter extraction.
- Method matching.
- 404 behavior.
- 405 behavior.
- Function composition.
- Pipeline ordering.
- Request cancellation.
- Error propagation.

## Flow.Html.Tests

Test:

- HTML parsing.
- Document loading.
- Fragment loading.
- Selector resolution.
- Text binding.
- Attribute binding.
- CSS class manipulation.
- Element insertion.
- Element replacement.
- Template cloning.
- Repeated components.
- Missing binding errors.
- HTML encoding.
- Trusted HTML behavior.
- Concurrent requests using the same template.

## Flow.Htmx.Tests

Test:

- HTMX header parsing.
- Boosted requests.
- History restoration.
- Fragment/document selection.
- Response header generation.
- Redirects.
- Trigger events.
- Empty responses.

## Flow.Integration.Tests

Run the application using the real Watson adapter on a local ephemeral port.

Test:

- Full document requests.
- HTMX fragment requests.
- Normal form submissions.
- HTMX form submissions.
- GET, POST, PUT, PATCH and DELETE.
- Static file serving.
- Cookie handling.
- Authentication.
- CSRF protection.
- Concurrent requests.
- Switching adapters without changing application handlers or routes.

Add a test adapter or fake server for testing the core request pipeline without opening network connections.

# 20. Reference application: TodoApp

The first real application must be a small but complete Todo application.

It serves as the framework's reference implementation.

Required features:

1. List tasks.
2. Create tasks.
3. Edit tasks.
4. Mark tasks complete.
5. Delete tasks.
6. Display task counts.
7. Filter tasks.
8. Use HTML files for every view and component.
9. Use HTMX for interactions.
10. Support normal browser navigation.
11. Support direct URL access.
12. Use persistent storage or a clearly isolated in-memory implementation for the first demo.

Suggested structure:

```text
TodoApp/
│
├── Program.cs
│
├── Functions/
│   ├── Tasks.cs
│   └── Dashboard.cs
│
├── Components/
│   ├── TaskList.cs
│   └── TaskItem.cs
│
├── Views/
│   ├── Layout.html
│   ├── Home.html
│   ├── TaskList.html
│   ├── TaskItem.html
│   └── TaskForm.html
│
└── Public/
    ├── app.css
    └── htmx.min.js
```

The reference application must not use Razor, ASP.NET Core, MVC, or any frontend framework.

# 21. Implementation milestones

Implement incrementally.

Do not attempt the complete framework in one implementation pass.

## Milestone 1: Foundation

- Create solution and project structure.
- Implement Request and Response.
- Implement Handler.
- Implement the server adapter contract.
- Implement and test the Watson adapter first.
- Implement server startup and shutdown.
- Implement basic routing.
- Implement route parameter extraction.
- Implement basic HTTP integration tests.

**Acceptance:** A Hello World application can receive HTTP requests and return responses without Kestrel or ASP.NET Core. A Flow application must be runnable using Watson by default, while its application code remains independent of Watson. Replacing Watson with another compatible server adapter must not require changes to the application, routing, HTML composition, or HTMX code.

## Milestone 2: Function composition

- Implement handler composition.
- Implement Pipeline.Compose.
- Implement request-scoped context.
- Implement centralized error handling.
- Implement authentication composition example.

**Acceptance:** Multiple handlers can be composed and tested independently.

## Milestone 3: HTML engine

- Add AngleSharp.
- Implement template loading.
- Implement document and fragment types.
- Implement selector access.
- Implement safe text binding.
- Implement attribute operations.
- Implement element replacement.
- Implement template cloning.
- Implement template caching.

**Acceptance:** HTML files can be loaded, manipulated, and returned as valid HTML.

## Milestone 4: Declarative binding

- Implement data-field.
- Implement data-attr-*.
- Implement data-value.
- Implement data-class-*.
- Implement data-visible.
- Implement object-to-binding mapping.
- Implement binding diagnostics.

**Acceptance:** A complete user profile can be populated from an ordinary C# object without embedding any C# expressions or templating syntax into HTML.

## Milestone 5: HTMX

- Implement HTMX request detection.
- Implement HTMX metadata.
- Implement response helpers.
- Implement document/fragment negotiation.
- Implement history restoration handling.
- Implement HTMX form examples.
- Implement error handling conventions.

**Acceptance:** The same route supports direct browser navigation and HTMX fragment requests correctly.

## Milestone 6: Static files and production readiness

- Implement static files.
- Implement MIME detection.
- Implement conditional requests.
- Implement CSRF protection.
- Implement secure cookie support.
- Implement request limits.
- Implement production error handling.
- Implement logging integration.

**Acceptance:** The reference application can run as a production-style server-rendered application.

## Milestone 7: TodoApp

Implement the complete reference application.

**Acceptance:** The TodoApp demonstrates the intended Flow architecture without requiring any framework concepts outside the documented programming model.

# 22. Definition of done

The initial Flow release is complete when:

- [ ] Runs on .NET 10.
- [ ] Does not depend on ASP.NET Core.
- [ ] Does not use Kestrel.
- [ ] Uses Watson Webserver as the default open-source HTTP server.
- [ ] Has an isolated HTTP server adapter.
- [ ] Ships application code independent of Watson types.
- [ ] Supports switching to another server adapter without changing app code.
- [ ] Supports function-based routing.
- [ ] Supports function composition.
- [ ] Supports async handlers and cancellation.
- [ ] Supports ordinary HTML documents.
- [ ] Supports HTML fragments.
- [ ] Supports HTML template caching.
- [ ] Supports selector-based binding.
- [ ] Supports declarative binding attributes.
- [ ] Supports repeated HTML templates.
- [ ] Escapes untrusted content.
- [ ] Supports HTMX request detection.
- [ ] Supports HTMX response headers.
- [ ] Supports full-page and fragment responses.
- [ ] Correctly handles HTMX history restoration.
- [ ] Supports static files.
- [ ] Has basic security protections.
- [ ] Has automated unit and integration tests.
- [ ] Includes a working TodoApp.
- [ ] Has a README with installation and usage instructions.

# 23. Explicit architectural constraints

The implementation agent must respect these constraints.

**Do not introduce:**

- MVC controllers.
- Razor.
- Blazor.
- A templating language.
- A frontend framework.
- A mandatory DI container.
- A mandatory ORM.
- Component lifecycle abstractions.
- A client-side binding runtime.
- A custom HTML syntax.
- ASP.NET Core dependencies.
- Kestrel as the HTTP transport.

**Do introduce:**

- Small, composable C# functions.
- A predictable handler signature.
- A minimal HTTP request/response model.
- Ordinary HTML documents and fragments.
- Explicit DOM binding operations.
- A small declarative HTML binding vocabulary.
- Native HTMX awareness.
- A replaceable HTTP server adapter.
- Good security defaults.
- Comprehensive tests.

# 24. Instructions to the implementation agent

Treat this document as the architectural source of truth.

Before implementation:

1. Inspect the current stable Watson Webserver packages and their actual APIs.
2. Verify supported .NET versions, lifecycle APIs, request-body handling, cancellation, and response streaming.
3. Verify that no Kestrel or ASP.NET Core dependency is introduced.
4. Inspect AngleSharp's current API and package compatibility.
5. Establish the actual .NET 10 package versions.
6. Create an implementation plan with concrete tasks and dependencies.
7. Identify any proposed public API signatures that need adjustment based on implementation realities.

Server adapter implementation requirements:

1. Implement and test the Watson adapter first.
2. Keep all Watson-specific types out of public Flow APIs.
3. Test the adapter independently from Flow.Core.
4. Add a test adapter or fake server for testing the core request pipeline without opening network connections.
5. Demonstrate that an application can switch to another adapter without changing its handlers or route definitions.
6. Document server-specific capabilities and limitations.

Then implement milestone by milestone.

Do not implement all milestones in a single large change.

For each milestone:

1. Implement the smallest working solution.
2. Write automated tests.
3. Build the entire solution.
4. Run the tests.
5. Update the documentation.
6. Record deviations from this proposal.
7. Obtain validation before moving to the next major architectural milestone.

Do not silently introduce architectural changes.

If an API design proves impractical, explain the problem and propose the smallest possible alternative that preserves the project's philosophy.

Prioritize a working, understandable implementation over premature optimization.

---

# 25. Final architectural statement

Flow should make web development feel like ordinary application programming.

A developer should be able to understand an application by following functions and opening HTML files.

A request arrives.

A function executes.

That function may call other functions.

Those functions retrieve data, apply business rules, compose HTML, and return a response.

The browser receives HTML.

HTMX allows the browser to request new representations and replace parts of the document.

The server remains responsible for application state and rendering.

There is no controller architecture to navigate, no template language to learn, and no client-side framework to maintain.

**Flow is a function-oriented, HTML-native, HTMX-first web application framework for .NET.**
