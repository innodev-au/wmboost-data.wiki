Entries have methods to set the value.

When you put an entry value:
* if the entry didn't exist, a new entry is created and the value assigned
* if the entry already exists, the previous value is replaced

There are two methods:
* ``put``: puts the provided value as is
* ``putConverted``: converts the provided value and puts the converted value

### put
Similarly, to get an entry, you first invoke an entry method and then invoke a put* method.

The following example sets an Integer value of 900 to the _releaseYear_ entry:
```java
document.entry("releaseYear").put(2016);
```

If you prefer compile safety to ensure the type you provide is indeed the one you intended, you may use one of the `*Entry` methods with the specific type to store. The following example uses `intEntry` to ensure an Integer value is provided:
```java
Integer releaseYear = 2016;
// possibly more code in between
document.intEntry("releaseYear").put(releaseYear);
```
This will prevent accidentally using another type, such as Float when _releaseYear_ was assigned.

### putConverted

The _putConverted_ method is used to automatically convert a value to the desired type, especially as String, which is very common in webMethods documents. 

The following example stores _releaseYear_ as a String. Note that the conversion from Integer to String is performed automatically.
```java
Integer releaseYear = 2016;
// possibly more code in between
document.stringEntry("releaseYear").putConverted(releaseYear);
```

The only caveat with `putConverted` is that it's not compile-safe. If you passed a value that couldn't be converted, an exception would be thrown at run time.