# VS Code Config Restore

Paste this into Claude Code to restore everything:

```
Clone https://github.com/Owensugiarto/vscodeconfig.git into a temp folder, then:
1. Copy settings.json to %APPDATA%/Code/User/settings.json
2. Copy keybindings.json to %APPDATA%/Code/User/keybindings.json
3. Install all extensions from extensions.txt by running: cat extensions.txt | xargs -I {} code --install-extension {}
```

## Manual restore (if no Claude Code yet)

```powershell
# 1. Copy settings
Copy-Item settings.json "$env:APPDATA\Code\User\settings.json" -Force
Copy-Item keybindings.json "$env:APPDATA\Code\User\keybindings.json" -Force

# 2. Install extensions
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```
