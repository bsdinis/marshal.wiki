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
ssize_t func_resp_sz(uint8_t code); // get the response size for a specific command code
int func_parse_exec(uint8_t *cmd, ssize_t); // parse the command buffer and dispatch the handler with the correct arguments
int resp_parse_exec(uint8_t *resp, ssize_t); // parses the response, dispatching the handler
```

For a specific command, several functions and constants are generated.
Take for example, the following command:
```C
long f(double d, char c);
```

The following is generated:
```C
uint8_t const func_f_code = 1;
ssize_t const func_f_sz = sizeof(uint8_t) + sizeof(double) + sizeof(char);
ssize_t const resp_f_sz = sizeof(uint8_t) + sizeof(long));
typedef int (* func_f_handler_t)(uint32_t, double, char);
typedef int (* resp_f_handler_t)(uint32_t, long);
int func_f_register(func_f_handler_t);
int resp_f_register(resp_f_handler_t);
int func_f_marshal(uint8_t *, ssize_t sz, uint32_t ticket, double d, char c);
int resp_f_marshal(uint8_t *, ssize_t sz, uint32_t ticket, long);
```

This may seem a lot, but in fact, you need only use the `_register` functions one each, at initialization, so that the correct handlers are called, and the `func_f_marshal` should be called, after a buffer of size `funf_f_sz` has been allocd, with the arguments at the end.

Note that there is an inserted element: the ticket; this is given by the client to identify a function call. The server may use it for bookkeeping and so can the client --- this way, we solve a lot of problems. 

Note that, barring some esoteric situations, you probably don't need to use:
* the type definitions
* the function code
* the the response size constant

However, they are shown to the user for simplicity and flexibility.

So, we have the functions, how should we use them?

First, remember to adequately register your handlers, both on the caller and on the receiver.

On the caller, you should have in your event loop (or equivalent) a call to `resp_parse_exec` on incoming messages. On the executor, a call to `func_parse_exec` should be made.

On the caller, alloc a buffer with the necessary space and call the marshal function, then you can send (by your own means) that message to the executor.

When the executor is ready to reply, a buffer with the necessary space for the response should also be allocated and marshalled.

That is (basically) it.
## The Anatomy of a `.m` file
An `.m` file can have four types of instructions, all reminiscent of C code.
The first two are boring: type instantiations and type definitions.

Example:
```C
double;
typedef int bool;
```

Here, the `double` marshaling functions are generated. Note that, right now, those are static functions, so, probably useless. The use case they do have is the following: if there is a bug in `marshal` and, for some reason, not all the type functions are being generated, you can force the compiler to do this.

The typedef is propagated, allowing your typedefs to be known to the marshaling code.

Slightly more interesting are struct definitions. They can use the typedef syntax or not, but a typedef is always generated. This means that:
```C
struct point {
  int x;
  int y;
}
```

Generates:
```C
typedef struct point {
  int x;
  int y;
} point;
```

The most interesting type of declaration is the function call. You define the functions as C code and the necessary functions are generated (as we've seen).

## Compiler Options
If you run `marshal -h` you can get all the options.
```
   usage: marshal.py [-h] [-H [header.h]] [-c [source.c]] [-p] [-n namespace]
                  [interface.m [interface.m ...]]

Marshal Compiler

positional arguments:
  interface.m    marshal source files

optional arguments:
  -h, --help     show this help message and exit
  -H [header.h]  generate C header code; optionally generates a specific .h
                 file
  -c [source.c]  generate C source code; optionally generates a specific .c
                 file
  -p             generate function prototypes for the C file
  -n namespace   prefix all public facing functions with namespace_ ; the
                 default is the name of the file (minus extension)
```

If a `code.m` file is provided, the `code.h` and `code.c` files are generated, unless the `-H` or `-c` flags are given with the positional value. 

By default, all three targets are generated. However, if any target is specified, the others are ignored.

## Advanced Usage
`marshal` accepts code from stdin.
This means that if you just need a small snippet (say, the header declarations), you can just run `marshal -H`, type your code, close the stream with Ctrl-D, and the corresponding declarations will be outputted (alternatively, a file could have been specified).

Another neat usage is inside an editor. Specifically, in `vi/vim`, you can type your `marshal` code, visually select and then call the marshal compiler (in this case, to generate the function prototypes) on that selection:
```vim
:! marshal -p
```
