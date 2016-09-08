Perl Object Orientation is a Design Pattern

This is to say that OO in Perl is really a set of agreed upon conventions such as; 

* methods just being subroutines within a given package
* inheritance being simply putting strings (package names) into a magic array named `@ISA`

Neither of the above required new functionality to be added to the Perl language, which was something I liked and tried to follow in this design.

My proposal is to add to the list of magic variables with;

* `%HAS` – this contains a key for every slot expected in the instance, the value associated with that key is a CODE reference which can be called to provide a default value for the slot.
* `@DOES` – much like `@ISA` this would contain strings (package names) to be composed in as a role

