> After feel boring typing in sinaapp engine, mainly caused by they asking money for me.^_^.
> So shall we start in git hub wiki now? OK, enjoy it.

What's the first one? How about java.lang?
---
Below list my topics about junior java programming here.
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
However,some sub-classes related *Number*.Cloud you know how could these objects generate?
```java
Integer i1 = 12;
Integer i2 = 12;
assertTrue(i1 == i2);
```
```java
Integer i1 = 1234;
Integer i2 = 1234;
assertFalse(i1 == i2);
```
There you can see if *Integer* is small enough to use constant copy in memory not for object in heap.
For Others, *Boolean* , yes , that's correct. It's used as constant. But not for *Double*, *Byte*. 

Some classes are lived for containing static methods
---
You can look at into this mode together with static import feature. This can help us implement utils. Like the *JUnit Assert* class and *Mokitco main* util class do this way. Paste *Scala* code to show how it implement in other JVM-based language.

```scala
Object test{
   def main(args : Array[String]):Unit{
       printf("hello world");
   }
}
```
 
@SuppressWarnings usage
---
annotation helps java more do the config inline, like javadoc comments help java to contain document.

> value deprecation : use @deprecated method

> value unchecked : cast class

> value fallthrough : Switch contains no break

> value path : no path warning

> value serial : @see serialible

> value finally : finally clause

> value all : all of these