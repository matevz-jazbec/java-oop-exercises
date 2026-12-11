# Java OOP Exercises

Two university exercises in object-oriented programming. Each uses Java classes and an `ArrayList` to represent a collection of related objects.

| Exercise | What the program does |
| --- | --- |
| [Exam](exam-task/Exam.java) | Lists exam tasks and filters them by difficulty. |
| [Subject schedule](subject-schedule/Schedule.java) | Adds up credits and lists the subjects taught by a given lecturer. |

## Getting started

You’ll need the [Java Development Kit (JDK)](https://adoptium.net/temurin/releases/), version 8 or later.

1. [Download ZIP](https://github.com/matevz-jazbec/java-oop-exercises/archive/refs/heads/main.zip) and extract it.
2. Open a terminal in the folder containing `exam-task` and `subject-schedule`. In VS Code, choose **File → Open Folder**, select that folder, then choose **Terminal → New Terminal**.

## Run an exercise

Choose either exercise and run its two commands in order. The first compiles the program. The second runs it and prints the results using the included sample data.

**Exam**

```bash
javac exam-task/Exam.java
java -cp exam-task Exam
```

**Subject schedule**

```bash
javac subject-schedule/Schedule.java
java -cp subject-schedule Schedule
```
