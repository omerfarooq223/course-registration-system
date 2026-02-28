# Course Registration System

A terminal-based university course registration system written in C++.

## Data Structures Used
- **BST** – Stores departments and courses
- **Stack** – Undo last action
- **Queue** – Waitlist when a course is full
- **Linked List** – Tracks student's registered courses

## Features
- Add departments and courses with capacity limits
- Register and drop courses
- Automatic waitlist enrollment when a spot opens
- Undo last registration or drop
- Max 6 courses per student enforced

## Usage
```bash
g++ -std=c++17 registration_system.cpp -o registration_system
./registration_system
```