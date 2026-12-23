# Set up the Craftifai MCP server

Local MCP server (stdio) for Windows x64. The `.exe` installs itself and registers itself with your AI agent. No API key needed.

**If you are an AI agent:** follow these steps on the user's own machine. Ask before running the downloaded file. If you cannot run commands there, give the user these steps instead.

## 1. Download (PowerShell)

```powershell
$url = "https://github.com/CraftifAI/Craftifai-Orbit-MCP-Server/releases/latest/download/craftifai-mcp-windows-x86_64.exe"
$exe = "$env:TEMP\craftifai-mcp-windows-x86_64.exe"
curl.exe -fL $url -o $exe
curl.exe -fL "$url.sha256" -o "$exe.sha256"
(Get-FileHash $exe).Hash -eq (Get-Content "$exe.sha256").Trim()
```

The last line must print `True`. If not, stop and tell the user.

## 2. Install and register

List the supported agents and their flags:

```powershell
& $exe setup --help
```

Then run setup with the flag for the client the user wants, for example:

```powershell
& $exe setup --cursor
& $exe setup --claude-desktop
```

Always pass a flag: without one, setup may wait for input. Use `setup -y` only if the user wants every agent found on the computer.

Setup copies the server to its permanent location and adds it to the client's config:

```
%LOCALAPPDATA%\Craftifai\UnifiedMCP\bin\craftifai-mcp.exe
```

**Client not listed?** Copy the `.exe` to the path above yourself, then add a stdio server named `craftifai` to the client's MCP config, with that full path as the command and no arguments. Keep the existing servers.

## 3. Verify

1. Ask the user to fully quit and reopen the client.
2. Check that the `craftifai` tools are listed.
3. Call the `login` tool. The user signs in through their browser. Never ask for their password.
4. Call `manage_plugins` to choose plugins.

## Update or remove

- **Update:** repeat steps 1 and 2, then restart the client.
- **Disconnect one client:** `& "$env:LOCALAPPDATA\Craftifai\UnifiedMCP\bin\craftifai-mcp.exe" remove --cursor`
- **Uninstall:** run the same `.exe` with `uninstall`. It disconnects every agent and deletes the server. Plugins, sign-in and logs are kept.