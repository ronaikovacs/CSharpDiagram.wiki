Everything you can do on the diagram, with pictures of the controls. Each change is one undo step (`Ctrl+Z`), and each one changes the text of the file.

**On this page:** [Adding types](#adding-types) · [The controls of a box](#the-controls-of-a-box) · [The menu of a box](#the-menu-of-a-box) · [Members](#members) · [Drawing lines](#drawing-lines) · [Shaping lines](#shaping-lines) · [Name, multiplicity and qualifiers](#name-multiplicity-and-qualifiers) · [Type parameters](#type-parameters) · [Notes](#notes) · [Hiding](#hiding) · [Arranging](#arranging) · [Diagram settings](#diagram-settings)

## Adding types

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-overview.png" alt="The diagram with the palette at the top" width="760">

Click a kind at the top, click the diagram, type a name and press `Enter`. **+ Other** has abstract class, static class, struct, record and record struct. `Esc` cancels.

To move around: scroll, or drag with the middle or right mouse button. `Ctrl` + scroll zooms, `Ctrl+0` shows the whole diagram.

## The controls of a box

Move the mouse over a box, or click it:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-box.png" alt="A selected box with its controls" width="293.5">

| Control | What it does |
|---|---|
| the box itself | drag it to move it; double-click the name to rename the type everywhere in the file |
| **filled circle**, right of the header | drag it onto another box to [draw a line](#drawing-lines) |
| **+** in a circle, at the edge of a section | adds a [member](#members) there |
| **small square**, bottom right | drag it to resize the box |

To move several boxes together, drag a rectangle around them on the background (or `Ctrl`+click them), then drag one of them.

A box is never smaller than its [qualifiers](Syntax#qualified-associations) need: if they don't fit, it is drawn larger than the size you set.

## The menu of a box

Right-click a box:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-menu-box.png" alt="The right-click menu of a box" width="317">

| Entry | What it does |
|---|---|
| **Go to Code** | opens the text at this type |
| **Add Note…** | a [note](#notes) connected to the box |
| **Rename…** | renames the type and everything that mentions it |
| **Type Parameters…** | see [below](#type-parameters) |
| **Add Member…** | see [below](#members) |
| **Add Referenced Type…** | adds types this one uses, from your code; see [File Management](File-Management#add-a-type-that-a-box-uses) |
| **Collapse** / **Expand** | only the name, or everything |
| **Reset Size** | fits the box to its content again (shown when it has a size) |
| **Colour**, **Kind**, **Accessibility** | fill colour; class, interface, record, …; `public`, `internal`, … |
| **Hide** | takes it off the picture, keeps it in the file |
| **Delete Type** | removes it from the file, with the lines to it; `Delete` does the same |

## Members

Click **+** on the box, or right-click → **Add Member…**:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-member-form.png" alt="The form for a new member" width="348">

The bottom line shows the C# that will be written. The form offers the kinds that fit the type: field, property, method, constructor, event, enum literal.

- **Edit:** double-click the member.
- **Delete:** select it and press `Delete`.

If the type of a new property is a box in the diagram, it appears as a line instead of a row.

## Drawing lines

Drag the circle at the right of a box's header onto another box, and choose the kind:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-connect.png" alt="Choosing the kind of a new line" width="794">

From the left: **association**, **aggregation**, **composition**, **inheritance**. For an interface, the last one is **implements**. Only what is possible between the two types is offered.

- The first three write a new property; you give it a name.
- The last one adds to the list of base types.

To change the kind later, right-click the line:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-menu-line.png" alt="The right-click menu of a line" width="655">

**No Edge** lists the member in the box instead of drawing a line. `Delete` on a selected line removes the member or the base type.

## Shaping lines

CSD routes lines by itself. To shape one, click it:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-line.png" alt="A selected line with its handles" width="694">

The circles are its ends and corners.

| To… | Do this |
|---|---|
| move a part of the line | drag it |
| move an end along the box | drag the end |
| leave the box on another side | drag the first or last part past the edge of the box |
| move a corner | drag it |
| add a step | `Alt`+drag a part of the line, or double-click it and drag |
| remove a corner | double-click it |
| let CSD route it again | right-click → **Reset Route**; **Reset Start** and **Reset End** for the ends |

The name on a line can be dragged too.

## Name, multiplicity and qualifiers

Double-click the name, the multiplicity or the qualifier box of a line:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-association.png" alt="The popup for the name, qualifiers and multiplicity" width="567.5">

CSD rewrites the C# type to match: `1` is `Product`, `0..1` is `Product?`, `*` is `List<Product>`. The first qualifier makes it a dictionary; removing the last one gives a list. See [Multiplicity](Syntax#multiplicity) and [Qualified associations](Syntax#qualified-associations).

## Type parameters

Right-click a box → **Type Parameters…**, or double-click the dashed box:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-type-parameters.png" alt="The popup for type parameters" width="541.5">

The left field is the name, the right one its constraints, as after `where T :` in C#. The rest of the file follows: a new type parameter is filled in as `object` wherever the type is used. One that is still used inside the type can't be removed; the popup says where it is used.

## Notes

- **Free note:** right-click the background → **Add Note…**.
- **Note on a type or member:** right-click it → **Add Note…**. A dashed line connects them, and the note moves with the box.
- Drag a note to move it. Right-click it to edit or delete it.

## Hiding

**Hide** on a box or **Hide Member** on a member takes it off the picture and keeps it in the file. To bring it back, right-click the background (for types) or the box (for members) → **Show** and the name.

## Arranging

- Right-click the background → **Arrange All** lays out every box: base types above the types that derive from them.
- With several boxes selected, right-click one → **Arrange Selection**.

Arranging also forgets the routes you shaped by hand. One `Ctrl+Z` brings everything back.

## Diagram settings

Right-click the background → **Diagram Settings…**. They are saved in the file, in `[diagram: …]`.

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-settings.png" alt="The diagram settings" width="348">

| Setting | What it does | In the file |
|---|---|---|
| **Title** | the diagram's title | `Title("Shop")` |
| **Members** | UML style `+ Name : string`, or C# style `+ string Name` | `MemberStyle(…)` |
| **Type parameters in a dashed box** | see [Generics](Syntax#generics) | `ShowTemplateBoxes` |
| **Show dependencies from** | which dashed "uses" arrows are drawn, see [Dependencies](Syntax#dependencies) | `ShowDependencies(…)` |
| **Include types**, **Exclude types** | which types *Update from Code* brings in | `Include("…")`, `Exclude("…")` |

The background menu also has the exports and **Open as Code**:

<img src="https://raw.githubusercontent.com/wiki/ronaikovacs/CSharpDiagram/images/ui-menu-background.png" alt="The right-click menu of the background" width="222">
