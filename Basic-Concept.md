**C# is almost CSD already.** Take some C#, add `using Csd;` and a `[diagram: …]` line, and you have a diagram.

## From C# to a diagram

Here is ordinary C#:

```csharp
public class Order
{
    public decimal Total { get; }
    public Customer Buyer { get; }
}

public class Customer
{
    public string Name { get; }
}
```

And here is the same as a `.csd` file, with its picture:

```csharp
using Csd;

[diagram: Version("0.2")]

public class Order
{
    public decimal Total { get; }
    public Customer Buyer { get; }
}

public class Customer
{
    public string Name { get; }
}
```

![concept](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/concept.svg)

Two lines were added:

| Line | Why |
|---|---|
| `using Csd;` | makes the diagram's attributes available |
| `[diagram: Version("0.2")]` | settings for the whole diagram; here only the version of the format |

The boxes have no position yet, so CSD places them. When you drag a box, its place is written down:

```csharp
[Position(300, 40)]
public class Order
{
    public decimal Total { get; }
    public Customer Buyer { get; }
}

[Position(40, 40)]
public class Customer
{
    public string Name { get; }
}
```

![concept position](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/concept-position.svg)

## The rules

- **The model is C#.** Types and members are written as in C#, without method bodies: `public void Ship();`. If you paste real code, the bodies are ignored.
- **The layout is attributes.** `[Position]`, `[Composition]` and others say where boxes are and how lines look. [All attributes](Attributes).
- **Lines come from the code.** `Buyer` is of type `Customer`, and `Customer` is in the file, so it is drawn as a line and not listed in the box. `Total` is a `decimal`, which isn't a box, so it stays in the list.
- **The text is all there is.** The diagram stores nothing else. Change the text or the picture; the other follows.
- **It is never compiled.** Types that aren't in the file are fine: they are just names.

## Your first diagram

About 10 minutes, from an empty file to the picture above.

1. **Create the file.** Add a new file named `Shop.csd`. It opens as an empty diagram.
2. **Add a class.** Click **+ Class** at the top, click where the box should go, type `Order` and press `Enter`.
3. **Add a member.** Move the mouse over the box and click the small **+** at its bottom edge. Choose **Property**, name `Total`, type `decimal`, and press `Enter`.
4. **Add another class**, `Customer`, with a property `Name` of type `string`.
5. **Connect them.** Move the mouse over `Order`, drag the small **circle** at the right of its header onto `Customer`, and choose **Association**. Name it `Buyer` and press `Enter`.
6. **Look at the text.** Click **Open as Code** (VS Code: at the top right of the editor; Visual Studio: right-click the tab). There is a new property `Buyer` of type `Customer` in `Order`: the line you drew *is* that property.
7. **Change the text.** Rename `Total` to `Amount`, go back to the diagram, and the box has the new name.
8. **Save** with `Ctrl+S` and commit the file like any other.

Next: the [Syntax](Syntax) with a picture for each concept, or the [controls on the diagram](Diagram-Editing). To start from code you already have, see [File Management](File-Management).
