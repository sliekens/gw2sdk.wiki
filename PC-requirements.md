I recommend using the included development container so you don't have to worry about system-side dependencies. See [this page](https://code.visualstudio.com/docs/remote/containers) if you are unfamiliar with devcontainers. In short, you only need two things:

- [Visual Studio Code](https://code.visualstudio.com/)
    - Install the [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) extension pack as recommended by VSCode when you open this repository's folder.
- [Docker Desktop](https://www.docker.com/products/docker-desktop)

VSCode will now prompt you to reopen the folder in a container. Just click yes, then go grab a coffee. Alternatively you can use the command palette (Ctrl+Shift+P) and do _> Remote Containers: Reopen in Container_.

![Prompt displayed by VSCode](img/dev-container-prompt.png)

The initial setup can take between 4 and 5 minutes. (It does not take that long the next time.)

You can ignore the rest of this file if you will only use the devcontainer. Otherwise install the software from the following sections.

## Required dependencies

- [.NET 6 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- [.NET 5 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/5.0)
- [.NET Core 3.1 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/3.1)
- One of
    - [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) (Windows)
    - [Mono 6.12](https://www.mono-project.com/download/stable/) (Mac/Linux/Windows)
- Visual Studio 2022, Code or Rider

## Optional Windows dependencies

Some features depend on the game client so they can only be tested on Windows.

- [Mumble Client](https://github.com/mumble-voip/mumble/releases)
    - `winget install Mumble.Mumble`
- [Guild Wars 2 Game Client](https://account.arena.net/welcome)

Then start both clients in that order. Restart your game client if it was already running before Mumble, or use a portal/waypoint to a different map.