Welcome to the TEAM-INTROSE wiki!

#I.Naming

##1.Variables

* Variables are written in ``lowerCamelCase``.  
* multi-worded names may be separated by the underscore character ``_``.  
* when using abbreviations, ``lowerCamelCase`` should still be applied.
* when using a class as a variable, ``lowerCamelCase`` should still be applied.

##2.Classes & Arrays

* Classes & Arrays are written in ``UpperCamelCase``.  
* Multi-worded names may be separated by the underscore character``_``.  
* When using abbreviations, ``UpperCamelCase`` should still be applied.
* When the name of the class is only one word, add the word Class at the end of the name.

##3.Methods & Functions

* Methods & Functions are written in ``lowerCamelCase``.  
* multi-worded names may be separated by the underscore character``_``.  
* when using abbreviations, ``lowerCamelCase`` should still be applied.
* must have verbs in their names that will specify the action of that particular method or function.

#II.Formatting


##1.Attributes

* Attributes should be declared individually per line.  
* Initial values for variables should be set in their respective set methods.

##2.Methods

* The opening bracket ``{`` should be one space next to the last element of the method.the closing bracket ``}`` should be aligned to the first element of the method.  
* Elements inside the method should be indented once.  
* There is no formal order of parameters.  
example:
```
public static void main(String[] args) {
    System.out.println("Hello World!");
    }
```

##3.Classes

* The opening bracket('{') should be one space next to the last element.The closing bracket ('}') should be aligned to the first element.  
* All variables should be on the first lines of the Class.  
* Below the variables should be the get and set methods.  
* Created methods should be below the get and set methods.  
* The Constructor,if needed, should be below the get and set methods.
example:
```
Public class MysteryClass {
    int number;
    char c;

    public int getNumber() {
        return number;
    {
    public void setNumber(int number) {
        this.number = number;
    {
    public char getC() {
        return c;
    {
    public char setC(char c) {
        this.c = c;
    }

    public MysteryClass(){//constructor

    }

    public void printHello() {
      System.out.println("hello");
    }
}
```

##4.miscellaneous

* when using braces``{}``, the opening bracket should be aligned to the code and the closing bracket should be below the first element of the code.  
* all indentations should at least be four(4) spaces.
example:
```
public class MyClass() {
  @Override public void method() {
    if (condition()) {
      try {
        something();
      } catch (ProblemException e) {
        recover();
        }
    }
  }
}
```