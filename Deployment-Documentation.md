# Deployment Documentation – SkillHabit

SkillHabit is a console-based habit tracker written in C# using .NET 8. This document provides instructions for setting up, running, and testing the SkillHabit application in a local development environment.

---

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) must be installed
- Git (optional, for cloning the repository)

---

## Project Structure

```
CS690-FinalProject/
├── SkillHabit/             ← Main application
│   ├── Program.cs
│   └── Goal.cs
├── Tests/                  ← xUnit test project
│   ├── GoalTests.cs
│   └── Tests.csproj
├── SkillHabit.sln
└── README.md
```

---

## Setup Instructions

### 1. Clone the repository (or download and unzip it)

```bash
git clone https://github.com/tmmht/CS690-FinalProject.git
cd CS690-FinalProject
```

### 2. Restore dependencies (required only once)

```bash
dotnet restore
```

---

## Running the Application

```bash
cd SkillHabit
dotnet run
```

The application will display a console menu that allows users to:

- Add new learning goals
- Track daily/weekly progress
- View progress, current and longest streaks
- Edit or delete goals
- View achievement badges and motivational feedback

---

## Running Tests

```bash
cd Tests
dotnet test
```

All unit tests will be executed, and results will be displayed in the terminal.

---

## Data Persistence

- User goals and logs are stored in `SkillHabit/data/goals.json`
- All data is saved locally and the application works completely offline

---

## Versioning

| Version | Features |
|---------|----------|
| v1.0.0  | Basic goal tracking: add, log, and view progress |
| v2.0.0  | Modularization, unit tests, edit/delete goals, badges, streak progress, daily reminders |

---



