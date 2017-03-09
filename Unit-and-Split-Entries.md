### Unit Entries

The common way to treat each document entry as a unit, with _up to one entry_ associated to a given key. This is similar to how you'd store entries in a Java Map. All entries we've presented so far have this characteristic.

In this library, we refer to them as **unit entries** or, more precisely, **unit entry references**. There are two types unit entries: ItemEntry (where the value is a single item) and CollectionEntry (where the value is a collection of elements). 

Consider the following example that shows information about M. Curie, a scientist that received the Nobel prize twice:
* name: Marie Curie
* birthYear: 1867
* novelPrizeYears:
  - 1903
  - 1911

The document contains 3 entries: _name_, _birthYear_ and _novelPrizeYears_.

_novelPrizeYears_ contains a collection with 2 elements. It's still considered a unit entry because the key is associated to a single entry and the value in that entry is a _single_ collection.

We could retrieve _novelPrizeYears_ with code like this:
```java
List<Integer> years = document.intsEntry("novelPrizeYears").getVal();
```
> Note: _get_ and _put_ methods in webMethods' `IDataUtil `class treat entries as unit entries. 

### Split Entries

There certain types of documents  that may contain more than one entry for a given key. Documents that result from parsing XML content with lists are one example.

In this library, a **split entry** has its value divided into multiple entries, all of them sharing the same key. Note that this structure resembles a multi-valued map (such as [the one in Guava](https://google.github.io/guava/releases/snapshot/api/docs/com/google/common/collect/Multimap.html) or the [one in Apache Commons](https://commons.apache.org/proper/commons-collections/apidocs/org/apache/commons/collections4/MultiValuedMap.html)) more than a java.util.Map.

Let's consider the following document:
* name: Marie Curie
* birthYear: 1867
* novelPrizeYear: 1903
* novelPrizeYear: 1911

_novelPrizeYear_ is a split entry. The entry values have been divided into two entries.

 The following code retrieves its value as a list:
```java
List<Integer> years = document.intsSplitEntry("novelPrizeYear").getValOrEmpty();
```

> It would've been possible to call `document.intsEntry("novelPrizeYear").getVal()`, which would've returned only the the first year. Treating _novelPrizeYear_ as a unit entry instead of a split entry in cases like this one is incorrect. Nevertheless, unit entries are appropriate for most other cases.