# Course Registration System (Improved)

A terminal-based university course registration system written in C++, modernized for multi-student support and per-course waitlists.

## Data Structures Used
- **BST (DepartmentTree)** – Stores departments and their courses.
- **BST (StudentTree)** – Manages multiple student records by Student ID.
- **Stack** – Undo last action (per student).
- **Queue** – Waitlist (per course) when a course is full.
- **Linked List** – Tracks student's registered courses (per student).

## Enhanced Features
- **Student Management:** Supports multiple students identified by unique Student IDs.
- **Per-Course Waitlists:** Each course now has its own independent waitlist.
- **Auto-Enrollment:** When a student drops a course, the next student on that course's waitlist is automatically enrolled.
- **Course Codes:** Courses now have codes (e.g., CS101) with automatic level detection (Freshman vs. Sophomore+).
- **Undo System:** Each student can undo their last registration or drop independently.
- **Memory Safety:** Manual memory management in destructors ensures a clean exit.

## Usage
```bash
g++ -std=c++17 "Course Registration System/registration_system.cpp" -o registration_system
./registration_system
```

Author: Muhammad Umar Farooq