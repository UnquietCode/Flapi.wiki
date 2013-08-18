Flapi 0.4 includes several bugfixes, as well as some new features.

## No more *Impl classes!
The biggest change is moving from the generated implementation classes to a single JDK proxy. This means that only the interfaces need to be generated for your API. A single, shared runtime is provided, and can even be included with the generated source.

## Triggered Methods
It is now possible to specify that a method should be 'triggered' to appear by another method. Just use `after(...)` on the method you want to trigger, and tie it via the group number to another method in the block.

## Generics Support
Where parameters can be specified, generics are now supported. (Sorry, no wildcards or bounded types just yet.)

## Enum Selectors
A list of enum values can be turned into a single method which fans out to those values. No need to import the enum at all when using the generated builder!

## $ Wrapper
The top level interface in every block now has an alias, `$`. This class extends from the top level and is nested inside of it. Classes which need to know this class previously needed to change with every build. Now the naming can be consistent across generations of your descriptor.

## Builder Partitioning
The generated classes are now broken up into individual packages for each block.

## Switch from CodeModel to JCodeModel
The CodeModel library has been replaced with a custom fork called [JCodeModel](https://github.com/UnquietCode/JCodeModel). This version fixes some bugs and adds support for features required by Flapi's code generation components.

## flapi-runtime
A new runtime jar is available. It is suggested that you include it as a runtime dependency of your API, however the older style of generating the runtime classes alongside your builder is still supported.

## **Breaking Change** Switch from

## New Documentation
A brand new documentation page is available at [http://unquietcode.github.io/Flapi](http://unquietcode.github.io/Flapi). Check it out! 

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