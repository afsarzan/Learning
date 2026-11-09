* In Java 21, STR and FMT(printf -style format specifiers)
```
String name = "Java";
int version = 21;
String message = STR."Welcome to \{name} \{version}!";
System.out.println(message); // Output: Welcome to Java 21!
```
*  String templates (STR) were previewed in Java 21 and 22, but later withdrawn from JDK 23+ for re-design.

* The Problem with ArrayList at the Front: An ArrayList is backed by a standard flat array. Adding or removing from index 0 (list.add(0, item) or list.remove(0)) requires shifting every remaining element in memory via System.arraycopy(). This turns front-operations into an $O(n)$ bottleneck.

* ArrayDeque uses a circular buffer with two pointers (head and tail). Adding or removing from either end is an amortized $O(1)$ operation because it merely updates an index pointer 

* Records are used as data object in java without boilerplate code
* Arguments in records are private and final
* if (item instanceof DrinkItem( var prop1, var prop2) ) -> new way way of check and assigning in java 21
* 
 ## Pattern matching for switch
```
public static String getLoggerType(Logger logger) {
   switch (logger) {
       case FileLogger fileLogger -> {
           return fileLogger.getLoggerType();
       }
       case ConsoleLogger consoleLogger -> {
           return consoleLogger.getLoggerType();
       }
       default -> {
           return "";
       }
   }
}
```