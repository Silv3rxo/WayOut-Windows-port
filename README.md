# WayOut for Windows

**A native Windows port of
[WayOut](https://github.com/justVisiting992/WayOut).**

WayOut for Windows aims to bring the original Android application's
features, design, and connection workflow to Windows 10 and Windows 11.

This is a native port, not an Android emulator, browser wrapper, or
repackaged mobile application. The goal is functional equivalence
wherever Windows provides a viable equivalent.

> **Development status:** In development. The Windows implementation is
> not yet a publicly released, fully validated application. Features
> described as goals or planned work below should not be assumed to be
> implemented.

------------------------------------------------------------------------

## Project goals

The Windows port follows five priorities:

-   **Feature parity:** Preserve the original application's features and
    behavior wherever technically possible.
-   **Visual fidelity:** Recreate the original WayOut interface, design
    language, and interactions while adapting them to desktop use.
-   **Native integration:** Use Windows capabilities for networking,
    permissions, filesystem access, and system integration.
-   **Maintainable engineering:** Keep the codebase modular, organized,
    and split into focused files and components.
-   **Real functionality:** No fake controls, placeholder screens
    presented as finished features, or simulated networking.

When an Android feature cannot be reproduced directly, the project
should document the limitation and implement the closest practical
Windows alternative.

## Connection architecture

WayOut's core connection approach uses a WARP entry followed by a proxy
exit.

``` text
       Windows PC
           |
           v
      WARP entry
   MASQUE / Aether
           |
           v
    Selected proxy exit
        Xray core
           |
           v
        Internet
```

The WARP connection provides the entry path. Proxy configurations are
used as exits through that entry rather than being dialed directly.

The upstream project documents configuration checking through the entry
tunnel, country verification when a country is selected, spare exits,
and switching entry carriers when traffic stops flowing. The Windows
port must preserve the original behavior where the platform and
implementation allow it.

For the authoritative description of the original connection logic, see
the [upstream WayOut
repository](https://github.com/justVisiting992/WayOut).

## Windows technology

The upstream Windows implementation documentation specifies the
following technology direction:

  Area                          Technology
  ----------------------------- ---------------
  Language                      C#
  Framework                     .NET 10
  Desktop UI                    WPF
  WARP entry                    Aether
  Proxy engine                  Xray
  Initial architecture target   Windows x64
  Additional target             Windows ARM64

The Windows implementation adapts Android-specific services and APIs to
Windows equivalents. It is developed as a separate desktop application
while following the original project's architecture and behavior.

## Porting requirements

The work is not complete merely because the application launches. The
port must be assessed and validated across the full application.

### Repository and architecture review

-   Inspect the complete upstream repository, its architecture,
    dependencies, and existing implementation.
-   Identify Android-specific APIs, services, permissions, and lifecycle
    assumptions.
-   Decide what can be reused and what must be replaced with
    Windows-native implementations.
-   Record platform limitations and migration decisions.

### Application experience

-   Recreate the original WayOut UI as closely as practical.
-   Adapt layouts and interactions for keyboard, mouse, and Windows
    desktop conventions.
-   Preserve the original design language and user workflows.
-   Support the planned Persian and English interface.

### Networking and system integration

-   Preserve the original WARP-entry and proxy-exit connection model.
-   Implement Windows-appropriate networking and permission handling.
-   Validate system-wide routing and proxy behavior before describing
    them as supported.
-   Handle disconnects, failures, cleanup, and restoration of modified
    system settings safely.

### Engineering quality

-   Use a modular, multi-file project structure.
-   Keep UI, networking, configuration, and platform-specific code
    separated.
-   Include useful logging and actionable error messages.
-   Avoid placeholder implementations and unconnected UI controls.
-   Build and run the application, test major workflows, and fix
    discovered issues.

## Windows-specific considerations

Android and Windows do not expose identical APIs or application
lifecycle behavior. Some features may need a different implementation or
additional user permissions on Windows.

The port must document any feature that cannot be reproduced exactly,
explain why, and identify the closest viable alternative.
Platform-specific behavior must be tested on Windows rather than assumed
to work because the Android version works.

## Development status

The Windows port is under development. The upstream Windows
documentation describes a native WPF implementation and a release plan,
but a planned feature is not proof that it is already implemented or
validated.

In particular, system-wide TUN routing, kill-switch behavior, proxy
restoration, LAN sharing, tray behavior, installers, and release
readiness require Windows-specific implementation and testing before
they can be advertised as working.

No public Windows release should be considered available until a tested
build is published.

## Build and setup

Build instructions will be published when the Windows source and
dependency setup are ready for reproducible builds.

Do not assume that Android build instructions apply to the Windows
project.

## Downloads

There is currently no confirmed public Windows release.

When release builds are available, they should be published through the
project's [GitHub
Releases](https://github.com/justVisiting992/WayOut/releases) page with
the relevant architecture, installation instructions, and checksums.

## Project links

-   [Original WayOut
    repository](https://github.com/justVisiting992/WayOut)
-   [Original Android
    README](https://github.com/justVisiting992/WayOut/blob/main/README.md)
-   [Windows implementation
    documentation](https://github.com/justVisiting992/WayOut/tree/main/windows)
-   [GitHub
    Releases](https://github.com/justVisiting992/WayOut/releases)

## License and attribution

WayOut is distributed under the GNU Affero General Public License v3.0
(AGPL-3.0), according to the upstream repository.

Review the upstream
[LICENSE](https://github.com/justVisiting992/WayOut/blob/main/LICENSE),
preserve required notices, and include applicable notices for
third-party components in this Windows port. The Windows repository
should make its own licensing and attribution files available.

------------------------------------------------------------------------

**WayOut for Windows**

*A native Windows port. The original experience, adapted for desktop.*
