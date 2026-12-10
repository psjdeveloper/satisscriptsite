---
title: Installation
description: SatisScript (SS) is a small, statically typed scripting language and interpreter written in TypeScript.
---

# Installation

This guide explains how to install SatisScript, configure the development environment, and set up the Visual Studio Code extension on your local machine.

## Prerequisites

Before installing SatisScript, make sure the following tools are installed:

- [Node.js](https://nodejs.org/) — JavaScript runtime.
- npm — Node Package Manager.
- [Git](https://git-scm.com/) — Version control system.

## 1. Clone the Repository

Clone the official SatisScript repository using Git:

```bash
git clone https://github.com/SatisCorprperation/SatisScript.git
```

## 2. Navigate to the Project

Move into the cloned repository directory:

```bash
cd SatisScript
```

## 3. Install Dependencies

Install the required project dependencies using npm:

```bash
npm install
```

npm will download and install the dependencies specified by the project.

## 4. Verify Installation

Run the included sample program to verify that SatisScript is working:

```bash
npm start -- run sample.ss
```

**Expected Output:**

```text
HI
```

If the sample program executes successfully, your SatisScript environment is ready.

## 5. Running SatisScript Scripts

To execute any `.ss` source file, use:

```bash
npm start -- run path/to/script.ss
```

Replace `path/to/script.ss` with the location of your source file.

## 6. Visual Studio Code Extension

SatisScript also provides a Visual Studio Code extension that offers language support and a built-in runner for `.ss` source files.

The extension includes a compiled copy of the SatisScript lexer, parser, and interpreter. Therefore, you do not need a separate SatisScript repository checkout or Node.js dependencies to run programs through the extension.

### Install the Extension

The extension is available on the Visual Studio Marketplace:

**[Install SatisScript for VS Code](https://marketplace.visualstudio.com/items?itemName=gtref.satisscript-vscode)**

Alternatively, you can install it manually using a VSIX package:

1. Download the `satisscript-vscode-0.1.4.vsix` package.
2. Open Visual Studio Code.
3. Open the Command Palette using `Ctrl + Shift + P` (Windows/Linux) or `Cmd + Shift + P` (macOS).
4. Select **Extensions: Install from VSIX...**.
5. Choose the downloaded VSIX file.
6. Open any `.ss` source file.

VS Code will automatically recognize SatisScript files.

### Language Support

The extension provides syntax highlighting for SatisScript language constructs, including:

- Variable declarations (`let`, `const`)
- Conditional statements (`if`, `ifelse`)
- Loops (`for`)
- Arithmetic expressions
- Strings and interpolated strings
- Built-in functions such as `print`

It also includes code snippets for commonly used keywords:

`let`, `const`, `print`, `if`, `ifelse`, `for`, and `fstr`.

### Running Programs with the Built-in Runner

You can execute SatisScript programs directly inside VS Code.

1. Open a `.ss` source file.
2. Select the **SatisScript** icon from the Activity Bar.
3. Open the **Runner** panel.
4. Click **Run current file**.
5. View program output and errors directly in the panel.

You can also execute the current file using:

- **Windows/Linux:** `Ctrl + F5`
- **macOS:** `Cmd + F5`

Alternatively, use **SatisScript: Run Current File** from the Command Palette.

Execution results are also available under:

**View → Output → SatisScript**

The runner uses the current editor contents, including unsaved changes. You can use the **Clear** option to empty the output panel.

### Extension Resources

- [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=gtref.satisscript-vscode)
- [Extension Source Code](https://github.com/SatisCorprperation/SatisScript/)
- [Report Issues](https://github.com/SatisCorprperation/SatisScript/issues)

## 7. Troubleshooting

**Node.js or npm not found**

Make sure Node.js is installed and available in your system's PATH.

**Dependencies not installed**

Run the following command from the project directory:

```bash
npm install
```

**Script execution issues**

Verify that the source file exists and uses the `.ss` extension. Also ensure that the command is executed from the correct project directory.

**VS Code extension not working**

Make sure the extension is installed and enabled. If necessary, reload the VS Code window and reopen your `.ss` file.

## Next Step

Continue to the [Language Guide](./language-guide) to explore SatisScript syntax, variables, data types, operators, conditionals, and loops.

---

**Repository:** [SatisScript on GitHub](https://github.com/SatisCorprperation/SatisScript)