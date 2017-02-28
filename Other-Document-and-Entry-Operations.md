### Removing an Entry

Invoke the ``remove`` method to remove an entry:
```java
document.entry("releaseYear").remove();
```

The typed entry references also allow you to remove an entry. However, note that the type and its conversion is not taken into account. For instance, invoking ``document.intEntry("releaseYear").remove()`` removes the entry even if the value was actually an enum.

Note that the `remove()` method is strict.: if there's no entry with the key, an exception is thrown. If you'd rather use a more lenient approach, then do this:
```java
document.entry("keyThatMayOrNotExist").remove(RemoveOption.LENIENT);
```

### Remove All Entries
To remove all entries in a document, invoke:
```java
document.clear();
```
### Checking whether an Entry Exists

If all you want is to check whether an entry with a key, such as _description_ exists, then use this:
```java
document.containsKey("description")
```

If after checking for existence you'll retrieve the value, it's better to use a combination of ``isAssigned()`` and ``getVal()`` as shown in the example in [Editing Documents and Entries](Editing Documents and Entries).

### Getting all Entry Keys

The following example gets the keys of all entries and collects the upper-cased version in a set. (This example shows code in Java 6. Simplifications may be achieved with higher versions.)
```java
Set<String> upperCased = new HashSet<String>();
for(String key: document.getKeys()) {
   upperCased.add(key.toUpperCase());
}
```

### Getting All Entries

Sometimes is necessary to get all entries for the implementation of a sophisticated Java service, such as one that copies entries that start with an underscore from one document to another.

In Java 7, you'd do something like this:
```java
Document pipeDoc = Documents.wrap(pipeline);
Document newDoc= Documents.wrap(pipeline);

try (EntryIterableResource entries = pipeDoc.getAllEntries()) {
    for (KeyValue entry : entries) {
        String key = entry.getKey();
        if (key.startsWith("_")) {
            newDoc.entry(key).put(entry.getValue());
        }
    }
}
pipeDoc.docEntry("newDoc").put(newDoc);
```

Note that (unfortunately) we needed to not only iterate on the entries but also surround it with a try-with resources block. This is necessary because IDataCursor instances are used internally.

### Getting unit entries
```java
try (EntryIterableResource entries = document.getAllEntries()) {
    for (KeyValue entry : entries) {
        String key = entry.getKey();
        if (key.startsWith("_")) {
            anotherDocument.entry().put(entry.getValue());
        }
    }
}
```
