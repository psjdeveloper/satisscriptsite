---
title: Example 
description: Explore SatisScript through practical examples, starting with simple output and moving towards conditions, loops, and expressions.
---

---
title: Examples
description: Explore SatisScript through practical examples, starting with simple output and moving towards conditions, loops, and expressions.
---

# SatisScript Examples

Explore SatisScript through practical examples, starting with simple output and gradually moving towards variables, conditions, loops, and mathematical expressions.

## 1. Hello World

The simplest SatisScript program.

```ss
print("Hello, World!");
```

## 2. Printing Multiple Values

```ss
print("Welcome to SatisScript");
print("Small Language. Big Possibilities.");
print(2026);
```

## 3. Variables

Use `let` to declare a variable whose value can change.

```ss
let name = "Prasoon";
let age = 17;

print(name);
print(age);
```

## 4. Constants

Use `const` to declare a variable that cannot be reassigned.

```ss
const language = "SatisScript";
const version = 1;

print(language);
print(version);
```

## 5. Data Types

SatisScript supports numbers, strings, and booleans.

```ss
let score = 95;
let username = "Developer";
let isActive = true;

print(score);
print(username);
print(isActive);
```

## 6. Arithmetic Operations

Perform basic mathematical calculations using arithmetic operators.

```ss
let a = 20;
let b = 5;

print(a + b);
print(a - b);
print(a * b);
print(a / b);
```

## 7. String Variables

Store and display text using string variables.

```ss
let firstName = "Prasoon";
let project = "SatisScript";

print(firstName);
print(project);
```

## 8. String Interpolation

Use f-strings to include variables inside strings.

```ss
let name = "Prasoon";

print(f"Hello, ${name}!");
print(f"Welcome to ${name}'s project.");
```

## 9. Boolean Values

Boolean values represent either `true` or `false`.

```ss
let isReady = true;
let isCompleted = false;

print(isReady);
print(isCompleted);
```

## 10. Comparison Operators

Compare values using comparison operators.

```ss
let a = 10;
let b = 20;

print(a < b);
print(a > b);
print(a == b);
```

## 11. If Statement

Execute a block of code when a condition is true.

```ss
let age = 18;

if (age > 17) {
    print("Eligible");
}
```

## 12. If-Else Statement

Use `if-else` to choose between two execution paths.

```ss
let number = 10;

if (number > 0) {
    print("Positive number");
} else {
    print("Zero or negative number");
}
```

## 13. Nested Conditions

Place an `if` statement inside another conditional block.

```ss
let number = 15;

if (number > 0) {
    if (number > 10) {
        print("Greater than 10");
    } else {
        print("Between 1 and 10");
    }
} else {
    print("Not positive");
}
```

## 14. Introduction to For Loops

SatisScript uses condition-based `for` loops.

A loop continues executing its body as long as its condition evaluates to `true`.

**Syntax:**

```ss
for (condition) {
    // code to execute
}
```

For example:

```ss
let count = 1;

for (count < 6) {
    print(count);
    count = count + 1;
}
```

**Output:**

```text
1
2
3
4
5
```

**How it works:**

1. `count` starts at `1`.
2. The condition `count < 6` is evaluated.
3. If the condition is true, the loop body executes.
4. The value of `count` increases by `1`.
5. The condition is evaluated again.
6. When `count` reaches `6`, the condition becomes false and the loop stops.

The loop variable must be updated appropriately to ensure that the condition eventually becomes false.

## 15. Countdown Using For Loops

A `for` loop can also count backwards by decreasing the variable.

```ss
let number = 5;

for (number > 0) {
    print(number);
    number = number - 1;
}

print("Finished!");
```

**Output:**

```text
5
4
3
2
1
Finished!
```

Here, the loop continues while `number` is greater than zero. Each iteration decreases its value by one.

## 16. Sum of Numbers Using For Loops

Use a loop to calculate the sum of numbers from 1 to 5.

```ss
let number = 1;
let total = 0;

for (number < 6) {
    total = total + number;
    number = number + 1;
}

print(total);
```

**Output:**

```text
15
```

**Explanation:**

- `number` stores the current number.
- `total` stores the accumulated sum.
- Each iteration adds `number` to `total`.
- The loop stops when `number` reaches `6`.

## 17. Multiplication Table

Use a loop to generate the multiplication table of a number.

```ss
let number = 5;
let multiplier = 1;

for (multiplier < 11) {
    print(number * multiplier);
    multiplier = multiplier + 1;
}
```

**Output:**

```text
5
10
15
20
25
30
35
40
45
50
```

The loop executes ten times, multiplying the number by values from 1 to 10.

## 18. Checking a Score

Combine conditional statements to evaluate a score.

```ss
let score = 85;

if (score > 89) {
    print("Excellent");
} else {
    if (score > 69) {
        print("Good");
    } else {
        print("Keep Practicing");
    }
}
```

## 19. Mathematical Expressions

SatisScript supports mathematical expressions using arithmetic operators.

```ss
let a = 10;
let b = 5;
let c = 2;

let result = a + b * c;

print(result);
```

## 20. Comments

Use `#` to write single-line comments.

```ss
# This is a comment

let name = "SatisScript";

# Display the language name
print(name);
```

## 21. Combining Variables, Conditions, and Loops

A more complete example combining variables, conditional statements, and loops.

This program calculates the sum of numbers greater than 5 between 1 and 10.

```ss
let number = 1;
let total = 0;

for (number < 11) {
    if (number > 5) {
        total = total + number;
    }

    number = number + 1;
}

print(f"Total: ${total}");
```

**Output:**

```text
40
```

The program checks each number, adds only those greater than 5, and displays the final total.

## Try It Yourself

You can experiment with these examples by saving them in `.ss` files and running them through the SatisScript CLI.

```bash
npm start -- run sample.ss
```

Try modifying variable values, changing loop conditions, experimenting with arithmetic operators, and creating your own programs.

---

**SatisScript** — Small Language. Big Possibilities.