# Exam

## Assignment

Write two Java classes to represent a programming exam and its tasks.

- `Task` stores the task text, points earned, points possible, author, and difficulty. Its constructor initializes all fields and checks that the difficulty is between 1 (easiest) and 3 (hardest). Add getters for all fields, setters for the text and difficulty, and a method that prints all task details.
- `Exam` stores a list of tasks and the exam duration in minutes. Its constructor takes the task list. Add a method that prints all tasks with a difficulty of 2 or higher.
- In the `Exam` class, write a `main` method that creates one exam with at least three tasks.

## Example output

The demo lists all three sample tasks and then prints the harder ones separately. This is the filtered part of the output.

```text
Tasks with difficulty at least 2:
Text: Implement bubble sort
Points earned: 8
Points possible: 15
Author: Assistant Kovac
Difficulty: 2

Text: Solve a small instance of the Traveling Salesman Problem (TSP)
Points earned: 10
Points possible: 20
Author: Professor Horvat
Difficulty: 3
```

## My solution

[Exam.java](Exam.java) keeps each task’s details in a `Task` object. `Exam` goes through the list and uses each task’s difficulty to decide whether to print it. The bubble sort task appears in the filtered list because its difficulty is 2. These difficulty levels are separate from the points earned.

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```
cd exam-task
javac Exam.java
java Exam
```
