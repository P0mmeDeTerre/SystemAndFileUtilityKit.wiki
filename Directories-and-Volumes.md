# Directories & Volumes

**Format**: every node in this section (Engine/Game/Project directories) returns a path **relative to the
running executable**, always with a trailing slash, e.g. `Get Project Dir` on a project called
`MyProject` typically returns something like `../../../MyProject/`, and `Get Content Dir` on that same
project returns `../../../MyProject/Content/`. If you need a canonical absolute path instead, pass the
result through **Convert Relative Path To Full**, available by default in Unreal.

## Engine directories

| Node | Returns |
|---|---|
| `Get Engine Dir` | The Unreal Engine installation folder. |
| `Get Engine Config Dir` | `Engine/Config/` |
| `Get Engine Content Dir` | `Engine/Content/` |
| `Get Engine Intermediate Dir` | `Engine/Intermediate/` |
| `Get Engine Plugins Dir` | `Engine/Plugins/` |
| `Get Engine Saved Dir` | `Engine/Saved/` |
| `Get Engine Source Dir` | `Engine/Source/` |
| `Get Engine User Dir` | The current user's engine-level directory (location varies by platform). |

## Game directories

| Node | Returns |
|---|---|
| `Get Game Source Dir` | The project's `Source/` folder. |
| `Get Game Developers Dir` | `Content/Developers/` |
| `Get Game Agnostic Saved Dir` | A `Saved` folder shared across every project using this engine install, not specific to this one project. |
| `Get Game User Developer Dir` | The current user's own subfolder under `Content/Developers/`. |

## Project directories

| Node | Returns |
|---|---|
| `Get Project Dir` | The project's root folder. |
| `Get Content Dir` | `Content/` |
| `Get Config Dir` | `Config/` |
| `Get Intermediate Dir` | `Intermediate/` |
| `Get Plugins Dir` | `Plugins/` |
| `Get User Dir DEBUG` | The project's per-user directory (`FPaths::ProjectUserDir`). |
| `Get Log Dir` | `Saved/Logs/` |
| `Get Saved Dir` | `Saved/` |
| `Get Persistent Download Dir` | A platform-managed download-cache folder (mainly relevant on consoles/mobile). |
| `Get Mod Dir` | `Mods/` |

## Platform / user directories

| Node | Notes |
|---|---|
| `Get Base Dir` | The running executable's own folder. |
| `Get Computer Name` | The machine's hostname. |
| `Get User Name` | The current OS user's account name. |
| `Get User Logs Dir` | **Mac only**, returns `""` with a warning logged on Windows/Linux |
| `Get User Preferences Dir` | **Mac only**, returns `""` with a warning logged on Windows/Linux |
| `Get Documents Dir` | The current user's documents folder. |
| `Get User Home Dir` | The current user's home folder. |
| `Get User Settings Dir` | The current user's OS-level settings/application-data folder. |
| `Get User Temp Dir` | The current user's temp folder. |

## Volumes

`Get All Volumes Directories` (`GetAllVolumesDirectories`) returns the root path of every mounted volume
as a `TArray<FString>`.

| Platform | Returns | Example |
|---|---|---|
| **Windows** | One entry per drive letter, including USB drives and connected network drives. | `["C:\\", "D:\\", "E:\\"]` |
| **Mac** | Every mounted volume. | `["/", "/Volumes/Macintosh HD - Data", "/Volumes/MyExternalDrive"]` |
| **Linux** | Physical and mounted paths, including virtual ones such as `/proc`, `/sys` and `/dev`. | `["/", "/boot", "/home", "/media/user/USBDrive"]` |
