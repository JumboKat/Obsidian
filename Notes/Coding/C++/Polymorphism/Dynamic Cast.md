A **dynamic cast** is a cast from a base pointer to a derived pointer that is only verified at runtime instead of than compile time. 

While virtual functions let you act on an object according to its real type, the pointer's own type is itself normally fixed at compile time.

With a C-style cast (e.g. `(Pointcol*) adp`, the compiler trusts that adp points to a valid object type (e.g. a descendent class). However, if `adp` points to a `Point`, you get undefined behaviour. A `dynamic_cast` checks the object's real type at the time of execution. 

There are two stages of checking:
1. **At compile time**: the compiler only checks if the conversion is plausible, i.e. `Pointcol` is derived from `Point`. Casting to an unrelated class would be rejected.
2. **At runtime**: checks whether `adp` points to an object of type `Pointcol` (or its descendent). 

`dynamic_cast` only succeeds if the pointed object exactly matches the target type, or is a type derived from it. If it fails, it returns 0 or `nullptr` for pointers , and references (throws `std::bad_cast` exception since there is no null reference).