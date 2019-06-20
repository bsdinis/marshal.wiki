`marshal` is implemented in python3.

The implementation is **prototypical**. See Future Directions for more on that.

There are 3 core modules:
* `scanner`
* `ast`
* `visit`

The `scanner` implements a very basic tokenizer. The return from the scan function is a nested list, wherein each statement (typically something terminating in `;`) is a list, the same being true for braced sections and parenthesized expressions. This is definitely not ideal, and was pretty much hacked together.

The `ast` creates and separates nodes, which make for the bulk of the work.
There are 6 types of nodes:
* types : types that need to be instantiated
* typedefs : simple type definitions
* structs : the structures that need to be instantiated
* functions: the functions to generate
* includes: C preprocessor includes that need to be propagated
* definitions: C preprocessor macros that need to be propagated

Note that macros need to be in one line, and the types field is filled with the necessary type instantiations required by other elements (namely structs and functions).

The `visit` module implements three visitors, that receive the AST:
* `visit_c_code` : generates the C function definitions
* `visit_c_header` : generates the header declarations
* `visit_c_prot` : generates the static prototype declarations

The `marshal` script parses the options, scans the input files, generates the corresponding AST and generates code as required, using the visitor `generate` method.

**NOTE**: this is not good design, it's good enough; see Future Directions for more on this.