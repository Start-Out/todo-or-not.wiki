# Quick Start

Get started by [installing todoon with pip!](https://pypi.org/project/todo-or-not/) Once you have todoon installed, you can run it "right out of the box" but it's strongly recommended that you initialize a .todo-ignore file as there can be a lot of files in your project directory that you might not be interested in maintaining (at least ignore '.git' please!)

## Hit Detection

todoon attempts to parse the comments in your code based on its file extension, see [this bit of code](https://github.com/Start-Out/todo-or-not/blob/1f29665af74936abcbfe59dccb3d3135dbc2d1b5/todo_or_not/todo_grammar.py#L11) to see how that works. It will always "fall back" on the C language's comment strings (`//` for line comments and `/* lorem ipsum */` for block comments) in case it doesn't know your file extension.

Any instance of the words "todo" or "fixme" (case-insensitive) in a line comment triggers a Hit. To ignore a line comment that contains a known TODO/FIXME string, add the following anywhere on the line:

```
todoon
```

For example, the following code:

```python
# Update the todo list with one item  # todoon
def add_to_todo_list(x):
  list.append(x)  # TODO Add additional validation
```

will result in only one Hit: `list.append(x)  # TODO Add additional validation`. Notice that the string 'todo' is in the comment above the function's signature, but it did not trigger a Hit.

> [!WARNING]
> Known Issues: 
> - [The grammar does not take into account when a line comment token is in a string](https://github.com/Start-Out/todo-or-not/issues/339). For example, the following would trigger a Hit: `print("The # of todo comments in this Python code is", n)`
> - Block comments are not yet implemented

## Basic Use

The command `todoignore-util` with the -p (arguments are paths) and -c (create a new file if one doesn't exist) used below with a function that collects all the hidden files and folders in the working directory should be a good start for your .todo-ignore file.

> TODO untested
 
```bash
pip install --upgrade todo-or-not
todoignore-util -pc $( ls -a | grep "^\.[^.]" )
todoon
```

## No Filter

This mode is not usually recommended! Use this if you are sure you don't have a large amount of files in the directory, because it will scan everything! 

```bash
pip install --upgrade todo-or-not
todoon --force
```

## Generate Issues

Generate all the issues found in the project that haven't already been generated (
assumes [issues environment](#issues) is set up correctly and a .todo-ignore is in place)

```bash
gh auth login 
todoon --silent --issue 
```

