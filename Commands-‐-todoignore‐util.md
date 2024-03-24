# `todoignore-util`

## Usage

```bash
'''

  Small utility for generating a .todo-ignore file

'''

Arguments:
  [SOURCES]...    [required]

                  When the option `-p` is specified (or when no option is specified), SOURCES are treated 
                  as paths to files whose contents will be added to the .todo-ignore file.
              
                  When the option `-t` is specified, SOURCES are treated as lines of text to be added to 
                  the .todo-ignore file.  

                  
Options:
  -c, --create / -u, --update     Whether to create a new .todo-ignore file or
                                  update an existing one  [default: create]
  -t, --source-text / -p, --source-paths
                                  Whether to treat SOURCES as text or as file
                                  paths.  [default: source-text]
  --help                          Show this message and exit.
```
