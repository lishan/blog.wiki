> After feel boring typing in sinaapp engine, mainly caused by they asking money for me.^_^.
> So shall we start in git hub wiki now? OK, enjoy it.

What's the first one? How about java.lang?
---
Below list my topic about junior java programming topics here.
+ Immutable classes and cache strategy
+ Math and System classes use static methods to be util, but not for Runtime class.
+ @SuppressWarning usage.

Immutable, == and equals, String and StringBuilder
---
As we all know, String is a immutable class and Java give a String operator override.
```java
String s = s + "abc";
```
like the code before, once the sentence run,there will be new string object generated in JVM heap. If you use the flyweight design pattern to re-use the string object. You can choose intern method.
```java
String s = "abc".intern();
String s1 = new String("abc").intern();
assertTrue(s1 == s2);
```
In addition, the *StringBuilder* and *StringBuffer* can help you do concatenate string. You should be already know its difference.^_^.




