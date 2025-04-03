# Scenario: A Day in the Life of Yuki

###  Morning
Yuki wakes up and checks her phone. The app reminds her: “5 minutes of English vocabulary practice today.” She smiles, opens her textbook, and sets a timer.

### Late Morning
On the train, Yuki listens to a podcast about productivity. “I should add this to my learning log,” she thinks, marking today’s listening practice as complete in the app.

### Lunch
During lunch, a coworker mentions a coding challenge. Yuki remembers she planned to practice algorithms today but hasn’t done it yet. “I’ll get to it after dinner,” she promises herself.

### Afternoon
Busy with meetings, Yuki almost forgets. But the app notifies her: “Don’t forget your 15-minute coding goal!” She appreciates the reminder.

### Evening
Yuki logs in her coding time. She sees a 6-day streak next to “Coding” and feels motivated. “One more day and I’ll get my first achievement badge!” she says excitedly.

# Business Requirements
Create a software system that helps users build and maintain consistent daily learning habits by tracking small, manageable skill-based goals.

Encourage motivation with visual feedback like streaks and badges.

# Use Cases & Functional Requirements
### UC1: Add and manage learning goals
[FR1 – Add a new learning goal](https://github.com/tmmht/CS690-FinalProject/issues/3)  (e.g., "Study English 10 mins daily")

[FR2 – Set frequency and duration of learning goals](https://github.com/tmmht/CS690-FinalProject/issues/4)

[FR3 – Edit or delete learning goals](https://github.com/tmmht/CS690-FinalProject/issues/5)

### UC2: Track daily learning progress
[FR4 – Log completion for a goal](https://github.com/tmmht/CS690-FinalProject/issues/6)

[FR5 – Record timestamps for logs](https://github.com/tmmht/CS690-FinalProject/issues/7)

[FR6 – Maintain streak counts](https://github.com/tmmht/CS690-FinalProject/issues/8)

### UC3: View progress and motivation tools
[FR7 – View streak count per goal](https://github.com/tmmht/CS690-FinalProject/issues/9)

[FR8 – Award achievement badges](https://github.com/tmmht/CS690-FinalProject/issues/10) (e.g., 7-day streak)

[FR9 – View summary statistics](https://github.com/tmmht/CS690-FinalProject/issues/11) (total days learned, current streaks, etc.)


# Non-Functional Requirements (NFR)
[NFR1 – Intuitive and text-based user interface](https://github.com/tmmht/CS690-FinalProject/issues/12)

[NFR2 – Provide motivational feedback with minimal effort](https://github.com/tmmht/CS690-FinalProject/issues/13) (e.g., short messages)

[NFR3 – Persistent local storage without internet](https://github.com/tmmht/CS690-FinalProject/issues/14)

[NFR4 – Reminder system for incomplete goals](https://github.com/tmmht/CS690-FinalProject/issues/15)

# Constraints
The system will be developed in C# using .NET 8


# Domain Model 
<img width="700px" src="https://github.com/user-attachments/assets/a417e986-ed5e-4bea-99af-6651c949c577"/>

# Activity Diagrams
<img width="500px" src="https://github.com/user-attachments/assets/adcb243d-b739-44e3-af91-6c95e64a82a5"/>

UC1: Add and manage learning goals
Diagram shows user entering goal details, frequency, category, saving to system.

UC2: Track daily learning progress
Diagram includes user selecting goal, marking it completed, system saving log, updating streak.

UC3: View progress and motivation tools
Diagram represents user viewing goal stats, system calculating streaks, and awarding badges.

# Architecture 
<img width="500px" src="https://github.com/user-attachments/assets/dc9e8373-4b1a-475b-a19d-a26076658256"/>

# UI Design

## Main Screen
==== SkillHabit Tracker ====
1. Add New Learning Goal
2. View Goals & Progress
3. Mark Goal as Completed
4. View Summary Statistics
5. Exit
Select an option: _

## Add Goal Screen

--- Add New Goal ---
- Enter Goal Name (e.g., Vocabulary Practice): ____________________
- Enter Category (e.g., Language, Coding): ____________________
- Frequency (Daily / Weekly): ________________
- Duration (in days): _______

[1] Save
[2] Cancel

## Log Progress Screen
--- Mark Goal as Completed ---
Select a goal to mark as completed:

1. English Vocabulary (🔥 6-day streak)
2. Coding Practice (🔥 2-week streak)
3. Reading Habit

Enter the goal number: _

✔️ Progress logged successfully!
Keep it up!!!

## View Progress Screen
[Vocabulary]
- Total Completions: 12
- Current Streak: 6 days
- Longest Streak: 6 days
- Badges: 🏅 7-Day Streak

[Coding Practice]
- Total Completions: 5
- Current Streak: 2 weeks
- Badges: None

[Back to Menu]