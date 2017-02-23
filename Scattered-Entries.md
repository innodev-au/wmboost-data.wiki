### Unit Entries

The common way to treat each document entry as a unit, with _up to one entry_ associated to a given key. This is similar to how you'd store entries in a Java Map. All entries we've presented so far have this characteristic.

In this library, we refer to them as **unit entries** or, more precisely, **unit entry references**. There are two types unit entries: ItemEntry (for single items) and CollectionEntry (for a collection of elements). 

Consider the following example that shows information about M. Curie, a scientist that received the Nobel prize twice:
* name: Marie Curie
* birthYear: 1867
* novelPrizeYears:
  - 1903
  - 1911

The document contains 3 entries: _name_, _birthYear_ and _novelPrizeYears_.

_novelPrizeYears_ contains a collection with 2 elements. It's still considered a unit entry because they key is associated to a single entry and the value in that entry is a collection.

### Scattered Entries

There certain types of documents  that may contain more than one entry for a given key. Documents that result from parsing XML content with lists are one example.

In this library, a **scattered entry** has a value stored in multiple entries. All entries share the same key.

For example, an invoice document may look like this:
* id: A654
* date: 2017-02-12
* totalAmount: 340.00
* line
  * product_id: UY5
  * amount: 140.00
* line
  * product_id: UY6
  * amount: 200.00

In the example, _line_ is considered a scattered entry. The following code retrieves the scattered _line_ entry as a list:
```java
List<Document> lines = invoiceDoc.scatteredEntryOfDocuments("line").getValues();
assert lines.size() == 2
```
> It would be possible to call `invoiceDoc.entryOfDocument("line").getVal()`, which would've returned only the first line. Treating line as a unit document instead of a scattered document in cases like this one would've been incorrect. In most  other cases, unit entries are the norm.