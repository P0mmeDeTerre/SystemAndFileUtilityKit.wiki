# Platform Support Matrix

All nodes are available on Windows, Mac and Linux, in the Editor and in packaged builds, except the
differences listed below. Tested on Windows. The Mac and Linux versions are implemented but not tested yet.

## Differences

| Node | Windows | Mac | Linux |
|---|---|---|---|
| `Get File Version` | ✅ | `-1` | `-1` |
| `Start Watching Directory` (subdirectories) | ✅ | ✅ | ⚠️ See [Directory Watcher](Directory-Watcher) |
| `Get Drive Stats` | ✅ with `DriveType` | ✅ `DriveType` is `Unknown` | ✅ `DriveType` is `Unknown` |
| `Get User Logs Dir`, `Get User Preferences Dir` | Empty | ✅ | Empty |
| `Open File Dialog`, `Open Directory Dialog`, `Save File Dialog` | ✅ | ✅ | ❌ `ApiUnavailable` |
| `Copy Files To Clipboard`, `Get Files From Clipboard` | ✅ | ✅ | ❌ |
| `Set File Hidden` | Hidden attribute | Leading `.` in the name | Leading `.` in the name |
| `Create Symlink` | ✅ Developer Mode or Administrator required | ✅ | ✅ |
| `Get CPU Infos` (`ClockSpeedMHz`) | Base clock | Base clock, `-1` on Apple Silicon | Current clock |
| `Get GPU Infos` (video memory) | All fields | `SystemWideVideoMemoryUsageBytes` is `-1` | Total and system-wide only, `-1` with the proprietary NVIDIA driver |
| `Get Device Id` | ✅ | ✅ | Empty on most distributions without root |

See [File Attributes & Metadata](File-Attributes-and-Metadata), [Hardware & System Info](Hardware-and-System-Info),
[Directories & Volumes](Directories-and-Volumes) and
[OS Dialogs, Clipboard & Environment](OS-Dialogs-Clipboard-and-Environment).
