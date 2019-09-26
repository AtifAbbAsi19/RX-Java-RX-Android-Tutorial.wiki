Welcome to the RX-Java-RX-Android-Tutorial wiki!

# _Introduction_


## definition 
_Observer pattern is used when there is one to many relationship between objects such as if one object is modified, its dependent objects are to be notified automatically and corresponding changes are done to all dependent objects._
They provide means of subscribing an observer to receive automatic notifications of an observable.

1. _Observable is a class and Observer is an interface.__
2.  _The Observable class maintains a list of Observers.__
3.  _When an Observable object is updated, it invokes the update() method of each of its Observers to notify that, it is changed.__

###  When to use it:

When one object changes its state, then all other dependents object must automatically change their state to maintain consistency

When the subject doesn't know about the number of observers it has.

When an object should be able to notify other objects without knowing who objects are.



## Example 
One example application where this may be useful is in data binding, let's say you have some UI that edits some data, and you want the UI to react when the data is updated, you can make your data observable, and subscribe your UI components to the data




`    private static void imperativeAddition() {`
        `int a = 2;`
        `int b = 3;`
        `int sum = a + b;`
        `Log.d("REACTIVE_PROGRAMMING", "" + sum);`
        `a = 54;`
        `Log.d("REACTIVE_PROGRAMMING", "" + sum);`
    `}`