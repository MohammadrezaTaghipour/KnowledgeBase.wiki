# Welcome to ASP.Net World

## Issues with the original HttpClient class available in .NET

Though this class implements IDisposable, declaring and instantiating it within a using statement is not preferred
because when the HttpClient object gets disposed of, **the underlying socket is not immediately released**, which can
lead
to a socket exhaustion problem. Therefore, HttpClient is intended to be instantiated once and reused throughout the life
of an application.
Instantiating an HttpClient class for every request will exhaust the number of sockets available under heavy loads.

Another issue that developers run into is when using a shared instance of HttpClient in long-running processes. In a
situation where the HttpClient is instantiated as a singleton or a static object, it fails to handle the DNS changes.

## Benefits of using IHttpClientFactory

The current implementation of IHttpClientFactory,
that also implements IHttpMessageHandlerFactory, offers the following benefits:

- Provides a central location for naming and configuring logical HttpClient objects. For example, you may configure a
  client (Service Agent) that's pre-configured to access a specific microservice.
- Codify the concept of outgoing middleware via delegating handlers in HttpClient and implementing Polly-based
  middleware to take advantage of Polly's policies for resiliency.
- HttpClient already has the concept of delegating handlers that could be linked together for outgoing HTTP requests.
  You can register HTTP clients into the factory, and you can use a Polly handler to use Polly policies for Retry,
  CircuitBreakers, and so on.
- Manage the lifetime of HttpMessageHandler to avoid the mentioned problems/issues that can occur when managing
  HttpClient lifetimes yourself.

**TIP -** The HttpClient instances injected by DI can be disposed of safely, because the associated HttpMessageHandler
is managed by the factory. Injected HttpClient instances are Transient from a DI perspective, while HttpMessageHandler
instances can be regarded as Scoped. HttpMessageHandler instances have their own DI scopes, separate from the
application scopes (for example, ASP.NET incoming request scopes).

## HttpClient lifetimes

Each time you get an HttpClient object from the IHttpClientFactory, a new instance is returned. But each HttpClient uses
an HttpMessageHandler that's pooled and reused by the IHttpClientFactory to reduce resource consumption, as long as the
HttpMessageHandler's lifetime has not expired.

The HttpMessageHandler objects in the pool have a lifetime that's the length of time that an HttpMessageHandler instance
in the pool can be reused. The default value is two minutes, but it can be overridden per Typed Client. To override it,
call SetHandlerLifetime() on the IHttpClientBuilder that's returned when creating the client, as shown in the following
code:

```csharp
//Set 5 min as the lifetime for the HttpMessageHandler objects in the pool used for the Catalog Typed Client
builder.Services.AddHttpClient<ICatalogService, CatalogService>()
    .SetHandlerLifetime(TimeSpan.FromMinutes(5));
```

## Consumption patterns to use IHttpClientFactory

- Basic usage
- Use Named Clients
- Use Typed Clients
- Use Generated Clients

### Basic usage

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddHttpClient();
```

```csharp

public class BasicModel : PageModel
{
    private readonly IHttpClientFactory _httpClientFactory;

    public BasicModel(IHttpClientFactory httpClientFactory) =>
        _httpClientFactory = httpClientFactory;

    public IEnumerable<GitHubBranch>? GitHubBranches { get; set; }

    public async Task OnGet()
    {
        var httpRequestMessage = new HttpRequestMessage(
            HttpMethod.Get,
            "https://api.github.com/repos/dotnet/AspNetCore.Docs/branches")
        {
            Headers =
            {
                { HeaderNames.Accept, "application/vnd.github.v3+json" },
                { HeaderNames.UserAgent, "HttpRequestsSample" }
            }
        };

        var httpClient = _httpClientFactory.CreateClient();
        var httpResponseMessage = await httpClient.SendAsync(httpRequestMessage);

        if (httpResponseMessage.IsSuccessStatusCode)
        {
            using var contentStream =
                await httpResponseMessage.Content.ReadAsStreamAsync();
            
            GitHubBranches = await JsonSerializer.DeserializeAsync
                <IEnumerable<GitHubBranch>>(contentStream);
        }
    }
}
```

### Named clients

Named clients are a good choice when:

- The app requires many distinct uses of HttpClient.
- Many HttpClients have different configuration.

```csharp
builder.Services.AddHttpClient("GitHub", httpClient =>
{
    httpClient.BaseAddress = new Uri("https://api.github.com/");

    // using Microsoft.Net.Http.Headers;
    // The GitHub API requires two headers.
    httpClient.DefaultRequestHeaders.Add(
        HeaderNames.Accept, "application/vnd.github.v3+json");
    httpClient.DefaultRequestHeaders.Add(
        HeaderNames.UserAgent, "HttpRequestsSample");
});
```

Each time CreateClient is called:

- A new instance of HttpClient is created.
- The configuration action is called.

```csharp
public class NamedClientModel : PageModel
{
    private readonly IHttpClientFactory _httpClientFactory;

