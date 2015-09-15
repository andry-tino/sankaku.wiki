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

### 1. Getting the AST
_sankaku_ is able to retrieve the AST from your ScriptSharp JavaScript files.