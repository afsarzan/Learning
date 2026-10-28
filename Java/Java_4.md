* In Java 21, STR and FMT(printf -style format specifiers)
```
String name = "Java";
int version = 21;
String message = STR."Welcome to \{name} \{version}!";
System.out.println(message); // Output: Welcome to Java 21!
```
*  String templates (STR) were previewed in Java 21 and 22, but later withdrawn from JDK 23+ for re-design.