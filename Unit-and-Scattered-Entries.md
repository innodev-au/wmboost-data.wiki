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
List<Integer> years = document.entryOfIntegers("novelPrizeYears").getVal();
```
> Note: _get_ and _put_ methods in webMethods' `IDataUtil `class treat entries as unit entries. 

### Scattered Entries

There certain types of documents  that may contain more than one entry for a given key. Documents that result from parsing XML content with lists are one example.

In this library, a **scattered entry** has a value stored in multiple entries. All entries share the same key.

Let's consider the following document:
* name: Marie Curie
* birthYear: 1867
* novelPrizeYear: 1903
* novelPrizeYear: 1911

Note that in this case the _novelPrizeYear_ is a scattered entry. The following code retrieves its value as a list:
```java
List<Integer> years = document.scatteredEntryOfIntegers("novelPrizeYear").getValOrEmpty();
```

> It would've been possible to call `document.entryOfIntegers("novelPrizeYear").getVal()`, which would've returned only the the first year. Treating line as a unit document instead of a scattered document in cases like this one is incorrect. Nevertheless, unit entries are appropriate for most other cases.