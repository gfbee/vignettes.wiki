# Types

What are the minimal examples driving extensions to the type system and changes to the algorithms?

For the simple symbolic execution: conditional and mutation look straightforward, especially because of lack of subtyping.
* What does the algorithm produce when we mimic those in the pure core lambda calculus?

## Polymorphism

We can ask about the types of `#%app`, `if`, and `set!` as if they were functions, since for typing we don't care that they're not eager by-value. They're each polymorphic, but if used only with non-polymorphic types the type-checking can still work on types as values with a bottom-up evaluation.
* `app`  : (a b ... -> z) a b ... -> z
* `if`   : Boolean a a -> a
* `set!` : a a -> Void

