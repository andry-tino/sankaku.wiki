This page described the steps sankaku goes through to perform the conversion.

## In general
When working on conversion from one format to another, parsing is involved. Typically we have two approaches:

- A **syntax-oriented** approach which takes advantage of the Abstract Syntax Tree ([AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree)) of the source and navigates it. This approach also includes the possibility to use [Syntax directed translation](https://en.wikipedia.org/wiki/Syntax-directed_translation).
- A **pure text approach** which navigates through the source file and uses [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression) to match content and try to locate interesting areas to act on.

Project _sankaku_ uses an hybrid approach to perform the conversion. It both uses the AST and the source files of your ScriptSharp project.

## The conversion process step by step
In order to understand better how _sankaku_ works, we are going through a very simple tutorial which shows, in the big picture, how the conversion is carried on. In our example, we are going to convert this ScriptSharp project:

    Namespace.MyClass = function Namespace_MyClass() {
        var component = new Namespace.Component1();
        component.doStuff();
        this.ready = true;
    }
    Namespace.MyClass.get_instance = function Namespace_MyClass$get_instance() {
        if (Namespace.MyClass._instance == null) {
            Namespace.MyClass._instance = new Namespace.MyClass();
        }
        return Namespace.MyClass._instance;
    }
    Namespace.MyClass.prototype = {
        _ready: false,
    
        get_ready: function Namespace_MyClass$get_ready() {
            return this.ready;
        },
        set_ready: function Namespace_MyClass$set_ready(value) {
            this._ready = value;
            return value;
        },
    
        addElement: function Namespace_MyClass$addElement(element) {
            var component = new Namespace.Component2(element);
            var processed = component.execute();
            return processed;
        },
    
        dispose: function Namespace_MyClass$dispose() {
            this._ready = false;
        }
    }

    Namespace.MyClass.registerClass('Namespace.MyClass', null, ss.IDisposable);
    Namespace.MyClass._instance = null;

### 0. Getting the AST (initialization)
_sankaku_ is able to retrieve the AST from your ScriptSharp JavaScript files. The AST is retrieved from an external process running [Mozilla Spider Monkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey). _sankaku_ will feed the source to the Mozilla JavaScript engine and get the corresponding AST in return.

We do not display the whole AST for the source in this example because it would be just nonsense. Basically what we get back is a JSON file with many information about the source syntax components. _sankaku_ will not use the AST 100%, it is only interested in two very important things:

1. Types of syntax constructs, namely if we are dealing with an expression, a declaration, a binary operation and so on.
2. Locations of syntax constructs in the source, thus the line and column numbers that will allow _sankaku_ to extract the code from source corresponding to a specific syntax construct in the AST.

### 1. Identifying types
Now that _sankaku_ has everything it needs, the first real step is identifying all types in the source, namely:

- Classes
- Interfaces
- Enums

ScriptSharp converts C# code into JavaScript following specific rules. When ScriptSharp parses a C# class, a certain JavaScript output will be generated. Typically all C# types are _registered_ in the final JavaScript code. By locating those statements, _sankaku_ will create a library of all types it needs to locate and assemble in TypeScript during the next steps.

#### Identifying
In our example, _sankaku_ will identify class `Namespace.MyClass` thanks to the class registration statement in the source:

    Namespace.MyClass.registerClass('Namespace.MyClass', null, ss.IDisposable);
    |-----class-----|                                    |     |--interface-|
                                                         |-base-class

The class registration statement will tell _sankaku_ that a class named `Namespace.MyClass` was registered, also it will tell _sankaku_ that that class has no base class but implements interface `ss.IDisposable`!

#### Building the type placeholder library
For every type being identified, _sankaku_ will populate a library of types called the _Type Placeholder Library_ (TPL). Later on, _sankaku_ will add more info to each type placeholder.

A _placeholder_ is basically an internal component which stores information of a type. A placeholder needs to know, for each type, some information. When all information have been collected and inserted in the placeholder, this component will be able to output the corresponding TypeScript representation of that type.

### 2. Collecting type information
Once TPL has been filled, _sankaku_ will iterate each placeholder in the library and perform the following process:

1. Collect, for that type, all related syntax components in the code.
2. Save those syntax components in the placeholder by detecting their types.
3. Process components according to their type.

In our example, class `Namespace.MyClass` has members, _sankaku_ knows that for a class it needs to look for the prototype:

    Namespace.MyClass.prototype = {
        _ready: false,
    
        get_ready: function Namespace_MyClass$get_ready() {
            return this.ready;
        },
        set_ready: function Namespace_MyClass$set_ready(value) {
            this._ready = value;
            return value;
        },
    
        addElement: function Namespace_MyClass$addElement(element) {
            var component = new Namespace.Component2(element);
            var processed = component.execute();
            return processed;
        },
        ...
    }

There it finds `_ready` and knows that the class will have to include a member called `ready`. Also, there are getters and setters:

        get_ready: function Namespace_MyClass$get_ready() {
            return this.ready;
        },
        set_ready: function Namespace_MyClass$set_ready(value) {
            this._ready = value;
            return value;
        }
        ...

_sankaku_ can detect them because there is a specific pattern in the generated JavaScript file by ScriptSharp. So the code for getters and setters will be retrieved and stored in the placeholder for `Namespace.MyClass`.

### 3. Rendering
Once each placeholder in TPL has been augmented with type info, each placeholder will generate an output which represents that type in TypeScript syntax. The way the output is generated depends on the strategy:

- One file will be generated with all TypeScript code in it.
- One file per type will be generated.

## Notes
The overall process will not bring to life to a fully working set of TypeScript files. Manual adjustments might be needed.