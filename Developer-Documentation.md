# Developer Documentation for SkillHabit

## Project Overview
SkillHabit is a console-based habit tracking application developed using C# and .NET 8. It enables users to create, track, and manage small daily or weekly learning goals. The project follows a modular structure to improve readability and maintainability.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) must be installed
- Git (optional, for cloning the repository)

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



## Running Tests

```bash
cd Tests
dotnet test
```

All unit tests will be executed, and results will be displayed in the terminal.



## Data Persistence

- User goals and logs are stored in `SkillHabit/data/goals.json`
- All data is saved locally and the application works completely offline



## Versioning

### Features (v1.0.0)

- Add new learning goals
- Set frequency (Daily/Weekly) and duration
- Track completion and update streaks
- View progress, total completions, and longest streak
- Local data storage (no internet required)
- Console UI with motivational messages

### Features (v2.0.0)

- Split logic: moved the Goal class into a dedicated Goal.cs file for clarity and separation of concerns.
- Simplified Program.cs to handle only user interaction logic.
- Added automated tests using xUnit for the Goal class to ensure correctness and reliability.
- Created a Tests project to organize and manage unit tests.
- Established a clean file structure to support modularity and testing.
- Added xUnit tests to test the Goal class.
- Introduced Tests project for structured testing.




