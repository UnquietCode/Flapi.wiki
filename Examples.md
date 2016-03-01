Several example descriptors with their use are included with the project. You can find them in the src/test directory under the unquietcode.tools.flapi.examples package.

Current examples, with some additional information:
* [Pizza Builder](Pizza-Builder-Example) - showcases automatically disappearing methods
* [Email Builder](Email-Builder-Example) - showcases minimum invocation tracking
* [Calculator](Calculator-Example) - a simple builder, making use of the newer Annotations
* [XHTML Builder](XHTML-Builder-Example) - showcases nested blocks
* [House Builder](House-Builder-Example) - showcases multiple return values and implicit terminals
* [Piped Process](https://github.com/UnquietCode/Flapi/tree/master/src/test/java/unquietcode/tools/flapi/examples/pipes) - a builder which builds up computation rather than an object

Did you know that Flapi's `DescriptorBuilder` is itself created with Flapi? See [this page](https://github.com/UnquietCode/Flapi/blob/master/flapi-descriptor/src/test/java/unquietcode/tools/flapi/builder/MainDescriptor.java) for the descriptor code.