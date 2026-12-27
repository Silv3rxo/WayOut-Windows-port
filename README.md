# WayOut for Windows

**Seamless connection. One tap.**

The Windows implementation of
[WayOut](https://github.com/justVisiting992/WayOut), bringing its
WARP-entry and chained-proxy architecture to Windows desktops.

Built with C#/.NET and native WPF, following the original project's
connection logic rather than wrapping its Android application.

> **Status: In development.** No public Windows release is available
> yet.

------------------------------------------------------------------------

## How it works

WayOut uses a two-stage connection:

``` text
       Your Windows PC
              |
              v
       WARP Entry
    MASQUE (HTTP/2 / HTTP/3)
              |
              v
       Checked Exit Config
       (Xray / Proxy)
              |
              v
           Internet
```

The WARP connection acts as the entry point. Proxy configurations are
chained behind it as exits.

The exit is never dialed directly. Traffic passes through the entry
first.

When connecting, WayOut brings up the entry, retrieves its configuration
list through the tunnel, checks configurations in random order, and
selects the first working exit.

If a country is selected, the exit's country is verified before it is
used.

## Windows implementation

The Windows version is designed as a native desktop application.

  Component        Technology
  ---------------- -------------------
  Language         C#
  Framework        .NET 10
  Interface        WPF
  WARP entry       Aether
  Proxy engine     Xray
  Windows target   x64, ARM64 target

The Windows implementation follows the original WayOut connection logic
while adapting the underlying networking and system integration to
Windows.

## Planned Windows functionality

The following functionality is part of the Windows development plan. It
should not be considered publicly released or device-verified yet.

-   Native WPF desktop interface.
-   Persian and English localization.
-   Whole-system VPN through TUN.
-   System proxy and local SOCKS modes.
-   Kill switch and traffic leak protection.
-   Automatic exit selection and spare exits.
-   Connection monitoring and recovery.
-   System proxy restoration after disconnects or crashes.
-   Network sharing with authentication.
-   System tray integration.
-   Portable and installer distributions.

## Downloads

**Not released yet.**

Windows builds are planned to be published alongside the Android APKs
through the same GitHub releases.

Planned distribution formats:

  File                                   Description
  -------------------------------------- ---------------------------------
  `WayOut-<version>-win-x64-setup.exe`   Per-user Windows installer
  `WayOut-<version>-win-x64.zip`         Portable x64 version
  `WayOut-<version>-win-arm64.zip`       ARM64-targeted portable version
  `SHA256SUMS.txt`                       Release file checksums

The release will not ship until the required real-device validation is
complete.

## Important notes

-   Windows is developed separately from the Android implementation.
-   Windows-specific networking functionality requires independent
    testing.
-   TUN and kill switch behavior must be verified on real Windows
    hardware.
-   The planned ARM64 distribution currently uses x64 Aether and Xray
    cores, relying on Windows 11 ARM compatibility.
-   Windows release binaries are planned to use the project's own
    self-signed certificate.

## Original project

WayOut was created by
[justVisiting992](https://github.com/justVisiting992/WayOut).

This Windows implementation follows the original project's architecture
and connection philosophy.

-   [Original Android
    project](https://github.com/justVisiting992/WayOut)
-   [Original
    README](https://github.com/justVisiting992/WayOut/blob/main/README.md)
-   [Windows implementation
    documentation](https://github.com/justVisiting992/WayOut/tree/main/windows)

## License

WayOut is free software licensed under the **GNU Affero General Public
License v3.0 (AGPL-3.0)**.

See
[LICENSE](https://github.com/justVisiting992/WayOut/blob/main/LICENSE)
for details.

------------------------------------------------------------------------

**WayOut**

*Seamless connection, one tap.*
