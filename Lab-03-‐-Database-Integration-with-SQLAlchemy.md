# Lab 03 - Database Integration with SQLAlchemy

## Activity

### Overview
In this assignment,  you will demonstrate competency with relational databases, Object Relational Models (ORMs), and database integration in a Python environment.

### Procedure
1. To complete this assignment, you will need the following:
    - Visual Studio Code
    - Python *3.13.0* or higher
    - A database browsing tool that works with SQLite -- e.g., *DB Browser for SQLite* or the *SQLite Viewer* plugin in Visual Studio Code
2. Submit your finalized project to D2L using the following procedure:
    - Zip your `.py` script(s) and any data you used (`.csv`, `.db`)
    - Submit the zipped folder to the drop box, and be prepared to demonstrate your project in class

## Setup
1. Download the SQLite database from D2L (`lab_data.db`)
2. Create a directory (folder) to work in. Your `.db` file and Python script(s) should be stored together in this directory

## Part 1: Creating the Model
1. Create a Python file for your ORM data model called `data_model.py`. We'll use this file to create an ORM mapping for the database using SQLAlchemy
2. At the beginning of your script, import the necessary modules from  SQLAlchemy
    - _Rememember to use the code we did in class if you need a reminder_
3. Create an ORM class that maps to the Pokemon table in the provided database
    - Remember to derive this class from `declarative_base`
    - Check the database structure using your DB browsing tool for the appropriate data types, column name mapping, and table name mapping

## Part 2: Creating CRRUD Operations
1. Create a second Python file. This script will house your main functionality
   - You'll need to import the necessary module compoenents, as well as several of the items you created in `data_model.py`
2. The following code snippet will serve to set up your database session:

```python
# Set up local database session
SQLALCHEMY_DATABASE_URL = "sqlite:///./your_file_name_here.db"
engine = create_engine(SQLALCHEMY_DATABASE_URL)

# This binds our ORM class models
Base.metadata.create_all(bind=engine)

# Create a session to interact with the database
Session = sessionmaker(bind=engine)
session = Session()
```
3. Write a function for each of the CRRUD functionalities (i.e., Create, Read, Read All, Update, Delete) with the following requirements:
    - Your script's read functionality must be able to find records by ID, DexNumber, Name, Type (look at both Types), and Generation
    - When using your update function, the user should **NOT** have to enter all attributes if they wish them to remain the same
      - E.g., if you are only changing the Type, you can simply hit `ENTER` for Name, DexNumber, etc.
    - Update and delete functionalities must confirm with the user that they are sure of their change before performing the operation
    - All functionalities should alert the user of  successes or failures, as well as any changes that occured after the function completed (e.g., "Pikachu was successfully deleted")
    - Your program should handle input validation, runtime exceptions, etc. gracefully

## Part 3: Menu
Likely, you've created some or most of a menu-driven program at this point. However, every piece of CRRUD functionality that you've written must be made available to an end user via a menu-driven program. 

The program should be relatively easy to navigate and should allow the user to continue to interact with the database until they decide to exit the program (e.g., the menu should be in a loop, and only end when the user selects the "exit" option).