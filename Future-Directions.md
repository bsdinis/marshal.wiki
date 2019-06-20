Here are the intended future directions:

## Re implementation
As it should be clear by now, this is a hack.
Python is not great for this, and **this compiler is a prototype**.

One idea is to re-implement in Go. The reasoning is the following:
* The inbuilt concurrency model allows for a cute situation: you can spawn the lexer and the parser as go-routines and the lexer emits tokens to the parser, who generates the AST
* This makes for a good exercise in Go
* Go is fun, and I need to learn it

## Arrays
Kind of tricky, but should be relatively easy to do if the length is known at compile time (similar semantics to C having real arrays if they are wrapped by a struct).
Very useful (namely for passing around bytes).

## Unions
Unions are tricky. It is non-obvious how to implement this. But it would be nice.

## Enums
Enums are probably feasible, in the same spirit as the typedefs are now being done.

## C++ compatibility
This is relatively easy (spit 'extern C' around)

## C++ generation
This is different. It implies modelling the problem in idiomatic C++, or at least wrapp the current C implementation in idiomatic C++. Not a priority.

## Nameless arguments
Right now, there are no default names for the arguments. This is needed if the function interface comes without argument names.

## Function Call ID
This is a tricky one.
Basically the problem comes as following: when a call is made, the executor may (and probably will) receive multiple calls to the same function, by different callers. It becomes non-trivial to the executor to route the responses. Similarly, the caller may call the same function on different executors, which also makes it hard to understand what responses are responding to.

Especially if the functions on the executor execute in an asynchronous model (ie: the handler simply registers that there is work to be done, and that is postumally handled).

To some extent, this is a user-level problem, and can be solved in different ways. At the top of my head:
* The caller maintains a map of executors to a list of functions codes.  When it receives a response from a specific peer, it parses it and matches on that list
* The executor maintains a similar scheme, with clients and functions. It remains to be figured out which client called what. One way is to include a client id on the function call.

## Namespaces
If a peer is running two interfaces, it probably has two `.m` files. It is necessary to differentiate the two. This is currently being done. Either the basename for the file is used or a specified argument or (if the code coms from stdin) there is no namespace.
**Note**: in the re-implementation, add a `namespace` keyword. Either a value is assigned and sets the namespace for that file or C++-style namespaces are used.

# Conclusion

There is a lot of work to do.
Critical work is:
* Function Call ID

Without this, the language is broken.

The re-implementation will probably happen somewhere during Summer '19
Easy additions, such as C++ compatibility and Enums, will probably be pushed to after the re-implementation.

Hard, but non critical problems, such as C++ generation and Unions, will be in the back-burner.