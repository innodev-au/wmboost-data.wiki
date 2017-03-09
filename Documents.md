### Concepts

A document is a concept in webMethods that allows retrieving and manipulating data associated to an entity or group.

A document consists of entries. An **entry** is a key/value pair. For instance, a document representing a product may have the following entries (as shown in the webMethods UI):

![Document Example](resources/img/product_document.png)

In the first entry, the **key** is _manufacturer_ and the **value** is _ACME_.

In this example, all entry values are stored as strings. Object types are also possible, which include specific types such as boolean and Integer. 

> In a programming language, one would typical prefer using more specific types, such as a boolean for the _active_ entry. However, in certain integration flows, it's not uncommon for certain entry values to be stored as strings. In your flow service implementation, wmboost-data makes it easy to use the most appropriate Java type by handling the conversion to that type.

### Document Interface
In wmboost-data, the main interface is ``Document``, which represents an Integration Server document.

Data in `Document` instances are internally backed by `com.wm.data.IData` instances because that's what Integration Server expects. Having said that, for typical implementations, you'll hardly need to access `IData` or `IDataUtil` methods.

In order to get a `Document` instance you may wrap an existing `IData` instance. You would typically do that when implementing a custom Integration Server Java service, such as the following:
```java
import au.com.innodev.wmboost.data.preset.Documents;
// ...
public static final void myService(IData pipeline) throws ServiceException {
    Document pipeDoc = Documents.wrap(pipeline);
    // do something with the document
}
```

You may also create a new document with code like this:
```java
Document doc1 = Documents.create();
// do something with the document
```

`Document` contains methods to:
* retrieve the value for an entry
* set the value for an entry
* determine whether an entry with a given key exists
* get all keys and get all entries
* remove an entry and clear all entries
