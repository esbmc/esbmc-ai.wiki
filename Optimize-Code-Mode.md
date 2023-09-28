Optimize Code Mode is an experimental new mode added into ESBMC-AI that optimizes functions into smaller, more efficient forms.

# Configuration Options

Currently, there are no configuration options that this mode supports.

# Unsupported C/C++ Language Features

Currently, the following C/C++ language features are not supported by Optimize Code Mode. The list might be incomplete.

* Typedefs: They are not renamed
* Classes
* Primitive Type Pointers \*1
* Primitive Type Arrays   \*1

## Notes
* \*1 Need to come up with strategy of how to expand into `__VERIFIER_nondet_x`, for example, max/min array size, perhaps configurable in config.