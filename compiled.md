
# Running Compiled Binaries

It is also possible to manually compile swift files. To do this, we use the `swiftc` command:

```bash
$ cd /path/to/program/
$ swiftc myprogram.swift
```

This will create an executable binary of the same name (here it would be `myprogram`) in the same directory.

## Other Options

- Specify a custom executable name:  

    ```bash
    $ swiftc myprogram.swift -o anothername
    ```

- Compile multiple source files together into one executable:

    ```bash
    $ swiftc main.swift constants.swift helperfuncs.swift -o myexecutable
    ```

    > Note:  
    > If compiling multiple files into one executable, you will need a 
    > main.swift file so that your program will have an insertion point. 
    > It may be best to use Xcode while working with a larger project 
    > as you will gain multiple advantages (specifically Code Completion).
