# Design Patterns

## Creational patterns

Creational patterns control how objects are constructed.

## How does the factory pattern work?

### When should you use a factory?

Use a factory when calling code should obtain an implementation without deciding which concrete type to instantiate.

In modern .NET applications, factories are commonly interfaces registered in the dependency injection container.

```csharp
public interface IDispenseStrategyFactory
{
    IDispenseTypeStrategy GetDispenseStrategyService();
}

public class DispenseStrategyFactory : IDispenseStrategyFactory
{
    private readonly IDispenseTypeStrategy _service;

    public DispenseStrategyFactory(
        DispenseByConfigStrategy dispenseByConfigService,
        DispenseByAmountStrategy dispenseByAmountService,
        IOptions<BillBreakSettings> settingsOptions)
    {
        var settings = settingsOptions?.Value ?? new BillBreakSettings();

        _service = settings.DispenseStrategy switch
        {
            DispenseStrategy.DispenseByAmount =>
                dispenseByAmountService,
            DispenseStrategy.DispenseByConfig =>
                dispenseByConfigService,
            _ => dispenseByAmountService
        };
    }

    public IDispenseTypeStrategy GetDispenseStrategyService()
    {
        return _service;
    }
}
```

The factory reads configuration once and exposes the selected strategy through a stable interface.

## How does the builder pattern work?

### When should you use a builder?

Use the builder pattern when an object:

- Has many optional parameters.
- Requires complex construction logic.
- Must be initialized through multiple steps.
- Needs validation before creation.

The builder keeps construction separate from the final object representation.

```csharp
public class HttpRequestMessage
{
    public string Url { get; set; } = string.Empty;
    public string Method { get; set; } = "GET";
    public Dictionary<string, string> Headers { get; set; } = new();
    public string? Body { get; set; }
}

public class HttpRequestBuilder
{
    private readonly HttpRequestMessage _request = new();

    public HttpRequestBuilder SetUrl(string url)
    {
        _request.Url = url;
        return this;
    }

    public HttpRequestBuilder SetMethod(string method)
    {
        _request.Method = method;
        return this;
    }

    public HttpRequestBuilder AddHeader(string key, string value)
    {
        _request.Headers[key] = value;
        return this;
    }

    public HttpRequestBuilder SetBody(string body)
    {
        _request.Body = body;
        return this;
    }

    public HttpRequestMessage Build()
    {
        if (string.IsNullOrEmpty(_request.Url))
        {
            throw new InvalidOperationException("URL is required.");
        }

        return _request;
    }
}
```

### How do you use the builder?

```csharp
var request = new HttpRequestBuilder()
    .SetUrl("https://api.example.com/users")
    .SetMethod("POST")
    .AddHeader("Authorization", "Bearer token123")
    .SetBody("{\"name\": \"John\"}")
    .Build();
```

Each fluent method modifies the in-progress object and returns the builder.

## How does the prototype pattern work?

### When should you use a prototype?

Use the prototype pattern when creating an object is expensive, such as when construction involves database calls or disk I/O.

Instead of creating a new instance from scratch, the application clones an existing prototype.

```csharp
public interface IPrototype<T>
{
    T Clone();
}

public class Enemy : IPrototype<Enemy>
{
    public string Type { get; set; }
    public int Health { get; set; }
    public List<string> Abilities { get; set; }

    public Enemy(
        string type,
        int health,
        List<string> abilities)
    {
        Type = type;
        Health = health;
        Abilities = abilities;
    }

    public Enemy Clone()
    {
        return new Enemy(
            Type,
            Health,
            new List<string>(Abilities));
    }
}
```

The `Abilities` list is copied by value because this is a deep clone. Changes to the cloned enemy do not affect the original list.

### How do you clone a prototype?

```csharp
var baseGoblin = new Enemy(
    "Goblin",
    100,
    new List<string> { "Bite", "Slash" });

var goblinClone = baseGoblin.Clone();
goblinClone.Health = 120;
```

## Creational-pattern comparison

| Pattern | Problem solved | Typical approach |
|---|---|---|
| Factory | Chooses an implementation at runtime | Returns an interface implementation |
| Builder | Constructs complex objects step by step | Fluent methods and a `Build()` method |
| Prototype | Creates variants of an expensive object | Clones an existing prototype |
| Singleton | Restricts a class to one shared instance | One instance for the application lifetime |

## Structural patterns

Structural patterns define how classes and objects are composed.

## How does the decorator pattern work?

### What does a decorator do?

A decorator wraps an object while implementing the same interface. It adds behavior without modifying the original class or using deep inheritance hierarchies.

### How is a decorator implemented in C#?

```csharp
public interface ICoffee
{
    decimal GetCost();
    string GetDescription();
}

public class SimpleCoffee : ICoffee
{
    public decimal GetCost() => 2.00m;
    public string GetDescription() => "Simple Coffee";
}

public abstract class CoffeeDecorator : ICoffee
{
    protected readonly ICoffee _coffee;

    protected CoffeeDecorator(ICoffee coffee)
    {
        _coffee = coffee ??
            throw new ArgumentNullException(nameof(coffee));
    }

    public virtual decimal GetCost() => _coffee.GetCost();

    public virtual string GetDescription()
        => _coffee.GetDescription();
}

public class MilkDecorator : CoffeeDecorator
{
    public MilkDecorator(ICoffee coffee)
        : base(coffee)
    {
    }

    public override decimal GetCost()
        => base.GetCost() + 0.50m;

    public override string GetDescription()
        => $"{base.GetDescription()}, Milk";
}

public class CaramelDecorator : CoffeeDecorator
{
    public CaramelDecorator(ICoffee coffee)
        : base(coffee)
    {
    }

    public override decimal GetCost()
        => base.GetCost() + 0.75m;

    public override string GetDescription()
        => $"{base.GetDescription()}, Caramel";
}
```

### How can decorators be combined?

```csharp
ICoffee myCoffee = new SimpleCoffee();

myCoffee = new MilkDecorator(myCoffee);
myCoffee = new CaramelDecorator(myCoffee);

Console.WriteLine(myCoffee.GetDescription());
Console.WriteLine($"Total: ${myCoffee.GetCost()}");
```

Output:

```text
Simple Coffee, Milk, Caramel
Total: $3.25
```

Each decorator wraps the previous component and extends its behavior.
