## 🛠️ `Tooling-&-IDE.md`

Logos includes a professional VS Code extension with a Language Server (LSP).

### Location
The extension source code is located in `packages/logos-vscode`.

### Features
*   Syntax Highlighting.
*   Snippet completion (`mystery`, `icon`, etc.).
*   Real-time error detection (Type mismatches, unreachable code).

### Installation Guide

1.  **Dependencies:** Ensure you have `npm` and `node` installed.
2.  **Build:**
    ```bash
    cd packages/logos-vscode
    npm install
    # Install vsce if you haven't: npm install -g @vscode/vsce
    vsce package
    ```
3.  **Install:** This generates a `.vsix` file. In VS Code, go to the Extensions view -> `...` -> `Install from VSIX...` and select the file.

### Bundled Server
For a production experience, the extension can use a bundled Python executable so the user doesn't need Python installed.
*   **Windows:** Run `packages/logos-vscode/server/build_server_win.ps1` to compile the LSP into an `.exe` before packaging.