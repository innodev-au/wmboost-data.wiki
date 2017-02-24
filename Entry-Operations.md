# Retrieving Entry Values
Entries are associated to a type, such as String, Boolean or List<String>. An important feature is the automatic type conversion while retrieving an entry's value. This example retrieves the value of _active_ as a boolean:
```java
boolean isActive = document.entryOfBoolean("active").getNonNullVal();
```
There are two steps in retrieving a value:
* An ``entry*`` method retrieves a reference to an entry
* A ``get*`` method retrieves the entry's value. This is done through a conversion, if necessary

In the example, the entry could've been stored as a string or a Boolean object. If it's stored as a Boolean object, the value is returned as is. If it's stored as a string, the value is converted to Boolean when the get* method is invoked. Possible (case-insensitive) values include: "true", "false", "yes", "no", "on", "off", "0" and "1". To make the behaviour predictable, an invalid string value throws a conversion exception. This exception automatically indicates the entry's key, which makes troubleshooting easier.

### Entry Interfaces
The following _entry*_ methods are available:
* Scalar
  * ``entryOfString``: for a String
  * ``entryOfBoolean``: for a Boolean
  * ``entryOfInteger``: for an Integer. Convenience methods for other numerical types are provided.
  * some others convenience methods
  * ``entry``: for the conversion of other classes
* ``entryOfDocument``: an entry containing a nested document
* Collections, which are similar to the scalar version but end in plural - with an "s" at the end
  * ``entryOfStrings``: for a string collection
  * ``entryOfBooleans``: for a boolean collection
  * ``entryOfDocuments``:  for a _Document_ collection
  * some other convenience methods
  * ``entryOfCollection``: similar to _entry_. An overloaded version allows you to specify the class of collection members.

The ``entry`` and ``entryOfCollection`` methods allow specifying a class for which a convenience class is not provided. The following types are supported:
* Enums
* Other classes, such as BigInteger, AtomicLong and File
* For any other class, including domain classes such as Product or Customer, you may retrieve the value with the cast done automatically for you. However, no conversion is performed. If you need to support other types, you may change the  default conversion service. Refer to the advanced section, [Document Factories](Document Factories) for more details.

The following example retrieves the value of an enum:
```java
import java.math.RoundingMode;
// ...
RoundingMode mode = document.entry("roundingMode", RoundingMode.class).getNonNullVal();
```

Similarly to the boolean example, if the entry value is already an instance of RoundingMode, it's returned as is. If the entry is a String, the library attempts to convert the value. Values such "CEILING" and "FLOOR" would return the equivalent RoundingMode instance. A value such as "NOT_SURE" would throw a conversion exception. 

> **Note:** Internally, wm-boost-data leverages conversion functionality from the Spring library.

### Options for Value Retrieval

The entry interfaces contain multiple _get*_ methods:

* ``getVal``: use it when you expect the entry to exist
* ``getNonNullVal``: use it when you expect the value to exist and also for it to be non-null
* ``getValOrDefault``: use it to retrieve an optional value. If the entry doesn't exist, the provided default value is returned.
* ``getValOrNull``: use it when you don't know if the entry exists. A null value is returned when either the entry doesn't exist or the actual entry value is null. Because there's no differentiation between those two cases, this method is not used as often as other alternatives. Typically, it's better to use a combination of `isAssigned` and `getVal`.

| Method        | Entry Exists  | Entry Doesn't Exist | Entry Contains _null_ | 
| ------------- |:--------------|:------------------ |:----------------------|
| getVal        | entry value   | exception thrown   | _null_ returned        |
| getNonNullVal | entry value   | exception thrown   | exception thrown       |
| getValOrNull  | entry value   | `null` returned   | depends on _nullValHandling_ arg. |
| getValOrDefault  | entry value   | `null` returned   | depends on _nullValHandling_ arg. |

The _nullValHandling_ argument allows you to specify the behaviour when a null value is found. Options are: throwing an exception, returning null or returning the default value.

### Combining isAssigned and getVal

When you want to optionally retrieve values, you may use a combination of ``isAssigned()`` and ``getVal()``. For example, the following code is a snippet of a transformer that takes a string and returns a lower-case version. If the string is not provided, the pipeline is not modified. If the value is null, null is returned:
```java
DocEntry<String> originalEntry = pipelineDoc.entryOfString("original");
if (originalEntry.isAssigned()) {
    String originalString = originalEntry.getVal();
    String lowerString = (originalString != null) ? originalString.toLowerCase() : null;
    pipelineDoc.entryOfString("lower").put(lowerString);
}
```

> You could achieve the same result with a call to `pipelineDoc.containsKey("original")` instead of `originalEntry.isAssigned()`. However, the advantge of the approach in the example is that it's more refactor-safe. If you decided to rename the input variable _original_ to something like _originalValue_, you'd only need to change it once, even though it's referenced in two places.

# Putting Entry Values

When you put an entry value:
* if the entry didn't exist, a new entry is created and the value assigned
* if the entry already exists, the previous value is replaced

There are two methods:
* ``put``: puts the provided value as is
* ``putConverted``: converts the provided value and puts the converted value

### put
Similarly, to get an entry, you first invoke an _entry*_ method and then invoke a put* method.

The following example sets an Integer value of 900 to the _releaseYear_ entry:
```java
document.entry("releaseYear").put(2016);
```

If you prefer compile safety to ensure the type you provide is indeed the one you intended, you may use _entryOf_ with the specific type to store:
```java
Integer releaseYear= 2016;
// possibly more code in between
document.entryOfInteger("releaseYear").put(releaseYear);
```
This will prevent accidentally using another type, such as Float when _releaseYear_ was assigned.

### putConverted

The _putConverted_ method is used to automatically convert a value to the desired type, especially as String, which is very common in webMethods documents. 

The following example stores _releaseYear_ as a String. Note that the conversion from Integer to String is performed automatically.
```java
Integer releaseYear= 2016;
// possibly more code in between
document.entryOfString("releaseYear").putConverted(releaseYear);
```

# Collection Entries

When an entry contains a collection as a value, you may use the ``entryOfCollection`` method or the ``entryOf*s`` convenience methods.

The following example is the implementation of an Integration Server transformer. It takes an optional list of BigDecimal and returns the highest value:
```java
public static final void getMaxNum(IData pipeline) throws ServiceException {
    CollectionDocEntry<BigDecimal> listEntry = pipeDoc.entryOfBigDecimals("list");

    if (listEntry.isAssigned()) {
        BigDecimal max = null;
			  
        for(BigDecimal number: listEntry.getVal()) {
            if (max != null) {
                if (number != null && number.compareTo(max) > 0) {
                    max = number;
                }
            }
            else {
                max = number; 
            }
        }
	  
	pipeDoc.entryOfBigDecimal("max").put(max); 
    }

}
```

Notice that we can simply call ``listEntry.getVal()`` and directly iterate over the list.

This implementation returns nothing when the list is not provided (which may be appropriate for the implementation of certain transformers). Also, null values in the list are allowed. A decision was made to return null if all values were null - we could've not assigned _max_ otherwise.

We could've simplified the code if had used Java 8 features but since the library is compatible with older Java versions, we show examples that also work in those versions.

> _Caution:_ Don't confuse collection entries with _scattered entries_. Refer to the [Scattered Entries](Scattered Entries) section for more details.
