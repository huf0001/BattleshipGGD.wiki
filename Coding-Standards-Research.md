# Coding Standards Research

We should have enough C# coding standards listed below to choose from for this project. There is a lot of overlap in what they each recommend, and, I think, little to no disagreement between them over any particular matter (or at least not that I can think of off the top of my head). Whichever we decide to go with, they're all pretty good, though the one we decide on should be discussed in terms of any conventions we disagree with and what to do in any such instances.

## DoFactory's C# coding standards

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

Microsoft's standards seem a lot more comprehensive than DoFactory's in terms of what is covered by their standards, though their use of examples and sample code for each convention is much less extensive. That said, there are a number of instances where instead of providing an example, they link to another webpage that no doubt expands upon the linked term. 


In terms of what we would use, there will probably be portions (e.g. LINQ Queries) that will be irrelevant to us for this project. Furthermore, there is some stuff (e.g. the use of implicit types over explicit types in a range of cases) that is not appealing (at least, to me) for one reason or another. If we want to use Microsoft's C# standards, those unappealing areas would need to be discussed so we agree on what to comply with and what rules we have good reason to bend. Though if we do use Microsoft's conventions, they would at least be very comprehensive.

## C# Coding Standards and Naming Conventions published by github user ktaranov

Github user "ktaranov" has published [a set of C# standards and conventions](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md). He starts of his entry with a table of SQL server object names, with recommendations for notation, length, prefix/suffix, etc. At the end of his entry he lists a number of official references that he presumably based his standards on: [MSDN General Naming Conventions](http://msdn.microsoft.com/en-us/library/ms229045(v=vs.110).aspx); [DoFactory C# Coding Standards and Naming Conventions](https://www.dofactory.com/reference/csharp-coding-standards) (which I noted above); [MSDN Naming Guidelines](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-1.1/xzf533w0(v=vs.71)); and [MSDN Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/index). From these, he recommendeds the conventions DoFactory lists, as well as the following additions:

* Do not use "Flag" or "Flags" suffixes in enum type names.
* Do use suffix EventArgs at creation of the new classes comprising the information on event.
* Do name event handlers (delegates used as types of events) with the "EventHandler" suffix.
* Do not create names of parameters in methods (or constructors) which differ only the register.
* Do use two parameters named "sender" and "e" in event handlers. The sender parameter represents the object that raised the event. The sender parameter is typically of type "object", even if it is possible to employ a more specific type.
* Do use suffix Exception at creation of the new classes comprising the information on exception.


These standards pretty much seem to only add some extra naming conventions to the standards provided by DoFactory, and as they seem unlikely to be too relevant to the code we're working on, I doubt we'd bother with those additions over just what DoFactory recommends. However, we can choose this set of standards if we feel it would be useful and appropriate.

## C# Coding Standards and Best Programming Practices according to T Manjaly

In 2004, Code Project contributor T Manjaly published [an article outlining a set of coding standards for C#](https://www.codeproject.com/Articles/8971/C-Coding-Standards-and-Best-Programming-Practices) that comprised the following:

### Naming Conventions and Standards

* Use PascalCase for class names and method names.
* Do not use Hungarian notation to name variables.
* Do not use abbreviations. Use "name" over "nam", "address" over "addr", etc.
* Do not use single character variable names like "i", "n", "x", etc. Use names like "index" and "temp". One exception is variables used for iterations in loops.
* Do not use underscores in variable names.
* Namespace names should follow the standard pattern: "<company name>.<product name>.<top level module>.<bottom level module>".
* File names should match with class names.
* Use TAB for indentation.
* Comments should be in the same (horizontal) level as the code.
* Curly braces should be in the same (horizontal) level as the code outside the braces.
* Use one blank line to separate logical groups of code.
* Use one blank line between each method.
* Curly braces should be on a separate line to "if", "for", etc.
* Use a single space before and after each operator and brackets.

### Good Programming Practices

* Avoid having too-large files. If a file has over 300-400 lines, consider splitting it into multiple files and classes.
* Avoid over-long methods; methods should typically be up to 25 lines long. If it has more, consider splitting it into multiple methods.
* The method's name should say what it does. Don't use misleading names.
* If the method name is obvious, there is no need for documentation explaining what it does.
* Methods should only do "one job". Don't combine multiple jobs into one method, even if the jobs are small.
* Use the C# or VB.NET specific types, rather than alias types defined in the "System" namespace.
* Don't hard code numbers; use constants.
* Don't hard code strings; use resource files.
* Avoid using many member variables.
* Declare local variables and pass them to methods instead of sharing a member variable between methods. Sharing means it's hard to track who changed the variable and when.
* Use enum wherever required. Don't use numbers or strings to indicate discrete values.
* Don't make member variables public or protected. Keep them private and expose public/protected properties.
* Don't use absolute file paths; use relative file paths.
* In the program start-up, do a "self check" to ensure all required files, dependencies, and database connections are available in the expected locations; alert the user of any related problems.
* If a configuration file is not found, the program should create one with default values.
* If a wrong value is found in the configuration file, throw an error or give an error message outlining what the correct values should be.
* Error messages sent to the user should be short, friendly, helpful (i.e. point the user in the right direction towards solving the problem) and intelligible to users (i.e. not gibberish error codes).
* Log the actual error with all information possible, so as to help in diagnosing problems.

### Comments

* Don't write comments for every line of code or every variable declared. Meaningful names will make code readable and commenting less prevalent.
* If the code is not clean, simple, or particularly readable, document it appropriately.
* Do a spell check on comments, and ensure proper grammar and punctuation are used.

### Exception Handling

* Never catch an exception and do nothing; if you hide an exception, you'll never know if it happened or not.
* When exceptions occur, give users a friendly message, but log the actual error with as much detail as possible.
* Catch only specific exceptions, not generic ones. For general exceptions, leave them open and let the program crash; this will help find most of the errors during development.
* Do not write "try-catch" in all your methods, but only where a specific exception could occur.
* Don't write very large "try-catch" blocks; split it up into "try-catch"'s enclosing only the specific piece of code, so as to help find the code generating the exception. This will help you give specific error messages to the user.
* You may write your own custom exception classes for your application where necessary, but don't derive them from the base class "SystemException". Instead, inherit from "ApplicationException".


These conventions also strike me as sensible and suitable for our use, with a lot of overlap between these, and Microsoft and DoFactory's standards. If we don't use either of those, this one could be the one we decide to use.