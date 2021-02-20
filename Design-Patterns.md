# Singleton Design Pattern:

* Singleton Design Pattern restricts the instantiation of a class to one "single" instance.
   * Define static instance variable
   * Define private Constructor
   * Define a public static method to return the instance of the class
    >  Note: To make sure only one thread will access this method, use synchronized keyword for the method