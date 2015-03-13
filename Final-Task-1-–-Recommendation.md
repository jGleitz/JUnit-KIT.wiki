## TODO-List
* Valid input files:
  * Use the same product with different amounts of zeroes as ID suffix (e.g. `CentOS5 ( id= 00105) contained-in operatingSystem` and `CentOS5 (id=105) predecessor-of centos6(id=106)`, maybe test in both ways)  
    [There will be no official testcase for the same issue on the `recommend` command](https://ilias.studium.kit.edu/ilias.php?ref_id=366572&cmdClass=ilobjforumgui&thr_pk=53302&pos_pk=196171&offset=0&cmd=viewThread&cmdNode=ed:5v&baseClass=ilRepositoryGUI#196171). However it is not clear if this applies to input file parsing as well.
  * Circles:
      * Test other circles that are valid because they consist of different edge types.
  * More than one connected component
  * Product with multiple parent categories
  * Test edges for <pre>A contains B
A contains B</pre>
* Invalid input files:
* Command line arguments:
  * [\[pull 46\]] (https://github.com/jGleitz/JUnit-KIT/pull/46) Zero or more than one arguments must result in error message and program exit with code `1`
  * [\[pull 46\]] (https://github.com/jGleitz/JUnit-KIT/pull/46) Passing nonreadable path (such as a nonexistent file or a folder) must result in error message and program exit with code `1`.