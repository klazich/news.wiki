# API

## [news.py](news.py)
The CLI entry point. Uses [click](http://click.pocoo.org/6/) to handle the command line interface.

### `cli(views, number, list-only)`
Handles command line arguments and printing output to `sys.stdout`. Uses the [Interface](interface.py) class to
handle query execution and response.
- **`number`, *str*** - the question number (1, 2 or 3) from `sys.argv`, parsed by [click](http://click.pocoo.org/6/).
- **`views,` *bool*** - an options flag that will print the contents of [views.sql](views.sql) then exit fuction.
- **`list-only`, *bool*** - and options flag to have the function return before initiallizing the DB interface.

## [utils_news.py](utils_news.py)
Utility functions for **news.py**.

### `QUESTIONS`, *dict*
The three project questions.

### `QUERY_1`, *str* `QUERY_2`, *str* `QUERY_3`, *str* `QUERYS`, *dict*
The three queries as strings that are executed to answer the questions.

### `format_query(string)`, *str*
Adds PSQL syntax highlighting to quieries using [pygments](http://pygments.org/).
- **`string`, *str*** - a PSQL query as a string.

### `format_response(response_obj)`, *str*
Formats the response from [psycopg2](https://pypi.python.org/pypi/psycopg2) after a query is
executed. Uses [tabulate](https://pypi.python.org/pypi/tabulate) to format the returned list
into a more easily readable table.
- **`response_obj` *dict*** - The dictionary returned from the [Interface](interface.py) class.

  Key        | Type   | Value
  -----------|--------|:---------------------------------------------------------------
  `'status'` | *str*  | The status as returned by `curs.statusmessage`.
  `'text'`   | *list* | The list returned by `curs.fetchall()` after a query execution.
  `'query'`  | *str*  | The query returned by `curs.query`.
  `'headers'`| *list* | The table headers parsed from `curs.description`.

## [interface.py](interface.py)
The **Interface** class that handles the DB connection and query execution through 
[psycopg2](https://pypi.python.org/pypi/psycopg2).

### `DBNAME`, *str*
The name of the the PSQL database.

### `DB_VIEWS`, *str*
The normalized path to the [views.sql](views.sql) file.

### `Interface`, *interface*
Handles the DB connections through [psycopg2](https://pypi.python.org/pypi/psycopg2).
- #### `interface._init_db_views()`
  Creates a cursor and executes the [views.sql](views.sql) file, creating the PSQL views needed
  for the question queries to work properly. It is called once, when a new instance is created.
- #### `interface.execute_query(query)`, *dict*
  Creates a cursor and executes a query passed with `query`. Returns a dictionary.
- #### `interface.close()`
  Closes the connection to the DB.
