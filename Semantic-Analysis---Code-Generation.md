# Visitor Pattern
Semantic analysis and code generation is done by traversing the AST using the [visitor pattern](https://en.wikipedia.org/wiki/Visitor_pattern). In order to perform high-level logic on each pass, visitors are created in the form of a plugin. To facilitate modification to plugin logic without recompiling, plugins exist in the form of python modules. The visitor order is determined lexicographically by the visitor file name.

# Visitor Specification
Adding visit functions for particular AST nodes is a matter of function naming. Visit functions should be named in the form of 

```python
def visitorder_nodeid(node):
    # ...
```

## Node ID
NodeID's in function names should correspond to the annotations used in the grammar specification during [syntax analysis](https://github.com/MatthewChrobak/GC-Toolchain/wiki/Syntactic-Analysis).

## Visit Order
AST nodes can have 0 to N child-nodes. As a result, only two visit orders are supported: [preorder](https://en.wikipedia.org/wiki/Tree_traversal#Pre-order_(NLR)), and [postorder](https://en.wikipedia.org/wiki/Tree_traversal#Post-order_(LRN)).

# Helper Functions/Objects
During AST traversal, various helper functions/objects are passed to the plugin to be able to construct and extract semantics.

## Node
Available during semantic analysis and code generation to extract and embed information in AST nodes.
```python
def inorder_function(node):

    # Check if child-nodes exist.
    if node.Contains("key"):
        # ...

    # Extract existing node value by key.
    value = node["existing-key"]

    # Embed new node value by key.
    node["new-key"] = "value"
```

## Log
Available during semantic analysis and code generation to print information.
```python
def inorder_function(node):
    # Write to the verbose channel.
    log.WriteLineVerbose("...")

    # Write to the error channel.
    log.WriteLineError("...")
```

## Symbol Table
Available during semantic analysis and code generation to construct and retrieve symbol tables.
```python
def inorder_function(node):
    # Check if symbol table exists by id.
    if symboltable.Exists("symbol_table_id"):

        # Gets or creates symbol table by id.
        table = symboltable.GetOrCreate("symbol_table_id")

        # Checks if table contains row where row[column] == value.
        if table.RowExistsWhere("column", "value"):
            # ...

        # Checks if table contains row where row[column1] == value1 && row[column2] = value2.
        if table.RowExistsWhere("column1", "value1", "column2", "value2"):
            # ...

        # Creates new row in the table.
        row = table.CreateRow()

        # Extract / embed existing and new data in the row.
        value = row["existing-id"]
        row["new-id"] = "value"
```

## Instruction Stream
Available during code generation.
```python
def inorder_function(node):
    # Appends instructions to a stream with or without a trailing new line.
    instructionstream.Append("...")
    instructionstream.AppendLine("...")
```

# Post-Traversal Build Script
After the visitor plugins finish running, the instructionstream will be exported to a file. A powershell script can be executed afterwards to do any post-traversal manipulation to the instructionstream. An example usecase for this build script would be to convert IR to an executable file.