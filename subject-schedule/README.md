# Subject Schedule

## Assignment

Write two Java classes to represent the subjects you attend and answer questions about your schedule.

- `Subject` stores the subject name, lecturer name, credit points, and whether the subject is mandatory. Its constructor lets you set all four values. Add getters for all fields, a setter for the lecturer name, and a method that prints all subject details.
- `Schedule` stores a list of `Subject` objects and takes that list in its constructor. Add one method to sum the credit points for all subjects and another to print all subjects taught by a specified lecturer.
- In the `Schedule` class, write a `main` method that creates a schedule with at least three subjects you attend.

## Example output

The sample schedule totals 18 credits. The last part of the output shows the subject taught by MSc. Kovac.

```text
Subjects taught by MSc. Kovac:
- Programming
```

## My solution

[Schedule.java](Schedule.java) uses Mathematics (6 credits), Programming (8), and English (4) as sample data. Each `Subject` keeps its lecturer and credit points with its name. `Schedule` uses the same list to add up the credits and to look for subjects whose lecturer matches the requested name.

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```
cd subject-schedule
javac Schedule.java
java Schedule
```
