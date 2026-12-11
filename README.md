# Java OOP Exercises

Exam and Subject Schedule are two independent Java exercises covering the basics of object-oriented programming.

1. Exam starts with a set of programming exam tasks. Each task has a difficulty level from 1 to 3. The program shows all tasks and lists the harder ones separately.
2. Subject Schedule starts with a student’s list of subjects, such as Mathematics and Programming. Each subject has a lecturer and a number of credits. The program shows how many credits those subjects are worth in total and which ones a particular lecturer teaches.

## Prerequisites

Java Development Kit (JDK) 8 or later.

## Download the project

On GitHub, click Code → Download ZIP and extract the ZIP file.

## Exercise 1 – Exam

### Assignment

Write a program that displays the tasks in an exam and shows the more difficult ones together.

- Create a `Task` class that stores the task text, author, points earned, possible points, and a difficulty level from 1 (easiest) to 3 (hardest). Use a constructor to set these values and check that the difficulty is valid. Provide getters for all fields, setters for the text and difficulty, and a method that prints the task details.
- Create an `Exam` class that stores a list of tasks and the exam duration in minutes. Pass the task list to the constructor. Add a method that prints the harder tasks, at difficulty levels 2 and 3.
- In `main`, create an exam with at least three tasks and demonstrate the difficulty filter.

### My solution

[Exam.java](exam-task/Exam.java) creates three sample tasks. Each `Task` keeps its own details, including its difficulty. After the program displays the full list, `Exam` goes through that same list and shows the tasks at levels 2 and 3. In the example, these are bubble sort (level 2) and the travelling salesman problem (level 3).

### Try it out

Open a terminal in the extracted project folder. Run the following commands to enter `exam-task`, compile the source file, and start the program.

```bash
cd exam-task
javac Exam.java
java Exam
```

## Exercise 2 – Subject Schedule

### Assignment

Write a program that takes a set of subjects, totals their credits, and shows which subjects a particular lecturer teaches.

- Create a `Subject` class that stores the subject name, lecturer, number of credits, and whether the subject is required. Set these values in the constructor. Provide getters for all fields, a setter for the lecturer, and a method that prints the subject details.
- Create a `Schedule` class that takes a list of subjects in its constructor. Add one method to calculate the total credits and another to list the subjects taught by a specified lecturer.
- In `main`, create a schedule with at least three subjects and demonstrate both methods.

### My solution

[Schedule.java](subject-schedule/Schedule.java) uses three sample subjects. Mathematics is worth 6 credits, Programming is worth 8, and English is worth 4. Each `Subject` keeps its credits and lecturer together. `Schedule` adds the credits from the list to get 18 and uses the same list to find what a lecturer teaches. Looking up MSc. Kovac shows Programming.

### Try it out

Open a terminal in the extracted project folder. Run the following commands to enter `subject-schedule`, compile the source file, and start the program.

```bash
cd subject-schedule
javac Schedule.java
java Schedule
```
