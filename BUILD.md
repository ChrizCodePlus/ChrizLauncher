# Building from source

[Home](README.md) · [Architecture](docs/architecture.md) · [Release checks](docs/updates.md)

These commands require a source checkout containing the four project directories. The documentation bundle alone cannot build the application. Development reports used SDK 11.0.100 to target `net10.0`. Use a compatible .NET SDK and access to the configured package feeds.

## Local build

From the repository root, check the SDK, then build the application and installer.

```sh
dotnet --info
dotnet build ChrizLauncher/ChrizLauncher.csproj -c Release
dotnet build ChrizLauncher.Setup/ChrizLauncher.Setup.csproj -c Release
```

Run the application from source with a disposable test account. A local development launch may access the same user data as an installed build.

```sh
dotnet run --project ChrizLauncher/ChrizLauncher.csproj -c Release --no-build
```

## Installer checks

Run these from the same checkout after building the installer.

```sh
dotnet run --project ChrizLauncher.Setup/ChrizLauncher.Setup.csproj -c Release --no-build -- --self-test
dotnet run --project ChrizLauncher.Setup/ChrizLauncher.Setup.csproj -c Release --no-build -- --update-test
dotnet run --project ChrizLauncher.Setup/ChrizLauncher.Setup.csproj -c Release --no-build -- --integration-test
```

Record each exit code and retain sanitized output. Repeat runtime tests on each target platform.

## Platform-specific outputs

Example for Windows x64. For Linux, replace every occurrence of `win-x64` with `linux-x64` and use a separate destination.

```sh
dotnet publish ChrizLauncher.GameHost/ChrizLauncher.GameHost.csproj -c Release -r win-x64 --self-contained true -o artifacts/win-x64/GameHost
dotnet publish ChrizLauncher/ChrizLauncher.csproj -c Release -r win-x64 --self-contained true -o artifacts/win-x64/Launcher
dotnet publish ChrizLauncher.Setup/ChrizLauncher.Setup.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o artifacts/win-x64/Setup
```

These commands produce separate development outputs. Release assembly must preserve the runtime layout expected by the launcher and package the correct host. Official signing is a separate maintainer operation. Contributors do not need the production private key.
