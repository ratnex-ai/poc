# Poc.WebApi — .NET 9 Web API (scaffold)

This repository contains a minimal .NET 9 Web API project scaffolded under `src/Poc.WebApi`.

Requirements
- .NET SDK 9.x installed locally (dotnet --info should show a 9.x SDK).

Quick start (PowerShell / Windows)

```powershell
cd C:\mypocs\poc\src\Poc.WebApi
dotnet restore
dotnet build
dotnet run
```

The API will be available at https://localhost:5001 (Swagger UI at /swagger when running in Development).

Notes
- This environment didn't have the dotnet CLI available here, so the project files were created manually in the workspace. Run the commands above on a machine with .NET 9 installed.
