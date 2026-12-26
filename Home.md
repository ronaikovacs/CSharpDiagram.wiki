**CSD (C# Diagram) is a way to write UML class diagrams as C#, and an extension for VS Code and Visual Studio that shows and edits them by drag and drop.**

```csharp
[Position(40, 60)]
public class Order
{
    public decimal Total { get; }
    public Customer Buyer { get; }
    [Composition]
    public List<OrderLine> Lines { get; }
}

[Position(400, 60)]
public class Customer
{
    public string Name { get; }
}

[Position(43, 220)]
public class OrderLine
{
    public int Quantity { get; }
}
```

![home](https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/home.svg)

That is a complete diagram. The types and members are plain C#; a few attributes say where the boxes are and how the lines look. Save it as a `.csd` file, and the editor opens it as the picture above. Drag a box, and one `[Position]` in the text changes. Edit the text, and the picture follows.

## Why it is useful

- **From code to diagram in two clicks.** Right-click your `.cs` files or a folder → **Create .csd**.
- **From diagram to code just as fast.** Design the classes first, then **Generate C# Skeleton…** writes one `.cs` file per type.
- **Nothing new to learn for a C# developer.** A property of type `Customer` *is* the association, `List<OrderLine>` *is* the multiplicity `*`.
- **It lives with your code.** A `.csd` is a small text file: commit it, compare versions, review it in a pull request.
- **The diagram can't lie.** Every line comes from the code in the file. There are no loose arrows.

## Pages

| Page | What you find there |
|---|---|
| [How to Install](How-to-Install) | VS Code and Visual Studio, updating, .NET |
| [Basic Concept](Basic-Concept) | how C# becomes a diagram, and your first diagram step by step |
| [Syntax](Syntax) | every concept as code and picture: types, members, relationships, multiplicity, generics, notes |
| [Attributes](Attributes) | the diagram's own attributes: `Position`, `From`, `To`, `Draw`, … |
| [Diagram Editing](Diagram-Editing) | the controls on the diagram, what they do, and the diagram settings |
| [File Management](File-Management) | diagram from code, code from diagram, updating, exporting; where it all is in each editor |
| [Shortcuts](Shortcuts) | mouse and keyboard on one page |
| [Problems and FAQ](Problems-and-FAQ) | when something doesn't work, and common questions |

The exact rules of the format are in the specification, [csd-syntax.md](https://github.com/ronaikovacs/CSharpDiagram/blob/main/docs/csd-syntax.md).
