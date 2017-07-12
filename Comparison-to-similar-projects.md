# redux-act

https://github.com/pauldijou/redux-act

## What we like

* It has a lot of helpers for more "meta" operations on reducers.
* It does not provide a way to structure your store, just different ways to write it.

## What we don't like

* It's not a minimal abstraction. You have to know redux-act in order to work on a project that uses it.
* Writing reducers with descriptor objects hurts composition and code reuse (e.g. you can't respond identically to different action types)
* It is more of a helper library, it does not provide structures
