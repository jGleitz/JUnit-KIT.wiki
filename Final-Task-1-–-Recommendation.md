## TODO-List
* Valid input files:
  * lines with duplicate semantic meaning
  * [The current `RecommendationSubtest#TASK_SHEET_INPUT_FILE`](https://github.com/jGleitz/JUnit-KIT/blob/983ea29dbd019f7db3cdebc46c5a120046300f36/src/final1/subtests/RecommendationSubtest.java#L17) does not contain any "backwards" relations, e.g. `operatingSystem contains CentOS5 ( id= 105)` (we should test both ways: have one relation first and the "backwards" relation after, and other way round)
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) Spacing: Try minimum amount of spaces (e.g. `CentOS5(id=105) contained-in operatingSystem`) and use more than one space where allowed, including padding the whole string (e.g. <code>&nbsp;&nbsp;&nbsp;CentOS5&nbsp;&nbsp;(&nbsp;&nbsp;&nbsp;id&nbsp;&nbsp;=&nbsp;&nbsp;105&nbsp;&nbsp;)&nbsp;&nbsp;&nbsp;&nbsp;contained-in&nbsp;&nbsp;operatingSystem&nbsp;&nbsp;&nbsp;</code>)
  * Use the same product with different amounts of zeroes as ID suffix (e.g. `CentOS5 ( id= 00105) contained-in operatingSystem` and `CentOS5 (id=105) predecessor-of centos6(id=106)`, maybe test in both ways)  
    [There will be no official testcase for the same issue on the `recommend` command](https://ilias.studium.kit.edu/ilias.php?ref_id=366572&cmdClass=ilobjforumgui&thr_pk=53302&pos_pk=196171&offset=0&cmd=viewThread&cmdNode=ed:5v&baseClass=ilRepositoryGUI#196171). However it is not clear if this applies to input file parsing as well.
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) Because it has been asked on ILIAS several times: Use `contains` as product/category name
  * Circles:
    * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) I'm not exactly sure, but I think the following is valid and not to be interpreted as a circle:
      <pre>A(id=1) successor-of B(id=2)
B(id=2) predecessor-of C(id=3)
C(id=3) predecessor-of A(id=1)</pre>
      Should be a good fit for a test case, since originally I interpreted such a graph as a circle, however now that I read the ILIAS comments more closely, this could be valid. [Your thoughts?](https://github.com/jGleitz/JUnit-KIT/issues/35)
      * Test other circles that are valid because they consist of different edge types.
  * Single-line input file
* Invalid input files:
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) Empty lines lead to errors (make sure to include a test with empty lines at the end too, because `FileInputHelper` apparently fails in such a case).  
    [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) A completely emtpy file (without any line break) is a syntactic error (PDF says: "Die Datenbestand-Datei besteht aus einer oder mehreren Zeilen.").
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) The keywords are case-sensitive, so `Id=` and `Contains` etc. must lead to errors
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) Spacing in between keywords, e.g. `i d=`
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) Try leaving out e.g. _subject_ or _object_
  * [pull 37](https://github.com/jGleitz/JUnit-KIT/pull/37) Use invalid symbols in product/category names, e.g. umlauts, dashes and spaces
* Command line arguments:
  * Zero or more than one arguments must result in error message and program exit with code `1`
  * Passing nonreadable path (such as a nonexistent file or a folder) must result in error message and program exit with code `1`