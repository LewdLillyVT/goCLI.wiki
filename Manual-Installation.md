# Manual Installation

This guide explains how to manually install plugins for goCLI without using the Plugin Library.

## Adding Plugins Manually

To add plugins manually:
1. **Download the plugin file** (in `.py`, `.js`, or `.ps1` format).
2. **Move the plugin file** to the `LOCALAPPDATA\goCLI\plugins` directory.
3. **Ensure dependencies are available**:
   - **JavaScript plugins**: If your plugin requires external modules, place the required modules in `LOCALAPPDATA\goCLI\dependencies`.
   - **Python plugins**: Requires Python 3 installed and added to PATH.
   - **PowerShell plugins**: Ensure PowerShell’s execution policy permits script execution (e.g., `Bypass`).

Once added, your plugin will be ready to run in goCLI!

## Local Plugin Folder Structure

goCLI organizes plugins in the `LOCALAPPDATA\goCLI\plugins` directory:
- **`plugins`**: Store all plugin files here.
- **`dependencies`**: For JavaScript plugins requiring external Node modules.
- **`logs`**: Error logs for troubleshooting.

You can also manage and remove plugins by simply adding or deleting files in this directory.

## Troubleshooting

For troubleshooting issues, review the error logs in `LOCALAPPDATA\goCLI\logs`. Make sure all dependencies are correctly installed and that plugin files have the correct extension.
