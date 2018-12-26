https://www.baeldung.com/java-8-interview-questions

### What is a default method and when do we use it?

We can use a default method to add a new functionality to an interface while maintaining backward compatibility with classes that are already implementing the interface

Usually, when a new abstract method is added to an interface, all implementing classes will break until they implement the new abstract method. In Java 8, this problem has been solved by the use of default method.

For example, Collection interface does not have forEach method declaration. Thus, adding such method would simply break the whole collections API.

Java 8 introduces default method so that Collection interface can have a default implementation of forEach method without requiring the classes implementing this interface to implement the same.