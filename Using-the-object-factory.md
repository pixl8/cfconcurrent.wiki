# Using the ObjectFactory

CFConcurrent provides several convenience `Service` objects that lube the friction when using the underlying Java objects with ColdFusion. 

Just as important, CFConcurrent provides an ObjectFactory that simplifies some of the more tedious aspects of working with the Java Concurrency Framework with ColdFusion.

In there, you'll find methods for:

1. creating "proxies", which are necessary to submit your CFC instances to the JCF
1. creating `Queue`s
1. creating Executors and Services
1. easily working with `TimeUnit`s
1. creating rejection policies

Note that, by design, the ObjectFactory does not expose methods for creating every single object provided by the Java Concurrency Framework; rather, in adherence to its goals, it exposes methods for simplifying the tedious parts. When you need to create and work with other parts of the JCF, simply use `createObject( 'java', 'java.util.concurrent.Whatever' )`