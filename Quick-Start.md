## Getting the Library

Download the `wmboost-data-x-standalone` JAR from the [releases section] (https://github.com/innodev-au/wmboost-data/releases/), where _x_ is the latest version number.

## Installing the Library in the Server

For this example, create a new Integration Server package named _Example1_ with Designer.

On the webMethods server, copy the downloaded JAR into the code/jars folder inside your IS package on the server. For instance, for package _Example1_ and assuming a base installation path of C:\SoftwareAG\IntegrationServer, then use:
* for webMethods 9.6 or higher: C:\SoftwareAG\IntegrationServer\instances\_default_\packages\Example1, where _default_ is the name of your Integration Server instance
* for previous versions: C:\SoftwareAG\IntegrationServer\packages\Example1

> Refer to the Integration Server Administration Guide for more information about using custom JARs.

## Implementing a Java Service with the Library

In this example, we'll implement a Java service that returns the maximum of two numbers. The result is returned in a string variable.

In Designer, locate the _Example1_ package and create a new folder named _example1_. Inside it, create a new Java service called _increment_.

Add the JAR you downloaded previously and copy it into the _lib_ folder of the _Example1_ project under the Java perspective. Refer to the Designer documentation for more information on this step.

Copy the following code:
```java
public static final void addNumToList(IData pipeline) throws ServiceException {
  Document pipeDoc = Documents.wrap(pipeline);

  int num1 = pipeDoc.entryOfInteger("num1").getNonNullVal();
  int num2 = pipeDoc.entryOfInteger("num2").getNonNullVal();

  int max = Math.max(num1, num2); 
  pipeDoc.entryOfString("max").putConverted(max);
}
```

and add the appropriate source code imports at the top of the Java file:
```java
import au.com.innodev.wmboost.data.preset.Documents;
```

Switch to the Input/Output tab and add _num1_ and _num2_ as two input strings and _max_ as an output string.

After saving the changes, you're ready to run the service to try it in action.