The project is written in Javascript and performs conversion using a specific approach. Here we do not detail the conversion process, instead we provide a wider picture of it from a design perspective.

## In general
When working on conversion from one format to another, parsing is involved. Typically we have two approaches:

- A **syntax-oriented** approach which takes advantage of the Abstract Syntax Tree ([AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree)) of the source and navigates it. This approach also includes the possibility to use [Syntax directed translation](https://en.wikipedia.org/wiki/Syntax-directed_translation).
- A **pure text approach** which navigates through the source file and uses [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression) to match content and try to locate interesting areas to act on.

Project _sankaku_ uses an hybrid approach to perform the conversion. It both uses the AST and the source files of your ScriptSharp project.