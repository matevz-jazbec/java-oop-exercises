# Java OOP Exercises

This repository contains simple Java exercises focused on basic object-oriented programming concepts.

The exercises were created as part of university coursework and are kept intentionally small and easy to read. The goal of this repository is to show clean beginner-level Java code, basic class design, and the ability to organize simple programming tasks in a clear GitHub project.

## What This Project Shows

- creating classes and objects
- using constructors, getters, and setters
- applying encapsulation with private fields
- working with `ArrayList`
- iterating through collections
- printing simple program output to the console

## Exercises

### 1. Exam Task

Folder: `exam-task`  
Main file: `Exam.java`

This exercise models a programming exam.

It contains:

- `Task` class, representing one exam task
- `Exam` class, representing an exam with multiple tasks
- a `main` method with sample data

The program creates several tasks, prints their details, and filters tasks by difficulty.

Run it with:

```bash
cd exam-task
javac Exam.java
java Exam
```

### 2. Subject Schedule

Folder: `subject-schedule`  
Main file: `Schedule.java`

This exercise models a study schedule.

It contains:

- `Subject` class, representing one study subject
- `Schedule` class, representing a list of subjects
- a `main` method with sample data

The program calculates the total number of credit points, prints subject details, and finds subjects taught by a selected lecturer.

Run it with:

```bash
cd subject-schedule
javac Schedule.java
java Schedule
```

## Project Structure

```text
java-oop-exercises/
|-- exam-task/
|   `-- Exam.java
|-- subject-schedule/
|   `-- Schedule.java
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Requirements

- Java JDK 8 or newer
- terminal or command prompt

No external libraries, build tools, or frameworks are required.

## Notes

This is a study project, not a production application. The code is intentionally written in a simple single-file style for each exercise, so the main OOP ideas are easy to follow.
