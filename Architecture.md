The project is written in Javascript and performs conversion using a specific approach. Here we do not detail the conversion process, instead we provide a wider picture of it from a design perspective.

## In general
When working on conversion from one format to another, parsing is involved. Typically we have two approaches:

- A **syntax-oriented** approach which takes advantage of the Abstract Syntax Tree ([AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree)) of the source and navigates it. This approach also includes the possibility to use [Syntax directed translation](https://en.wikipedia.org/wiki/Syntax-directed_translation).
- A **pure text approach** which navigates through the source file and uses [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression) to match content and try to locate interesting areas to act on.

Project _sankaku_ uses an hybrid approach to perform the conversion. It both uses the AST and the source files of your ScriptSharp project.

## AST-driven parts localization vs Regex-driven extraction
When performing the conversion process, the idea is to have an easy to follow algorithm. So the approach maximizes simplicity over speed or memory which are not quantities we want to optimize since _sankaku_ is not a project involving frequent activities, but a once-only task.

The conversion is carried out thanks to these two tasks (in order):

1. Localizing (in the source code) syntax structures via the AST.
2. Detecting useful piece of information inside syntax structures via Regex.

### Why a non-hybrid approach would be bad
Following a pure AST-oriented approach or a full text one would not be simple because:

- Given the complexity of the AST being returned, it is difficult to get all required information on types from the same AST. Browsing it across all possible branches leads to complex algorithms.
- Using regexes on the full source would cause the project to implement and maintain difficult regular expressions. Also, given the [CFG](https://en.wikipedia.org/wiki/Context-free_grammar) nature of Javascript, regular expression would not be able to capture required information (being tools limited to regular grammars).

So the benefit here is to have **simple regexes** via **AST-driven source extraction** practice, used to identify parts of the source where a regex can act simply and safely.