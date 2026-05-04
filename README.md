# ScreenshotBlocker

ScreenshotBlocker is a small Windows desktop utility that installs a low-level keyboard hook and blocks common screenshot shortcuts while it is running.

It currently blocks:

- `PrintScreen`
- `Alt + PrintScreen`
- `Win + Shift + S`

## Requirements

- Windows
- .NET 8 SDK

The project targets `net8.0-windows` and uses Windows Forms for the message loop, so the application itself must run on Windows.

## Run

```bash
dotnet run --project ScreenshotBlocker.csproj
```

When the app is running, it writes blocked shortcut events to the console. Stop it with `Ctrl+C`.

## Build

```bash
dotnet build ScreenshotBlocker.csproj -c Release
```

## Publish

Publish a Windows x64 release build:

```bash
dotnet publish ScreenshotBlocker.csproj -c Release -r win-x64 --self-contained true
```

The published output is generated under `bin/Release/net8.0-windows/win-x64/publish/`.

## Project Structure

```text
.
├── Program.cs
├── ScreenshotBlocker.csproj
└── README.md
```

## Notes

This tool blocks keyboard shortcuts that initiate screenshots. It does not prevent every possible screen capture method, such as external cameras, remote desktop capture, privileged system software, or other capture tools that do not rely on these shortcuts.
