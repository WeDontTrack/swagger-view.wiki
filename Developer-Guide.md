# Developer Guide

## Prerequisites
- Node.js (Latest LTS recommended).
- VS Code (Latest recommended).


## Building from Source
Currently, the extension is built manually to allow for complete user auditing
1. **Install VS Code Extension Manager:**
    ```shell
    bash npm install -g @vscode/vscell 
    ```
2. Setup Project:
    ```shell
    git clone [https://github.com/WeDontTrack/swagger-view.git](https://github.com/WeDontTrack/swagger-view.git)
    cd swagger-view
    npm install
    ```
3. Generate VSIX:
    ```shell
    vsce package #enter y to when prompted for user inputs
    ```


## Installation
1. Open the Extensions view in VS Code `(Ctrl+Shift+X)`.
2. Click the `...` (Views and More Actions) menu.
3. Select Install from VSIX... and choose your generated `.vsix` file.