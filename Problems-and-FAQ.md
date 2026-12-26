**On this page:** [Problems](#problems) · [Lines](#questions-about-lines) · [Files](#questions-about-files) · [Other questions](#other-questions)

## Problems

| What you see | What to do |
|---|---|
| The `.csd` opens as text | **VS Code:** right-click the tab → **Reopen Editor With…** → **CSD Diagram**. **Visual Studio:** right-click the file → **Open With…** → **CSD Diagram** → **Set as Default**. |
| A message about .NET | Install the [.NET 10 runtime](https://dotnet.microsoft.com/download/dotnet/10.0), then click **Retry**. |
| The diagram is grey and doesn't react | The text has a syntax error. Fix the line shown in **Problems** (`Ctrl+Shift+M`) or the **Error List**, and the diagram comes back. |
| The diagram stays empty | Close the tab and open the file again. |
| The diagram stops updating | **CSD: Restart Engine** in the Command Palette; in Visual Studio **Extensions → CSD → Restart Engine**. |
| A box or a member is missing | It may be hidden: right-click the background or the box → **Show …**. |
| Editing is slow in a very large file | A known limit with hundreds of members. Split the diagram into several `.csd` files. |
| Visual Studio: the commands are missing in Solution Explorer | Open a solution or a `.csd` first. |
| Visual Studio: the text has no colours | Update Visual Studio to 18.13 or later. |
| Something else | Open **View → Output**, choose **CSD**, and include that log when you [report the problem](https://github.com/ronaikovacs/CSharpDiagram/issues). |

## Questions about lines

**I added a property, but there is no line.**
Its type must be in the same `.csd`, neither box may be hidden, and the member must not have `[NoEdge]`.

**Why are some properties lines and others text?**
A property whose type is a box in the diagram is a line; the others are text.

**Can I show it as text anyway?**
Right-click the line → **No Edge**.

**Can I draw a line that isn't in the code?**
No. Every line comes from the C# in the file. For a remark, use a [note](Diagram-Editing#notes).

**A line takes a strange way.**
Drag its parts, or right-click → **Reset Route**.

**Why is my box larger than the size I set?**
Its qualifiers need the room. The size in the file stays as you set it.

## Questions about files

**Does CSD change my `.cs` files?**
Not when it reads them for a diagram. Only **Generate C# Skeleton…** writes `.cs` files, and it asks before overwriting any.

**Is a `.csd` compiled?**
No. It is C# *syntax*, but it is never built. Missing bodies and unknown types are fine.

**Can I have several diagrams of the same code?**
Yes. Make one `.csd` per topic, each with its own types and layout.

**What happens to my comments and formatting?**
They stay. A change on the diagram rewrites only what it touches.

**How do I put a diagram into a README or wiki?**
**Export as SVG…**, commit the file and link it as an image. Or **Export as Mermaid…** and paste it into a `mermaid` code block.

## Other questions

**Which kinds of diagrams are there?**
Class diagrams only.

**Can one team use both VS Code and Visual Studio?**
Yes. The files and the diagrams are the same.

**Where are the exact rules of the format?**
In the specification: [csd-syntax.md](https://github.com/ronaikovacs/CSharpDiagram/blob/main/docs/csd-syntax.md).
