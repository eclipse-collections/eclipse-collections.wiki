## Acquire source code
Clone Eclipse Collections repository from GitHub.

```
git clone https://github.com/eclipse/eclipse-collections.git
```

## Build
The Eclipse Collections build performs code-generation to create primitive collections (like IntArrayList and LongArrayList) from templates (like primitiveArrayList.stg). You'll need to run the full build once, or the IDE will complain that it can't find these Java files.

Run Maven build.

```
mvn clean install
```

Once you run maven build, you should rarely need to run the maven build. Running the Maven build is only necessary when you need to force a clean build or recreate the generated sources because you edited stg template files. Usually it's enough to just run unit tests with incremental compilation.

## Coding Style
Eclipse Collections Coding Style is very similar to [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html), but with curly braces on their own lines. 

Example:

```java
public class ClassName
{
    @Override
    public void methodName()
    {
        if(someCondition == true)
        {
            try
            {
                doSomething();
            }
            catch (SomeException e)
            {
                processException(e);
            }
        }
        else
        {
            doSomethingElse();
        }
    }
}
```

Instead of

```java
public class ClassName
{
    @Override
    public void methodName() {
        if(someCondition == true) {
            try {
                doSomething();
            } catch (SomeException e) {
                processException(e);
            }
        } else {
            doSomethingElse();
        }
    }
}
```

Before submitting your contribution, make sure to run static analysis build and it should pass.

```
mvn clean install checkstyle:check findbugs:check
```

## How to submit pull requests
### Contribution License Agreement
If this is the first time you contribute to a Eclipse Foundation project, make sure you follow the steps described in [Contributing to Eclipse Collections](CONTRIBUTING.md#contributor-license-agreement) to sign CLA.

### Clean up your commit
* Make sure your commit message is concise and readable. Use GitHub issue name and # when relevant.
* Stash your commits into a single commit unless there was a separate instruction from a project committer to submit multiple commits.

### Submit pull-request
Now that you're ready, submit your pull-request. Pull-request will invoke CLA check and also [travis CI build](https://travis-ci.org/eclipse/eclipse-collections). Please make sure the check passes. Once the check passes, wait for the committer's feedback. If your pull-request looks good, the committer will merge your contribution.

Thanks for your contribution to the Eclipse Collections project!!

