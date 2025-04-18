# Developer Documentation for SkillHabit

## Project Overview
SkillHabit is a console-based habit tracking application developed using C# and .NET 8. It enables users to create, track, and manage small daily or weekly learning goals. The project follows a modular structure to improve readability and maintainability.

---

## Requirements
- .NET 8 SDK
- xUnit for testing

---

## File Structure
```
CS690-FinalProject/
├── SkillHabit/              # Main application
│   ├── Program.cs           # Console UI and logic controller
│   └── Goal.cs              # Model representing a learning goal
├── Tests/                   # Unit tests
│   ├── Tests.csproj         # xUnit test project
│   └── GoalTests.cs         # Unit tests for the Goal class
├── README.md                # Project overview and instructions
```

---

## Modules

### Goal.cs
This file defines the `Goal` class, which includes properties such as `Name`, `Category`, `Frequency`, and logic-related properties like `TotalCompletions`, `CurrentStreak`, and `CompletionDates`.

### Program.cs
Handles user interaction through console menus. Includes methods like `AddGoal()`, `EditGoal()`, `DeleteGoal()`, `ViewGoals()`, `MarkGoalCompleted()`, and `ShowReminders()`.

---

## Tests
All tests are written using the xUnit framework and reside in the `Tests/` directory.

### GoalTests.cs
Includes tests for:
- Property initialization
- Streak logic
- Completion behavior
- Edge cases (e.g., repeated completions)

To run the tests:
```bash
cd Tests
dotnet test
```

---

## Development Guidelines
- Follow C# naming conventions (PascalCase for classes/methods, camelCase for variables)
- Keep business logic in the `Goal` model and user interaction in `Program.cs`
- Add unit tests when new features are implemented
- Validate user input gracefully (e.g., number checks)

---

## Future Improvements
- Export data to external formats (CSV, PDF)
- Add scheduling/reminder system
- Add goal categories and tagging system

---

For questions or contributions, please contact the project owner or submit a GitHub issue.
