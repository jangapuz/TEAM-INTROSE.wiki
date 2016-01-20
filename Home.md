Welcome to the TEAM-INTROSE wiki!

#I.Naming

##1.Variables

* Variables are written in ``lowerCamelCase``.  
* when using abbreviations, ``lowerCamelCase`` should still be applied.
* when using a class as a variable, ``lowerCamelCase`` should still be applied.

##2.Classes & Arrays

* Classes & Arrays are written in ``UpperCamelCase``.  
* When using abbreviations, ``UpperCamelCase`` should still be applied.
* When the name of the class is only one word, add the word "Class" at the end of the name.

##3.Methods & Functions

* Methods & Functions are written in ``lowerCamelCase``.  
* when using abbreviations, ``lowerCamelCase`` should still be applied.
* must have verbs in their names that will specify the action of that particular method or function.


#II.Formatting

##1.Attributes

* Attributes should be declared individually per line.  
* Initial values for variables should be set in their respective set methods.

##2.Methods

* The opening curly brace ``{`` should be one space next to the last element of the method declaration, which is the group of parameters. The closing curly brace ``}`` should be aligned to the first letter of the code line where the opening curly brace is placed.  
* Elements inside the method should be indented once.  
* There is no formal order of parameters.  
example:
```
public static void main(String[] args) {
    System.out.println("Hello World!");
}
```

##3.Classes

* The opening curly brace ``{`` should be one space next to the last element of the method declaration, which is the group of parameters. the closing curly brace ``}`` should be aligned to the first letter of the code line where the opening curly brace is placed.  
* All variables should be on the first lines of the Class.  
* Below the variables should be the get and set methods.  
* The Constructor,if needed, should be below the get and set methods.
* Other created methods should be below the get and set methods or below the Constructor, if there is any.
* All classes should be one line break apart from each other.  
example:
```
Public class MysteryClass {
    int number;
    char c;

    public int getNumber() {
        return number;
    }

    public void setNumber(int number) {
        this.number = number;
    }

    public char getC() {
        return c;
    }

    public char setC(char c) {
        this.c = c;
    }

    public MysteryClass(){ //constructor

    }

    public void printHello() {
        System.out.println("hello");
    }
}
```

##4.Miscellaneous

* when using curly braces``{}``, the opening curly brace should be aligned to the code and the closing curly brace should be aligned to the first letter of the code line where the opening curly brace is placed.  
* all indentations should be at least four(4) spaces (if auto-indention is not working).
* one-liner comments in the code body should be seen beside the line of code, one space apart and with ``//`` symbol.
* blocked comments in the code body should be seen on the next line or below the line of code, with ``/* .. */`` symbol.  
example:
```
public class MyClass() {
  @Override public void method() {
       if (condition()) {
           try {
               something(); //this does something
           } catch (ProblemException e) {
               recover();
               /* 
                  this is
                  for recovery
               */
             }
       }
   }
}
```