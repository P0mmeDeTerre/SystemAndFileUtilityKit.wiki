# Hardware & System Info

Read-only hardware and OS queries. Nodes are `BlueprintPure` unless noted.

`Get Free Space For Path`, `Get Total Space For Path` and `Get File Version` take a path and check it with
[`Is Path Safe`](Safe-Paths-and-Security). `Get Drive Stats` takes a drive, not a path, and is not checked.

## CPU

| Node | Returns |
|---|---|
| `Get CPU Cores` | `int`: number of logical cores (hyperthreads included) |
| `Get CPU Infos` | `FFileToolManagerCPUInfos { Brand, Vendor, NumCores, NumThreads, ClockSpeedMHz }` |

### `ClockSpeedMHz`

`-1` if unavailable.

| Platform | Value |
|---|---|
| Windows | Base clock (Turbo Boost is not included) |
| Linux | Current clock of the first core, it changes with the load |
| macOS (Intel) | Base clock |
| macOS (Apple Silicon) | Always `-1` |

## GPU

`Get GPU Infos` → `FFileToolManagerGPUInfos`:

| Field | Meaning |
|---|---|
| `IsValid` | `true` if the driver information could be read |
| `Brand`, `Description`, `Provider`, `VendorId` | GPU and vendor identification |
| `DriverDate`, `DriverUserVersion`, `DriverInternalVersion` | Driver version |
| `RHI` | Active rendering API (D3D12, Vulkan, Metal...) |
| `DedicatedVideoMemoryBytes` | Total VRAM |
| `CurrentVideoMemoryUsageBytes` | VRAM used by this game |
| `VideoMemoryBudgetBytes` | VRAM the OS recommends this game to stay under |
| `SystemWideVideoMemoryUsageBytes` | VRAM used by all processes on the machine |

The four memory fields are in bytes and are `-1` when unavailable.

| Field | Windows | macOS | Linux |
|---|---|---|---|
| `DedicatedVideoMemoryBytes` | Yes, with any RHI | Yes | AMD and some Intel GPUs. `-1` with the proprietary NVIDIA driver |
| `CurrentVideoMemoryUsageBytes` | Yes | Yes | `-1` |
| `VideoMemoryBudgetBytes` | Yes | Yes (same value as total) | `-1` |
| `SystemWideVideoMemoryUsageBytes` | Yes | `-1` | Yes (when the driver exposes it) |

## Memory (RAM)

`Get Memory Infos` → `FFileToolManagerMemoryInfos { TotalPhysicalRAM, AvailablePhysicalRAM,
UsedPhysicalRAM, TotalVirtualMemory, AvailableVirtualMemory }`, all `int64` in bytes. Use
`Octets To Mo` / `Go` / `To` to convert.

## Display

`Get Display Infos` → `FFileToolManagerDisplayInfos { NumMonitors, PrimaryDisplayWidth,
PrimaryDisplayHeight, VirtualDisplayWidth, VirtualDisplayHeight }`. The virtual size is the bounding box of
all connected monitors.

### Monitors

| Node | Signature | Notes |
|---|---|---|
| `Get Monitor List` | `GetMonitorList()` → `TArray<FFileToolManagerMonitorInfo>` | Name, Id, native resolution, position, work area, primary flag, DPI. |
| `Move Window To Monitor` | `MoveWindowToMonitor(int32 monitorIndex, bool bMaximize = true)` → `bool` | Moves the game window to a monitor of `Get Monitor List`. `false` if the index is invalid. |
| `Start Watching Monitor Changes` / `Stop Watching Monitor Changes` | `(callback)` / `()` | Calls `callback` with the new monitor list when the monitor setup changes. |

## Storage

| Node | Signature | Notes |
|---|---|---|
| `Get Drive Stats` | `GetDriveStats(const FString& drive)` → `FFileToolManagerDriveStats { DriveName, UsedBytes, FreeBytes, DriveType }` | See below. |
| `Get Free Space For Path` | `GetFreeSpaceForPath(FString path)` → `int64` | Free bytes on the drive that holds `path`. Works with any drive (subst, network). |
| `Get Total Space For Path` | `GetTotalSpaceForPath(FString path)` → `int64` | Total bytes on the drive that holds `path`. |
| `Get File Version` | `GetFileVersion(const FString& path)` → `int64` | Windows only. `-1` on Mac and Linux. |
| `Octets To Mo` / `Octets To Go` / `Octets To To` | `(int64 octets)` → `double` | Bytes to MB / GB / TB. |

### `Get Drive Stats`

| Platform | `FreeBytes` / `UsedBytes` | `DriveType` |
|---|---|---|
| Windows | Read live at each call | `HDD`, `SSD`, `NVMe` or `Other` |
| Mac | Space available to a normal user | Always `Unknown` |
| Linux | Space available to a normal user | Always `Unknown` |

On Windows, `DriveType` is `Unknown` when the drive does not report it (some USB enclosures, old drives);
the byte values are still valid. A hybrid drive (SSHD) is reported as `HDD`.

## Network & power

| Node | Returns |
|---|---|
| `Get Local IP Address` | `FString`: local IP address |
| `Is On AC Power` | `bool`: `true` if plugged in |
| `Get Battery Level` | `int`: 0-100, or `-1` if there is no battery |

## Identity & locale

| Node | Returns |
|---|---|
| `Get Device Id` | `FString`: identifier of the physical machine. Survives an OS reinstall. |
| `Get Operating System Id` | `FString`: identifier of the OS installation. Changes after a reinstall. |
| `Get Computer Name` | See [Directories & Volumes](Directories-and-Volumes) |
| `Get Os Version` | `FString` |
| `Get Default Language` / `Get Default Locale` | `FString` |
| `Get Timezone Id` | `FString`. Falls back to `"UTC±HH:MM"` if the platform returns nothing. |

### Where the ids come from

| Platform | `Get Device Id` | `Get Operating System Id` |
|---|---|---|
| Windows | SMBIOS system UUID | Registry `MachineGuid` |
| Mac | Hardware serial number | Platform UUID |
| Linux | `/sys/class/dmi/id/product_uuid`, empty on most distributions without root | `/etc/machine-id` |

`Get Operating System Id` is never empty on the three platforms. Use `Get Device Id` when the id must
survive an OS reinstall (hardware-locked licenses), and handle an empty result on Linux.
