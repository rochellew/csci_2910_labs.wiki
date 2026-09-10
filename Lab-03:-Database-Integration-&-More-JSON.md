# Lab 3
## Activity

### Overview
In this assignment,  you will demonstrate competency with relational databases, Object Relational Models (ORMs), and database integration in a Python environment.

### Read This First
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

## Part 2: Creating CRUD Operations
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
    - Update and delete functionalities must confirm with the user that they are sure of their change before performing the operation
    - All functionalities should alert the user of  successes or failures, as well as any changes that occured after the function completed (e.g., "Pikachu was successfully deleted")
    - Your program should handle input validation, runtime exceptions, etc. gracefully
4. Your Create and Update functions must take their input as **JSON** rather than a series of individual prompts:
    - Import the `json` module (`import json`) and use `json.loads()` to parse the text the user provides
    - For **Create**, the user should paste/type a single JSON object representing the new record, e.g.:
      ```json
      {"DexNumber": 25, "Name": "Pikachu", "Type1": "Electric", "Type2": null, "Generation": 1}
      ```
    - For **Update**, the user first identifies the record (e.g., by ID), then pastes a JSON object containing **only** the fields they want to change, e.g.:
      ```json
      {"Type1": "Electric", "Type2": "Fairy"}
      ```
      Merge these keys onto the existing record rather than requiring the full set of attributes — this replaces the old "hit ENTER to keep the current value" approach with a JSON-native equivalent.
    - Validate that required keys are present and that values are of a reasonable type/shape before writing to the database
5. SQLAlchemy ORM objects are **not** directly JSON-serializable. Write your own helper function (e.g., `pokemon_to_dict(pokemon)`) that converts one ORM row into a plain Python `dict` by pulling out each column attribute you care about. You'll reuse this helper for:
    - Turning the record you just created/updated back into JSON to show the user a confirmation (e.g., `"Created: " + json.dumps(pokemon_to_dict(new_pokemon))`)
    - The JSON export functionality described in Part 3
6. Write an **Export to JSON** function that:
    - Accepts either a single record (from one of your Read-by-X lookups) or the full result of Read All
    - Converts the record(s) to a `dict`/`list[dict]` using your helper from step 5, then serializes with `json.dumps(..., indent=2)`
    - Either prints the resulting JSON to the console or writes it to a `.json` file (your choice — pick one and document it in comments), and confirms to the user what happened (e.g., "Exported 42 records to pokemon_export.json")

## Part 3: Menu
Likely, you've created some or most of a menu-driven program at this point. However, every piece of CRRUD functionality that you've written — including the JSON-based create/update and the JSON export — must be made available to an end user via a menu-driven program.

Your menu should include, at minimum:
1. Add Pokemon (paste JSON)
2. Read Pokemon (by ID, DexNumber, Name, Type, or Generation)
3. Read All Pokemon
4. Export Pokemon to JSON (single record or full table)
5. Update Pokemon (paste JSON with only the fields to change)
6. Delete Pokemon
7. Exit

The program should be relatively easy to navigate and should allow the user to continue to interact with the database until they decide to exit the program (e.g., the menu should be in a loop, and only end when the user selects the "exit" option).

A malformed JSON paste (bad syntax, missing keys, wrong types) should never crash the menu loop — catch the error, tell the user what went wrong, and return them to the menu.