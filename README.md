# Java Notes App

## Overview
This is a simple **text-based Notes Manager** built in Java. It allows users to **add notes** and **view saved notes** using file I/O operations (`FileWriter` and `FileReader/BufferedReader`). All notes are stored in a text file (`notes.txt`).

---

## Features
- Add new notes to the file.
- View all saved notes.
- Simple console-based menu.
- Notes are stored persistently in `notes.txt`.

---

## Tools Used
- Java
- VS Code (or any IDE)
- Terminal / Command Prompt

---

## How It Works
1. **Menu Options**
    - `1. Add Note` → Write a new note to `notes.txt`.
    - `2. View Notes` → Read and display all notes from `notes.txt`.
    - `3. Exit` → Close the program.

2. **File Operations**
    - **FileWriter**: Used in **append mode** to save new notes.
    - **BufferedReader/FileReader**: Used to read notes line by line.

---

## How to Run
1. Open terminal in the project directory.
2. Compile the Java program:
    ```bash
    javac NotesApp.java
    ```
3. Run the program:
    ```bash
    java NotesApp
    ```
4. Follow the on-screen menu to add or view notes.

---

## Files
- `NotesApp.java` → Main Java program.
- `notes.txt` → Text file where notes are saved (created automatically).

---

## Sample Output

=== Notes App ===

Add Note

View Notes

Exit
Enter your choice: 1
Enter your note: Learn Java File I/O
Note saved successfully!

=== Notes App ===

Add Note

View Notes

Exit
Enter your choice: 2

--- Your Notes ---
Learn Java File I/O

yaml
Copy code

---

## Author
Ritika Rathore