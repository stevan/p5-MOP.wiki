[[Object Orientation in Perl is just a Design Pattern]]

In particular two parts of the Perl object system ...

* methods just being subroutines within a given package
* inheritance being simply putting strings (package names) into a magic array named `@ISA`

Neither of the above required new functionality to be added to the Perl language, which was something I liked and tried to follow in this design.

My proposal is to add to the list of magic variables with;

* `%HAS` – this contains a key for every slot expected in the instance, the value associated with that key is a CODE reference which can be called to provide a default value for the slot.
* `@DOES` – much like `@ISA` this would contain strings (package names) to be composed in as a role

Then to establish some conventions such as;

* predeclared subroutines are treated as abstract methods
* standard instance creation protocol
    * most easily done with a common base class (`mop::object`) 
 


