# Java How to Program: Exercises
My personal solutions to the exercises in *Java How to Program, Late Objects* by Paul and Harvey Deitel.

This is a learning project: I work through the book on my own and solve the exercises myself, without AI.

## Structure
Each chapter of the book is a Gradle module named `chapterNN`:

```
chapter02/
  src/main/java/org/personalearning/chapter02/
  src/test/java/org/personalearning/chapter02/
```

To add a chapter, create its directory (e.g. `chapter03/src/main/java/org/personalearning/chapter03`)
and reload the Gradle project. No other configuration is needed.

- Build everything: `./gradlew build`
- Build one chapter: `./gradlew :chapter02:build`
