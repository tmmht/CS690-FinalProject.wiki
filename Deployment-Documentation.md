# SkillHabit - Deployment Documentation

## Download the Executable

Go to the [Latest Release](https://github.com/georgehyde-dot/CS690-FinalProject/releases/latest) page of this repository.

Scroll down to the **"Assets"** section and download the available application package.

> **Note:** This version assumes that you already have the **.NET Runtime (version 8 or later)** installed on your system.  
> If not, install it from the official [.NET 8 Runtime Download](https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime).  
> Make sure to select the runtime version appropriate for your OS (Windows/macOS/Linux).

---

## Running the Application

### Requirements

- [.NET Runtime 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime)

### Steps to Run

1. **Extract the downloaded ZIP file.**

2. **Open your terminal or command prompt:**
   - **Windows**: Open `cmd` or `PowerShell`
   - **macOS**: Open the `Terminal` app
   - **Linux**: Use your preferred terminal emulator

3. **Navigate to the extracted folder:**

   ```bash
   cd path/to/extracted/folder

4. Go to the executable folder:

   ```bash
   cd ./SkillHabit/bin/Release/net8.0

5.Run the application:

   ```bash
   dotnet SkillHabit.dll



## Exiting the Application

Press Ctrl + C in the terminal where the app is running
OR

Navigate to the Exit option in the main menu using the arrow keys and press Enter.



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

