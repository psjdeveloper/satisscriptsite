---
title: VS Code Extension
description: SatisScript for Visual Studio Code provides language support and a built-in runner for writing and executing .ss source files.
---

# Visual Studio Code Extension

SatisScript provides an official Visual Studio Code extension for developing, editing, and running `.ss` source files directly within the editor.

The extension combines language support with a built-in execution environment, making SatisScript development easier and more convenient.

Unlike a traditional editor extension, SatisScript for VS Code includes a compiled copy of the language's lexer, parser, and interpreter. This means you do not need a separate SatisScript repository checkout, Node.js dependencies, or an external interpreter to execute your programs through the extension.

**SatisScript Project:** [SatisCorprperation/SatisScript](https://github.com/SatisCorprperation/SatisScript/)

## 1. Installation

SatisScript for VS Code is available through the Visual Studio Marketplace.

**Marketplace:** [Install SatisScript for VS Code](https://marketplace.visualstudio.com/items?itemName=gtref.satisscript-vscode)

Alternatively, you can install the extension manually using a VSIX package.

### Installing from VSIX

1. Download the `satisscript-vscode-0.1.4.vsix` package.
2. Open Visual Studio Code.
3. Open the Command Palette using `Ctrl + Shift + P` (Windows/Linux) or `Cmd + Shift + P` (macOS).
4. Search for and select **Extensions: Install from VSIX...**.
5. Select the downloaded VSIX file.
6. Open a `.ss` source file.

VS Code will automatically recognize SatisScript files.

## 2. File Extension

SatisScript source files use the `.ss` file extension.

Example:

```text
hello.ss
```

Create a new file with the `.ss` extension to start writing SatisScript programs.

## 3. Writing SatisScript Code

Once the extension is installed, you can write SatisScript programs directly inside Visual Studio Code.

Example:

```ss
let name = "SatisScript";
let version = 1;

print(f"Welcome to ${name} v${version}!");
```

The extension provides syntax highlighting for language constructs, including:

- Variable declarations (`let`, `const`)
- Conditional statements (`if`, `ifelse`)
- Loops (`for`)
- Arithmetic expressions
- Strings and interpolated strings
- Built-in functions such as `print`

### Code Snippets

The extension also provides ready-to-use code snippets to speed up development.

Type any of the following keywords inside a `.ss` file to access the corresponding snippet:

| Keyword | Description |
| --- | --- |
| `let` | Variable declaration |
| `const` | Constant declaration |
| `print` | Print statement |
| `if` | Conditional statement |
| `ifelse` | Conditional with an alternative branch |
| `for` | Loop structure |
| `fstr` | Interpolated string |

## 4. Running SatisScript Programs

SatisScript for VS Code includes a built-in runner that allows you to execute programs without leaving the editor.

### Using the Runner Panel

1. Open a `.ss` source file.
2. Select the **SatisScript** icon from the Activity Bar.
3. Open the **Runner** panel.
4. Click **Run current file**.
5. View the program output and errors directly in the panel.

You can also use the **Clear** option to clear the runner output.

### Using Keyboard Shortcuts

You can execute the currently open SatisScript file using:

- **Windows/Linux:** `Ctrl + F5`
- **macOS:** `Cmd + F5`

Alternatively, open the Command Palette and execute:

```text
SatisScript: Run Current File
```

### Viewing Execution Output

Execution results are also available through the VS Code Output panel.

Navigate to:

**View → Output → SatisScript**

The runner executes the current editor contents, including unsaved changes. This allows you to test modifications without saving the file first.

## 5. Example Program

The following example demonstrates variable declarations, string interpolation, loops, and output in SatisScript.

```ss
let name = "Ada";
print(f"Hello, ${name}!");

let i = 0;

for (i < 3) {
    print(i);
    i = i + 1;
}
```

**Expected Output:**

```text
Hello, Ada!
0
1
2
```

The `for` loop continues executing its body while its condition remains true. Updating the loop variable ensures that the condition eventually becomes false.

## 6. Extension Development

You can also contribute to or modify the SatisScript VS Code extension.

### Setting Up the Development Environment

1. Clone the [SatisScript repository](https://github.com/SatisCorprperation/SatisScript/).
2. Open the extension folder in Visual Studio Code.
3. Press `F5` to launch an Extension Development Host.
4. Test the extension in the newly opened VS Code window.

### Building the Extension

From the repository root, execute:

```bash
npm run build
```

This compiles the TypeScript interpreter into the extension and prepares it for distribution.

To package the extension, run the following command from the extension folder:

```bash
npm run package
```

The generated VSIX package will appear in the extension folder.

## 7. Additional Information

| Property | Details |
| --- | --- |
| Extension Name | SatisScript for VS Code |
| Publisher | gtref |
| Extension Identifier | `gtref.satisscript-vscode` |
| Version | 0.1.5 |
| Language | SatisScript |
| File Extension | `.ss` |
| Platform Support | Universal |

### Categories

[Programming Languages](https://marketplace.visualstudio.com/search?sortBy=Installs&category=Programming%20Languages&target=VSCode)

### Tags

- `satisscript`
- `ss`
- `keybindings`
- `snippet`

### Resources

- [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=gtref.satisscript-vscode)
- [GitHub Repository](https://github.com/SatisCorprperation/SatisScript)
- [Homepage](https://github.com/SatisCorprperation/SatisScript#readme)
- [Issue Tracker](https://github.com/SatisCorprperation/SatisScript/issues)
- [License](https://marketplace.visualstudio.com/items/gtref.satisscript-vscode/license)

---

**SatisScript** — Small Language. Big Possibilities.