Main able$ java classes which are got from j2se package
---
 1 AccessibleStreamable
 2 Appendable
 3 Callable
 4 Cloneable
 5 Closeable
 6 Comparable
 7 Compilable
 8 Destroyable
 9 Externalizable
 10 Flushable
 11 Invocable
 12 Iterable
 13 JMXAddressable
 14 Joinable
 15 Observable
 16 Pageable
 17 Readable
 18 Referenceable
 19 Refreshable
 20 Runnable
 21 Scrollable
 22 Serializable
 23 Streamable
 24 Throwable
 25 Transferable
 26 TypeVariable
 27 TypeVariable

Perl truncate program
---
\#\!/usr/bin/perl 
open FILE,"javadoc.txt";
while(defined($line=<FILE>)){
    chomp($line);
    $_ = $line;
    if(/able\b/ && !/table\b/i){
        print $_."\n";
    }
}