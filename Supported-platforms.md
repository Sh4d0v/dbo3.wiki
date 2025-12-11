# Supported platforms

> [!TIP]
> _There is a port for the Unity engine that allows compilation for mobile devices. However, this is not a ready-made solution, but rather a curiosity._

--------------------------------------------------------------------------------------------
| OS                  | Official | Status | Notes                                          |
----------------------|----------|--------|-------------------------------------------------
| [Linux](#linux)     |    ✅    |   ✅   | ARM64 not currently supported                  |
| [MacOS](#macos)     |    ✅    |   ✅   | ARM64 only supported via [Rosetta][rosetta]    |
| [Windows](#windows) |    ✅    |   ✅   | Only 10+ on x64 supported, but others may work |
| Android             |          |        | 🚫 Not Yet Supported                           |
| iOS                 |          |        | 🚫 Not Yet Supported                           |
--------------------------------------------------------------------------------------------

## 1. Linux

---------------------------------------------------------------------------------------------------------------------------------------------------
| Distro              | Kernel             | Status | Notes                            | Version tested                                           |
----------------------|--------------------|--------|----------------------------------|----------------------------------------------------------|
| Manjaro             | 5.15.133-1-MANJARO |   ✅   | Only tested on dev machine       |                                                          |
| Arch                | 6.13.2-arch1-1     |   ✅   | Only tested on dev machine       | v0.8.0.433-beta+7542bc79922660075708287220a648a150a54d8f |
---------------------------------------------------------------------------------------------------------------------------------------------------

## 2. MacOS

> [!TIP]
> Note: Launching the Client/Server from Finder via clicking appears to launch it from `$HOME`.
> You need to launch them from the command line or via a wrapper (not included).

> You may need to install [Rosetta 2](https://support.apple.com/en-us/102527)

------------------------------------------------------------------------
| Version          | Official | Status | Notes                         | 
-------------------|----------|--------|-------------------------------|
| 11.7 Big Sur     |    🚫    |   ⚠️  | Untested                      |
| 12.7 Monterey    |    🚫    |   ⚠️  | Untested                      |
| 13.6 Ventura     |    ✅    |   ✅  | Only tested on dev machine    |
| 14.0 Sonoma      |    ✅    |   ✅  | Untested                      |
------------------------------------------------------------------------

## 3. Windows
> You may need to install [.NET 8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
------------------------------------------------------------------------
| Version          | Official | Status | Notes                         | 
-------------------|----------|--------|-------------------------------|
| Windows 7        |    🚫    |   ⚠️  | End-of-Life 2020-01-14        |
| Windows 8        |    🚫    |   ⚠️  | End-of-Life 2016-01-12        |
| Windows 8.1      |    🚫    |   ✅  | End-of-Life 2023-07-11 + [KB3118401](https://www.microsoft.com/en-us/download/details.aspx?id=51109)  |
| Windows 10       |    ✅    |   ✅  |                               |
| Windows 11       |    ✅    |   ✅  |                               |
------------------------------------------------------------------------


[rosetta]: https://support.apple.com/en-us/HT211861