# Study Session Planner

A Java command-line program that builds a day-by-day study schedule from my exam dates and the hours I have available each day.

## The Problem

I spend too much time playing video games and not enough time studying, mostly because I never plan my study time ahead. This program lets me enter my courses, exam dates, and daily study hours, then generates a schedule so I know exactly what to work on each day.

## How It Works

You add each course with its exam date, then tell the program how many hours you can study per day. The planner goes through every day from today until the day before your last exam. Each day it splits your hours among the courses whose exams are still ahead, giving a bigger share to the closer exams (each course is weighted by 1 divided by the days left until its exam). The schedule is printed in the terminal, grouped by day. You can also view your courses sorted by exam date and delete a course.

![System diagram](docs/system-diagram.png)


## Setup and Run

You need Git and a JDK 17 or newer (check with `java -version` and `javac -version`).

1. Clone the repo and go into it:

   ```
   git clone https://github.com/nitkish/study-session-planner.git
   cd study-session-planner
   ```

2. Compile:

   ```
   mkdir out
   javac -d out src/*.java
   ```

3. Run:

   ```
   java -cp out Main
   ```

Choose option 1 to add a course (exam dates look like `2026-12-15` and must be in the future), then option 3 to generate your schedule.

### Example run

Input is whatever follows each prompt. The menu is shown in full once and trimmed after that.

```
Welcome to the Study Session Planner!

-------------------------
1. Add course
2. View courses
3. Generate schedule
4. Delete course
5. Quit
Choose an option: 1
Type the course name: CS 180
Type in the exam date (YYYY-MM-DD): 2026-12-02
Added course: CS 180

(menu) Choose an option: 1
Type the course name: MA 161
Type in the exam date (YYYY-MM-DD): 2026-12-05
Added course: MA 161

(menu) Choose an option: 3
Hours you can study each day (ex. 3 or 2.5): 3

SUNDAY, 2026-11-29
  CS 180 - 2.00 hours
  MA 161 - 1.00 hours

MONDAY, 2026-11-30
  CS 180 - 2.25 hours
  MA 161 - 0.75 hours

TUESDAY, 2026-12-01
  CS 180 - 2.50 hours
  MA 161 - 0.50 hours

WEDNESDAY, 2026-12-02
  MA 161 - 3.00 hours

(menu) Choose an option: 5
Goodbye, good luck on your exams!
```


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

- **Language:** Java (JDK 17)
- **Libraries:** Java standard library only: `java.time` (`LocalDate`, `ChronoUnit`) and `java.util` (`ArrayList`, `List`, `Scanner`)
- **Data storage:** In memory only (an `ArrayList` of `Course` objects). Courses are not saved when the program closes.
- **External data sources:** None, all data is entered by the user
- **Tools:** Git, GitHub, and IntelliJ

## Demo

Video: https://www.youtube.com/watch?v=O5H7JvSH_Ds

## Documentation

- [Eisenhower Matrix](docs/eisenhower-matrix.pdf)
- [System Diagram](docs/system-diagram.png) (source file: `docs/system-diagram.drawio` [in the docs folder])
