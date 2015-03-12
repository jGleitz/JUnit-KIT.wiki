## TODO-List
* Valid input files:
  * [\[pull 41\]](https://github.com/jGleitz/JUnit-KIT/pull/41) lines with duplicate semantic meaning
  * [\[pull 41\]](https://github.com/jGleitz/JUnit-KIT/pull/41) [The current `RecommendationSubtest#TASK_SHEET_INPUT_FILE`](https://github.com/jGleitz/JUnit-KIT/blob/983ea29dbd019f7db3cdebc46c5a120046300f36/src/final1/subtests/RecommendationSubtest.java#L17) does not contain any "backwards" relations, e.g. `operatingSystem contains CentOS5 ( id= 105)` (we should test both ways: have one relation first and the "backwards" relation after, and other way round)
  * Use the same product with different amounts of zeroes as ID suffix (e.g. `CentOS5 ( id= 00105) contained-in operatingSystem` and `CentOS5 (id=105) predecessor-of centos6(id=106)`, maybe test in both ways)  
    [There will be no official testcase for the same issue on the `recommend` command](https://ilias.studium.kit.edu/ilias.php?ref_id=366572&cmdClass=ilobjforumgui&thr_pk=53302&pos_pk=196171&offset=0&cmd=viewThread&cmdNode=ed:5v&baseClass=ilRepositoryGUI#196171). However it is not clear if this applies to input file parsing as well.
  * Circles:
      * Test other circles that are valid because they consist of different edge types.
  * [\[pull 41\]](https://github.com/jGleitz/JUnit-KIT/pull/41) Single-line input file
* Invalid input files:
* Command line arguments:
  * [\[pull 46\]] (https://github.com/jGleitz/JUnit-KIT/pull/46) Zero or more than one arguments must result in error message and program exit with code `1`
  * [\[pull 46\]] (https://github.com/jGleitz/JUnit-KIT/pull/46) Passing nonreadable path (such as a nonexistent file or a folder) must result in error message and program exit with code `1`.