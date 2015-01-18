# Task 5
The tests are written (thanks to Roman!) an roughly confirmed. People rethinking it would be appreciated. Contact us if you did so!

Run `CitiesInteractiveConsoleTest` for mandatory tests of Task B.<br>
Run `OptionalCitiesInteractiveConsoleTest` for mandatory and optional tests of Task B.<br>
Run `BooksInteractiveConsoleTest` for mandatory tests of Task C.<br>
Run `OptionalBooksInteractiveConsoleTest` for mandatory and optional tests of Task C.<br>

## Test status

The tests assert that:
### Task B

#### Mandatory tests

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
 * the order of `info` is correct for the given command line argument
 * providing no command line argument behaves exactly like providing `traverse=in-order`

##### Error messages
 * the program outputs an error message for any faulty command line parameter

#### Optional tests

##### Error messages
 * an error message is printed if bad parameters are provided for `insert` and `search`
 * the program continues to take commands and behaves correctly after an error message is printed

### Task C
#### Mandatory tests
**TODO**
#### Optional tests
**TODO**