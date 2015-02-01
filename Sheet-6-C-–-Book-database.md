Please collaborate!<br>
[Open a new issue](https://github.com/jGleitz/JUnit-KIT/issues/new) if you have an idea for something that should be tested and tag it with the tag _proposal_.

## Incomplete
This page is incomplete! The test does way more than listed here. But I don't feel like updating it. If someone volunteers, feel free to do so! All other may just look into the Javadoc, nearly all tests are documented there.

## Asserted
The following things are asserted by the test in the moment:

### Error messages
in the following cases, the program terminates and prints an error message. If it calls `System.exit(x)`, `x>0`.

#### cli paramters
 - not enough cli parameters are passed
 - a malformed tolerance cli parameter is passed
 - an input file path cli parameter is passed that does not point to a file

#### input file
 - the input file contains a general syntax error (bad characters, spaces, wrong placed comma)
 - the input file contains a wrong attribute name
 - the input file contains a malformed attribute value
 - the input file contains an attribute dublicate

### Correct calls
In the following cases, the program terminates and does not print anything. If it calls `System.exit(x)`, `x=0`.
 - the program gets passed a correct tolerance between 0 and 1 a a path to well formed input file.

### `search`
**in progress** The program outputs correct, well formed results for valid search strings and a valid input file.