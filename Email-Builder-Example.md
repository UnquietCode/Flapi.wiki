The email builder showcases a few important concepts, including dynamic methods and minimum invocations. In the example, the user can build an email message by specifying the subject, body, recipient(s), etc. At least one sender and one recipient must be specified, though any number can be added.

The descriptor looks like this:
```java
	DescriptorGenerator.create(new DescriptorHelperImpl())
		.setPackage("unquietcode.tools.flapi.examples.email.builder")
		.setStartingMethodName("compose")
		.setDescriptorName("Email")
		.setReturnType(EmailMessage.class)

		.addMethod("setSubject(String subject)").once()
		.addMethod("addRecipient(String emailAddress)").atLeast(1)
		.addMethod("setSender(String emailAddress)").atLeast(1)
		.addMethod("addCC(String emailAddress)").any()
		.addMethod("addBCC(String emailAddress)").any()
		.addMethod("setBody(String text)").once()
		.addMethod("addAttachment(java.io.File file)").any()
		.addMethod("send()").last()
	.build()
```

The methods can be mapped to this table listing their allowed invocations in the builder:
