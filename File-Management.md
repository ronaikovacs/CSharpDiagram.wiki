A diagram can start from your code, stay up to date with it, and become code itself.

**On this page:** [Where the commands are](#where-the-commands-are) · [Diagram from code](#diagram-from-code) · [Add to a diagram](#add-to-a-diagram) · [Add a type that a box uses](#add-a-type-that-a-box-uses) · [Update from code](#update-from-code) · [Code from a diagram](#code-from-a-diagram) · [Text and diagram](#text-and-diagram) · [Export](#export)

## Where the commands are

| Command | VS Code | Visual Studio |
|---|---|---|
| **Create .csd** | right-click a `.cs` file or folder in the Explorer | right-click C# files, folders or projects in Solution Explorer |
| **Add to Diagram** | same | same |
| **Generate C# Skeleton…** | right-click a `.csd` in the Explorer, or the **…** menu at the top right of a diagram | right-click a `.csd` in Solution Explorer, or the diagram's tab |
| **Update from Code** | top right of a diagram | right-click the diagram's tab |
| **Open as Code** | top right of a diagram | right-click the diagram's tab |
| **Reveal in Diagram** | right-click in the text | right-click in the text |
| **Export as SVG…**, **Export as Mermaid…** | right-click the diagram's background | same |
| all of them | Command Palette (`Ctrl+Shift+P`), type `CSD` | **Extensions → CSD**, or `Ctrl+Q` and type `CSD` |

## Diagram from code

1. Right-click a `.cs` file or a folder → **Create .csd**.
2. Choose where to save it.
3. The diagram opens. Drag the boxes where you want them, or use [Arrange All](Diagram-Editing#arranging).

| Kept | Left out |
|---|---|
| types, members, signatures | method and property bodies |
| XML doc comments (shown as tooltips) | initial values, except of a `const` |
| generics and constraints | attributes like `[Obsolete]` |
| nested types | static constructors, finalizers |

Your `.cs` files are only read, never changed.

A big folder gives a big diagram. **Hide** boxes you don't need, or limit it with **Include types** and **Exclude types** in the [diagram settings](Diagram-Editing#diagram-settings), such as `Shop.Orders.*`.

## Add to a diagram

Open the diagram, then right-click `.cs` files or folders → **Add to Diagram**. Their types are added in a free spot.

## Add a type that a box uses

Right-click a box → **Add Referenced Type…**. It lists the types the box mentions that are in your code but not in the diagram. Pick the ones to add.

## Update from code

When the code has changed, **Update from Code** reads it again. It

- keeps the positions, lines, notes and colours of what it finds again,
- adds new types and members,
- removes what is gone from the code.

> **Renames:** a type renamed in the code looks like one removed and another added, so its box is placed anew. Members too.

## Code from a diagram

**Generate C# Skeleton…** writes one `.cs` file per type into a folder you choose, with subfolders by namespace: `Shop.Orders.Order` → `Shop/Orders/Order.cs`.

From this in the diagram:

```csharp
[Position(40, 60)]
public class Order
{
    public decimal Total { get; }
    public void Ship(Address to);
}
```

you get code you can build on:

```csharp
public class Order
{
    public decimal Total { get; }

    public void Ship(Address to)
    {
        throw new NotImplementedException();
    }
}
```

- The diagram's attributes and `using Csd;` are left out; doc comments stay.
- If files already exist, you are asked once before they are overwritten. **This can't be undone**, so commit first.
- If the diagram has errors, fix those first.

## Text and diagram

**Open as Code** shows the file as text, **Reveal in Diagram** goes back. Both show the same document: change either one, and the other follows. Your comments and formatting stay as they are. **Go to Code** in the menu of a box jumps to its place in the text.

Mistakes in the text are listed in **Problems** (VS Code) or the **Error List** (Visual Studio).

## Export

Right-click the background:

- **Export as SVG…** saves a picture that looks like the diagram. Good for a README, a wiki or slides.
- **Export as Mermaid…** gives a Mermaid `classDiagram`, as a `.mmd` file or on the clipboard. GitHub and GitLab draw it in Markdown. Mermaid does its own layout, so your positions are not kept.

## In Visual Studio

- **Projects** stand for their folder. New files are added to older projects when they are inside the project's folder; SDK-style projects pick them up by themselves.
- **Sources** for *Update from Code* and *Add Referenced Type…* are the C# files in the solution's folder, with unsaved changes. In VS Code it is the workspace folder.
- **Options** are under **Tools → Options → CSD** (VS Code: Settings → CSD).
