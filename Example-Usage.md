# Basic Usage:

For example, if my class looks like this:
```scala
package com.my.package

class MyClass extends TestPlugin {
    def execute(project: MavenProject): Unit = TestPluginPlugin.mojo().getLog().info("Hello world from the testrunner!")
}
```

Then my plugin declaration would be:
```xml
<plugin>
	<groupId>com.reedoei</groupId>
	<artifactId>testrunner-maven-plugin</artifactId>
	<version>1.0-SNAPSHOT</version>
	<configuration>
		<className>com.my.package.MyClass</className>
	</configuration>
</plugin>
```

Then I can run:
```
mvn testrunner:testplugin
```

And I will see (in addition to all the standard Maven output):
```
[INFO] Hello world from the testrunner!
```

# Running tests

We may modify the above example to run all tests and then print a report to the screen like so:

```scala
package com.my.package

class MyClass extends TestPlugin {
    override def execute(project: MavenProject): Unit =
        RunnerFactory.from(project)
        .map(runner => runner.run(TestLocator.tests(project)).map(printResults))

    private def printResults(runResult: TestRunResult): Unit =
        runResult.results()
            .forEach((testName, result) => println(testName + ": "+  result))
}
```