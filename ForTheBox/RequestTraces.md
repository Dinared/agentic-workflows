# Request traces

Follow this to give an existing API **request traces**: one structured log event per request that says what was
checked, what failed and why. It suits APIs where understanding a failure means piecing together many scattered log
lines. The samples are C# on ASP.NET Core; see [Adapting it](#adapting-it) for other stacks. They have not been
compiled as a set, so build and test each step.

## The principle

> **Every check records its result. The request writes one event when it ends.**

```text
POST enrollments/{id}/activate -> 409 in 84 ms | EnrollmentExists: OK, EnrollmentRightStatus: FAIL (Enrollment in invalid state)
```

That text is for people. The same event also carries separate fields (`StatusCode`, `FailedStep`, `Steps` and so on),
so you can search for every request where `EnrollmentRightStatus` failed.

Recording belongs in shared code, not in each check. What authors must remember to log will be forgotten, and a trace
with gaps misleads.

### When not to use one

- **As the only log.** If the process crashes or a request hangs, the final event is never written. Keep immediate
  logs for exceptions, warnings and slow external calls.
- **To follow a request across services.** That is distributed tracing; see
  [OpenTelemetry](#where-opentelemetry-fits).
- **For very simple endpoints.** If the status code already explains every failure, enriched request logging is
  enough.

### With rulebooks

[Rules and rulebooks](../Architecture/Rulebooks.md) solve a different problem: decisions that many features extend. The rules here are
plain validations that pass or fail, and the first failure ends the run. **Don't mix the two meanings:** a rulebook's
`false` only means "stop", never "failed". If the project already has rulebooks, keep them, skip the rule
runner in steps 3 and 4, and have the owner record its answer with `trace.Check(...)`.

## The model

| Piece | Job | Who touches it |
|---|---|---|
| `RequestTrace` | Collects steps and fields for one request | Core maintainers |
| `RequestTraceMiddleware` | Writes the event when the request ends | Core maintainers |
| `IRule<TContext>` | One business check | Everyone |
| `RuleRunner` | Runs rules and records each result | Core maintainers |
| `trace.Check(...)` | Records a check not yet moved into a rule | Everyone |

New rules are traced automatically. Existing `if` statements can be traced with one line.

## What the samples assume

- ASP.NET Core on .NET 8 or later, with nullable reference types and implicit usings enabled.
- Serilog behind the standard `ILogger<T>`. The `@Steps` scope key below relies on it to store steps as objects. With
  another provider, check how it handles nested objects; you may need to serialize the steps to JSON first.
- Classic ASP.NET on .NET Framework needs a different integration (an HTTP module or message handler), although the
  rule design still applies.

## Step 1: Add the trace collector

```csharp
public sealed record TraceStep(string Name, bool Passed, string? Reason, double? Ms);

public sealed record TraceSnapshot(
    IReadOnlyList<TraceStep> Steps,
    IReadOnlyDictionary<string, object?> Fields,
    TraceStep? LastFailure,
    int DroppedSteps);

public sealed class RequestTrace
{
    private const int MaxSteps = 100;

    private readonly object _lock = new();
    private readonly List<TraceStep> _steps = [];
    private readonly Dictionary<string, object?> _fields = new();
    private TraceStep? _lastFailure;
    private int _dropped;

    /// <summary>Records a check and returns its result, so it can sit inside an if.</summary>
    public bool Check(string name, bool passed, string failureReason)
    {
        Add(name, passed, failureReason);
        return passed;
    }

    /// <summary>Adds a searchable field, such as an ID. Never pass personal data.</summary>
    public void Set(string name, object? value)
    {
        lock (_lock) _fields[name] = value;
    }

    internal void Add(string name, bool passed, string? reason, double? ms = null)
    {
        var step = new TraceStep(name, passed, passed ? null : reason, ms);

        lock (_lock)
        {
            // Remember the failure even when the step list is full.
            if (!passed) _lastFailure = step;

            if (_steps.Count < MaxSteps) _steps.Add(step);
            else _dropped++;
        }
    }

    internal TraceSnapshot Snapshot()
    {
        lock (_lock)
        {
            return new TraceSnapshot(
                _steps.ToArray(),
                new Dictionary<string, object?>(_fields),
                _lastFailure,
                _dropped);
        }
    }
}
```

The lock makes it safe when checks run in parallel. The cap stops a loop over thousands of items from producing an
enormous event.

`internal` limits `Add` to the project containing these classes. If the core lives in a shared library, teams can only
use `Check` and `Set`, which is the intent.

## Step 2: Write the event when the request ends

```csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Routing;

public sealed class RequestTraceMiddleware(
    RequestDelegate next,
    ILogger<RequestTraceMiddleware> logger)
{
    public async Task InvokeAsync(HttpContext context, RequestTrace trace)
    {
        var started = Stopwatch.GetTimestamp();
        Exception? escaped = null;

        try
        {
            await next(context);
        }
        catch (Exception ex)
        {
            escaped = ex;
            throw;
        }
        finally
        {
            try
            {
                Write(context, trace.Snapshot(), escaped, Stopwatch.GetElapsedTime(started));
            }
            catch (Exception ex)
            {
                // A logging problem must never break a request.
                logger.LogWarning(ex, "Could not write the request trace");
            }
        }
    }

    private void Write(
        HttpContext context, TraceSnapshot trace, Exception? escaped, TimeSpan elapsed)
    {
        // UseExceptionHandler swallows the exception and clears the endpoint,
        // but keeps both on this feature.
        var handled = context.Features.Get<IExceptionHandlerFeature>();
        var exception = escaped ?? handled?.Error;
        var endpoint = handled?.Endpoint ?? context.GetEndpoint();

        // Use the route pattern, not the raw path, so that events group together.
        var route = (endpoint as RouteEndpoint)?.RoutePattern.RawText ?? "(no route)";

        // If an exception escaped, the status code has not been set to 500 yet.
        var status = escaped is not null && !context.Response.HasStarted
            ? StatusCodes.Status500InternalServerError
            : context.Response.StatusCode;

        var clientLeft = context.RequestAborted.IsCancellationRequested;
        var level = !clientLeft && (exception is not null || status >= 500)
            ? LogLevel.Error
            : LogLevel.Information;

        var summary = trace.Steps.Count == 0
            ? "no steps"
            : string.Join(", ", trace.Steps.Select(s =>
                s.Passed ? $"{s.Name}: OK" : $"{s.Name}: FAIL ({s.Reason})"));

        // Searchable fields that should not clutter the readable message.
        // The @ tells Serilog to store the value as an object.
        using var scope = logger.BeginScope(new Dictionary<string, object?>
        {
            ["FailedStep"] = trace.LastFailure?.Name,
            ["FailureReason"] = trace.LastFailure?.Reason,
            ["ClientLeft"] = clientLeft,
            ["DroppedSteps"] = trace.DroppedSteps,
            ["TraceId"] = Activity.Current?.TraceId.ToString() ?? context.TraceIdentifier,
            ["@Fields"] = trace.Fields,
            ["@Steps"] = trace.Steps
        });

        logger.Log(level, exception,
            "{Method} {Route} -> {StatusCode} in {DurationMs} ms | {Summary}",
            context.Request.Method,
            route,
            status,
            Math.Round(elapsed.TotalMilliseconds),
            summary);
    }
}
```

`FailedStep` is the **last** failed check. That is usually what ended the request, but not always: code can record a
failed check and carry on. Treat it as a strong hint and read `Steps` for the full story.

## Step 3: Define rules

```csharp
public enum FailureKind { Invalid, Forbidden, NotFound, Conflict }

public sealed record RuleResult
{
    public bool Passed { get; }
    public string? Reason { get; }
    public FailureKind Kind { get; }

    private RuleResult(bool passed, string? reason, FailureKind kind)
        => (Passed, Reason, Kind) = (passed, reason, kind);

    public static RuleResult Pass() => new(true, null, default);

    public static RuleResult Fail(FailureKind kind, string reason)
        => new(false, reason, kind);
}

public interface IRule<in TContext>
{
    Task<RuleResult> CheckAsync(TContext context, CancellationToken ct);
}
```

The constructor is private, so the only way to fail a rule is to give a reason.

The runner does the tracing, so rule authors never need to think about it:

```csharp
using System.Diagnostics;

public sealed class RuleRunner<TContext>(
    IEnumerable<IRule<TContext>> rules,
    RequestTrace trace)
{
    public async Task<RuleResult> RunAsync(TContext context, CancellationToken ct)
    {
        foreach (var rule in rules)
        {
            var name = rule.GetType().Name;
            var started = Stopwatch.GetTimestamp();
            RuleResult result;

            try
            {
                result = await rule.CheckAsync(context, ct);
            }
            catch (Exception ex)
            {
                trace.Add(name, false, $"Threw {ex.GetType().Name}", ElapsedMs(started));
                throw;
            }

            trace.Add(name, result.Passed, result.Reason, ElapsedMs(started));
            if (!result.Passed) return result;
        }

        return RuleResult.Pass();
    }

    private static double ElapsedMs(long started)
        => Math.Round(Stopwatch.GetElapsedTime(started).TotalMilliseconds, 1);
}
```

It stops at the first failure. Rules after that point do not appear in the trace, because they did not run.

## Step 4: Register everything

```csharp
builder.Services.AddScoped<RequestTrace>();
builder.Services.AddScoped(typeof(RuleRunner<>));

// Rules run in the order they are registered.
builder.Services.AddScoped<IRule<ActivateEnrollment>, EnrollmentExists>();
builder.Services.AddScoped<IRule<ActivateEnrollment>, EnrollmentRightStatus>();

builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseMiddleware<RequestTraceMiddleware>(); // First: outside the exception handler.
app.UseExceptionHandler();
// ...the rest of your existing pipeline
```

Two things matter here:

- **`RequestTrace` must be scoped.** As a singleton it would mix requests together; as a transient each class would
  get its own empty trace. A singleton service cannot inject it.
- **The middleware goes first.** It must sit outside the exception handler to see the final status code.

If you have your own exception-handling middleware or an MVC exception filter instead of `UseExceptionHandler`, the
exception will not be on `IExceptionHandlerFeature`. The event will still have the right status and steps, but not the
exception itself. Keep logging it where you catch it.

## Step 5: Convert existing code

### Before

```csharp
[HttpPost("{id:int}/activate")]
public async Task<IActionResult> Activate(int id, CancellationToken ct)
{
    _logger.LogInformation("Activating enrollment {Id}", id);

    var enrollment = await _repository.FindAsync(id, ct);
    if (enrollment is null)
    {
        _logger.LogWarning("Enrollment not found");
        return NotFound();
    }

    if (enrollment.Status != EnrollmentStatus.Pending)
    {
        _logger.LogWarning("Enrollment has wrong status");
        throw new Exception("Enrollment in invalid state");
    }

    await _service.ActivateAsync(enrollment, ct);
    return NoContent();
}
```

### Option A: one line per check

This needs the least change and is the best starting point for legacy code. Inject `RequestTrace` as `_trace`:

```csharp
_trace.Set("EnrollmentId", id);

var enrollment = await _repository.FindAsync(id, ct);
_trace.Check("EnrollmentExists", enrollment is not null, "Enrollment not found");
if (enrollment is null) return NotFound();

if (!_trace.Check("EnrollmentRightStatus",
        enrollment.Status == EnrollmentStatus.Pending, "Enrollment in invalid state"))
    return Conflict();
```

The null check stays as a separate `if` so the compiler knows `enrollment` is not null afterwards.

### Option B: rules

This suits checks that are reused, complicated or frequently changed.

```csharp
public sealed record ActivateEnrollment(int EnrollmentId, Enrollment? Enrollment);

public sealed class EnrollmentExists : IRule<ActivateEnrollment>
{
    public Task<RuleResult> CheckAsync(ActivateEnrollment context, CancellationToken ct)
        => Task.FromResult(context.Enrollment is not null
            ? RuleResult.Pass()
            : RuleResult.Fail(FailureKind.NotFound, "Enrollment not found"));
}

public sealed class EnrollmentRightStatus : IRule<ActivateEnrollment>
{
    public Task<RuleResult> CheckAsync(ActivateEnrollment context, CancellationToken ct)
        => Task.FromResult(context.Enrollment?.Status == EnrollmentStatus.Pending
            ? RuleResult.Pass()
            : RuleResult.Fail(FailureKind.Conflict, "Enrollment in invalid state"));
}
```

The action, with a `RuleRunner<ActivateEnrollment>` injected as `_rules`:

```csharp
[HttpPost("{id:int}/activate")]
public async Task<IActionResult> Activate(int id, CancellationToken ct)
{
    _trace.Set("EnrollmentId", id);

    var enrollment = await _repository.FindAsync(id, ct);
    var result = await _rules.RunAsync(new ActivateEnrollment(id, enrollment), ct);
    if (!result.Passed) return this.ToProblem(result);

    await _service.ActivateAsync(enrollment!, ct);
    return NoContent();
}
```

One shared method maps failures to HTTP responses:

```csharp
using Microsoft.AspNetCore.Mvc;

public static class RuleResultExtensions
{
    public static IActionResult ToProblem(this ControllerBase controller, RuleResult result)
        => controller.Problem(
            detail: result.Reason,
            statusCode: result.Kind switch
            {
                FailureKind.Forbidden => StatusCodes.Status403Forbidden,
                FailureKind.NotFound => StatusCodes.Status404NotFound,
                FailureKind.Conflict => StatusCodes.Status409Conflict,
                _ => StatusCodes.Status422UnprocessableEntity
            });
}
```

This sends the reason to the client. If your reasons contain internal details, omit `detail` or use a separate public
message.

> **This can change your API's behavior.** The original returned 500 for an invalid state; this returns 409. That is
> more accurate and keeps 500 meaning "we have a bug", but check whether any client depends on the old code first.

## Step 6: Cover filters and model validation

Filters do not go through `RuleRunner`. Add a `Check` line to each filter that can reject a request:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

public sealed class TenantHeaderFilter(RequestTrace trace) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context, ActionExecutionDelegate next)
    {
        var present = context.HttpContext.Request.Headers.ContainsKey("X-Tenant");

        if (!trace.Check(nameof(TenantHeaderFilter), present, "Missing X-Tenant header"))
        {
            context.Result = new BadRequestResult();
            return;
        }

        await next();
    }
}
```

Apply it with `[ServiceFilter<TenantHeaderFilter>]` and register it as scoped, or add it globally with
`options.Filters.Add<TenantHeaderFilter>()`. Do not add a global *instance*, because it would be shared by all
requests.

Controllers marked `[ApiController]` return 400 for invalid models before your action runs. To trace that, put this
after `AddControllers()`:

```csharp
builder.Services.PostConfigure<ApiBehaviorOptions>(options =>
{
    var original = options.InvalidModelStateResponseFactory;

    options.InvalidModelStateResponseFactory = context =>
    {
        // Field names only. Error messages can contain what the user typed.
        var fields = context.ModelState
            .Where(entry => entry.Value?.Errors.Count > 0)
            .Select(entry => entry.Key);

        context.HttpContext.RequestServices.GetRequiredService<RequestTrace>()
            .Check("ModelValidation", false, $"Invalid: {string.Join(", ", fields)}");

        return original(context);
    };
});
```

## Step 7: Test it

The key test is that the runner records results without help from the rule:

```csharp
public sealed class RuleRunnerTests
{
    private sealed class Passes : IRule<string>
    {
        public Task<RuleResult> CheckAsync(string context, CancellationToken ct)
            => Task.FromResult(RuleResult.Pass());
    }

