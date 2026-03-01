# CLAUDE.md — TMORESTServiceTemplate

## Project Overview

This is a **scientific data processing REST API** built with ASP.NET MVC 5 and ServiceStack 4. The core functionality implements a **chromatography peak detection algorithm** that identifies peaks in Extracted Ion Chromatogram (XIC) data. The application exposes REST endpoints for peak analysis and includes an MVC web frontend.

## Tech Stack

- **Language:** C# (.NET Framework 4.5 / 4.5.2)
- **Web Framework:** ASP.NET MVC 5.1.2
- **REST Framework:** ServiceStack 4.0.44
- **View Engine:** Razor 3.1.2
- **Frontend:** Bootstrap 3.0.0, jQuery 1.10.2
- **Testing:** NUnit 2.6.3
- **Build System:** MSBuild (Visual Studio 2015 / v14.0)
- **Package Manager:** NuGet (packages.config format)

## Solution Structure

```
TMORESTServiceTemplate.sln
├── TMOWebApp/TMOWebApp/                    # Main ASP.NET MVC + ServiceStack web app
├── TMOWebApp/TMOWebApp.ServiceModel/       # DTOs and data models for REST API
├── TMOWebApp/TMOWebApp.ServiceInterface/   # REST API service implementations
├── TMOWebApp/TMOWebApp.Tests/              # NUnit test project
├── ConsoleApplication1/                    # Console app for testing peak detection with CSV data
└── Utilities/                              # Shared library (CSV I/O, peak detection)
```

### Project Details

| Project | Type | Output | Target Framework |
|---------|------|--------|-----------------|
| TMOWebApp | ASP.NET MVC Web App | Class Library | .NET 4.5 |
| TMOWebApp.ServiceModel | Class Library | DLL | .NET 4.5 |
| TMOWebApp.ServiceInterface | Class Library | DLL | .NET 4.5 |
| TMOWebApp.Tests | NUnit Test Library | DLL | .NET 4.5 |
| ConsoleApplication1 | Console Application | EXE | .NET 4.5.2 |
| Utilities | Class Library | DLL | .NET 4.5 |

### Dependency Graph

```
TMOWebApp ──► TMOWebApp.ServiceInterface ──► TMOWebApp.ServiceModel
    │                    │
    │                    ▼
    └──────────────► Utilities

ConsoleApplication1 ──► Utilities

TMOWebApp.Tests ──► TMOWebApp.ServiceInterface
                ──► TMOWebApp.ServiceModel
```

## Key Source Files

| File | Purpose |
|------|---------|
| `TMOWebApp/TMOWebApp/AppHost.cs` | ServiceStack configuration; sets API path to `/api`, JSON as default content type, integrates Funq IoC with MVC |
| `TMOWebApp/TMOWebApp/Global.asax.cs` | Application startup; initializes AppHost, routing, and bundling |
| `TMOWebApp/TMOWebApp/App_Start/RouteConfig.cs` | MVC route configuration |
| `TMOWebApp/TMOWebApp/App_Start/BundleConfig.cs` | CSS/JS bundle configuration |
| `TMOWebApp/TMOWebApp/Controllers/HomeController.cs` | MVC controller with Index, About, Contact actions |
| `TMOWebApp/TMOWebApp.ServiceInterface/MyServices.cs` | REST API endpoint implementations |
| `TMOWebApp/TMOWebApp.ServiceModel/TestService.cs` | All DTOs: request/response types, data models, and PeakFinder algorithm |
| `TMOWebApp/TMOWebApp.Tests/UnitTest1.cs` | NUnit test fixture with ServiceStack BasicAppHost |
| `Utilities/PeakFinder.cs` | Peak detection algorithm (XICDataPoint, PeakData, PeakFinder classes) |
| `Utilities/CSVFile.cs` | CSV reader/writer with quote and comma escaping (ReadWriteCsv namespace) |
| `ConsoleApplication1/Program.cs` | Console app that reads XIC data from CSV and runs peak detection |

## REST API Endpoints

All API endpoints are served under the `/api` path prefix.

| Route | Method | Request DTO | Response DTO | Description |
|-------|--------|-------------|--------------|-------------|
| `/api/datatest` | Any | `TestData` | `TestResponse` | Simple test endpoint; returns `paramValue * 25` |
| `/api/getpeaks` | Any | `PeakFinderInput` | `PeakFinderOutput` | Accepts XIC data points, returns detected peaks |

### Request/Response Models

