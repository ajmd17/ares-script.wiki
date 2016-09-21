# In Ares, objects are dynamically typed. 
Functions and values are interchangeable.
Here is an example.

    module DynamicTypingExample;

    func SomeFunction {
      return "a string";
    }

    // print result of calling SomeFunction()
    print("SomeFunction() = ", SomeFunction(), "\n");
    // Prints out:
    //   SomeFunction() = a string

    // set function to value
    SomeFunction = "Not a function!";
    // note: we are not invoking SomeFunction with () ... we are just printing the value!
    print("SomeFunction = ", SomeFunction, "\n");
    // Prints out:
    //   SomeFunction = Not a function!

    // now, let's set it back to a function!
    SomeFunction = func { 
      return "I'm a function again";
    }

    // Let's invoke it!
    print("SomeFunction() = ", SomeFunction(), "\n");
    // Prints out:
    //   SomeFunction() = I'm a function again