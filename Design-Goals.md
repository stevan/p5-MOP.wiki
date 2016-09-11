__Use as many existing features of Perl as possible__

The less code we have to write the better, Nuff Said. 

__Do as much as possible at compile time to make things easy (and cheap) at runtime__

The construction protocol for `mop::object` is a good example of this. It expects that by runtime you have already "compiled" all the necessary meta information into the package, specifically the `%HAS` variable. This is because it wants be able to read all meta information using just package stash/glob operations only.
