# CrossWord (C#)

## Overview
A C# project that generates, solves, and displays crossword puzzles. Designed as a modular codebase with a console prototype and extensible UI layer for future desktop/web front ends.

## Goals
- Generate valid crossword grids from word lists
- Create and store clues
- Provide solver and verifier
- Clean, testable architecture (domain, services, persistence, UI)

## Tech stack
- .NET 7+ (C# 10+)
- xUnit / NUnit for tests
- Optional: WPF / Avalonia / ASP.NET Core for GUI/web

## Prerequisites
- .NET SDK installed (dotnet --version >= 7.0)
- Word list (plain text) placed in /data or configured path

## Build & run
- Restore & build: dotnet build
- Run console prototype: dotnet run --project src/CrossWord.Console
- Run tests: dotnet test

## Project layout (suggested)
- src/CrossWord.Core — domain models (Grid, Cell, Clue, Word), rules
- src/CrossWord.Services — generation, solver, clue-generation
- src/CrossWord.Persistence — load/save puzzles and wordlists
- src/CrossWord.Console — minimal UI and CLI
- tests/ — unit and integration tests
- data/ — sample wordlists and puzzle fixtures

## Usage
- Provide a word list and desired grid size via CLI
- Generator produces a grid and clues; solver validates/fills
- Output formats: plain text, JSON, or saved puzzle file

## Contributing
- Fork, create feature branch, open PR
- Follow C# conventions, include tests for new logic

## License
- Add your chosen open-source license in LICENSE.md

Add or adjust sections as the implementation evolves.