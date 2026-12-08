# SdpPlayground

> 한국어: [README.md](README.md)

A playground for exploring the [StaticDataPipeline (Sdp)](https://github.com/bluekms/StaticDataPipeline) library.
It reproduces the Excel → CSV → strongly-typed record/Table loading flow with a small sample.

## Requirements

- .NET 10 SDK
- Download the following two zips from the [StaticDataPipeline releases](https://github.com/bluekms/StaticDataPipeline/releases) and extract them into the listed paths.

| Release asset | Destination |
|---|---|
| `Sdp-v<ver>.zip` | `First/libs/` (`net10.0/Sdp.dll` with language folders, `analyzers/Sdp.SourceGenerator.dll`) |
| `Sdp.Tools-v<ver>-win-x64.zip` | `Tools/` (`ExcelColumnExtractor.exe`, `StaticDataHeaderGenerator.exe`) |

> `First/libs/` and `Tools/*.exe` are gitignored, so they must be placed manually after every clone.
> `Second` keeps the `net10.0` and `analyzers` folders of the same zip in `Second/libs/` in the repository, so it only needs `Tools/*.exe`.

## Getting Started

```bash
dotnet run --project First
```

At build time, `Tools/ExcelColumnExtractor.exe` reads `First/StaticData/SampleExcels/Excel.xlsx` and emits
`First/StaticData/SampleCsvs/Excel.*.csv`, which are then copied into the build output's `StaticData/` folder.

## Usage

See [First/USAGE.en.md](First/USAGE.en.md) for a step-by-step guide on defining records, creating tables, and loading static data.
