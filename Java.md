Welcome to the HelloService wiki!
# Java
###  OOPS Principles

	-> Inheritence ==> inherit the features(properties and methods) of another class.
		==> code reusability.
	-> Polymorphism ==> to differentiate between entities with the same name efficiently 
		=> Overloading
			-> Overloading occurs when two or more methods in one class have the same method name 
                           but different signature.
		=> Overriding
			-> Overriding means having two methods with the same method name and parameters
	-> Encapsulation ==> wrapping up of data under a single unit
	
	-> Abstraction  ==> Hiding background  details and showing functionality is known as abstraction


	* Composition - Has a relationship
	* Inheritence - Is a relationship

### Java Varaibles
* Instance Variables (Non-Static Fields)
* Class Variables (Static Fields)
* Local Variables
* Parameters 

### Naming Conventions
   ![](https://github.com/sulochanamanyam/HelloService/blob/master/JavaNC.png)
    
### Data Types 
    * Primitives Data Types
    * Wrapper Classes
### Control Flow Statements
    * if, if-else
    * while, do-while, for, for-each
    * Switch Case
### Access Modifiers
    * Default – No keyword required
    * Private
    * Protected
    * Public
### Initialization Blocks
   * IIB
   * SIB

### String vs StringBuffer vs StringBuilder
	=> String is immutable whereas StringBuffer and StringBuider are mutable classes.
	=> StringBuffer is thread safe and synchronized whereas StringBuilder is not, 
           thats why StringBuilder is more faster than StringBuffer.
	=> String concat + operator internally uses StringBuffer or StringBuilder class.
	=> For String manipulations in non-multi threaded environment, we should use StringBuilder
          else use StringBuffer class.	
	* JVM string pool
## Exceptional Handling
  
  --> Error vs Exception

  * **Error**: An Error indicates serious problem that a reasonable application should not try to catch.
  * **Exception**: Exception indicates conditions that a reasonable application might try to catch.

  --> Keywords:  Try, catch, Throw, Throws and finally

  --> Custom Exceptional Handling
## Java Object Class
 * [Java Object Class](https://www.geeksforgeeks.org/object-class-in-java/)
 * Swallow Copy vs Deep Copy in java
## File System
[Java File](https://www.geeksforgeeks.org/file-handling-in-java-with-crud-operations/)
## Multi Threading
[Multi Threading](https://www.geeksforgeeks.org/multithreading-in-java/)
   ### Volatile 
    ==> The value of this variable will never be cached thread-locally
    ==> Without volatile the code doesn't work correctly with multiple threads
	

## Collections
Any group of individual objects which are represented as a single unit is known as the collection of the objects. In Java, a separate framework named the “Collection Framework” has been defined in JDK 1.2 which holds all the collection classes and interface in it.
advantages 💯 1 Consistent API 
               2 Reduces programming effort
               3 Reduces programming effort
* List: This interface is dedicated to the data of the list type in which we can store all the ordered collection of the objects
ArrayList : The size of an ArrayList is increased automatically if the collection grows or shrinks if the objects are removed from the collection. Java ArrayList allows us to randomly access the list. ArrayList can not be used for primitive types, like int, char, etc. We will need a wrapper class for such cases. 
, LinkedList
 * HashSet: The HashSet class is an inherent implementation of the hash table data structure. The objects that we insert into the HashSet do not guarantee to be inserted in the same order. The objects are inserted based on their hashcode. This class also allows the insertion of NULL elements.
LinkedHashSet:A LinkedHashSet is very similar to a HashSet. The difference is that this uses a doubly linked list to store the data and retains the ordering of the elements. 
TreeSet
 * HashMap:HashMap is similar to the HashTable, but it is unsynchronized. It allows to store the null keys as well, but there should be only one null key object and there can be any number of null values.  This class makes no guarantees as to the order of the map. To use this class and its methods, you need to import java.util.HashMap package or its superclass.
, TreeMap, LinkedHashMap
 * Hashtable
 * Iterator and ListIterator
 * Comparable and Comparator

 ###  How HashMap works

	=> Hashing Principle
	=> Map.Entry
	
### Java 8 Features
1. Lambda Expressions 
     => a new language feature allowing treating actions as objects
2. Method References   
    => enable defining Lambda Expressions by referring to methods directly using their names
3. Optional      
	=> special wrapper class used for expressing optionality
4. Functional Interface
      => an interface with maximum one abstract method, 
         implementation can be provided using a Lambda Expression
5. Default methods 
     => give us the ability to add full implementations in interfaces besides abstract methods
6. Nashorn, JavaScript Engine 
     => Java-based engine for executing and evaluating JavaScript code
7. Stream API 
     => a special iterator class that allows processing collections of objects in a functional manner
8. Date API  
     => an improved, immutable JodaTime-inspired Date API
	
### Intermediate operations vs Terminal operations
	==> Intermediate operations return a stream so we can chain multiple intermediate operations
           without using semicolons. 
ex:laptopList.sort((p1, p2) -> p1.compareTo(p2));
	==> Terminal operations are either void or return a non-stream result.
	
	* filter, map and sorted are intermediate operations whereas forEach is a terminal operation. 
    ex:laptopList.forEach(a -> {

