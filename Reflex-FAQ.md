### Does Reflex work with Haste?

Not at this time.  Reflex does not currently work with Haste because Haste does not support weak references which are crucial to implementing the reflex FRP semantics efficiently.

References:

https://github.com/reflex-frp/reflex-dom/issues/86#issuecomment-241418181

### Why doesn't Dynamic have Functor/Applicative/Monad instances

Reflex is scheduled to get these instances in version 0.5.  As of this writing the implementation is mostly complete and is undergoing final polish and testing before release and is currently available on github in reflex's develop branch.