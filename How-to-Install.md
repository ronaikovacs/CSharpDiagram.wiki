The same diagrams and files work in both editors, so a team can mix them.

## VS Code

You need **VS Code 1.100 or later** on Windows, macOS or Linux.

- **In VS Code:** open the Extensions view (`Ctrl+Shift+X`), search for **C# Diagram (CSD)** and click **Install**.
- **From a terminal:**

  ```powershell
  code --install-extension ronaikovacs.csd-vscode
  ```

- **From a file** (no Marketplace access): download `csd-vscode-<version>.vsix` from the [Releases page](https://github.com/ronaikovacs/CSharpDiagram/releases), then Extensions view → **⋯** → **Install from VSIX…**.

VS Code also installs Microsoft's **.NET Install Tool**, which CSD needs. The first time you open a diagram, CSD may download the **.NET 10 runtime** (about 10 seconds). If .NET 10 or later is already installed, nothing is downloaded.

## Visual Studio

You need **Visual Studio 2026** (18.0 or later) on Windows, x64 or Arm64.

- **In Visual Studio:** **Extensions → Manage Extensions**, search for **C# Diagram (CSD)**, click **Install**, then close Visual Studio so that the installer can finish.
- **From the Marketplace:** [C# Diagram (CSD) for Visual Studio](https://marketplace.visualstudio.com/items?itemName=ronaikovacs.csd-visualstudio).
- **From a file:** download `csd-visualstudio-<version>.vsix` from the [Releases page](https://github.com/ronaikovacs/CSharpDiagram/releases) and double-click it.

CSD needs the **.NET 10 runtime** or later. It looks in the folder in `DOTNET_ROOT`, then in `C:\Program Files\dotnet`, then uses the copy that comes with Visual Studio. If there is none, the diagram shows a yellow bar with **Download .NET 10**; install it and click **Retry**. In Visual Studio, CSD never downloads anything itself.

## Is it working?

Create an empty file `Test.csd` and open it. You should see an empty diagram with **+ Class**, **+ Interface**, **+ Enum** and **+ Other** at the top. If not, see [Problems and FAQ](Problems-and-FAQ).

Next: [Basic Concept](Basic-Concept).

## Updating and uninstalling

Both editors update the extension from the Marketplace. If you installed from a file, install the newer file the same way.

Uninstall it like any other extension. Your `.csd` files are ordinary text files and stay as they are.
