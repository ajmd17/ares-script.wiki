# In Ares, objects are dynamically typed. 
Functions and values are interchangeable.
Here is an example.

    module DynamicTypingExample;

    func SomeFunction {
      return "a string";
    }

Let's print result of calling SomeFunction().

    print("SomeFunction() = ", SomeFunction(), "\n");

It will print out:

    SomeFunction() = a string


Now, let's try setting the function to be value.

    SomeFunction = "Not a function!";

Let's print it out.
Note, we are not invoking SomeFunction with () ... we are just printing the value!

    print("SomeFunction = ", SomeFunction, "\n");

This should print out:

    SomeFunction = Not a function!
