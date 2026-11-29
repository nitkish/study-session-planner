# Study Session Planner

A Java command-line program that builds a day-by-day study schedule from my exam dates and the hours I have available each day.

## The Problem

I spend too much time playing video games and not enough time studying, mostly because I never plan my study time ahead. This program lets me enter my courses, exam dates, and daily study hours, then generates a schedule so I know exactly what to work on each day.

## MVP Scope

Version 1.0 includes:

- Add a course with its exam date (with date validation)
- Enter the hours available to study per day
- Generate a schedule that gives more time to closer exams (varies by day)
- View courses sorted by exam date
- Print the schedule in the terminal
- Delete a course (only one exam at a time) (Originally a Schedule Feature I planned for V2.0+, but I decided to implement it for the project's schedule feature.)

## Future Plans (V2.0+)

- Save and load courses from a file
- Tests that are closer for a course / difficulty of course adjusts study time
- Mark study sessions as completed
- Edit courses
- Weekly stats on hours studied vs. planned

## Roadmap

- [x] Set up the Git repository, project folder, and initial documentation
- [x] Create the `Course` class with exam date validation
- [x] Build the console menu loop with `Scanner`
- [x] Implement "Add course" and store objects in an `ArrayList`
- [x] Implement "View courses" sorted by exam date
- [x] Implement "Delete a course"
- [x] Build the daily study hours and scheduling logic algorithm
- [x] Finalize testing and push on Github
- [ ] Save and load courses from a file (V2.0+)
- [ ] Adjust study time based on course difficulty / test proximity (V2.0+)
- [ ] Mark individual study sessions as completed (V2.0+)
- [ ] Edit existing courses (V2.0+)
- [ ] Generate weekly stats comparing hours studied vs. planned (V2.0+)

## Tech Stack

- **Language:** Java (command-line program)
- **Libraries:** Java standard libraries only, consisting of `java.time.LocalDate`, and `java.util.ArrayList`, `java.util.Scanner`.
- **Data storage:** In memory (an `ArrayList` of `Course` objects) for the MVP
- **External data sources:** All data is entered by the user
- **Tools:** Git, GitHub, and IntelliJ

## Documentation / How It Works

- [Eisenhower Matrix](docs/eisenhower-matrix.pdf)
- [System Diagram](docs/system-diagram.png) (source file: `docs/system-diagram.drawio` [in the docs folder])
