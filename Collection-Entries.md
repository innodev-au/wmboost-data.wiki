When an entry contains a collection as a value, you may use the ``entryOfCollection`` method or the ``entryOf*s`` convenience methods in `Document`.

The following example is the implementation of an Integration Server transformer. It takes an optional list of BigDecimal and returns the highest value:
```java
public static final void getMaxNum(IData pipeline) throws ServiceException {
    CollectionEntry<BigDecimal> listEntry = pipeDoc.entryOfBigDecimals("list");

    if (listEntry.isAssigned()) {
        BigDecimal max = null;
			  
        for(BigDecimal number: listEntry.getValOrEmpty(NullValHandling.RETURN_DEFAULT)) {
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