    private sealed class Fails : IRule<string>
    {
        public Task<RuleResult> CheckAsync(string context, CancellationToken ct)
            => Task.FromResult(RuleResult.Fail(FailureKind.Conflict, "nope"));
    }

    [Fact]
    public async Task Records_each_rule_and_stops_at_the_first_failure()
    {
        var trace = new RequestTrace();
        var runner = new RuleRunner<string>([new Passes(), new Fails(), new Passes()], trace);

        var result = await runner.RunAsync("anything", CancellationToken.None);

        var snapshot = trace.Snapshot();
        Assert.False(result.Passed);
        Assert.Equal(new[] { "Passes", "Fails" }, snapshot.Steps.Select(s => s.Name).ToArray());
        Assert.Equal("nope", snapshot.LastFailure?.Reason);
    }
}
```

`Snapshot` is internal, so the project needs `<InternalsVisibleTo Include="YourTestProject" />` in an `ItemGroup`.

Then run the API and go through [Done when](#done-when).

## Rollout

1. **Survey.** List how requests are rejected today (filters, validation, `if` statements, exceptions), the logger in
   use, and what handles exceptions. Pick the first endpoint.
2. **Add the core (steps 1 to 4, without registering any rules yet).** Every request immediately gets one event with
   status, route and duration, even with no steps.
3. **Convert one endpoint**, ideally the one that causes the most support work. Keep its old logs for now.
4. **Compare during a real problem.** If the trace does not explain the failure alone, add what is missing.
5. **Remove the old "entering", "checking" and "done" logs** from that endpoint. Without this step, you have only
   added more logs.
6. **Convert the rest as you touch them.** New checks should be rules; old ones can use `Check`.

## Working with an agent

Put these in the agent instructions and the contributing guide. They hold for people and agents alike:

1. New business check? Create an `IRule<T>` and register it. Tracing is automatic.
2. Editing an old `if` that rejects a request? Wrap its condition in `trace.Check(...)`.
3. Write reasons that explain the problem: "Enrollment in invalid state", not "Error".
4. Keep reasons constant. Put IDs in `trace.Set(...)`, so identical failures group together.
5. Never record passwords, tokens, request bodies or personal data.
6. Expected failures return 4xx. Only bugs and outages should be 500.

## Adapting it

| Here | Elsewhere |
|---|---|
| Scoped `RequestTrace` | whatever holds per-request state: request context, async-local storage, context variables |
| Middleware with `finally` | the outermost middleware, interceptor or request hook |
| `RuleRunner` | any one place that runs the checks; a decorator works too |
| Serilog `@Steps` | your logger's structured fields, or a JSON string if it has none |

Three things must survive the move: one trace per request, one event written outside the error handler, and results
recorded by the runner instead of by each rule.

## Pitfalls

- **Background work.** Anything that outlives the request must not use its `RequestTrace`; the event has already been
  written. Give each job its own scope and trace.
- **Checks inside loops.** Record one summary step for the loop, not one per item.
- **Forgotten registration.** An unregistered rule silently never runs, which is a bug in behavior and not just
  logging. Add a test that resolves `IEnumerable<IRule<T>>` from the container and checks the expected list and order.
- **Noisy endpoints.** Health checks can flood the logs. Skip them in the middleware or filter them out in the logger.
- **Long-lived connections.** WebSockets and streaming responses write their event only when they close.

## Where OpenTelemetry fits

This design explains decisions inside one API. OpenTelemetry follows a request across services and shows where the
time went. They work well together: the shared `TraceId` lets you go from a trace event to the matching distributed
trace. Add it if you have several services, not as a prerequisite.

## Done when

- A successful request writes exactly one trace event.
- A failed rule shows the right `FailedStep` and `FailureReason`.
- An unhandled exception shows status 500, the route and the steps before it.
- An invalid model shows `ModelValidation`.
- `Steps` is stored as searchable objects, not as a type name or a flat string.
- A new rule appears in the trace without any logging code of its own.
- Converted endpoints no longer write the old step-by-step logs.
- No event contains passwords, tokens, request bodies or personal data.
