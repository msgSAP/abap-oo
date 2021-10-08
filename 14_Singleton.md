# Chapter 11: Advanced Techniques - Singleton Classes

When you have finished this exercised, you are able to:

- Create a singleton

Solution:	ZCL_100_SINGLETON Z100_SPCS_MAIN_A

1. Create the global class `ZCL_##_SINGLETON`. The class should meet the following requirements:

    - The class shall have a public attribute `shared_text` of type `string`.
    - The class shall be only instantiated exactly once.
      The very first access to the class shall trigger creating the only one object.
    - Creating objects shall be only allowed from within the class itself.
    - The class shall contain a static reference `instance` to the object created.
    - The class shall contain a method `get_instance`, returning the object reference.
    - What is the reason the method `get_instance` has to be static?

2. Create a new global class with a main method (implementing interface `if_oo_adt_classrun`).

3. Verify your singleton design in the main method:

    - Use `get_instance` of `ZCL_##_SINGLETON` to get an instance of that class.
    - set the public attribute `shared_text` to a freely chosen text.
    - Use `get_instance` of `ZCL_##_SINGLETON` to get an instance of that class again.
    - Check the value of `shared_text` of the instance you now have (write to console, or use debugger)
