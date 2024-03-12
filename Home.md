# StringBuilder and StringBuffer

## Overview
StringBuilder and StringBuffer are classes in Java that represent mutable sequences of characters. They are used to create and manipulate strings efficiently.

## StringBuilder
StringBuilder was introduced in Java 5.
It is not synchronised, which means it is not thread-safe.
StringBuilder is more efficient in most cases where a string is being modified frequently.
## StringBuffer
StringBuffer is the older class, present since the early versions of Java.
It is synchronized, making it thread-safe.
StringBuffer is less efficient than StringBuilder in most cases due to the synchronisation overhead.
***
## Key Differences
### Synchronisation: 
> String Buffer is synchronised, while StringBuilder is not.
### Thread Safety:
> StringBuffer is thread-safe, while StringBuilder is not.
### Performance: 
> StringBuilder is generally faster than StringBuffer due to lack of synchronisation.
## Usage
Use StringBuilder when you need a mutable sequence of characters in a single thread.
Use StringBuffer when you need a mutable sequence of characters that can be accessed from multiple threads safely.