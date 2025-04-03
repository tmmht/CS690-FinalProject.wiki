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
FR1: User can add a new learning goal (e.g., "Study English 10 mins daily")

FR2: User can specify frequency (daily/weekly), duration, and category

FR3: User can edit or delete existing goals

### UC2: Track daily learning progress
FR4: User can log completion for a goal each day

FR5: System records timestamps for each log

FR6: System maintains streaks for continuous completion

### UC3: View progress and motivation tools
FR7: User can view streak count per goal

FR8: System awards achievement badges based on milestones (e.g., 7-day streak)

FR9: User can view summary statistics (total days learned, current streaks, etc.)

# Non-Functional Requirements (NFR)
NFR1: The user interface must be intuitive and text-based

NFR2: System should provide motivational feedback with minimal effort (e.g., short messages)

NFR3: Data should persist across sessions without internet access

NFR4: The app must provide reminders for incomplete goals

# Constraints
The system will be developed in C# using .NET 8

The interface will be console-based only

The system will not connect to external databases or APIs

Data will be stored locally in files or serialized format

