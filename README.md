# Exam class design (UML to C#)

An object-oriented design exercise from November 2022: model an exam, its questions and its answers in UML, then turn the diagram into C# classes.

![Class diagram](Conception/ExamConcept.png)

**Practised here:** abstract classes, inheritance, composition, going from a class diagram to code.

- `Question` has open, multiple-choice and yes/no versions
- `Reponse` (answer) mirrors them with one class per question type

> Coursework, kept as it was written. This is a class skeleton, not a program you can run. The working app that followed is [ExamenForm](https://github.com/OuadieZerhouni/ExamenForm).