    public NamedClientModel(IHttpClientFactory httpClientFactory) =>
        _httpClientFactory = httpClientFactory;

    public IEnumerable<GitHubBranch>? GitHubBranches { get; set; }

    public async Task OnGet()
    {
        var httpClient = _httpClientFactory.CreateClient("GitHub");
        var httpResponseMessage = await httpClient.GetAsync(
            "repos/dotnet/AspNetCore.Docs/branches");

        if (httpResponseMessage.IsSuccessStatusCode)
        {
            using var contentStream =
                await httpResponseMessage.Content.ReadAsStreamAsync();
            
            GitHubBranches = await JsonSerializer.DeserializeAsync
                <IEnumerable<GitHubBranch>>(contentStream);
        }
    }
}
```

In the preceding code, the request doesn't need to specify a hostname.
The code can pass just the path, since the base address configured for the client is used.

### Typed clients

Typed clients:

- Provide the same capabilities as named clients without the need to use strings as keys.
- Provides IntelliSense and compiler help when consuming clients.
- Provide a single location to configure and interact with a particular HttpClient. For example, a single typed client
  might be used: For a single backend endpoint.
- To encapsulate all logic dealing with the endpoint.
- Work with DI and can be injected where required in the app.

```csharp
public class GitHubService
{
    private readonly HttpClient _httpClient;

    public GitHubService(HttpClient httpClient)
    {
        _httpClient = httpClient;

        _httpClient.BaseAddress = new Uri("https://api.github.com/");

        // using Microsoft.Net.Http.Headers;
        // The GitHub API requires two headers.
        _httpClient.DefaultRequestHeaders.Add(
            HeaderNames.Accept, "application/vnd.github.v3+json");
        _httpClient.DefaultRequestHeaders.Add(
            HeaderNames.UserAgent, "HttpRequestsSample");
    }

    public async Task<IEnumerable<GitHubBranch>?> GetAspNetCoreDocsBranchesAsync() =>
        await _httpClient.GetFromJsonAsync<IEnumerable<GitHubBranch>>(
            "repos/dotnet/AspNetCore.Docs/branches");
}
```

The following code calls AddHttpClient in Program.cs to register the GitHubService typed client class:

```csharp
builder.Services.AddHttpClient<GitHubService>(httpClient =>
{
    httpClient.BaseAddress = new Uri("https://api.github.com/");

    // ...
});
```

The typed client can be injected and consumed directly:

```csharp
public class TypedClientModel : PageModel
{
    private readonly GitHubService _gitHubService;

    public TypedClientModel(GitHubService gitHubService) =>
        _gitHubService = gitHubService;

    public IEnumerable<GitHubBranch>? GitHubBranches { get; set; }

    public async Task OnGet()
    {
        try
        {
            GitHubBranches = await _gitHubService.GetAspNetCoreDocsBranchesAsync();
        }
        catch (HttpRequestException)
        {
            // ...
        }
    }
}
```

## Outgoing request middleware

HttpClient has the concept of delegating handlers that can be linked together for outgoing HTTP requests.
IHttpClientFactory:

- Simplifies defining the handlers to apply for each named client.
- Supports registration and chaining of multiple handlers to build an outgoing request middleware pipeline. Each of
  these handlers is able to perform work before and after the outgoing request. This pattern:
    - Is similar to the inbound middleware pipeline in ASP.NET Core.
    - Provides a mechanism to manage cross-cutting concerns around HTTP requests, such as:
        - caching
        - error handling
        - serialization
        - logging

To create a delegating handler:

-Derive from DelegatingHandler.

- Override SendAsync. Execute code before passing the request to the next handler in the pipeline:

```csharp
public class ValidateHeaderHandler : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken cancellationToken)
    {
        if (!request.Headers.Contains("X-API-KEY"))
        {
            return new HttpResponseMessage(HttpStatusCode.BadRequest)
            {
                Content = new StringContent(
                    "The API key header X-API-KEY is required.")
            };
        }

        return await base.SendAsync(request, cancellationToken);
    }
}
```

```csharp
builder.Services.AddTransient<ValidateHeaderHandler>();

