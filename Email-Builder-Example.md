The email builder showcases a few important concepts, including dynamic methods and minimum invocations. In the example, the user can build an email message by specifying the subject, body, recipient(s), etc. At least one sender and one recipient must be specified, though any number can be added. There is one `last()` method which is `send()`, and this allows us to exit the descriptor to send the email message.

The descriptor looks like this:
```java
	DescriptorGenerator.create(new DescriptorHelperImpl())
		.setPackage("unquietcode.tools.flapi.examples.email.builder")
		.setStartingMethodName("compose")
		.setDescriptorName("Email")
		.setReturnType(EmailMessage.class)

		.addMethod("setSubject(String subject)").once()
		.addMethod("addRecipient(String emailAddress)").atLeast(1)
		.addMethod("setSender(String emailAddress)").between(1,1)
		.addMethod("addCC(String emailAddress)").any()
		.addMethod("addBCC(String emailAddress)").any()
		.addMethod("setBody(String text)").once()
		.addMethod("addAttachment(java.io.File file)").any()
		.addMethod("send()").last()
	.build()
```

The methods can be mapped to the following table listing their allowed invocations in the builder:
<table>
<tr>
 <td><b>Method Name</b></td>
 <td><b>Invocations</b></td>
</tr>
<tr>
 <td>setSubject(...)</td>
 <td>[0,1]</td>
</tr>
<tr>
 <td>addRecipient(...)</td>
 <td>[1,&#8734;)</td>
</tr>
<tr>
 <td>setSender(...)</td>
 <td>[1,1]</td>
</tr>
<tr>
 <td>addCC(...)</td>
 <td>[0,&#8734;)</td>
</tr>
<tr>
 <td>addBCC(...)</td>
 <td>[0,&#8734;)</td>
</tr>
<tr>
 <td>setBody(...)</td>
 <td>[0,1]</td>
</tr>
<tr>
 <td>addAttachment(...)</td>
 <td>[0,&#8734;)</td>
</tr>
</table>
(where &#8734; is, for our purposes, MAX_INT)

After generating the builder classes and implementing the helpers, we can use it like this:
```java
EmailMessage message = EmailGenerator.compose(new EmailHelperImpl())
	.setSender("iamthewalrus@hotmail.com")
	.addRecipient("unclebob@unquietcode.com")
	.setSubject("Has you seen my bucket?")
	.setBody("Dear sir,\nI was wondering, have you seen my bucket? It is small, metallic, somewhat used, " +
		 "and slightly smells of fish. Please let me know if you have or do ever see it.\n\nThanks!")
.send();
```

Note that if we failed to call either `setSender(...)` or `addRecipient(...)` then when the `send()` method was called we would have triggered a `MinimumInvocationsException`. This is a result of using the `atLeast(1)` method qualifier. Further, after calling `setSender(...)` the method would no longer be present in the API. This behavior is immediately recognizable when using code completion.

The full example can be found [here](https://github.com/UnquietCode/Flapi/tree/master/src/test/java/unquietcode/tools/flapi/examples/email).