Eclipse Collections 12.0
-----------------------
**Target: TBD**

Note: This release will baseline on Java 11 for development. 

Eclipse Collections 11.1
-----------------------
**Target: July 2022**

Eclipse Collections 11.0
-----------------------
**Target: October 2021**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Nov 2nd, 2020|11.0.0.M1|
|Mar 18th, 2021|11.0.0.M2|
|Jul 1st, 2021|11.0.0.M3|

Eclipse Collections 10.4
-----------------------
**Target: August 2020**

Eclipse Collections 10.3
-----------------------
**Target: August 2020**

Eclipse Collections 10.2
-----------------------
**Target: February 2020**

Eclipse Collections 10.1
-----------------------
**Target: December 2019**

Eclipse Collections 10.0
-----------------------
**Target: January 2019**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|August 15th, 2018|10.0.0.M1|

Eclipse Collections 9.2
-----------------------
**Target: May 2018**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Feb 10th, 2018|9.2.0.M1|
|May 16th, 2018|9.2 release review concludes|
|May 20th, 2018|9.2 release gets uploaded to Maven Central|

Eclipse Collections 9.1
-----------------------
**Target: January 2018**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Dec 6th, 2017|9.1.0.M1|
|Dec 11th, 2017|9.1.0.M2|
|Dec 20th, 2017|9.1 release review concludes|
|Jan 2nd, 2018|9.1 release gets uploaded to Maven Central|

Eclipse Collections 9.0
-----------------------
**Target: September 2017**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Jul 31th, 2017|9.0-M1|
|Sep 6th, 2017|9.0-RC (a.k.a feature complete). Release review gets kicked off|
|Sep 20th, 2017|9.0 release review concludes|
|Sep 21st, 2017|9.0 release gets uploaded to Maven Central|

Eclipse Collections 8.2
-----------------------
**Target: June 2017**

Schedule Plan

|Date|Milestone|
|:---|:------- |
|Jun 01th, 2017|8.2-RC (a.k.a feature complete). Release review gets kicked off|
|Jun 21st, 2017|8.2 release review concludes|
|Jun 28th, 2017|8.2 release gets uploaded to Maven Central|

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
