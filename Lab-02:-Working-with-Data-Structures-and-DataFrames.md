# Lab 2: Working with Data Structures and `DataFrames`

## Lab Description
In this lab, you will be creating a dataset of movies with which you can practice `pandas` `DataFrame` operations, data manipulation, dictionary conversions, and JSON file output. All of this will be achieved through the use of an interactive console menu.

## Dataset Description
You will be creating a dataset called `movies.csv` which will need to contain the following columns. Note that you may add more columns if you like, but these need to be present at minimum.

* `movie_id`: Unique identifier for each movie in the dataset
* `title`: Title of the movie
* `year`: Release year
* `genre`: Primary genre
* `director`: Directory name
* `rating`: IMDb rating (1.0-10.0)
* `runtime_minutes`: Movie duration in minutes
* `box_office_millions`: Box office earnings in millions (USD)
* `budget_millions`: Production budget in millions (USD)

## Sample Dataset
Create a file called `movies.csv` that contains at least 30 records. You may use the fifteen records below (IMDb's 15 most popular films of all time) if you like, or choose different movies. 

[IMDb](https://www.imdb.com) will be a good resource for you to find the required information. Try to make it as accurate as possible.

```csv
movie_id,title,year,genre,director,rating,runtime_minutes,box_office_millions,budget_millions
1,The Shawshank Redemption,1994,Drama,Frank Darabont,9.3,142,16.3,25
2,The Godfather,1972,Crime,Francis Ford Coppola,9.2,175,134.9,6
3,The Dark Knight,2008,Action,Christopher Nolan,9.0,152,1004.6,185
4,Pulp Fiction,1994,Crime,Quentin Tarantino,8.9,154,214.2,8
5,Forrest Gump,1994,Drama,Robert Zemeckis,8.8,142,677.4,55
6,Inception,2010,Action,Christopher Nolan,8.8,148,836.8,160
7,The Matrix,1999,Action,Lana Wachowski,8.7,136,463.5,63
8,Goodfellas,1990,Crime,Martin Scorsese,8.7,146,46.8,25
9,Schindler's List,1993,Drama,Steven Spielberg,8.9,195,321.3,22
10,The Lord of the Rings: The Fellowship of the Ring,2001,Fantasy,Peter Jackson,8.8,178,871.5,93
11,Avatar,2009,Action,James Cameron,7.8,162,2847.2,237
12,Titanic,1997,Romance,James Cameron,7.8,194,2187.5,200
13,Jurassic Park,1993,Adventure,Steven Spielberg,8.1,127,1029.2,63
14,Star Wars: A New Hope,1977,Adventure,George Lucas,8.6,121,775.4,11
15,E.T. the Extra-Terrestrial,1982,Family,Steven Spielberg,7.8,115,792.9,10.5
```

## Assignment Instructions

See the *Tips* section below for some helpful hints.

### 1. Data Loading & Exploration (20 points)
In a `python` application, write code that performs the following functionality.

1. Load the CSV (`movies.csv`) into a `pandas` `DataFrame`
2. Display basic information about about the dataset (see the `info()` function)
3. Show the first and last 5 rows (see the `head()` and `tail()` functions)
4. Check for any missing values (see the `isna()` function )

### 2. Data Analysis (30 points)
Create functions that will analyze the data as follows.

1. Find the top 5 highest-rated movies
2. Calculate the average rating by genre
3. Find movies released in a specific decade (user input decade)
4. Identify the most profitable movies (highest box-office-to-budget ratio)
5. Find all movies by a specific director (user input director)

### 3. Dictionary Conversion and JSON Exports (25 points)

Implement functions that convert `DataFrame` selections into dictionaries and save as JSON files.

*NOTE THAT THERE ARE FUNCTIONS THAT CAN **CONVERT DICTIONARIES DIRECTLY TO JSON** -- RESEARCH THIS TO POTENTIALLY SAVE YOURSELF A LOT OF TIME.*

#### Example Dictionary Structures

The following structures are using the data from the top 15 movies of all time (shown earlier) but you may replace the values here with your movies. Again, **do this programatically**. It will be easier and save you a lot of time.

##### Top Movies Format:
```json
{
  "export_info": {
    "export_date": "2024-01-15",
    "criteria": "Top 5 rated movies",
    "total_movies": 5
  },
  "movies": [
    {
      "rank": 1,
      "title": "The Shawshank Redemption",
      "year": 1994,
      "rating": 9.3,
      "genre": "Drama",
      "director": "Frank Darabont"
    }
    // put the four other movies here
  ]
}
```

##### Genre Summary Format
```json
{
  "genre_analysis": {
    "Action": {
      "movie_count": 4,
      "average_rating": 8.575,
      "total_box_office": 4152.1,
      "movies": ["The Dark Knight", "Inception", "The Matrix", "Avatar"]
    }
  }
}
```
### 4. Interactive Menu (25 points)
Create a console menu that allows users to perform the following tasks. Note that these will use the data analytics functions from sections 1 and 2.

1. Display data summary (`info()`, `head()`, `tail()`, `isna()`)
2. Display average ratings by genre
3. Export five top-rated movies to JSON file (`top_rated.json`)
4. Export movies by genre to JSON file (`movies_by_genre.json`)
5. Export director filmography to JSON file (`director_filmography.json`)
6. Display top 3 most profitable movies
7. Display all movies released in a certain decade (user input)
8. Exit the program

This menu should run in a loop; the program should only terminate when the user chooses that menu option.


### Starter Code (Example)

Below is a template you may use to help you get started. Note that this is not the only way to do this, nor is it required that you use this starter code. **The only metric for success is meeting the requirements listed above.**

Remove comments and `pass` keywords after function implementation if you use this code.

```python
import pandas as pd
import json
from datetime import datetime

def load_data():
    """Load the CSV file and return DataFrame"""
    pass

def display_menu():
    """Display the interactive menu options"""
    pass

def export_top_movies(df, n=5):
    """Convert top N movies to dictionary and save as JSON"""
    pass

def export_by_genre(df):
    """Group movies by genre and export as JSON"""
    pass

def export_director_portfolio(df, director_name):
    """Export all movies by a specific director"""
    pass

def main():
    """Main program loop"""
    pass

if __name__ == "__main__":
    main()
```

### Submission Requirements
* Python script file(s) (`.py`)
* Data file of movies (`movies.csv`)
* At least one JSON output file per export

### Tips 
* Use the `.to_dict()` function provided by `pandas` with different orient parameters to easily create  the required dictionaries
* Use one of the many functions Python provides  to convert dictionaries to JSON after they're properly constructed
* Handle user input validation for menu choices (e.g., what happens if the user enters 10000 or "croissant" for their input)
* Use try-except blocks for file operations
* Test your JSON outputs as you go to ensure they're valid
* Consider using the `.groupby()` function provided by `pandas` for genre analysis
* Format floating-point numbers appropriately (e.g.,  2 decimal places, dollar sign for money, etc.) in your output