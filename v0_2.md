Flapi 0.2 contains several bugfixes, as well as a complete rearchitecture of the code generation
classes. More javadocs have been added, a few new features, and a few API changes. All of the examples
have been updated. As well, tests have been improved with a suite of in-memory compilation tests, as
well as the inclusion of example code as full-fledged tests.

For clarity, the `once()` method when delaring methods and blocks has been replaced with `exactly(x)`.
`exactly(1)` is equivalent to using `between(1, 1)`.

The `@Generated` annotation is now added to classes when the JDK version is set to >= 6. You can set the target JDK version in Flapi by calling `Flapi.setJDKVersion(...)` and this setting will affect how the classes are generated.

The most important external change is that the 'support' classes and interfaces which comprise the 
runtime dependencies of Flapi have been reduced. The required classes are written out with the
generated ones and can be dropped into your application.

A new feature, implicit terminals, allows a block to automatically exit when there are no more methods
left to call. See [this example](House-Builder-Example) for more information.


Key points:
+ StateClass rearchitecture [FLAPI-83]
+ common interface for implementation classes [FLAPI-67]
+ intermediate values, descriptor value, etc. [FLAPI-50]
+ implicit terminals [FLAPI-37]
+ more javadocs [FLAPI-7]
+ Remove runtime dependencies on the tool. [FLAPI-47] [FLAPI-70]
+ Change 'once' to 'exactly'. [FLAPI-48]
+ [FLAPI-55] - Utilize the @Generated annotation
+ boolean configuration methods no longer require a parameter [FLAPI-59]
+ loaded into maven repo 
+ test improvements
	+ [FLAPI-25] - Create a test harness to test known cases of compilation failures.
	+ [FLAPI-56] - Incorporate existing examples into tests.


The full list of tasks and issues included in the release is available on the project's [JIRA](https://unquietcode.atlassian.net/secure/ReleaseNote.jspa?projectId=10160&version=10141).