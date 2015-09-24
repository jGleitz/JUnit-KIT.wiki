# Configuring Eclipse to use the tests
### 0. Get the tests
Download the tests and save them to a folder on your disk. You can get them either using ``git``, from the ownCloud (contact Joshua Gleitze) or simply [download them as a ZIP](https://github.com/jGleitz/JUnit-KIT/archive/master.zip).

Make sure you have a JDK (and not just a JRE) installed!
## 1. Add the tests to your project
First, you'll have to add the tests and the JUnit library to your project:
 1. Right click on your project and hit _Properties_<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/01.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/01.png)
 2. In section _Java Build Path_, first tab _Source_, hit _Link Source..._<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/02.png" alt="Link a source" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/02.png)
 1. Hit _Browse..._ and select the _src_ subfolder of this repository.<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/03.png" alt="Hit Browse" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/03.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/04.png" alt="select the src folder" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/04.png)
 1. Give the folder another name, e.g. _JUnit-KIT_<br>
 1. Select _Update exclusion filters in other source folders to solve nesting_<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/05.png" alt="select 'Update exclusion filters in other source folders to solve nesting'" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/05.png)
 1. Close the window by hitting _Finish_<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/06.png" alt="hit Finish" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/06.png)
 1. Still in _Java Build Path_, select the tab _Libraries_
 1. Hit _Add Library..._ and select _JUnit_ <br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/07.png" alt="Add a library" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/07.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/08.png" alt="select JUnit" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/08.png)
 1. Hit _Next >_ and _Finish_ to close the window<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/09.png" alt="Hit Next" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/09.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/10.png" alt="Hit Finish" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/10.png)
 1. Hit _OK_ to close the _Properties_ window<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/11.png" alt="Hit OK" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/11.png)

## 2. Create a run configuration
 1. Select the test you want to run and right click on it. Select _Properties..._<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/01.png" alt="Test Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/01.png)
 1. In section _Run/Debug Settings_, hit _New..._<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/02.png" alt="new run configuration" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/02.png)
 1. Select _JUnit_ hit _OK_<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/03.png" alt="select JUnit" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/03.png)
 1. Got to tab _Arguments_ and enter the full qualified class name of your class via the _-D_ argument, like this: ``-DclassName=your.package.path.YourClassName``<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/04.png" alt="enter the full qualified class name" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/04.png)
 1. Hit _OK_ in both windows to close them<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/05.png" alt="hit OK" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/05.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/06.png" alt="hit OK" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/2/06.png)

## 3. Launch the run configuration
 1. Open the drop down menu of the Play Button and hit _Run Configurations..._<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/01.png" alt="run configuration menu" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/01.png)
 1. Select the run configuration you just created<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/02.png" alt="select your run configuration" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/02.png)
 1. Hit _Run_<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/03.png" alt="hit Run" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/03.png)
 1. **Happy testing!**<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/04.png" alt="Happy Testing!" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/04.png)
 1. The next time you want to run the test, you can just select it from the drop down menu of the Play button
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/05.png" alt="the run configuration is now in your favorites" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/3/05.png)

## 4. More options
Each test method has a timeout, that aborts the method if your program gets stuck. It's set to 5 seconds per default. You can change this setting through the VM arguments, too, using `-Dtimeout=X`, where `X` is the number of milliseconds you want to set the timeout to. Set `X` to `0` to disable the timeout completely.

If you want to look deeper into how your program behaves, see [[HTML output|Generating-HTML-output]]