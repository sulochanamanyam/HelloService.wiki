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
## File System
## Multi Threading
## Collections
 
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

### How HashMap works

	=> Hashing Principle
	=> Map.Entry
	
### Volatile 
    ==> The value of this variable will never be cached thread-locally
    ==> Without volatile the code doesn't work correctly with multiple threads
	

	
### Intermediate operations vs Terminal operations
	==> Intermediate operations return a stream so we can chain multiple intermediate operations
           without using semicolons. 
	==> Terminal operations are either void or return a non-stream result.
	
	* filter, map and sorted are intermediate operations whereas forEach is a terminal operation. 
# Spring Boot
Spring Boot is an open source Java-based framework used to create a micro Service. It is developed by Pivotal Team and is used to build stand-alone and production ready spring applications.  
  ## features
* starter dependencies to simplify build and application configuration
* Embedded server to avoid complexity in application deployment
* Metrics, Health check, and externalized configuration
* Automatic config for Spring functionality

# Swagger
 Swagger is an Interface Description Language for describing RESTful APIs expressed using JSON. Swagger is used together with a set of open-source software tools to design, build, document and use RESTful web services. Swagger includes automated documentation, code generation, and test-case generation.

# Gradle
 Gradle is a build automation tool for multi-language software development. It controls the development process in the tasks of compilation and packaging to testing, deployment, and publishing.

# GitHub
It offers the distributed version control and source code management functionality of Git

# Logging
 * Slf4j for logging
 *  Tools: Kibana, Splunk