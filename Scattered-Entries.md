Contents of most webMethods documents may be treated in a way similar to a Java Map, i.e., assuming there's only one entry associated to a given key (even if the entry value was a collection). 

However, some documents may contain more than one entry with the same key. Documents that result from parsing XML content with lists are one example. For example, an invoice document may look like this:
* id: A654
* date: 2017-02-12
* totalAmount: 340.00
* line
  * product_id: UY5
  * amount: 140.00
* line
  * product_id: UY5
  * amount: 200.00

wmboost-data provides access to **scattered entries**, such as _line_ in the example.

The following code retrieves the scattered _line_ entry as a list:
```java
List<Document> lines = invoiceDoc.scatteredEntryOfDocuments("line").getValues();
assert lines.size() == 2
```
> It would be possible to call `invoiceDoc.entryOfDocument("line").getVal()`, which would've returned only the first line. Treating line as a unit document instead of a scattered document in cases like this one would've been incorrect. In most  other cases, unit entries are the norm.