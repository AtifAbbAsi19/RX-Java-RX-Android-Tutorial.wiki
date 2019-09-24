Welcome to the RX-Java-RX-Android-Tutorial wiki!

# Definition

_Observer pattern is used when there is one to many relationship between objects such as if one object is modified, its dependent objects are to be notified automatically and corresponding changes are done to all dependent objects._

### 1) _Observable is a class and Observer is an interface._
### 2) _The Observable class maintains a list of Observers._
### 3) _When an Observable object is updated, it invokes the update() method of each of its Observers to notify that, it is changed._

# When to use it:

When one object changes its state, then all other dependents object must automatically change their state to maintain consistency

When the subject doesn't know about the number of observers it has.

When an object should be able to notify other objects without knowing who objects are.