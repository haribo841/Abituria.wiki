# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Follow docs/INSTALLATION.md for the published Windows, Linux and macOS packages. Source builds use SDK 10.0.302 pinned in global.json, .NET 10 and Avalonia UI.

## First useful path

1. For the public release, follow the installation guide and verify the release checksum before starting a guest profile.
2. For source exploration, restore the locked solution and run the main project.
3. Distinguish the published v0.9.3 package from the newer main branch; the README explicitly records a releaseEligible=false gate for that newer state.

Run from the cloned repository root unless a command changes directory:

~~~powershell
dotnet restore Abituria.sln --configfile NuGet.Config --locked-mode
dotnet run --project Abituria.csproj
~~~

[Read the complete source README](https://github.com/haribo841/Abituria/blob/b18cc756fc2c4a79c3c868911c2782dd4f9ad0c4/README.md) before changing versions, configuration or input data.

## Before running anything

The MIT code license does not replace separate rights/provenance decisions for educational materials. Do not publish a new binary or copy exam content while the release/content gates are unresolved. Local study and profile data remain on the user's device.
