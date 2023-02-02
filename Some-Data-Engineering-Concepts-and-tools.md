You should be familiar with the following concepts/tools:

- _**idempotency**_
- _**backpressure**_
- _**late-arriving data**_
- _**Apache Flink and Kafka**_
- _**exactly-once semantics**_
- _**Lambda vs Kappa data architecture**_

### What Does Backpressure Mean?

 Backpressure refers to the buildup of data at an I/O switch when buffers are full and not able to receive additional data. No additional data packets are transferred until the bottleneck of data has been eliminated or the buffer has been emptied.

### What is Idempotence ?

Idempotence, in programming and mathematics, is a property of some operations such that no matter how many times you execute them, you achieve the same result. In programming, idempotence can be a property of many different code elements, including functions, methods, requests and statements.