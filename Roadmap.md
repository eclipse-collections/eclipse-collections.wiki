Eclipse Collections 9.0
-----------------------
**Target: September 2017**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Jun 30th, 2017|9.0-M1|
|Jul 31th, 2017|9.0-M2|
|Sep 6th, 2017|9.0-RC (a.k.a feature complete). Release review gets kicked off|
|Sep 20th, 2017|9.0 release review concludes|
|Sep 21st, 2017|9.0 release gets uploaded to Maven Central|

Eclipse Collections 8.3
-----------------------
**Target: June 2017**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|May 17th, 2017|8.3-RC (a.k.a feature complete). Release review gets kicked off|
|Jun 7th, 2017|8.3 release review concludes|
|Jun 8th, 2017|8.3 release gets uploaded to Maven Central|

Eclipse Collections 8.2
-----------------------
**Target: April 2017**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Apr 02th, 2017|8.2-RC (a.k.a feature complete). Release review gets kicked off|
|Apr 19th, 2017|8.2 release review concludes|
|Apr 20th, 2017|8.2 release gets uploaded to Maven Central|

Eclipse Collections 8.1
-----------------------

**Target: March 2017**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Mar 1st, 2017|8.1-RC (a.k.a feature complete). Release review gets kicked off|
|Mar 15th, 2017|8.1 release review concludes|
|Mar 16th, 2017| 8.1 release gets uploaded to Maven Central|

Eclipse Collections 8.0
-----------------------

**Target: September 2016** => [Released](https://github.com/eclipse/eclipse-collections/releases/tag/8.0.0)

Leverage features of Java 8. Eclipse Collections already uses Java 8 in test modules, but the main library targets Java 5 bytecode. By dropping support for older versions of Java, Eclipse Collections can benefit from new features and better integrate with the standard libraries.

* Make Eclipse Collections [functional interfaces](https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html) extend [Java 8 functional interfaces](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html)
* Add new API methods that return `Optional`
* Add Java 8 feature compatible APIs such as `reduce`, `reduceInPlace`, `summarize{Int/Float/Long/Double}`
* Add Collectors2 utility class that contains Collector implementations that work well with Eclipse Collections types and algorithms.
* Use default methods to reduce lines of code and jar size

**Schedule Plan:**
* Early July: 8.0 Milestone 1 => [Released](https://github.com/eclipse/eclipse-collections/releases/tag/8.0.0-M1)
* Early Sep: 8.0 Release => [Released](https://github.com/eclipse/eclipse-collections/releases/tag/8.0.0)

Eclipse Collections 7.1
-----------------------

**Target: April 2016** => [Released](https://projects.eclipse.org/projects/technology.collections/reviews/7.1.0-release-review)

Make minor updates for OSS community engagement. 

* Migrate the GS Collections Kata to the Eclipse Collections Kata.
* Provide instruction on migration from GS Collections to Eclipse Collections.
* Update Eclipse project files.

Eclipse Collections 7.0
-----------------------

**Target: January 2016** => [Released](https://projects.eclipse.org/projects/technology.collections/reviews/7.0.0-release-review)

The initial release of Eclipse Collections. We're starting the version number at 7.0 since it's functionally equivalent to [GS Collections 7.0](https://github.com/goldmansachs/gs-collections/releases/tag/7.0.0) after migrating the project to the Eclipse Foundation.

* Replace Apache 2.0 license with EDL and EPL dual license.
* Convert package names, directory structures from "com.gs" to "org.eclipse".
* Remove the memory-tests module that rely on a third party library with a different license. 
* Update author information, README.md, and any other strings which refer to GS Collections.
* Update README.md contents to be in line with Eclipse Collections.
* Configure git settings.
