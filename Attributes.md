The diagram's own attributes. They need `using Csd;` at the top of the file. You rarely write them by hand: the editor does it when you drag things. They are good to know when you read a file or a change in a pull request.

**On this page:** [Boxes](#boxes) · [Where a line starts and ends](#where-a-line-starts-and-ends) · [The path of a line](#the-path-of-a-line) · [Lines to base types](#lines-to-base-types) · [The name on a line](#the-name-on-a-line) · [All attributes](#all-attributes)

## Boxes

```csharp
[Position(40, 40)]
public class Order
{
    public decimal Total { get; }
}

[Position(280, 40), Size(200, 90)]
public class Customer
{
    public string Name { get; }
}

[Position(40, 160), Color("moccasin")]
public class Product
{
    public string Name { get; }
}

[Position(280, 170), Collapsed]
public class Invoice
{
    public int Number { get; }
}
```

![attr boxes](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/attr-boxes.svg)

- `Position(x, y)` is the top left corner. A type without it is placed by CSD.
- `Size(width, height)` sets the size. Without it, the box fits its content.
- `Color` takes a name or a code such as `"#ffe4b5"`.
- `Collapsed` shows only the name.

## Where a line starts and ends

```csharp
[Position(40, 40), Size(120, 80)]
public class Order
{
    [From(Side.Right, 0.25), To(Side.Left, 0.75)]
    public Customer Buyer { get; }

    [From(Side.Bottom), To(Side.Left)]
    public Address ShipTo { get; }
}

[Position(340, 40), Size(120, 80)]
public class Customer { }

[Position(340, 180)]
public class Address { }
```

![attr ends](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/attr-ends.svg)

`From` is the end at the type with the member, `To` the end at the other box. The number says how far along the side, from `0` (left or top) to `1` (right or bottom); without it, the middle.

## The path of a line

```csharp
[Position(40, 40)]
public class Order
{
    [From(Side.Right), Draw(60, 90, 80), To(Side.Bottom)]
    public Customer Buyer { get; }
}

[Position(340, 40)]
public class Customer { }
```

![attr draw](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/attr-draw.svg)

`Draw(60, 90, 80)`: right 60, then down 90, then right 80, and CSD finds the rest.

- The first number goes straight out of the `From` side.
- Each next number turns by 90°. `+` is right or down, `-` is left or up.

The path counts from the box, so it moves along with it. **Reset Route** in the right-click menu removes it.

## Lines to base types

C# has no place for attributes in a list of base types. So they go on the type and name the base type in `< >`:

```csharp
[Position(40, 40)]
public abstract class Payment { }

[Position(220, 120)]
[From<Payment>(Side.Top), To<Payment>(Side.Right)]
public class CardPayment : Payment { }
```

![attr base](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/attr-base.svg)

`Draw<Payment>(…)` works the same way.

## The name on a line

```csharp
[Position(40, 60)]
public class Order
{
    [Label(-20, -10)]
    public Customer Buyer { get; }
}

[Position(340, 60)]
public class Customer { }
```

![attr label](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/attr-label.svg)

`Label(x, y)` moves the member's name, counted from the middle of the line.

## All attributes

### For the whole diagram, in `[diagram: …]`

| Attribute | Example | Does |
|---|---|---|
| `Version` | `Version("0.2")` | version of the format |
| `Title` | `Title("Orders")` | the diagram's title |
| `Include`, `Exclude` | `Include("Shop.Orders.*")` | which types *Update from Code* brings in |
| `MemberStyle` | `MemberStyle(MemberStyleKind.CSharp)` | members in UML style (`Uml`, the default) or C# style |
| `ShowTypeVisibility` | `ShowTypeVisibility` | `+` or `-` before the names of types |
| `ShowTemplateBoxes` | `ShowTemplateBoxes` | type parameters in a dashed box |
| `ShowDependencies` | `ShowDependencies(DependencySource.Parameter)` | "uses" arrows |
| `Canvas` | `Canvas(2000, 1200)` | size of the drawing area |
| `Note` | `Note("Draft", 600, 40)` | a note at a fixed place |

### On a type

| Attribute | Example | Does |
|---|---|---|
| `Position` | `Position(40, 60)` | top left corner |
| `Size` | `Size(300, 120)` | size; without it, the box fits its content |
| `Color` | `Color("moccasin")` | fill colour |
| `Collapsed` | `Collapsed` | only the name |
| `Note` | `Note("Aggregate root", 0, -60)` | a note, counted from the box's corner |
| `Hide`, `Show` | `Hide` | take it off the picture; show it again inside a hidden type |
| `From<T>`, `To<T>`, `Draw<T>` | `From<Entity>(Side.Top)` | the line to the base type `T` |
| `ShowDependencies`, `HideDependencies` | `HideDependencies` | "uses" arrows of this type |

Before C# 11, write `From(nameof(Entity), Side.Top)` instead of `From<Entity>(Side.Top)`.

### On a field or property

| Attribute | Example | Does |
|---|---|---|
| `Association`, `Aggregation`, `Composition` | `Composition` | the kind of line; the multiplicity comes from the [type](Syntax#multiplicity) |
| `NoEdge` | `NoEdge` | list it in the box, draw no line |
| `Qualifier` | `Qualifier("sku")` | names the key of a dictionary or lookup, one name per part |
| `From`, `To` | `From(Side.Right, 0.3)` | where the line starts and ends |
| `Draw` | `Draw(40, -60, 30)` | the path; needs `From` |
| `Label` | `Label(10, -20)` | moves the name |
| `Note` | `Note("Never empty", 200, 0)` | a note on the member |
| `Hide`, `Show` | `Hide` | take the member and its line off the picture |

`ShowDependencies` and `HideDependencies` also work on a method or parameter. The nearest one wins.

`Side` is `Top`, `Bottom`, `Left` or `Right`. Attributes without values are written without parentheses: `[Hide]`.
