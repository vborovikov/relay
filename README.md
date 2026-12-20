# Relay Toolkit
The missing link between UI and API

[![Downloads](https://img.shields.io/nuget/dt/RelayTk.svg)](https://www.nuget.org/packages/RelayTk)
[![NuGet](https://img.shields.io/nuget/v/RelayTk.svg)](https://www.nuget.org/packages/RelayTk)
[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/vborovikov/relay/blob/master/LICENSE)

Relay is a mediator toolkit for .NET applications. It provides lightweight, framework-agnostic building blocks that connect the presentation layer (UI) with the application layer (API). The toolkit is organized around five complementary models:

| Model | Pattern | Namespace |
| --- | --- | --- |
| [Request Model](#request-model) | CQRS | `Relay.RequestModel` |
| [Presentation Model](#presentation-model) | MVVM | `Relay.PresentationModel` |
| [Process Model](#process-model) | Sagas | `Relay.ProcessModel` |
| [Interaction Model](#interaction-model) | Pagination | `Relay.InteractionModel` |
| [Document Model](#document-model) | Event sourcing | `Relay.DocumentModel` |

## Request Model

The Request Model separates requests into **commands** (which modify the application state) and **queries** (which return data without side effects), and routes each request to a dedicated handler.

### Requests

```csharp
using Relay.RequestModel;

public record CreateOrderCommand(string CustomerId, decimal Amount) : ICommand
{
    public CancellationToken CancellationToken { get; init; }
}

public record GetOrderQuery(Guid OrderId) : IQuery<OrderDto>
{
    public CancellationToken CancellationToken { get; init; }
}
```

- `ICommand` — a request that modifies the application state.
- `IQuery` / `IQuery<TResult>` — a request that returns a result without modifying the state.
- Every request exposes a `CancellationToken` for cancellation support (it is ignored during JSON serialization).

### Handlers

```csharp
public class CreateOrderHandler : IAsyncCommandHandler<CreateOrderCommand>
{
    public Task ExecuteAsync(CreateOrderCommand command) => ...;
}

public class GetOrderHandler : IQueryHandler<GetOrderQuery, OrderDto>
{
    public OrderDto Run(GetOrderQuery query) => ...;
}
```

Handler interfaces:

| Interface | Purpose |
| --- | --- |
| `ICommandHandler<TCommand>` | Executes commands synchronously |
| `IAsyncCommandHandler<TCommand>` | Executes commands asynchronously |
| `IQueryHandler<TQuery, TResult>` | Runs queries synchronously and returns a result |
| `IAsyncQueryHandler<TQuery, TResult>` | Runs queries asynchronously and returns a result |

### Dispatcher

`IRequestDispatcher` routes requests to the appropriate handlers:

```csharp
Task ExecuteAsync<TCommand>(TCommand command) where TCommand : ICommand;
Task<TResult> RunAsync<TResult>(IQuery<TResult> query);
```

`DefaultRequestDispatcher` resolves handlers from a dependency injection container:

```csharp
services.AddScoped<IRequestDispatcher>(sp => new DefaultRequestDispatcher(sp));
```

or from a single handler object:

```csharp
IRequestDispatcher dispatcher = DefaultRequestDispatcher.From(handler);
```

Async handlers take precedence; synchronous handlers are wrapped in `Task.Run` automatically. If no handler can be resolved, dispatching throws `NotImplementedException`.

`DebugRequestDispatcher` is a decorator that logs each executed request to the `Debug` output stream with its duration:

```csharp
var dispatcher = new DebugRequestDispatcher(new DefaultRequestDispatcher(sp));
```

### Scheduler

`IRequestScheduler` extends the dispatcher with durable, time-scheduled command execution:

```csharp
Task ScheduleAsync<TCommand>(TCommand command, DateTimeOffset at) where TCommand : ICommand;
```

`DefaultRequestScheduler` persists commands through an `IPersistentCommandStore` and executes them when they are due, retrying failed executions:

```csharp
public class OrderScheduler : DefaultRequestScheduler, ICommandHandler<CreateOrderCommand>
{
    public OrderScheduler(IPersistentCommandStore store)
        : base(store)
    {
    }

    public void Execute(CreateOrderCommand command)
    {
        // ...
    }
}

var scheduler = new OrderScheduler(store);
_ = scheduler.ProcessAsync(cancellationToken); // run the processing loop
await scheduler.ScheduleAsync(command, DateTimeOffset.UtcNow.AddMinutes(5));
```

`IPersistentCommandStore` is a small contract (`AddAsync`, `GetAsync`, `RemoveAsync`, `RetryAsync`) that you implement against your storage of choice. The default polling period is 24 hours and can be tuned through the constructor.

### Generic dispatch

Extension methods allow dispatching requests whose concrete type is only known at runtime:

```csharp
await dispatcher.ExecuteGenericAsync(command);   // ICommand
var result = await dispatcher.RunGenericAsync(query); // IQuery -> Task<object>
```

## Presentation Model

The Presentation Model provides a framework-agnostic MVVM presenter that works with any view technology.

### Presenter

`Presenter` implements `INotifyPropertyChanged` and `ICommandManager`:

```csharp
using Relay.PresentationModel;

public class OrderPresenter : Presenter
{
    private readonly IRequestDispatcher dispatcher;

    public OrderPresenter(IRequestDispatcher dispatcher)
    {
        this.dispatcher = dispatcher;
        this.SaveCommand = GetCommand(SaveAsync, () => IsDirty);
    }

    public ICommand SaveCommand { get; }

    private async Task SaveAsync()
    {
        await dispatcher.ExecuteAsync(new CreateOrderCommand("C1", 100m));
    }
}
```

Key features:

- `GetCommand(Func<Task>, Func<bool>?)` and `GetCommand<T>(Func<T, Task>, Func<T, bool>?)` create and cache `ICommand` instances from delegates.
- `IsBusy` — a reference-counted busy state. Wrap work in `using (Busy())` and the presenter reports busy while any operation is in flight.
- `Status` — a status message. `using (WithStatus("Saving..."))` sets the status and restores the previous one on dispose.
- `RegisterCommandManager(ICommandManager)` — hooks the presenter into a global command manager (for example, WPF's `CommandManager`) so `CanExecute` is requeried automatically.

Commands created by the presenter (`PresenterCommand` and `PresenterCommand<T>`) are disabled while executing, and their `CanExecute` state is requeried through the command manager whenever a presenter property changes.

## Process Model

The Process Model implements sagas: a sequence of activities that are executed in order, compensated in reverse order on failure, and can be resumed from a persisted state.

### Building a process

```csharp
using Relay.ProcessModel;

var context = new OrderContext { OrderId = id };

var process = Process
    .CreateProcess(context)
    .AddActivity(
        (ctx, ct) => ctx.ReserveStock(ct),
        (ctx, ct) => ctx.ReleaseStock(ct))
    .AddActivity(
        (ctx, ct) => ctx.ChargePayment(ct),
        (ctx, ct) => ctx.RefundPayment(ct))
    .BuildProcess();

using (process)
{
    await process.RunAsync(CancellationToken.None);
}
```

Each activity is a pair of execute/compensate functions (or actions) that receive the process context and a cancellation token. If an activity fails, the process switches to `Compensating` and runs the compensate functions in reverse order.

### State machine

```
NotStarted → Executing → Executed
                 ↓
           Compensating → Compensated
                 ↓
              Aborted
```

`Process.State` tracks the `ProcessId`, `ProcessStatus`, `CompletedActivityCount`, `CompensationIndex`, and the last `Exception`. The `Changed` event fires with a clone of the state on every transition.

### Long-running processes

```csharp
await process.StartAsync();            // start in the background
var state = await process.StopAsync(); // stop
var state = await process.AbortAsync(); // abort
var state = await process.ProcessingTask; // final state
```

### Resuming

A process can be rebuilt from a persisted state, which makes sagas resilient to application restarts:

```csharp
var process = Process
    .LoadProcess(savedState, context)
    .AddActivity(...)
    .BuildProcess();
```

The underlying `Executive<TState>` base class drives the process with a timer and a semaphore, so at most one step runs concurrently even when multiple process instances share the same state.

## Interaction Model

The Interaction Model standardizes paging, filtering, and sorting of collections across the UI, API, and data layers.

### Page request

`PageRequest` captures the paging parameters of a request:

| Property | Meaning |
| --- | --- |
| `P` | Page number (1-based) |
| `Ps` | Page size |
| `Q` | Search query |
| `F` | Filter query |
| `S` | Sort query |

Its `ToString()` produces a URL query string that can be sent to an API:

```csharp
var request = new PageRequest { P = 2, Ps = 25, Q = "invoice" };
// "?p=2&ps=25&q=invoice"
```

### Page response

`PageResponse<T>` carries a page of items together with the metadata needed to render paging controls:

```csharp
public class OrderDto { }

var response = new PageResponse<OrderDto>(items, page, request);
// response.Items, response.TotalCount, response.FilterCount,
// response.PageNumber, response.PageSize, ...
```

### Paging a collection

`Page.ToPage` applies filtering, sorting, and paging to any in-memory sequence:

```csharp
using Relay.InteractionModel;

IPage<OrderDto> page = orders
    .ToPage((order, filter) => order.Number.Contains(filter), request);

int number = page.GetPageNumber();
int size   = page.GetPageSize();
```

`Page.NormalizePageSize` snaps a requested size to the nearest available page size. The default available sizes are `10, 25, 50, 100, 200` and can be replaced with `Page.Initialize(...)`.

### Event deferral

`DeferredEventArgs` lets event handlers defer the completion of an event until asynchronous work is done:

```csharp
public class LoadingEventArgs : DeferredEventArgs
{
}

public void OnLoading(object sender, LoadingEventArgs e)
{
    using (e.GetDeferral())
    {
        // ... do async work ...
    } // the event completes here
}

await handler.InvokeAsync(sender, new LoadingEventArgs());
```

`EventHandlerExtensions.InvokeAsync` invokes all handlers and awaits their deferrals.

## Document Model

The Document Model implements event-sourced documents: a document is the result of replaying a history of edits, and new edits are appended with optimistic concurrency.

### Documents and edits

```csharp
using Relay.DocumentModel;

public record OrderShipped(Guid OrderId, DateTimeOffset At) : IEdit
{
    public Guid DocumentId => OrderId;
}

public class Order : Document, IChange<OrderShipped>
{
    public Order(Guid id)
    {
        this.Id = id;
    }

    public override Guid Id { get; }

    public DateTimeOffset? ShippedAt { get; private set; }

    public void Ship(DateTimeOffset at) => ApplyChange(new OrderShipped(Id, at));

    public void Apply(OrderShipped edit)
    {
        this.ShippedAt = edit.At;
    }
}
```

- `IEdit` — a single edit; every edit carries the `DocumentId` of the document it belongs to.
- `IChange<TEdit>` — implemented by the document; `Apply(TEdit)` mutates the document state.
- `Document` — tracks the `Version` (`NoVersion = -1` for new documents), `IsChanged`, and the pending changes. `ApplyChange` dispatches an edit to the matching `IChange<TEdit>` implementation.

### Repositories

`IDocumentChangeStore` persists the edit history:

```csharp
void StoreChanges(Guid documentId, IEnumerable<IEdit> edits, int expectedVersion);
IEnumerable<IEdit> RestoreChanges(Guid documentId);
```

`DocumentRepository<TDocument>` builds on top of a change store:

- `Load(documentId)` — creates a document and replays its edit history.
- `Save(document, expectedVersion)` — stores the pending changes with the expected version (optimistic concurrency) and accepts them.
- `Add` / `Remove` — tracked by the concrete repository.

```csharp
var repository = new OrderRepository(changeStore);

var order = repository.Load(id);
order.Ship(DateTimeOffset.UtcNow);
repository.Save(order, order.Version);
```
