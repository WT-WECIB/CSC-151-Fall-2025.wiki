# Java I Style Guidelines

## 1. File Header

Every `.java` file must start with:

```java
/**
 * Your Name
 * Course: Java I
 * Date: MM/DD/YYYY
 *
 * Brief description of the class or program.
 */
```

---

## 2. Class, Method, and Variable Naming Requirements

| Element | Format | Example |
|---------|--------|---------|
| Class Names | PascalCase | `StudentInfo` |
| Method Names | camelCase | `calculateTotal()` |
| Variable Names | camelCase | `totalScore` |
| Constants | ALL_CAPS_WITH_UNDERSCORES | `MAX_ATTEMPTS` |

Do not use single-letter variable names unless inside simple loops such as:

```java
for (int i = 0; i < 10; i++) {
    sum += i;
}
```

All names must be spelled correctly or points will be deducted.

---

## 3. Indentation and Braces

Use 4 spaces for indentation. No tabs.

Left brace on same line:

```java
public class Example {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

---

## 4. Spacing

Use spaces for readability.

```java
int total = 0;
if (score > 90) {
    total += score;
}
```

Incorrect:

```java
int total=0;
if(score>90){
    total+=score;
}
```

---

## 5. Javadoc Requirements

All classes and methods must include complete and correct Javadoc comments.

### 5.1 Class-Level Javadoc

A class-level Javadoc block must:

- Appear immediately above the `public class` line
- Briefly explain the purpose of the class
- Summarize what the class is responsible for

Example (generic):

```java
/**
 * Represents a utility class used for demonstrating Javadoc formatting.
 * Provides example methods for students to practice documenting code.
 */
public class ExampleClass {
```

### 5.2 Method-Level Javadoc

Every method must include:

- A summary sentence describing what the method does
- `@param` tags for each parameter
- `@return` for non-void methods
- No `@throws` tag unless the method explicitly declares `throws`

**Method with parameters and return value:**

```java
/**
 * Computes a value based on the given inputs.
 *
 * @param first the first input value
 * @param second the second input value
 * @return the result of combining the two values
 */
public static int compute(int first, int second) { ... }
```

**Method with no parameters (void):**

```java
/**
 * Displays a message to the user.
 */
public static void displayMessage() { ... }
```

**Method that validates input:**

```java
/**
 * Retrieves a valid number from the user within the specified bounds.
 *
 * @param min the minimum acceptable value
 * @param max the maximum acceptable value
 * @return a number between min and max inclusive
 */
public static int readNumber(int min, int max) { ... }
```

**Boolean method:**

```java
/**
 * Determines whether the provided value meets a required condition.
 *
 * @param value the value to evaluate
 * @return true if the condition is met; false otherwise
 */
public static boolean meetsCondition(int value) { ... }
```

### 5.3 Javadoc for main

The `main` method always requires:

- A summary sentence
- An `@param args` tag

Example (generic):

```java
/**
 * Entry point for the program. Demonstrates basic method calls.
 *
 * @param args command-line arguments
 */
public static void main(String[] args) { ... }
```

---

## 6. Method Structure

- Methods should be short and focused
- Use clear parameter names
- Use meaningful return types

---

## 6.5 Spelling and Professionalism

All identifiers must be spelled correctly. Comments must be clear and free of spelling errors.

---

## 7. Constants Over Magic Numbers

Always replace fixed values with constants unless the number is trivial.

Correct:

```java
public static final int MAX_RETRIES = 3;
```

Incorrect:

```java
int max = 3;
```

---

## 8. Readability

Use blank lines to separate logical code blocks. Keep lines under 100 characters.

---

## 9. Error Handling

Use `try-catch` when appropriate. Always validate user input.

---

## 10. Compilation and Submission

- Code must compile with no errors or warnings
- Failure to compile results in a zero
- Style violations will lose points
- Submit all files with correct headers

---

## 11. Example Template (Updated With Javadoc Main)

```java
/**
 * Purple Folder
 * Java I
 * 08/15/2025
 *
 * Simple program to greet the user.
 */
public class HelloWorld {

    /**
     * Program entry point. Prints a greeting to the console.
     *
     * @param args command-line arguments (unused)
     */
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```