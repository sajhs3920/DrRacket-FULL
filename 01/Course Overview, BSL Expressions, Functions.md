# CPSC 110 – Chapter 1: Beginning Student Language (BSL)

> Complete beginner-friendly notes for UBC CPSC 110.  
> Topics include BSL syntax, arithmetic, strings, constants, functions, Boolean logic, images, DrRacket and step-by-step evaluation.

---

## Table of Contents

1. [Introduction to BSL](#1-introduction-to-bsl)
2. [DrRacket Interface](#2-drracket-interface)
3. [Basic Syntax](#3-basic-syntax-of-bsl)
4. [Comments](#4-comments-in-bsl)
5. [Arithmetic Operations](#5-arithmetic-operations)
6. [Pythagoras Theorem](#6-pythagoras-theorem)
7. [Numbers and Rounding](#7-numbers-and-rounding)
8. [Strings](#8-strings)
9. [Number to String Conversion](#9-number-to-string-conversion)
10. [Constants](#10-constant-definitions)
11. [Functions](#11-functions)
12. [Boolean Values](#12-boolean-values)
13. [AND Function](#13-and-function)
14. [OR Function](#14-or-function)
15. [IF Function](#15-if-function)
16. [Image Functions](#16-image-functions)
17. [Combining Images](#17-combining-images)
18. [Image Alignment](#18-image-alignment)
19. [Rotate Function](#19-rotate-function)
20. [Text as an Image](#20-text-as-an-image)
21. [Image Dimensions](#21-image-dimensions)
22. [Radial Star](#22-radial-star)
23. [Step-by-Step Evaluation](#23-step-by-step-evaluation)
24. [Function Evaluation](#24-function-evaluation)
25. [DrRacket Stepper](#25-drracket-stepper)
26. [DrRacket Help Desk](#26-drracket-help-desk)
27. [Common Errors](#27-common-errors)
28. [Quick Revision Table](#28-quick-revision-table)
29. [Chapter 1 Exam Preparation](#29-chapter-1-exam-preparation)

---

# 1. Introduction to BSL

BSL stands for **Beginning Student Language**.

It is a specially designed programming language used in CPSC 110 to introduce programming concepts.

### Why do we use BSL?

- Easy for beginners to understand.
- Helps develop programming logic.
- Introduces functions and expressions.
- Teaches the fundamentals of programming.
- Builds a foundation for learning other programming languages.

### Learning Goals

By the end of this chapter, you should be able to:

- Write expressions using numbers, strings, images and Booleans.
- Write constant definitions.
- Write function definitions.
- Understand step-by-step expression evaluation.
- Use the DrRacket Stepper.
- Use the DrRacket Help Desk to discover primitives.

---

# 2. DrRacket Interface

DrRacket has two main areas.

| Area | Purpose |
|---|---|
| Definitions Area | Write programs, constants and function definitions. |
| Interactions Area | Run expressions and see their results. |

Example:

```racket
;; DEFINITIONS AREA

(define PI 3.14)

(define (area r)
  (* PI (sqr r)))
```

Run the expression in the Interactions Area:

```racket
(area 5)
```

Output:

```racket
78.5
```

---

# 3. Basic Syntax of BSL

### General Syntax

```racket
(function-name expression1 expression2 ...)
```

In BSL:

- Parentheses `()` are used to call functions.
- The function name comes first.
- Arguments come after the function name.
- Arguments are separated by spaces.

### Example

```racket
(+ 1 2)
```

Output:

```racket
3
```

### Important: Prefix Notation

Normal mathematics:

```text
2 + 3
```

BSL:

```racket
(+ 2 3)
```

The operator comes BEFORE the arguments.

---

# 4. Comments in BSL

Comments explain code and are ignored when the program runs.

### A. Single-Line Comments

Use `;`.

```racket
;; This is a comment.

(+ 2 3)
```

### B. Multi-Line Comments

Use `#|` to start and `|#` to end.

```racket
#|
This is a multi-line comment.
You can write multiple lines here.
|#
```

---

# 5. Arithmetic Operations

BSL supports basic mathematical operations.

| Operation | Function | Example | Result |
|---|---|---|---|
| Addition | `+` | `(+ 2 3)` | 5 |
| Subtraction | `-` | `(- 5 2)` | 3 |
| Multiplication | `*` | `(* 3 4)` | 12 |
| Division | `/` | `(/ 10 2)` | 5 |
| Square | `sqr` | `(sqr 4)` | 16 |
| Square root | `sqrt` | `(sqrt 16)` | 4 |

### Multiple Arguments

Some BSL functions accept more than two arguments.

```racket
(* 3 5 7)
```

Output:

```racket
105
```

### Nested Arithmetic Expressions

You can put one expression inside another.

Mathematics:

```text
(6 + 3) * (9 - 7)
```

BSL:

```racket
(* (+ 6 3) (- 9 7))
```

Evaluation:

```racket
(* (+ 6 3) (- 9 7))
(* 9 (- 9 7))
(* 9 2)
18
```

### Example: Another Arithmetic Expression

Mathematics:

```text
(7 - 2) * 4
```

BSL:

```racket
(* (- 7 2) 4)
```

Output:

```racket
20
```

### Important Rule

Always preserve the structure of the original mathematical expression.

Do not simply write the final answer when asked to represent an equation in BSL.

---

# 6. Pythagoras Theorem

The Pythagoras theorem:

```text
a² + b² = c²
```

To calculate the hypotenuse:

```text
c = √(a² + b²)
```

BSL:

```racket
(sqrt (+ (sqr a) (sqr b)))
```

### Example

Given:

```text
a = 3
b = 4
```

Expression:

```racket
(sqrt (+ (sqr 3) (sqr 4)))
```

Output:

```racket
5
```

---

# 7. Numbers and Rounding

BSL supports exact and inexact numbers.

### Inexact Numbers

Example:

```racket
(/ 5 3)
```

An inexact result may look like:

```racket
#i1.6666666666666667
```

`#i` indicates an inexact number.

### Rounding

Use `round`.

```racket
(round 4.6)
```

Output:

```racket
5
```

Another example:

```racket
(round 4.2)
```

Output:

```racket
4
```

---

# 8. Strings

A string is a sequence of characters enclosed in double quotation marks.

Examples:

```racket
"Hello"

"Computer Science"

"CPSC 110"
```

## 8.1 Compare Two Strings

Use:

```racket
(string=? string1 string2)
```

Example:

```racket
(string=? "hello" "hello")
```

Output:

```racket
true
```

Another example:

```racket
(string=? "hello" "world")
```

Output:

```racket
false
```

## 8.2 Combine Strings

Use `string-append`.

```racket
(string-append "Super" " " "Glue")
```

Output:

```racket
"Super Glue"
```

Important:

- Strings must be enclosed in quotation marks.
- `string-append` combines strings.
- Convert numbers into strings before combining them with strings.

## 8.3 Find String Length

Use:

```racket
(string-length "Hello")
```

Output:

```racket
5
```

## 8.4 Extract Part of a String

Use:

```racket
(substring string starting-index ending-index)
```

Important rules:

- String indexing starts at `0`.
- Starting index is INCLUDED.
- Ending index is EXCLUDED.

Example:

```racket
(substring "Computer" 0 3)
```

Output:

```racket
"Com"
```

Index positions:

```text
 C  o  m  p  u  t  e  r
 0  1  2  3  4  5  6  7
```

Another example:

```racket
(substring "Wow so funny" 4 6)
```

Output:

```racket
"so"
```

## 8.5 Access a Particular Character

Use:

```racket
(string-ref string index)
```

Example:

```racket
(string-ref "Hello" 1)
```

Output:

```racket
#\e
```

Note: `string-ref` returns a character, not a string.

## 8.6 Repeat a String

Use:

```racket
(replicate number string)
```

Example:

```racket
(replicate 3 "ha")
```

Output:

```racket
"hahaha"
```

---

# 9. Number to String Conversion

Use:

```racket
(number->string number)
```

Example:

```racket
(number->string 110)
```

Output:

```racket
"110"
```

### Combining Number and String

```racket
(string-append "CPSC " (number->string 110))
```

Output:

```racket
"CPSC 110"
```

---

# 10. Constant Definitions

A constant is a name assigned to a value.

Use `define`.

### Syntax

```racket
(define NAME expression)
```

Example:

```racket
(define PI 3.14)

(define RADIUS 5)
```

Use the constants:

```racket
(* PI (sqr RADIUS))
```

Output:

```racket
78.5
```

### Why Use Constants?

1. Avoid repeating values.
2. Make code easier to understand.
3. Make modifications easier.
4. Reduce redundancy.

### Example: Without Constants

```racket
(* 3.14 (sqr 3))
(* 3.14 (sqr 6))
(* 3.14 (sqr 2.5))
```

### Example: With Constants

```racket
(define PI 3.14)

(* PI (sqr 3))
(* PI (sqr 6))
(* PI (sqr 2.5))
```

---

# 11. Functions

Functions eliminate repeated code.

Instead of writing the same expression multiple times, define a function and reuse it.

### Function Syntax

```racket
(define (function-name parameter)
  expression)
```

### Example: Area of a Circle

```racket
(define (area r)
  (* 3.14 (sqr r)))
```

Components:

| Component | Meaning |
|---|---|
| `define` | Defines a function |
| `area` | Function name |
| `r` | Parameter |
| `(* 3.14 (sqr r))` | Function body |

### Calling a Function

```racket
(area 3)
```

Output:

```racket
28.26
```

Other calls:

```racket
(area 6)

(area 2.5)
```

### Function with Two Parameters

```racket
(define (multiply x y)
  (* x y))
```

Calling:

```racket
(multiply 3 4)
```

Output:

```racket
12
```

### Important Terminology

| Term | Meaning |
|---|---|
| Function | Reusable piece of code |
| Parameter | Variable in function definition |
| Argument | Actual value passed to function |
| Function Body | Expression that determines the result |

Example:

```racket
(define (square-number x)
  (sqr x))

(square-number 5)
```

Here:

- `square-number` = Function name.
- `x` = Parameter.
- `5` = Argument.
- `(sqr x)` = Function body.

---

# 12. Boolean Values

Boolean values represent two possible results:

```racket
true

false
```

Boolean expressions check conditions.

### Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| `>` | Greater than | `(> 5 3)` |
| `<` | Less than | `(< 2 5)` |
| `>=` | Greater than or equal | `(>= 5 5)` |
| `<=` | Less than or equal | `(<= 3 5)` |
| `=` | Equal numbers | `(= 5 5)` |
| `not` | Opposite Boolean value | `(not true)` |

Examples:

```racket
(> 5 3)
;; true

(< 2 1)
;; false

(>= 5 5)
;; true

(= 10 10)
;; true

(not true)
;; false
```

---

# 13. AND Function

`and` checks whether ALL conditions are true.

### Syntax

```racket
(and expression1
     expression2
     expression3)
```

Example:

```racket
(and (= 2 2)
     (= 3 3)
     (= 4 4))
```

Output:

```racket
true
```

Another example:

```racket
(and (= 2 2)
     (= 3 3)
     (= 4 5))
```

Output:

```racket
false
```

### Short-Circuit Evaluation

As soon as `and` encounters `false`, the entire expression becomes false.

Example:

```racket
(and true true false true)
```

Output:

```racket
false
```

Step-by-step:

```racket
(and (= 2 2) (= 3 3) (= 4 5) (= 2 2))
(and true (= 3 3) (= 4 5) (= 2 2))
(and true true (= 4 5) (= 2 2))
(and true true false (= 2 2))
false
```

---

# 14. OR Function

`or` checks whether AT LEAST ONE condition is true.

### Syntax

```racket
(or expression1
    expression2
    expression3)
```

Example:

```racket
(or (= 2 2)
    (= 3 4))
```

Output:

```racket
true
```

Another example:

```racket
(or (= 2 3)
    (= 3 4))
```

Output:

```racket
false
```

### Short-Circuit Evaluation

As soon as `or` encounters `true`, the entire expression becomes true.

Example:

```racket
(or false false true false)
```

Output:

```racket
true
```

Step-by-step:

```racket
(or (= 2 2) (= 3 3) (= 4 5) (= 2 2))
(or true (= 3 3) (= 4 5) (= 2 2))
true
```

### AND vs OR

| AND | OR |
|---|---|
| All conditions must be true | At least one condition must be true |
| One false makes the result false | One true makes the result true |
| Stops at first false | Stops at first true |

---

# 15. IF Function

`if` allows a program to make decisions.

It checks a condition and chooses between two expressions.

### Syntax

```racket
(if condition
    expression-if-true
    expression-if-false)
```

Example:

```racket
(if (> 10 5)
    "Greater"
    "Smaller")
```

Output:

```racket
"Greater"
```

Another example:

```racket
(if (> 2 5)
    "Greater"
    "Smaller")
```

Output:

```racket
"Smaller"
```

### Example: Find the Larger Number

```racket
(define (larger x y)
  (if (>= x y)
      x
      y))
```

Calling:

```racket
(larger 3 4)
```

Output:

```racket
4
```

Another call:

```racket
(larger 10 5)
```

Output:

```racket
10
```

---

# 16. Image Functions

BSL allows us to create and manipulate images using built-in functions.

First, include:

```racket
(require 2htdp/image)
```

Without this, image functions may not work.

### 16.1 Rectangle

Syntax:

```racket
(rectangle width height "solid" "color")
```

Example:

```racket
(rectangle 100 50 "solid" "red")
```

### 16.2 Square

Syntax:

```racket
(square size "solid" "color")
```

Example:

```racket
(square 50 "solid" "blue")
```

### 16.3 Circle

Syntax:

```racket
(circle radius "solid" "color")
```

Example:

```racket
(circle 40 "solid" "green")
```

### 16.4 Triangle

Syntax:

```racket
(triangle size "solid" "color")
```

Example:

```racket
(triangle 50 "solid" "blue")
```

### Solid vs Outline

Filled circle:

```racket
(circle 40 "solid" "red")
```

Circle outline:

```racket
(circle 40 "outline" "red")
```

---

# 17. Combining Images

These functions combine multiple images.

## 17.1 ABOVE

Places images vertically, one above another.

```racket
(above image1
       image2
       image3)
```

Example:

```racket
(above
 (circle 40 "solid" "red")
 (circle 40 "solid" "yellow")
 (circle 40 "solid" "green"))
```

## 17.2 BESIDE

Places images horizontally.

```racket
(beside image1
        image2)
```

Example:

```racket
(beside
 (square 50 "solid" "red")
 (square 50 "solid" "blue"))
```

## 17.3 OVERLAY

Places one image on top of another.

```racket
(overlay image1 image2)
```

Example:

```racket
(overlay
 (circle 30 "solid" "red")
 (square 100 "solid" "blue"))
```

## 17.4 UNDERLAY

Places an image underneath another image.

```racket
(underlay image1 image2)
```

Example:

```racket
(underlay
 (square 100 "solid" "blue")
 (circle 30 "solid" "red"))
```

## 17.5 EMPTY-IMAGE

Represents an empty image.

```racket
empty-image
```

Example:

```racket
(above empty-image
       (circle 30 "solid" "red"))
```

---

# 18. Image Alignment

Alignment functions control where images are positioned.

### 18.1 ABOVE Alignment

```racket
(above/align "left" image1 image2)

(above/align "right" image1 image2)

(above/align "middle" image1 image2)
```

### 18.2 BESIDE Alignment

```racket
(beside/align "top" image1 image2)

(beside/align "bottom" image1 image2)

(beside/align "middle" image1 image2)

(beside/align "baseline" image1 image2)
```

### 18.3 OVERLAY Alignment

```racket
(overlay/align "left" "top"
               image1
               image2)
```

First argument: Horizontal alignment.

Second argument: Vertical alignment.

Horizontal options:

```text
"left"
"right"
"middle"
```

Vertical options:

```text
"top"
"bottom"
"middle"
"baseline"
```

### 18.4 UNDERLAY Alignment

```racket
(underlay/align "right" "bottom"
                image1
                image2)
```

---

# 19. Rotate Function

Used to rotate images.

### Syntax

```racket
(rotate angle image)
```

Example:

```racket
(rotate 45
        (square 50 "solid" "red"))
```

### Direction

- Positive angle: Counterclockwise.
- Negative angle: Clockwise.

Example:

```racket
(rotate -90
        (triangle 50 "solid" "blue"))
```

---

# 20. Text as an Image

Use `text` to create text images.

### Syntax

```racket
(text "string" size "color")
```

Example:

```racket
(text "CPSC 110" 30 "blue")
```

### Combining Text with Shapes

```racket
(above
 (circle 40 "solid" "blue")
 (text "Blue Circle" 15 "dark gray"))
```

This produces a blue circle with a caption underneath.

### Function Example

```racket
(define (give-caption cap img)
  (above img
         (text cap 15 "dark gray")))

(give-caption "Blue Circle"
              (circle 40 "solid" "blue"))
```

---

# 21. Image Dimensions

We can check the width and height of an image.

### 21.1 Image Width

```racket
(image-width image)
```

Example:

```racket
(image-width
 (rectangle 100 50 "solid" "red"))
```

Output:

```racket
100
```

### 21.2 Image Height

```racket
(image-height image)
```

Example:

```racket
(image-height
 (rectangle 100 50 "solid" "red"))
```

Output:

```racket
50
```

### 21.3 Comparing Two Images

Define two images:

```racket
(define IMAGE1
  (rectangle 10 15 "solid" "red"))

(define IMAGE2
  (rectangle 15 10 "solid" "red"))
```

Check whether IMAGE1 is taller:

```racket
(> (image-height IMAGE1)
   (image-height IMAGE2))
```

Check whether IMAGE1 is narrower:

```racket
(< (image-width IMAGE1)
   (image-width IMAGE2))
```

Check whether both have the same width AND height:

```racket
(and
 (= (image-height IMAGE1)
    (image-height IMAGE2))
 (= (image-width IMAGE1)
    (image-width IMAGE2)))
```

---

# 22. Radial Star

Use `radial-star` to create a star with alternating inner and outer points.

### Syntax

```racket
(radial-star point-count
             inner-radius
             outer-radius
             "solid"
             "color")
```

Example:

```racket
(radial-star 5 10 30 "solid" "blue")
```

Parameters:

| Parameter | Meaning |
|---|---|
| `5` | Number of points |
| `10` | Inner radius |
| `30` | Outer radius |
| `"solid"` | Filled star |
| `"blue"` | Star colour |

### Combining Multiple Stars

```racket
(overlay
 (radial-star 5 10 20 "solid" "blue")
 (radial-star 5 20 30 "solid" "yellow")
 (radial-star 5 30 40 "solid" "blue"))
```

### Rotating a Star

```racket
(rotate -20
 (radial-star 5 10 30 "solid" "blue"))
```

---

# 23. Step-by-Step Evaluation

> IMPORTANT: Step-by-step evaluation is an important CPSC 110 skill.

It means showing how BSL evaluates an expression one step at a time.

You must show:

1. Original expression.
2. Every intermediate step.
3. Final result.

## 23.1 Primitive Evaluation

Expression:

```racket
(+ (* 2 3) (/ 8 2))
```

Evaluation:

```racket
(+ (* 2 3) (/ 8 2))
(+ 6 (/ 8 2))
(+ 6 4)
10
```

## 23.2 String Evaluation

Expression:

```racket
(* (string-length "foo") 2)
```

Evaluation:

```racket
(* (string-length "foo") 2)
(* 3 2)
6
```

## 23.3 Function Evaluation

Function:

```racket
(define (silly x)
  (* 2 (sqr x)))
```

Expression:

```racket
(silly (* 1 3))
```

Evaluation:

```racket
(silly (* 1 3))
(silly 3)
(* 2 (sqr 3))
(* 2 9)
18
```

---

# 24. Function Evaluation

Consider the following function:

```racket
(define LOWER 10)
(define UPPER 20)

(define (foo x y)
  (if (and (> x LOWER) (< x UPPER))
      (- x (* y 2))
      (+ x (* y 3))))
```

Expression:

```racket
(foo (* 3 4) (+ 0 2))
```

Step-by-step evaluation:

```racket
(foo (* 3 4) (+ 0 2))
(foo 12 (+ 0 2))
(foo 12 2)
(if (and (> 12 LOWER) (< 12 UPPER))
    (- 12 (* 2 2))
    (+ 12 (* 2 3)))
(if (and (> 12 10) (< 12 UPPER))
    (- 12 (* 2 2))
    (+ 12 (* 2 3)))
(if (and true (< 12 UPPER))
    (- 12 (* 2 2))
    (+ 12 (* 2 3)))
(if (and true (< 12 20))
    (- 12 (* 2 2))
    (+ 12 (* 2 3)))
(if (and true true)
    (- 12 (* 2 2))
    (+ 12 (* 2 3)))
(if true
    (- 12 (* 2 2))
    (+ 12 (* 2 3)))
(- 12 (* 2 2))
(- 12 4)
8
```

### Evaluation Rules

1. Evaluate function arguments.
2. Replace parameters with their arguments.
3. Evaluate the function body.
4. Evaluate primitive operations.
5. For `if`, evaluate the condition first.
6. Evaluate only the selected branch.
7. For `and`, stop at the first false.
8. For `or`, stop at the first true.

## 24.1 Function Evaluation with Strings

Function:

```racket
(define (foo s)
  (if (string=? (substring s 0 1) "a")
      (string-append s "a")
      s))
```

Expression:

```racket
(foo (substring "abcde" 0 3))
```

Evaluation:

```racket
(foo (substring "abcde" 0 3))
(foo "abc")
(if (string=? (substring "abc" 0 1) "a")
    (string-append "abc" "a")
    "abc")
(if (string=? "a" "a")
    (string-append "abc" "a")
    "abc")
(if true
    (string-append "abc" "a")
    "abc")
(string-append "abc" "a")
"abca"
```

---

# 25. DrRacket Stepper

DrRacket has a built-in tool called the **Stepper**.

It automatically shows the evaluation process of an expression.

### How to Use It

1. Write your BSL program.
2. Click Run.
3. Open the Stepper.
4. Select or enter the expression to evaluate.
5. Click Next to see each evaluation step.

The Stepper helps you understand how expressions and functions execute.

---

# 26. DrRacket Help Desk

The Help Desk provides documentation for built-in functions.

You can use it to discover:

- Function names.
- Function arguments.
- How functions work.
- Examples of usage.
- Expected inputs and outputs.

For example, if you want to learn about `radial-star`, search for it in the DrRacket Help Desk.

---

# 27. Common Errors in BSL

## Error 1: Missing Quotation Marks

Incorrect:

```racket
(rectangle 10 20 solid red)
```

Correct:

```racket
(rectangle 10 20 "solid" "red")
```

## Error 2: Wrong Argument Order

Incorrect:

```racket
(replicate "ha" 3)
```

Correct:

```racket
(replicate 3 "ha")
```

## Error 3: Incorrect String Indexing

Incorrect:

```racket
(substring "Wow so funny" 5 6)
```

Correct:

```racket
(substring "Wow so funny" 4 6)
```

## Error 4: Missing Image Library

Incorrect:

```racket
(circle 40 "solid" "blue")
```

Correct:

```racket
(require 2htdp/image)

(circle 40 "solid" "blue")
```

## Error 5: Missing Parentheses

Incorrect:

```racket
+ 2 3
```

Correct:

```racket
(+ 2 3)
```

## Error 6: Using a Number Instead of a String

Incorrect:

```racket
(string-append "CPSC " 110)
```

Correct:

```racket
(string-append "CPSC "
               (number->string 110))
```

---

# 28. Quick Revision Table

| Function | Purpose | Example |
|---|---|---|
| `+` | Addition | `(+ 2 3)` |
| `-` | Subtraction | `(- 5 2)` |
| `*` | Multiplication | `(* 2 3)` |
| `/` | Division | `(/ 10 2)` |
| `sqr` | Square | `(sqr 4)` |
| `sqrt` | Square root | `(sqrt 16)` |
| `round` | Round number | `(round 4.6)` |
| `string=?` | Compare strings | `(string=? "a" "a")` |
| `string-append` | Join strings | `(string-append "a" "b")` |
| `string-length` | Find string length | `(string-length "abc")` |
| `substring` | Extract string | `(substring "hello" 0 2)` |
| `string-ref` | Access character | `(string-ref "hello" 0)` |
| `replicate` | Repeat string | `(replicate 3 "ha")` |
| `number->string` | Convert number to string | `(number->string 10)` |
| `define` | Define constant/function | `(define X 10)` |
| `if` | Conditional expression | `(if (> 5 3) 1 0)` |
| `and` | All conditions true | `(and true true)` |
| `or` | At least one true | `(or false true)` |
| `not` | Reverse Boolean | `(not false)` |
| `above` | Stack images vertically | `(above img1 img2)` |
| `beside` | Place images horizontally | `(beside img1 img2)` |
| `overlay` | Place images on top | `(overlay img1 img2)` |
| `underlay` | Place image underneath | `(underlay img1 img2)` |
| `rotate` | Rotate image | `(rotate 90 img)` |
| `text` | Create text image | `(text "Hi" 20 "red")` |
| `image-width` | Find image width | `(image-width img)` |
| `image-height` | Find image height | `(image-height img)` |
| `empty-image` | Empty image | `empty-image` |
| `radial-star` | Create radial star | `(radial-star 5 10 30 "solid" "blue")` |

---

# 29. Chapter 1 Exam Preparation

Based on the lecture and practice problems, concentrate on these topics:

| Topic | What You Should Know |
|---|---|
| Basic Syntax | Write valid BSL expressions |
| Arithmetic | Convert mathematical equations into BSL |
| Strings | Append, compare, extract and access characters |
| Constants | Use `define` to avoid repetition |
| Functions | Write and call functions |
| Booleans | Understand true and false |
| AND / OR | Evaluate logical expressions |
| IF | Write conditional expressions |
| Images | Create shapes and combine images |
| Image Dimensions | Compare image width and height |
| Stepper | Understand evaluation step by step |
| Function Evaluation | Substitute arguments into parameters |
| Debugging | Identify and correct errors |

## Five Important Things to Remember

1. **BSL uses prefix notation:** `(+ 2 3)`, not `2 + 3`.
2. **String indexing starts at 0:** The ending index in `substring` is excluded.
3. **Functions reduce repetition:** Define once and reuse.
4. **IF evaluates only one branch:** Depending on whether the condition is true or false.
5. **Evaluation questions require every intermediate step:** Do not jump straight to the answer.

---

## Chapter 1 Completion Checklist

- [ ] Understand BSL syntax.
- [ ] Understand arithmetic expressions.
- [ ] Know how to work with strings.
- [ ] Know how to define constants.
- [ ] Know how to define and call functions.
- [ ] Understand Boolean expressions.
- [ ] Understand AND, OR and IF.
- [ ] Know how to create images.
- [ ] Know how to combine and rotate images.
- [ ] Understand image dimensions.
- [ ] Know how to evaluate expressions step by step.
- [ ] Know how to use the DrRacket Stepper.
- [ ] Know how to use the DrRacket Help Desk.

---

**End of Chapter 1 – Beginning Student Language (BSL)**
