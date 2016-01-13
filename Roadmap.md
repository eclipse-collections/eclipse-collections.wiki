## Eclipse Collections 8.0 (TBD)
Primary focus in this release is to leverage Java 8 functionalities in production code. This means we drop the support for Java 7 and before after this release.

* Make Eclipse Collections functional interfaces extend Java 8 functional interfaces.
* Override Streams for better performance.
* Add new API methods that return Optional.
* Create implementations of NavigableSet and NavigableMap.
* Use default methods and traits to reduce code and bytecode size

## Eclipse Collections 7.1 (target date: 2016/02/17)
Primary focus in this release is to make minor updates for OSS community engagement. 

* Migrate Eclipse Collections Kata.
* Implement a conversion tool to replace dependencies from GS Collections to Eclipse Collections in user's project code base.
* Make Eclipse Collections OSGi compliant.
* Update Eclipse project files.


## Eclipse Collections 7.0 (target date: 2016/01/20)
Initial contribution to Eclipse Collections, migrating from [GS Collections 7.0](https://github.com/goldmansachs/gs-collections/releases/tag/7.0.0). 

* Replace Apache 2.0 license with EDL and EPL dual license. 
* Convert package names, directory structures from "com.gs" to "org.eclipse".
* Replace strings that refer to GS Collections with Eclipse Collections.
* Remove the memory-tests module that rely on a third party library with a
different license. 
* Remove test strings referring to GS Collections.
* Update author information to be Eclipse Collections committers.
* Update README.md contents to be in line with Eclipse Collections.
* Configure git settings.
* Normalize all the line endings.
