`marshal` is actually quite flexible. The main goal is to avoid unnecessary typing. In this page an overview of the different use cases are laid out:

* Simple Usage
  * The Anatomy of a `.m` file
* Compiler Options
* Advanced Usage

***

# Simple Usage

Its intended, general, workflow is the following:
* Create a `.m` file, where you define your interface. Let's imagine this file is named `test.m`
* Compile with `marshal test.m`. This will generate two files, `test.h` and `test.c`.
* You can now used the functions defined in the `.h` to marshal your arguments and unmarshal your replies.

For each command you define, a series of helper functions for the marshaling and unmarshaling are generated. Besides, some high level functions are generated to. They are:

```C
ssize_t func_resp_sz(uint8_t code); // tells you the size of the response based on the commands code
int func_parse_exec(uint8_t *cmd, ssize_t); // parse the command buffer and dispatch the handler with the correct arguments
int resp_parse_exec(uint8_t *resp, ssize_t); // parses the response, dispatching the handler
```

## The Anatomy of a `.m` file

## Compiler Options

## Advanced Usage