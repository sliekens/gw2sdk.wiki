I recommend using the included development container so you don't have to worry about system-side dependencies. See [this page](https://code.visualstudio.com/docs/remote/containers) if you are unfamiliar with devcontainers. In short, you only need two things:

- Visual Studio Code (and the Remote Development extension pack)
- Docker Desktop

You can ignore the rest of this file if you use the devcontainer. Otherwise install the software from the following sections.

## Required dependencies

- [.NET Core SDK 3.1.x](https://dotnet.microsoft.com/en-us/download/dotnet/3.1)
- [.NET SDK 5.x](https://dotnet.microsoft.com/en-us/download/dotnet/5.0)
- [.NET SDK 6.x](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- One of
    - [.NET Framework 4.8 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) (Windows)
    - [Mono 6.x](https://www.mono-project.com/download/stable/) (Mac/Linux/Windows)
- Visual Studio 2022, Code or Rider

## Optional Windows dependencies

Some features depend on the game client so they can only be tested on Windows.

- [Mumble Client](https://github.com/mumble-voip/mumble/releases)
    - `winget install Mumble.Mumble`
- [Guild Wars 2 Game Client](https://account.arena.net/welcome)

Then start both clients in that order. Restart your game client if it was already running before Mumble, or use a portal/waypoint to a different map.