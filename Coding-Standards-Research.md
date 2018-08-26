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


* Naming conventions
** Test