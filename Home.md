# StringBuilder and StringBuffer

## Overview
StringBuilder and StringBuffer are classes in Java that represent mutable sequences of characters. They are used to create and manipulate strings efficiently.

## StringBuilder
Tthe StringBuilder in Java represents a mutable sequence of characters. Since the String Class in Java creates an immutable sequence of characters, the StringBuilder class provides an alternative to String Class, as it creates a mutable sequence of characters. The function of StringBuilder is very much similar to the StringBuffer class, as both of them provide an alternative to String Class by making a mutable sequence of characters. Similar to StringBuffer, in order to create a new string with the name str, we need to create an object of StringBuilder, (i.e.):
> StringBuilder str = new StringBuilder(); 

StringBuilder was introduced in Java 5.
It is not synchronised, which means it is not thread-safe.
StringBuilder is more efficient in most cases where a string is being modified frequently.
## StringBuffer
StringBuffer is a peer class of String that provides much of the functionality of strings. The string represents fixed-length, immutable character sequences while StringBuffer represents growable and writable character sequences. StringBuffer may have characters and substrings inserted in the middle or appended to the end. It will automatically grow to make room for such additions and often has more characters preallocated than are actually needed, to allow room for growth. In order to create a string buffer, an object needs to be created, (i.e.), if we wish to create a new string buffer with name str, then:
> StringBuffer str = new StringBuffer();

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