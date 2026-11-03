# Settings

## Project Settings

Go to **Edit > Project Settings > Plugins > System & File Utility Kit**.

![Project Settings panel](images/project-settings.png)

| Setting | Default | Description |
|---|---|---|
| **Safe Path** | `Blacklist` | `Disabled`, `Blacklist` or `Whitelist`. See [Safe Paths & Security](Safe-Paths-and-Security). |
| **Is Recursive** | `true` | Enabled: a path matches an entry of **Paths List** when the entry is one of its folder names. Disabled: only a path equal to an entry matches. |
| **Paths List** | System folders of Windows, macOS and Linux | Folders blocked in `Blacklist` mode, or allowed in `Whitelist` mode. Entries can be added and removed. |
| **Make Unreal Default Paths Safe** | `true` | The Unreal directories listed in [Directories & Volumes](Directories-and-Volumes) (project, content, saved, engine...) and everything under them are always safe. |

## Default Paths List

| Platform | Entries |
|---|---|
| Windows | `Windows`, `Program Files`, `Program Files (x86)`, `ProgramData`, `Users`, `Documents and Settings`, `Config.Msi`, `Windows.old`, `System Volume Information`, `$Recycle.Bin`, `Temp` |
| macOS | `System`, `Library`, `Applications`, `private`, `Volumes`, `cores` |
| Linux | `etc`, `proc`, `sys`, `root`, `boot`, `dev`, `var`, `snap` |

With **Is Recursive** enabled, an entry is a folder name, not a full path. `bin`, `lib` and `usr` are not in
the default list because they are also common names for project folders.
