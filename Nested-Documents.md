webMethods supports nested documents. wmboost-data makes it easier to manipulate them compared to the alternative of using IData and other classes - using IDataCursors is particularly inconvenient.

### Nested Document Example
Let's assume we want to represent a simplified invoice. The invoice is linked to a client, which is a nested document.
* id: A654
* dateTime: 2017-02-12T05:00:00Z
* totalAmount: 340.00
* client
  * id: AC880
  * businessName: ACME
  * email: acme@example.org

### Populating a Nested Document

Let's populate the document in code
```java
Document client = Documents.create();
client.entry("id").put("AC880");
client.entry("businessName").put("ACME");
client.entry("email").put("acme@example.org");

Document invoice = Documents.create();
invoice.entry("id").put("A654");
invoice.entry("dateTime").put("2017-02-12T05:00:00Z");
invoice.entryOfBigDecimal("totalAmount").putConverted("340.00");
invoice.entryOfDocument("client").put(client);
```

The most important line is the last one. Notice how we can put a nested _client_ document inside the _invoice_ document.

### Getting a Nested Document

If we wanted to get an attribute from the nested document in another service, we could do this:
```java
Document pipeDoc = Documents.wrap(pipeline);
Document invoiceDoc = pipelineDoc.entryOfDocument("invoice").getVal(); 
Document clientDoc = invoiceDoc.entryOfDocument("client").getVal();
String businessName = clientDoc.entryOfString("businessName").getVal();
// do something with the business name
```


