Object Orientation in Perl is just a Design Pattern
---------------------------------------------------

The mechanisms of OO Perl are few and they all operate off of 
the assumption that users have followed the agreed upon patterns.

- classes are packages
- methods are subs in a package
- `our @ISA` is used to store inheritance relationship
- `bless` is used to attach a reference (instance) to 
   a package (class)
- methods are dispatched using the `->` operator

This proposal aims to add a few more items to the pattern.

- roles are just packages
- role methods are subs that are defined in a package
    - inherited methods are ignored
    - imported subs are ignored
- required (abstract) methods are just pre-declared subs
- `our @DOES` is used to store role relationships
- `our %HAS` is used to store attribute/member/slot 
  information

... and not strictly needed, but very nice to have.

- an absract class is a class which has one or more 
  required methods
- it is possible to close a class/package, which implies
  a promise of no future alteration will be done
