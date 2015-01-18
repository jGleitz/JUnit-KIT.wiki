# Task 5
The tests are written (thanks to Roman!) an roughly confirmed. People rethinking it would be appreciated. Contact us if you did so!<br>
_This page is incomplete. Help completing it!_

Run `CitiesInteractiveConsoleTest` for mandatory tests of Task B.<br>
Run `OptionalCitiesInteractiveConsoleTest` for madatory and optional tests of Task B.<br>
Run `BooksInteractiveConsoleTest` for mandatory tests of Task C.<br>
Run `OptionalBooksInteractiveConsoleTest` for madatory and optional tests of Task C.<br>

## Test status

The tests assert that:
### Task B

#### Mandatory tests

##### Traversing
 * the order of `info`'s is correct for the given command line argument
 * Providing no command line argument behaves exactly like providing `traverse=in-order`

##### Basic commands
* ``quit`` works as expcected without any output
* the program can be called without a command line parameter

##### insert
 * ``insert`` inserts without an error message or exception
 * ``insert`` overrides elements for existing keys
 * `insert` works for citiy names with spaces and special characters

##### search
 * ``search`` outputs existent elements in the right format
 * ``search`` outputs nonexistent elements in the right format (as well on an empty tree)
 * ``search`` outputs elements consistently to ``insert``
 * `search` works for city names with spaces and special characters.

##### info
 * `info` behaves correcty on an emtpy tree
 * `info` has the correct output format

##### Error messages
* the program outputs an error message for any faulty command line parameter

#### Optional tests
### Task C
#### Mandatory tests
#### Optional tests