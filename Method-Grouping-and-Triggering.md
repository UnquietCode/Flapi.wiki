## Method Groups
For methods in your API which are not required (those declared with `any()` and `atMost(..)`) it is possible to assign to them a group number. Grouping methods allows for more complicated (A|B) scenarios, where the user might pick one method over another. The first time a method with a group is called, all other methods in the group are removed from play.

In the following example, assume we are writing a file uploader service. The developer could select either to upload from a file or from a stream, but not both. (For the moment, assume that we can't just wrap a file in a FileInputStream). After they make their selection, we want the other option to go away. To accomplish this, we can use method grouping.

```java
int FILE_OR_STREAM = 1;

Descriptor descriptor = Flapi.builder()
    .setPackage("unquietcode.tools.flapi.examples")
    .setDescriptorName("FileUploader")

    .addMethod("fromFile(File file)").atMost(1, FILE_OR_STREAM)
    .addMethod("fromStream(InputStream stream)").atMost(1, FILE_OR_STREAM)
    .addMethod("fromStream(InputStream stream, long length)").atMost(1, FILE_OR_STREAM)
    .addMethod("upload()").last()
.build();

descriptor.writeToStream(System.out);
```

In the resulting builder, after `fromFile(..)` is called the `fromStream(..)` method will disappear, and vice versa.


## Method Triggering
Building off of the group numbers, it is also possible to have a method appear _after_ a method in a group has been called. The method will be hidden initially, and will only enter play after its group has been hit for the first time.  This functionality is available to all methods in a block via the `after(int group)` method.

We can enhance the previous example to use method triggering. Let's say that if the developer selects an InputStream as their upload choice then we want to enable some settings, such as the length of the stream and a file name to use. In the previous example we provided the stream length via an overloaded method, but with more optional parameters this becomes cumbersome. In the case of the file name, it is optional for file uploads (since we have the name) but required for the stream. How can we capture all of these rules in our builder?

```java
Descriptor descriptor = Flapi.builder()
    .setPackage("unquietcode.tools.flapi.examples")
    .setDescriptorName("Something")


.build();
```