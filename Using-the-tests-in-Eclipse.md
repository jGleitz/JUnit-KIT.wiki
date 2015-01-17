# Configuring Eclipse to use the tests
### 0. Get the tests
Download the tests and save them to a folder on your disk. You can get them either using ``git``, from the ownCloud (contact Joshua Gleitze) or simply [download them as a ZIP](https://github.com/jGleitz/JUnit-KIT/archive/master.zip).
## 1. Add the tests to your project
First, you'll have to add the tests and the JUnit library to your project:
 1. Right click on your project and hit _Properties_
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/01.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/01.png)
 2. In section _Java Build Path_, first tab _Source_, hit _Link Source..._
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/02.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/02.png)
 1. Hit _Browse..._ and select the _src_ subfolder of this repository.
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/03.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/03.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/04.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/04.png)
 1. Give the folder another name, e.g. _JUnit-KIT_
 1. Select _Update exclusion filters in other source folders to solve nesting_
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/05.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/05.png)
 1. Close the window by hitting _Finish_<br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/06.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/06.png)
 1. Still in _Java Build Path_, select the tab _Libraries_
 1. Hit _Add Library..._ and select _JUnit_ <br>
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/07.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/07.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/08.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/08.png)
 1. Hit _Next >_ and _Finish_ to close the window
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/09.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/09.png)
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/10.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/10.png)
 1. Hit _OK_ to close the _Properties_ window
[<img src="http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/11.png" alt="Project Properties" width="600" />](http://files.joshuagleitze.de/JUnit-Kit-images/how-to-use/1/11.png)