- **`TestData`** — `{ paramName: string, paramValue: double }`
- **`TestResponse`** — `{ valueName: string, value: double }`
- **`PeakFinderInput`** — `{ xicData: XICDataPoint[] }` where `XICDataPoint = { scanNumber: int, intensity: double }`
- **`PeakFinderOutput`** — `{ peaklist: PeakData[] }` where `PeakData = { startScan: double, endScan: double, intensityValues: double[] }`

## Core Algorithm: Peak Detection

The `PeakFinder` class implements a derivative-based peak identification algorithm for chromatography data:

1. **`GetPeaks(xicPoints)`** — Entry point; returns dummy data if input is empty, otherwise calls `FindPeaks` with `numPeakPoints=2` and `startCursor=3`
2. **`FindPeaks(xicPoints, numPeakPoints, startCursor)`** — Iterates through data points using a cursor, calling `CheckPeak` at each position
3. **`CheckPeak(xicPoints, numPeakPoints, midCursor)`** — Validates that a point is a local maximum by checking that adjacent points on both sides decrease in intensity
4. **`buildPeak(xicPoints, numPeakPoints, cursor)`** — Extracts a `PeakData` object spanning `2*numPeakPoints + 1` data points centered on the peak

## Build & Development

### Prerequisites

- Visual Studio 2015 or later (or MSBuild v14.0+)
- .NET Framework 4.5.2 SDK
- NuGet package restore enabled

### Building

```bash
# Restore NuGet packages (if using CLI)
nuget restore TMORESTServiceTemplate.sln

# Build solution
msbuild TMORESTServiceTemplate.sln /p:Configuration=Debug
```

### Running

- **Web App:** Run via IIS Express (configured on port 58518) or deploy to IIS
- **Console App:** Build and run `ConsoleApplication1.exe`; expects `C:\temp\XICData.csv` as input

### Running Tests

```bash
# Using NUnit console runner
nunit-console TMOWebApp/TMOWebApp.Tests/bin/Debug/MvcEmptyWebApp1.Tests.dll
```

The test project uses ServiceStack's `BasicAppHost` for in-process integration testing.

## Code Conventions

### Naming

- **Classes:** PascalCase (e.g., `PeakFinder`, `XICDataPoint`)
- **Public properties:** camelCase (e.g., `scanNumber`, `intensityValues`, `paramValue`)
- **Private fields:** Underscore prefix (e.g., `_finder`)
- **Private methods:** camelCase (e.g., `buildPeak`) — note: inconsistent, some use PascalCase (e.g., `FindPeaks`, `CheckPeak`)

### Patterns

- **ServiceStack DTOs:** Request classes implement `IReturn<TResponse>` and use `[Route]` attributes
- **Service classes:** Inherit from ServiceStack `Service` base class; use `Any()` methods for HTTP-verb-agnostic endpoints
- **MVC controllers:** Inherit from `ServiceStackController` (Funq IoC integration)
- **Singleton:** `PeakFinderOutput.Finder` uses lazy initialization via null-check property getter
- **IoC:** Funq container shared between ServiceStack and ASP.NET MVC via `FunqControllerFactory`

### Configuration

- **API path:** ServiceStack endpoints served under `/api` (set in `AppHost.Configure`)
- **Default content type:** JSON (`MimeTypes.Json`)
- **Web.config:** Debug compilation enabled; ServiceStack HTTP handler configured at `/api` path

## Known Issues & Technical Debt

1. **Duplicate code:** `PeakFinder`, `XICDataPoint`, and `PeakData` classes are duplicated in both `Utilities/PeakFinder.cs` and `TMOWebApp.ServiceModel/TestService.cs`. The ServiceModel version is the one used by the API.
2. **Legacy naming:** Root namespace `MvcEmptyWebApp1` remains in ServiceInterface and Tests projects despite the project being renamed to `TMOWebApp`.
3. **Stale test:** `UnitTest1.cs` references `Hello`/`HelloResponse` DTOs that no longer exist in the ServiceModel — the test will not compile.
4. **Commented-out code:** Several files contain commented-out code blocks (MyServices.cs, Program.cs, PeakFinder.cs).
5. **Hardcoded path:** Console app hardcodes `C:\temp\XICData.csv` for input data.
6. **Thread safety:** `PeakFinderOutput.Finder` singleton uses a non-thread-safe lazy initialization pattern.

## Deployment

Azure publish profiles exist for deployment:
- `SacTMOApp5` — Azure Web App
- `SacTMOApp6` — Azure Web App (two profile variants)

Profiles are located at `TMOWebApp/TMOWebApp/Properties/PublishProfiles/`.

## Git Workflow

- **Main branch:** `master`
- **Commit style:** Short descriptive messages (e.g., "Initial Upload", "Update")
