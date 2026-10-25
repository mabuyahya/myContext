### what is a database?
in simple terms, if you write a C++ program that saves data to a text file using fstream, that is a primitive database.
However, a real Database Management System (DBMS) (like PostgreSQL, MySQL, SQLite) is a complex piece of software (usually written in C or C++) that manages data persistence efficiently.
in other words, data needs to be stored somewhere, we can store it in a text file (in the disk) or memory, and if you want to store it in disk you need a way to read and write data from/to the disk, and process can do that using system calls. 
so if a want to make a database i only need a process that can read and write data from/to the disk.
people did that, and they made a complex software that can do that efficiently, and they called it Database Management System (DBMS), (just a c++ big program that reads and writes data to disk).

### what does the DBMS process do?
the DBMS process in a big c++ program that takes queries from clients (other processes) and process them, the queries are usually in a language called SQL (Structured Query Language).

### what is SQL?
SQL is a language used to communicate with the DBMS process, it is a declarative language, meaning that you tell the DBMS what you want, and it figures out how to do it.
the SQL language in just a like a application protocol, it is a way to communicate with the DBMS process, it is not a programming language like C++ or Python. 
similer to HTTP (see the whoDoesTheInternetWork.md file in the web repo), SQL is just a protocol to communicate with the DBMS process.

### The Problem with just SQL?
SQL is a declarative language (like an application protocol). You send a message: "Give me the names of all students." The DBMS process receives it, looks at the disk, and sends the data back to your client process (your C++ or Java program).
The Limitation: SQL cannot do programming logic easily. It has no for loops, no if statements (in the traditional sense), and no variables to hold temporary values during a calculation. but you can do these things in a programming language like C++ or Python (the client process).
here comes a problem another problem:
Client: Send SQL query to get data (SELECT *...).
DBMS: Send 1,000 rows over the network/socket to the Client.
Client: Loop through data in C++, calculate new GPA.
Client: Send 1,000 distinct UPDATE SQL commands back to the DBMS.

This causes huge Network Traffic (context switching between processes). It is slow.
to solve this problem, people invented PL/SQL.

### what is PL/SQL?
PL/SQL (Procedural Language extensions to SQL) is a Turing-complete programming language that lives inside that "big C++ DBMS process."

Think of it this way: The DBMS developers (Oracle) realized that just processing SQL commands wasn't enough. So, they embedded a Virtual Machine (VM) inside the DBMS process (similar to how a browser has a Javascript engine built-in).
SQL = Ask for data (Data Manipulation).
PL/SQL = Process data inside the server (Procedural Logic).

- How does it work? (The Architecture)
Inside the DBMS memory space, there are now two engines:
SQL Engine: Handles the "Fetch/Write to disk" part.
PL/SQL Engine: Handles variables, loops, logic, and error handling.

- When you send a block of PL/SQL code to the DBMS:
The DBMS recognizes it is code, not just a query.
It passes the code to the PL/SQL Engine.
The PL/SQL engine executes the procedural logic (loops, ifs).
When the code encounters a standard SQL command (like SELECT), it passes just that line to the SQL Engine to get the data from the disk.
The data goes back to the PL/SQL engine variables, never leaving the DBMS process memory.

- PL/SQL allows you to write actual code (loops, variables, functions, triggers) that executes inside the database process and updating the database directly, drastically reducing the communication overhead between your client program and the database.