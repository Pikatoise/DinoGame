<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">DinoGame</h1>
<p align="center">A Russian-language endless runner for Windows with cactus jumps and a local leaderboard.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="MIT license for original code"></a>
  <img src="https://img.shields.io/badge/.NET-7-512BD4?style=flat-square" alt=".NET 7">
</p>
<p align="center"><a href="#features">Features</a> · <a href="#getting-started">Getting started</a> · <a href="#usage">How to play</a></p>

<p align="center"><img src="docs/assets/screenshots/gameplay.png" width="400" alt="The dinosaur jumps over a cactus, with the current score in the upper right"></p>

*A jump during a run.*

## Overview

DinoGame was built as a practice project in 2023. Choose a nickname and keep the dinosaur running for as long as you can. The cactus keeps coming back, and the game scrolls faster as the run goes on.

## Features

- Jump with **Space**, **W**, or **↑**. One jump can be active at a time.
- Dodge a cactus that respawns at varying distances. The score rises as you survive and accumulates faster at higher speed.
- A collision ends the run. Returning to the menu saves the first score for a nickname or replaces its previous best with a higher score.
- View the best scores for all nicknames on this copy of the game, sorted from highest to lowest.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet,sqlite&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet,sqlite&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,sqlite&amp;theme=light" alt="C#, .NET 7 with Windows Presentation Foundation (WPF), and SQLite with EF Core">
</picture>

## Screenshots

<p align="center"><img src="docs/assets/screenshots/leaderboard.png" width="400" alt="Local results screen with two fictional nicknames ranked by their best scores"></p>

*Local leaderboard after three demo runs with two nicknames.*

## Getting Started

You need Windows, Git, and the [.NET 7 SDK for Windows](https://dotnet.microsoft.com/en-us/download/dotnet/7.0), which includes the Windows Desktop Runtime. Microsoft has ended support for .NET 7. The build restores packages from NuGet.

Clone, build, and launch the game in PowerShell.

```powershell
git clone https://github.com/Pikatoise/DinoGame.git
cd DinoGame
dotnet build .\DinoGame.sln -c Release
$gameDir = '.\DinoGame\bin\Release\net7.0-windows'
if (-not (Test-Path (Join-Path $gameDir 'gamedb'))) {
    Copy-Item .\DinoGame\gamedb -Destination $gameDir
}
Push-Location $gameDir
.\DinoGame.exe
Pop-Location
```

The game opens to the Russian main menu. It reads and writes `gamedb` in its working directory. Launch it from the build directory as shown so it uses the local database with the existing table schema.

## Usage

1. Select **Играть** (Play), enter a nickname such as `demo-dino`, and select **Начать** (Start).
2. Press **Space**, **W**, or **↑** as the cactus approaches to jump over it.
3. After a collision, use the arrow button on **GAME OVER** to return to the menu and save the result. Select **Результаты** (Results) to see your best score or start another run with the same nickname to try to beat it.

## License

- The project's original source code is available under the [MIT License](LICENSE).
- Monocraft v3.0 by Idrees Hassan is distributed under the SIL Open Font License 1.1. [Font license](THIRD-PARTY-NOTICES.md) · [Upstream release](https://github.com/IdreesInc/Monocraft/releases/tag/v3.0)
- The sources and reuse terms for the game's artwork are undocumented, including the dinosaur and cactus sprites, ground, background, and icon. The dinosaur and cactus resemble [Chromium's offline game sprites](https://github.com/chromium/chromium/blob/main/components/neterror/resources/images/default_200_percent/offline/200-offline-sprite.png). Confirm the artwork's provenance and reuse terms before redistributing it or the screenshots that depict it.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
