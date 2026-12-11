# Java OOP Exercises

This repository contains two independent Java exercises covering the basics of object-oriented programming. The first exercise, Exam, models a programming exam. The second, Subject Schedule, models a study schedule. Each exercise includes the assignment, my solution, and instructions for running it.

## Prerequisites

Java Development Kit (JDK) 8 or later.

## Download the project

On GitHub, click Code → Download ZIP and extract the ZIP file.

## Exercise 1 – Exam

### Assignment

Model a programming exam and make it possible to list its more difficult tasks.

- Create a `Task` class that stores the task text, author, points earned, possible points, and a difficulty level from 1 (easiest) to 3 (hardest). Use a constructor to set these values and check that the difficulty is valid. Provide getters for all fields, setters for the text and difficulty, and a method that prints the task details.
- Create an `Exam` class that stores a list of tasks and the exam duration in minutes. Pass the task list to the constructor. Add a method that prints the harder tasks, at difficulty levels 2 and 3.
- In `main`, create an exam with at least three tasks and demonstrate the difficulty filter.

### Solution

[Exam.java](exam-task/Exam.java) contains both classes and a sample exam. The program prints the first task, lists all tasks, and then shows the harder tasks separately.

### Run the exam exercise

Open a terminal in the extracted project folder. Run the following commands to enter `exam-task`, compile the source file, and start the program.

```bash
cd exam-task
javac Exam.java
java Exam
```

## Exercise 2 – Subject Schedule

### Assignment

Model a study schedule so you can calculate its total credits and find the subjects taught by a given lecturer.

- Create a `Subject` class that stores the subject name, lecturer, number of credits, and whether the subject is required. Set these values in the constructor. Provide getters for all fields, a setter for the lecturer, and a method that prints the subject details.
- Create a `Schedule` class that takes a list of subjects in its constructor. Add one method to calculate the total credits and another to list the subjects taught by a specified lecturer.
- In `main`, create a schedule with at least three subjects and demonstrate both methods.

### Solution

[Schedule.java](subject-schedule/Schedule.java) contains both classes and a sample schedule. The program prints the total of 18 credits, shows the details of each subject, and lists the subjects taught by one lecturer from the sample data.

### Run the schedule exercise

Open a terminal in the extracted project folder. Run the following commands to enter `subject-schedule`, compile the source file, and start the program.

```bash
cd subject-schedule
javac Schedule.java
java Schedule
```
