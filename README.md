File Transfer Manager
Course: CS 212 – Data Structures  
Language: C++
Project Description
File Transfer Manager is a console-based C++ project that organizes file records and simulates a file transfer process. It uses a Linked List, Binary Search Tree (BST), Queue, and Stack.
The program stores file details, manages waiting transfers, marks transfers as completed or cancelled, and displays records and statistics.
Requirements
A C++ compiler such as `g++`.
A terminal or command prompt.
C++11 support or later.
Setup
Download or copy the project source file.
Place the `.cpp` file in a folder on your computer.
Open a terminal or command prompt in that folder.
Make sure a C++ compiler is installed and available from the terminal.
Compile
If the source file is named `project.cpp`, run:
```bash
g++ -std=c++11 project.cpp -o FileTransferManager
```
On Windows using MinGW, the same compile command can be used in Command Prompt or PowerShell if `g++` is added to PATH.
Run
On Linux or macOS:
```bash
./FileTransferManager
```
On Windows:
```bash
FileTransferManager.exe
```
The main menu will appear. Enter the number of the operation you want, then follow the prompts.
Main Menu Functions
Option	Function
1	Add New File
2	Delete File
3	Search File by ID
4	Update File
5	Display All Files
6	Sort Files by ID
7	Process Next Upload
8	Cancel Pending Transfer
9	Display Waiting Queue
10	Display Completed Transfers
11	Display BST Traversals
12	Display System Counts
13	Show Last Completed Transfer
14	Search File by Name
15	Display Cancelled Files
16	File Statistics
17	Sort Files by Name
0	Exit
Basic Usage
Add a file
Choose option `1`.
Enter a positive, unused file ID.
Enter the file name, type, positive size, source path, and destination path.
The file is added with status `Waiting`, and its ID is placed in the waiting Queue.
Search for a file
Choose option `3` and enter the file ID.
To search by exact file name, choose option `14`.
Update a file
Choose option `4`.
Enter the file ID.
Select the field to update from the displayed update menu.
Choose `0` when finished.
Process the next transfer
Choose option `7`. The program processes the first ID in the waiting Queue, changes its status to `Completed`, and adds its ID and name to the completed Stack.
Cancel a waiting transfer
Choose option `8` and enter the file ID. Only files with status `Waiting` can be cancelled.
View and sort records
Option `5`: display all records.
Option `6`: sort records by ID and display them.
Option `17`: sort records by name and display them.
View queue, stack, and statistics
Option `9`: view waiting IDs in the Queue.
Option `10`: view completed transfers in the Stack.
Option `13`: view the most recently completed transfer.
Option `16`: view counts by status.
Input Notes
File IDs must be positive and unique.
File name, type, source path, and destination path cannot be empty.
File size must be greater than zero.
The program checks integer and numeric input and asks again when the input is invalid.
Important Limitation
This project simulates transfer management. It does not physically move files, and the records are kept in memory only. Closing the program clears the records.
