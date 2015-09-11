# Introduction

TabAL is procedural language for rule creation intended for information extraction, mainly from the tables in XML annotated documents. Interpreter will iterate through the documents and main annotation tags we defined by building [[TableAnnotator|https://github.com/nikolamilosevic86/TableAnnotator]]. These main tags include *Article*, *Table* and *Cell* tags. Basically, this means that it will check whether any defined rule matches anything defined under main Article tag (article title, abstract, etc.), each Table tag (captions, footer, table order) and each Cell (cell content, role, header, stub, etc.).   

# Variable definitions
Variables in TabAL can be either String, Boolean or Numeric. There has to be one command per line. 
Examples of variable definitions:
    
    Numeric a;
    Numeric b = 15;
    String c;
    Boolean d = False;
    String e = "Hello World";

Boolean variables can have values of True and False (note the capital letter). Numeric values are seen as floating point numbers. 

# Loops and conditions
TabAL supports Java-like *if*, *for* and *while* statements. This means that condition needs to be in brackets. However, all the commands, even when there is a single one, need to be surrounded by _{}_ symbol.

# Operators
- *+* - plus operator sums 2 numeric values. If it is between two strings, it will concatenate them.
- *-* - minus symbol can be used only with numeric values.
- */* - only numeric values can be divided.
- * - only numeric values can be multiplied.

# Built-in functions
### toNumeric
* This function transforms String value into Numeric. 
* Example:

     `a = toNumeric(25);`

### matchField
* Definition of method is

`Boolean matchField(String annotationField,String RegEx, String recursiveRefField)`
* in a given annotation 

### extractFromField

### matchFieldAdvanced

### extractFromFieldAdvnaced