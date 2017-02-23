webMethods supports nested documents. wmboost-data makes it easier to manipulate them compared to the alternative of using IData and other classes - using IDataCursors is particularly inconvenient.

### Nested Document Example
Let's assume we want to represent a simplified invoice. The invoice is linked to a client, which is a nested document.
* id: A654
* date: 2017-02-12
* totalAmount: 340.00
* client
  * id: AC880
  * businessName: ACME
  * email: acme@example.org

### Populating a Nested Document

Let's populate the document in code
```java
Document invoice = Documents.create();
invoice.entry("id").put("A654");
invoice.entry("date").put("2017-02-12");
invoice.entryOfBigDecimal("totalAmount").putConverted("340.00");

Document client = invoice.entryOfDocument("client").putNew();
client.entry("id").put("AC880");
client.entry("businessName").put("ACME");
client.entry("email").put("acme@example.org");
```
The most important part is the use of `entryOfDocument` and `putNew`. This allows us to put and create a nested document in one go.

An alternative would've been to create the client first and link it to the invoice at the end:
```java
Document client = Documents.create();
// Set invoice values

// Init all invoice entries but client

invoice.entryOfDocument("client").put(client);
```

> Note: as of version 1.0, one may also  use `entry `instead of `entryOfDocument`, resulting in `invoice.entry("client").put(client)`. Still, the use `entryOfDocument`is recommended due to compilation safety.

### Getting a Nested Document

If we wanted to get an attribute from the nested document in another service, we could do this:
```java
Document pipeDoc = Documents.wrap(pipeline);
Document invoiceDoc = pipelineDoc.entryOfDocument("invoice").getNonNullVal(); 
Document clientDoc = invoiceDoc.entryOfDocument("client").getNonNullVal();
String businessName = clientDoc.entryOfString("businessName").getVal();
// do something with the business name
```