builder.Services.AddHttpClient("HttpMessageHandler")
    .AddHttpMessageHandler<ValidateHeaderHandler>();
```

Multiple handlers can be registered in the order that they should execute. Each handler wraps the next handler until the
final HttpClientHandler executes the request:

```csharp
builder.Services.AddTransient<SampleHandler1>();
builder.Services.AddTransient<SampleHandler2>();

builder.Services.AddHttpClient("MultipleHttpMessageHandlers")
    .AddHttpMessageHandler<SampleHandler1>()
    .AddHttpMessageHandler<SampleHandler2>();
```

## Use Polly-based handlers

AddTransientHttpErrorPolicy provides access to a PolicyBuilder object configured to handle errors representing a
possible transient fault:

```csharp
builder.Services.AddHttpClient("PollyWaitAndRetry")
    .AddTransientHttpErrorPolicy(policyBuilder =>
        policyBuilder.WaitAndRetryAsync(
            3, retryNumber => TimeSpan.FromMilliseconds(600)));
```

Add multiple Polly handlers

```csharp
builder.Services.AddHttpClient("PollyMultiple")
    .AddTransientHttpErrorPolicy(policyBuilder =>
        policyBuilder.RetryAsync(3))
    .AddTransientHttpErrorPolicy(policyBuilder =>
        policyBuilder.CircuitBreakerAsync(5, TimeSpan.FromSeconds(30)));
```

In the preceding example:

- Two handlers are added.
- The first handler uses AddTransientHttpErrorPolicy to add a retry policy. Failed requests are retried up to three
  times.
- The second AddTransientHttpErrorPolicy call adds a circuit breaker policy. Further external requests are blocked for
  30 seconds if 5 failed attempts to occur sequentially. **Circuit breaker policies are stateful**. All calls through
  this client share the same circuit state.

## Header propagation middleware

Header propagation is an ASP.NET Core middleware to propagate HTTP headers from the incoming request to the outgoing
HttpClient requests. To use header propagation:

- Install the Microsoft.AspNetCore.HeaderPropagation package.
- Configure the HttpClient and middleware pipeline in Program.cs:

```csharp
// Add services to the container.
builder.Services.AddControllers();

builder.Services.AddHttpClient("PropagateHeaders")
    .AddHeaderPropagation();

builder.Services.AddHeaderPropagation(options =>
{
    options.Headers.Add("X-TraceId");
});

var app = builder.Build();

// Configure the HTTP request pipeline.
app.UseHttpsRedirection();

app.UseHeaderPropagation();

app.MapControllers();
```

## Use HttpContext in ASP.NET Core

HttpContext encapsulates all information about an individual HTTP request and response.
An HttpContext instance is initialized when an HTTP request is received.
The HttpContext instance is accessible by middleware and app frameworks such as Web API controllers, Razor Pages,
SignalR, gRPC, and more.

### HttpContext isn't thread safe

This article primarily discusses using HttpContext in request and response flow from Razor Pages, controllers,
middleware, etc. Consider the following when using HttpContext outside the request and response flow:

- The HttpContext is NOT thread safe, accessing it from multiple threads can result in exceptions, data corruption and
  generally unpredictable results.
- The IHttpContextAccessor interface should be used with caution. As always, the HttpContext must not be captured
  outside the request flow. IHttpContextAccessor:
    - Relies on AsyncLocal<T> which can have a negative performance impact on asynchronous calls.
    - Creates a dependency on "ambient state" which can make testing more difficult.
- IHttpContextAccessor.HttpContext may be null if accessed outside the request flow.
- To access information from HttpContext outside the request flow, copy the information inside the request flow. Be
  careful to copy the actual data and not just references. For example, rather than copying a reference to an
  IHeaderDictionary, copy the relevant header values or copy the entire dictionary key by key before leaving the request
  flow.
- Don't capture IHttpContextAccessor.HttpContext in a constructor.



