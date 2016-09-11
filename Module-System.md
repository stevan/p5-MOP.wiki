This proposal introduces the idea of a `module` to Perl as a first class citizen. 

## What is a `module`?

A `module` is an extension of the concept of a `package` in Perl.

A `module` has built in mechanisms for exporting functions, no `Exporter.pm` module 
needed. (NOTE: this should basically be the Importer spec)

A `module` can be marked as closed. This makes the module read-only, allowing for 
the perl compiler to perform optimizations, etc. (hand-wave)

A `module` has a finalization step. It is possible to add finalizer hooks that will 
run in the next available `UNITCHECK` phase, but unlike `UNITCHECK` they are package
specific and run in FIFO order.

A `module` also extends the set of `our` variables which have special meaning to 
include the following:

### $VERSION

This is already special for `package`, but in a `module`, it is required.

### $AUTHORITY

This is borrowed directly from Perl 6, for now please refer to that for any questions
regarding this variable. It is optional. 

