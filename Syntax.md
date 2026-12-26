Each concept as code and picture. The code is shown without the first lines of the file (`using Csd;`, `[diagram: …]`) and without the layout (`[Position]`, `[Size]`, `[From]`, `[To]`), which only makes the pictures tidy. The layout is on the page [Attributes](Attributes).

**On this page:** [Types](#types) · [Members](#members) · [Relationships](#relationships) · [Multiplicity](#multiplicity) · [Qualified associations](#qualified-associations) · [Generics](#generics) · [Nested types](#nested-types) · [Dependencies](#dependencies) · [Notes](#notes) · [What is not drawn](#what-is-not-drawn)

## Types

```csharp
public class Order { }

public abstract class Payment { }

public static class Prices { }

public interface IRepository { }

public record Address { }

public struct Money { }

public enum Status { Open, Paid, Shipped }

public delegate void PriceChanged(decimal price);
```

![types](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/types.svg)

The kind is written above the name in « ». The name of an abstract type is in italics, that of a static class underlined.

## Members

```csharp
public abstract class Account
{
    private int _count;
    public string Owner { get; set; }
    public decimal Balance { get; }
    public const int Limit = 500;

    protected Account(string owner);

    public void Pay(decimal amount);
    protected abstract decimal Fee();
    public static Account Open(string owner);
    internal event EventHandler Changed;
}
```

![members](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/members.svg)

| In C# | In the box |
|---|---|
| `public`, `private`, `protected`, `internal` | `+`, `-`, `#`, `~` |
| `static` | underlined |
| `abstract` | in italics |
| `{ get; }` | `{readOnly}` |

This is UML style, with the type after the name. If you prefer C# style, `+ string Owner { get; set; }`, choose it in the [diagram settings](Diagram-Editing#diagram-settings).

Members have no bodies. Methods and constructors end with `;`.

## Relationships

A line is drawn when **both types are in the file**. Which one depends on the code:

### Association, aggregation, composition

A field or property whose type is a box in the diagram. Without an attribute it is an association; `[Association]` says the same explicitly.

```csharp
public class Car
{
    public Driver Driver { get; }

    [Association]
    public Owner Owner { get; }

    [Aggregation]
    public Garage Garage { get; }

    [Composition]
    public Engine Engine { get; }
}

public class Driver { }

public class Owner { }

public class Garage { }

public class Engine { }
```

![associations](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/associations.svg)

| | Drawn as | Meaning |
|---|---|---|
| no attribute, or `[Association]` | arrow | `Car` knows its `Driver` and its `Owner` |
| `[Aggregation]` | hollow diamond | `Garage` belongs to the car, but also exists without it |
| `[Composition]` | filled diamond | `Engine` is a part of the car |

The name of the member stands at the end of the line. The member is not listed in the box as well. To list it instead of drawing a line, write `[NoEdge]`.

### Inheritance and interfaces

The base list. A base class gives a solid line, an interface a dashed one.

```csharp
public abstract class Vehicle { }

public interface IInsured { }

public class Truck : Vehicle, IInsured { }
```

![inheritance](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/inheritance.svg)

## Multiplicity

How many there are comes from the member's type.

```csharp
public class Team
{
    public Person Coach { get; }
    public Person? Captain { get; }
    public List<Person> Players { get; }
}

public class Person { }
```

![multiplicity](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/multiplicity.svg)

| Type of the member | Multiplicity |
|---|---|
| `Person` | exactly one; nothing is written |
| `Person?` | `0..1` |
| `List<Person>`, `Person[]`, `IEnumerable<Person>`, `HashSet<Person>`, … | `*` |

To change it, change the type; on the diagram, double-click the multiplicity and choose another.

If you choose `*` there, the type becomes a `List<>` by default: `Person` → `List<Person>`. An array or another collection stays what it is. A [qualified association](#qualified-associations) stays a dictionary, and only its values become a list: `Dictionary<string, Product>` → `Dictionary<string, List<Product>>`.

## Qualified associations

A dictionary says "give me a key, get a product". UML draws the key in a small box at the owner: the **qualifier**.

```csharp
public class Catalog
{
    [Qualifier("sku")]
    public Dictionary<string, Product> BySku { get; }

    public Dictionary<(string shelf, int slot), Product> ByPlace { get; }

    [Qualifier("category")]
    public ILookup<string, Product> ByCategory { get; }
}

public class Product { }
```

![qualifiers](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/qualifiers.svg)

- `[Qualifier("sku")]` names the key; without it, the name is `key`.
- A key with several parts, `(string shelf, int slot)`, gives several qualifiers, with the names written there.
- `Dictionary<K, V>` gives `0..1`; `ILookup<K, V>` and `Dictionary<K, List<V>>` give `*`.

## Generics

```csharp
public abstract class Repository<TItem>
    where TItem : class
{
    public abstract void Add(TItem item);
}

public class OrderRepository : Repository<Order> { }

public class Order { }
```

![generics](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/generics.svg)

The line to a generic base type says what is filled in: `«bind» TItem → Order`. Several type parameters are on a line each.

With `[diagram: ShowTemplateBoxes]` the type parameters are drawn as in UML, in a dashed box with their constraints:

```csharp
using Csd;

[diagram: Version("0.2"), ShowTemplateBoxes]

public abstract class Repository<TKey, TItem>
    where TKey : notnull
    where TItem : class
{
    public abstract TItem Find(TKey key);
}

public class OrderRepository : Repository<int, Order> { }
```

![generics boxes](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/generics-boxes.svg)

## Nested types

```csharp
public class Order
{
    public decimal Total { get; }

    public class Line
    {
        public int Quantity { get; }
    }
}
```

![nested](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/nested.svg)

## Dependencies

A dashed arrow for "uses it in a signature". They are off by default, because they quickly clutter a diagram. Switch them on for the whole file, a type, or one method:

```csharp
[ShowDependencies(DependencySource.Parameter | DependencySource.ReturnType)]
public class Billing
{
    public Invoice Bill(Order order);
}

public class Order { }

public class Invoice { }
```

![dependencies](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/dependencies.svg)

Sources: `Parameter`, `ReturnType`, `ConstructorParameter`, `GenericConstraint`, `BaseTypeArgument`, `EventType`, or `All`.

## Notes

```csharp
using Csd;

[diagram: Version("0.2"), Note("Draft, to be discussed", 300, 40)]

[Note("Aggregate root", 0, 80)]
public class Order
{
    public decimal Total { get; }
}
```

![notes](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/notes.svg)

A note on a type or member moves with its box; its numbers count from the box's top left corner. A note in `[diagram: …]` stands at a fixed place.

## What is not drawn

- **Types that aren't in the file.** `string`, `Guid` or a `Customer` you left out are only names in a box.
- **Hidden types and members.** `[Hide]` keeps something in the file and takes it off the picture.
- **Bodies and initial values**, except the value of a `const`.

The complete rules are in [csd-syntax.md](https://github.com/ronaikovacs/CSharpDiagram/blob/main/docs/csd-syntax.md).
