Flapi 0.3 includes several bugfixes, as well as some new features.

## Javadocs
Documentation is now available using the `withDocumentation`. Because of this, javadocs have been added to the
generated Flapi descriptor classes.

## Deprecation
Methods can now be marked as @Deprecated, which allows an API to be changed more incrementally.
Use the `markAsDeprecated(..)` method on descriptor methods to enable this.

## Method Grouping
Methods which are marked `atMost(..)` can now be grouped together within the same block.
This means that when one goes, so does the other. Use this in place of unnecessary anonymous blocks.
The new documentation methods, for example, make use of this.

## Demos and Examples
A screencast which attempts to explain the basic use of Flapi has been posted [here](http://vimeo.com/58855907/).

As well, a new example has been added, called PipedProcessorExample. This showcases building up computation
instead of an object, by piping processes together. Find it in the
[test directory](https://github.com/UnquietCode/Flapi/tree/master/src/test/java/unquietcode/tools/flapi/examples/pipes).


## Resolved Issues

### Bug
    + [FLAPI-28] - Add parsing of type parameters in MethodParser
    + [FLAPI-127] - Builder names are too verbose.

### Feature
    + [FLAPI-126] - Create a wrapper interface to buffer against changes between generations.
    + [FLAPI-128] - Support for triggered methods.
    + [FLAPI-129] - Replace generated implementation classes with a single dynamic proxy.
    + [FLAPI-144] - Maven build plugins
    + [FLAPI-145] - Support typed enum selectors.

### Improvement
    + [FLAPI-22] - Provide trace logging.
    + [FLAPI-23] - builder package partitioning
    + [FLAPI-130] - Switch to custom JCodeModel.
    + [FLAPI-140] - Remove ObjectWrapper in favor of JDK AtomicReference
    + [FLAPI-143] - Introduce a flapi-runtime module for the support classes.
    + [FLAPI-149] - Change BlockChain API

### Task
    + [FLAPI-42] - Enable parameterized types within Flapi methods.
    + [FLAPI-124] - Add java.util to class search path.
    + [FLAPI-139] - Create two-column documentation of Flapi features.

The full list of tasks and issues included in the release is available on the project's [JIRA](https://unquietcode.atlassian.net/secure/ReleaseNote.jspa?projectId=10160&version=10640).