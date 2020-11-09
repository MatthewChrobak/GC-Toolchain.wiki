# CLR Construction
The CLR parser is constructed using a variant [context-free-grammar](https://en.wikipedia.org/wiki/Context-free_grammar) given in a configuration file.

## Productions
Productions are a collection of rules defined by a non-terminal. Non-terminals in the grammar correspond to the names of tokens.

The CFG
```
A -> A a
A -> b
A -> a
```
is equivalent to
```
#production A
$A a
a
b
```

The language defined in the configuration file is a varient of a context-free-grammar. Epsilon is not a semantically recognized symbol. The only epsilon productions allowed in the grammar are productions where the non-terminal produces epsilon. This transition is expressed via header annotation.

The grammar
```
S -> a
S -> Ɛ
```
is identical to 
```
#production S epsilon:true
a
```

## Token Blacklist
While parsing a source file, certain symbols may be present that should otherwise be ignored. Some programming languages do not take into consideration whitespace between tokens, but others do. To allow for this flexibility, your syntax configuration file can specify which types of tokens should be discarded prior to parsing. 

```
#blacklist
whitespace
comment
```

## Production Transformation
Prior to CLR state generation, the productions are transformed into their epsilon-closure.

The grammar 
```
A' -> a B a
A' -> b A b

A -> A a
A -> Ɛ

B -> B b
B -> Ɛ
```

gets transformed into 
```
A' -> a a
A' -> a B a
A' -> b b
A' -> b A b

A -> A a
A -> a

B -> B b
B -> b
```

## State and Table Generation
The transformed productions are used to generate CLR states, which get used to generate a CLR parsing table. The resulting table and states are present in the compilation report, as well as the parsing trace done if a source program is present.

# AST Construction
The program AST is constructed dynamically at parse time. Annotated entries in the grammar are constructed into AST nodes and paired for every reduce action, while un-annotated entries are not. 

## Grammar Annotation
Certain types of symbols in the grammar offer a particular type of syntax that allow for more precise parsing, but not all of these symbols should be considered throughout the semantic-analysis and code generation. Curly braces, for example, are a simple example of this.

### AST Node Retention Problem
Consider a program of the form:
```CSharp
class Person {

}
```

The grammar to parse such a structure would look like

```
#blacklist
whitespace

#production class
class id { }
```

If all tokens would be stored in the AST, parsing would yield an AST which (in JSON format) would look like
``` JSON
{
    "class" : { "content" : "class" },
    "id" : { "content" : "Person" },
    "{"  : { "content" : "{" },
    "}"  : { "content" : "}" }
}
```

### Solution
To only retain the important information in this class structure, we annotate the symbols in the production rule which we want to retain with a name.

The grammar
```
#blacklist
whitespace

#production class
class id:class_name { }
```
would give us
```
{
    "class_name" : { "content" : "Person" }
}
```

## Collections
The name does not have to be unique. If the same name exists, a collection will be created under the name.

To parse a program with exactly two classes, you would have a grammar of the form
```
#blacklist
whitespace

#rule start
S

#production S
$class:classes $class:classes

#production class
class id:class_name { }
```

would result in an AST (again, in JSON form)

```
{
    "classes": [
        {
            "class_name" : { "content" : "Person" }
        },
        {
            "class_name" : { "content" : "Person" }
        }
    ]
}
```

## Infinitely Large Collections
Most programs don't contain the same number of classes. In order to parse these types of programs successfully, we need productions which allow for multiple classes.

```
#blacklist
whitespace

#rule start
S

#production S epsilon:true
$class:classes $S

#production class
class id:class_name { }
```

But this grammar would only retain the first class since technically the remaining classes are defined in the $S production. Annotating this $S production won't solve the problem. For each subsequent class, the AST node for that class would be wrapped in additional JSON object layers. You would end up with an AST that looks like

```
{
    "classes" : [
        {
            "classes" : [
                {
                    "classes" : [ ... ]
                },
                {
                    "class_name" : ... 
                }
            ]
        },
        {
            "class_name" : ...
        }
    ]
}
```

To remove this object wrapping, use the inline annotation to denote that the contents of the AST node should be brought up to its parent.

```
#blacklist
whitespace

#rule inline
^

#rule start
S

#production S epsilon:true
$class:classes $S:^

#production class
class id:class_name { }
```

results in an AST (in JSON notation)

```
{
    "classes" : [
        {
            "class_name" : { ... }
        },
        {
            "class_name" : { ... }
        },
        {
            "class_name" : { ... }
        },
        ...
    ]
}
```