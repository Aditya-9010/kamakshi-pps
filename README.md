# Programming Through Problem Solving (PPS) – Self-Learning Module

Welcome to the PPS coursework repository for Kamakshi Khandelwal. This repository contains C programs covering debugging exercises, file handling, AI-assisted documentation, and version control workflows.

## Student Details

- **Student Name:** Kamakshi Khandelwal
- **Roll Number / PRN:** 120
- **Course Name:** Programming Through Problem Solving (PPS)
- **College:** D. Y. Patil College of Engineering & Technology, Kolhapur
- **Academic Year:** 2026–2027

## Repository Structure

- `assignment1_a.c` – Syntax error debugging (`int age;` and `&age`)
- `assignment1_b.c` – Logical error debugging (`marks >= 40`)
- `assignment1_c.c` – Infinite loop debugging (`count--`)
- `assignment2.c` – Basic file I/O using `student.txt`
- `assignment3.c` – Multiple student records using `class_records.txt`
- `assignment5.c` – AI-documented version of Assignment 3

## Assignment 1A: Syntax Error Debugging

The original program used `scanf("%d", age)` instead of `scanf("%d", &age)` and also omitted a semicolon. The corrected program is in `assignment1_a.c`.

**Sample Output**

```text
Enter your age: 19
Your age is 19
```

## Assignment 1B: Logical Error Debugging

The original `if (marks = 40)` assigned 40 to `marks`. The corrected condition is `marks >= 40`, and the complete program is in `assignment1_b.c`.

**Sample Output**

```text
Checking student result...
Student has failed.
```

## Assignment 1C: Infinite Loop Debugging

The original loop used `count++`, which prevented `count > 0` from becoming false. The corrected countdown uses `count--` and is in `assignment1_c.c`.

**Sample Output**

```text
Starting countdown:
Count: 5
Count: 4
Count: 3
Count: 2
Count: 1
Done!
```

## Assignment 2: Basic File I/O

`assignment2.c` writes one student's roll number and name to `student.txt`, then reopens and reads the file.

**Sample Output**

```text
Enter Roll Number: 120
Enter Name: Kamakshi
Data successfully written to 'student.txt'!

--- Reading from student.txt ---
Roll Number: 120
Name: Kamakshi
```

## Assignment 3: Multiple Student Records

`assignment3.c` collects three student records and writes them to `class_records.txt` before reading and displaying each saved record.

**Sample Output**

```text
--- Enter Details for 3 Students ---

Student 1:
Enter Roll Number: 101
Enter Name: Rahul
Enter Marks: 90

Student 2:
Enter Roll Number: 102
Enter Name: Harsh
Enter Marks: 94

Student 3:
Enter Roll Number: 103
Enter Name: Yash
Enter Marks: 90

All 3 records successfully written to 'class_records.txt'!

--- Reading Records from class_records.txt ---
Roll: 101 | Name: Rahul | Marks: 90.00
Roll: 102 | Name: Harsh | Marks: 94.00
Roll: 103 | Name: Yash | Marks: 90.00
```

## Assignment 5: AI-Documented Code

`assignment5.c` is the fully commented version of Assignment 3. It explains `fopen`, `fprintf`, `fgets`, and `fclose` and demonstrates the same input and output behavior.

## Screenshots

### Assignment 1A: Syntax Error Debugging

![Assignment 1A screenshot](assets/screenshots/assignment1a.png)

### Assignment 1B: Logical Error Debugging

![Assignment 1B screenshot](assets/screenshots/assignment1b.png)

### Assignment 1C: Infinite Loop Debugging

![Assignment 1C screenshot](assets/screenshots/assignment1c.png)

### Assignment 2: Basic File I/O

![Assignment 2 screenshot](assets/screenshots/assignment2.png)

### Assignment 3: Multiple Student Records

![Assignment 3 screenshot](assets/screenshots/assignment3.png)

### Assignment 5: AI-Documented Code

![Assignment 5 screenshot](assets/screenshots/assignment5.png)

## How to Run

1. Open any `.c` file in OnlineGDB, Programiz C Compiler, VS Code, or Code::Blocks.
2. Compile and run the program.
3. Enter the requested inputs in the console.

```sh
gcc assignment1_a.c -o assignment1_a
./assignment1_a
```
