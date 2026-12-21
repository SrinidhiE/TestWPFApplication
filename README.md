# Test WPF App
The project to test CI CD using GitHub Actions.

## Project structure

- [src/TestWPFApplication/](/src/TestWPFApplication) - a basic WPF application targeting `net10.0-windows`.
- [GeneralBuild.props](/GeneralBuild.props) - shared MSBuild properties (version, description, authors, etc.) imported by all projects in this repository.
- [TestWPFApplication.slnx](/TestWPFApplication.slnx) - solution file (XML-based `.slnx` format).

## Building locally

```powershell
dotnet restore
dotnet build -c Release
```

Requires a .NET SDK capable of targeting `net10.0-windows` (.NET 10 or later) on Windows, since WPF is a Windows-only UI framework.
