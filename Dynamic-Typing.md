# In Ares, objects are dynamically typed. 
Functions and values are interchangeable.
Here is an example.

    module example1;

    func some_function() {
      return 'a string';
    }

    // print result of calling some_function()
    print('some_function() = ', some_function(), '\n');

    // set function to value
    some_function = 'hello world';
    // note: calling the value like a function now with () will throw an error
    print('some_function = ', some_function, '\n');

    // set it back to a function
    some_function = func() { 
      return 'i\'m a function again';
    }

    // print result again
    print('some_function() = ', some_function(), '\n');