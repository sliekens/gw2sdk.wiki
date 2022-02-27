I recommend using the included development container so you don't have to worry about system-side dependencies. See [this page](https://code.visualstudio.com/docs/remote/containers) if you are unfamiliar with devcontainers. In short, you only need two things:

- Visual Studio Code (and the Remote Development extension pack)
- Docker Desktop
- (WSL2 for better filesystem performance on Windows)

If for some reason you don't want to use VSCode and/or Docker, ensure your development machine has the following software installed.

- .NET Core SDK 3.1.x
- .NET SDK 5.x
- .NET SDK 6.x
- .NET Framework 4.6.1+ SDK (Windows) or Mono 6.x (Mac/Linux)
- Visual Studio 2022 or Rider