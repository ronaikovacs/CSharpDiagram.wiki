# CSD — C# Diagram

**Draw UML class diagrams in VS Code or Visual Studio. Save them as plain C#.**

A `.csd` file is a C# file with type declarations and a few layout attributes. VS Code and Visual Studio open it as a diagram you can drag around. Every change you make in the diagram is written back into the C# text, so the file stays readable, diffable and easy to review.

![A diagram made with CSD](https://github.com/ronaikovacs/CSharpDiagram/raw/HEAD/examples/UmlDiagrams/UmlDiagrams.svg)

## Start here

| I want to… | Read |
|---|---|
| install the extension | [Installation](https://github.com/ronaikovacs/CSharpDiagram/wiki/Installation) (VS Code) |
| make my first diagram in 10 minutes | [Getting Started](https://github.com/ronaikovacs/CSharpDiagram/wiki/Getting-Started) |
| find out how to do something in the diagram | [Working with Diagrams](https://github.com/ronaikovacs/CSharpDiagram/wiki/Working-with-Diagrams) |
| look up a mouse or keyboard action | [Mouse and Keyboard](https://github.com/ronaikovacs/CSharpDiagram/wiki/Mouse-and-Keyboard) |
| turn existing C# code into a diagram | [Code and Diagrams](https://github.com/ronaikovacs/CSharpDiagram/wiki/Code-and-Diagrams) |
| understand what is inside a `.csd` file | [CSD Files Explained](https://github.com/ronaikovacs/CSharpDiagram/wiki/CSD-Files-Explained) |
| know why a line is (or isn't) drawn | [How Relationships Are Drawn](https://github.com/ronaikovacs/CSharpDiagram/wiki/How-Relationships-Are-Drawn) |
| look up an attribute | [Attribute Cheat Sheet](https://github.com/ronaikovacs/CSharpDiagram/wiki/Attribute-Cheat-Sheet) |
| use CSD in Visual Studio | [CSD in Visual Studio](https://github.com/ronaikovacs/CSharpDiagram/wiki/CSD-in-Visual-Studio) |
| fix a problem | [Troubleshooting and FAQ](https://github.com/ronaikovacs/CSharpDiagram/wiki/Troubleshooting-and-FAQ) |

## The idea in 30 seconds

```csharp
using Csd;

[Position(40, 40)]
public class Order
{
    public Customer Buyer { get; }               // ← drawn as a line to Customer
    [Composition]
    public List<OrderLine> Lines { get; }        // ← drawn as a filled diamond, multiplicity *
}

[Position(360, 40)]
public class Customer { public string Name { get; } }

[Position(40, 240)]
public class OrderLine { public int Quantity { get; } }
```

- **The model is C#.** Types and members are written as in C#, without method bodies.
- **The layout is attributes.** `[Position]`, `[Composition]` and friends say where boxes go and how lines look.
- **Lines come from the code.** A property of type `Customer` *is* the association. You never draw a line that the code doesn't back.
- **The text is the source of truth.** The diagram never stores anything else. Edit the text, and the diagram follows; drag a box, and one attribute changes.

## Where the details live

This guide is for learning and looking things up. The exact rules are in the specification: [csd-syntax.md](https://github.com/ronaikovacs/CSharpDiagram/blob/main/docs/csd-syntax.md) for the file format.
