# Coding Standards Research

## Dofactory's C# coding standards

The website www.dofactory.com has on its website [a set of C# coding standards, naming conventions, and best practices](https://www.dofactory.com/reference/csharp-coding-standards) it uses for C# coding:

* Do use PascalCasing for class names and method names.
* Do use camelCasing for method arguments and local variables
* Do not use Hungarian notation or any other type identification in identifiers
* Do not use SCREAMINGCAPS for constants or readonly variables.
* Avoid using abbreviations. Exceptions: abbreviations commonly used as names, such as Id, Xml, Ftp, Url.
* Do use PascalCasing for abbreviations 3 characters or more (2 chars are both uppercase).
* Do not use underscores in identifiers. Exceptions: you can prefix private static variables with an underscore.
* Do use predefined type names instead of system type names like Int16, Single, UInt64, etc.
* Do use implicit type var for local variable declarations. Exception: primitive types (int, string, double, etc.) use predefined names.
* Do use noun or noun phrases to name a class.
* Do prefix interfaces with the letter I. Interface names are noun (phrases) or adjectives.
* Do name source files according to their main classes. Exception: file names with partial classes reflect their source or purpose, e.g. designer, generated, etc.
* Do organise namespaces with a clearly defined structure.
* Vertically align curly brackets.
* Do declare all member variables at the top of a class, with static variables at the very top.
* Do use singular names for enums. Exceptions: bit field enums.
* Do not explicitly specify a type of an enum or values of enums (except bit fields).
* Do not suffix enum names with "Enum".


For each of these statements, they include a justification for it, and examples of what complies and what doesn't, including exceptions where relevant.


Personally, I find this set of conventions to be a good one that before reading the linked article I pretty much adhered to anyway, for the most part at least. Might be the first set of C# standards I've read through so far here, but it's looking to be a pretty strong candidate to me.

## Microsoft's C# coding conventions

Microsoft has published online its [C# coding conventions/programming guide](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions):

### Naming conventions

* In short examples that don't include using directives,use namespace qualifications. If you know that a namespace is imported by default in a project, you don't have to fully qualify the names from that namespace. Qualified names can be broken after a dot (.) if they are too long for a single line.
* You don't have to change the names of objects that were created using the Visual Studio designer tools to make them fit other guidelines.

### Layout conventions

* Use the default Code Editor settings (smart indenting, four-characters indents, tabs saved as spaces).
* Write only one statement per line.
* Write only one declaration per line.
* If continuation lines are not indented automatically, indent them one tab stop (four spaces).
Add at least one blank line between method definitions and property definitions.
Use parentheses to make clauses in an expression apparent.

### Commenting conventions

* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) and the comment text.
* Do not create formatted blocks of asterisks around comments.

### Language Guidelines

#### String Data Type

* Use string interpolation to concatenate short strings.
* To append strings in loops, especially when you are working with large amounts of text, use a StringBuilder object.

#### Implicitly Typed Local Variables

* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.
* Do not use var when the type is not apparent from the right side of the assignment.
* Do not rely on the variable name to specify the type of variable. It might not be correct.
* Avoid the use of "var" in place of "dynamic".
* Use implicit typing to determine the type of the loop variable in for and foreach loops.

#### Unsigned Data Type

* In general, use "int" rather than unsigned types. The use of "int" is common throughout C#, and it is easier to interact with other libraries when you use "int".
* Use the concise syntax when you initialise arrays on the declaration line.

#### Delegates

* Use the concise syntax to create instances of a delegate type.

#### try-catch and using Statements in Exception Handeling

* Use a "try-catch" statement for most exception handling.
* Simplify your code by using the C# "using" statement. If you have a "try-finally" statement in which the only code in the "finally" block is a call to the Dispose method, use a "using" statement instead.

#### && and || Operators

* To avoid exceptions and increase performance by skipping unnecessary comparisons, use "&&" instead of "&", and "||" instead of "|" when you perform comparisons.

#### New Operator

* Use the concise form of object instantiation, with implicit typing.
* Use object initialisers to simplify object creation.

#### Event Handling

* If you are defining an event handler that you do not need to remove later, use a lambda expression.

#### Static Members

* Call static members by using the class name: "ClassName.StaticMember". This practice makes code more readable by making static access clear. Do not qualify a static member defined in a base class with the name of a derived class. While that code compiles, the code readability is misleading, and the code may break in the future if you add a static member with the same name to the derived class.

#### LINQ Queries

* Use meaningful names for query variables.
* Use aliases to make sure that property names of anonymous types are correctly capitalised, using Pascal casing.
* Rename properties where the property name in the result would be ambiguous.
* Use implicit typing in the declaration of query variables and range variables.
* Use where clauses before other query clauses to ensure that later query clauses operate on the reduced, filtered set of data.
* Use multiple "from" clauses instead of a "join" clause to access inner collections. 

Microsoft's standards seem a lot more comprehensive than Dotfactory's in terms of what is covered by their standards, though their use of examples and sample code for each convention is much less extensive. That said, there are a number of instances where instead of providing an example, they link to another webpage that no doubt expands upon the linked term. 


In terms of what we would use, there will probably be portions (e.g. LINQ Queries) that will be irrelevant to us for this project. Furthermore, there is some stuff (e.g. the use of implicit types over explicit types in a range of cases) that is not appealing (at least, to me) for one reason or another. If we want to use Microsoft's C# standards, those unappealing areas would need to be discussed so we agree on what to comply with and what rules we have good reason to bend. Though if we do use Microsoft's conventions, they would at least be very comprehensive.