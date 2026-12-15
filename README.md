# Invertedsearch
The Inverted Search project is a Data Structures application implemented using the C programming language. It uses Hashing and Linked Lists to create an inverted index that helps search words efficiently across multiple text files.  An inverted index stores each unique word along with the names of files in which that word occurs. 

Objectives

- To understand the concept of inverted indexing.
- To implement Hashing techniques.
- To use Linked Lists for storing word information.
- To perform efficient word searching.
- To create and maintain a searchable database.

⚙️ Features

1. Create Database: Reads multiple text files and extracts words.
2. Create Inverted Index: Stores unique words and their corresponding file details.
3. Display Database: Displays all indexed words and file information.
4. Search Word: Searches for a given word and displays the files containing it.
5. Update Database: Updates the database when new files are added.
6. Save Database: Stores the indexed information in a backup file.

🛠️ Technologies Used

- Programming Language: C
- Data Structures: Hashing, Singly Linked Lists
- Concepts: File Handling, Pointers, Dynamic Memory Allocation
- Platform: Linux
- Compiler: GCC

🧠 Working Principle

The project works in two major stages:

1. Indexing

- Read the input text files.
- Extract individual words.
- Calculate the hash index for each word.
- Store unique words in the database.
- Maintain file names and word counts.

2. Querying

- Accept a word from the user.
- Search the word in the hash table.
- Identify the files containing that word.
- Display the matching file names and word counts.

📂 Project Structure

Inverted_Search/
│
├── main.c
├── create_database.c
├── display_database.c
├── search.c
├── update_database.c
├── save_database.c
├── inverted_search.h
└── README.md



▶️ Compilation and Execution

Compile the project using GCC:

gcc *.c -o inverted_search

Run the executable:

./inverted_search

📚 Learning Outcomes

- Practical implementation of Hashing.
- Understanding Linked Lists.
- Improved knowledge of File Handling in C.
- Understanding database creation and indexing.
- Developing efficient searching techniques.
- Improving modular programming skills.
