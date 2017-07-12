# redux-act

https://github.com/pauldijou/redux-act

## What we like

* It has a lot of helpers for more "meta" operations on reducers.
* It does not provide a way to structure your store, just different ways to write it.

## What we don't like

* It's not a minimal abstraction. You have to know redux-act in order to work on a project that uses it.
* Writing reducers with descriptor objects hurts composition and code reuse (e.g. you can't respond identically to different action types)
* It is more of a helper library, it does not provide structures

# reduxsauce

https://github.com/skellock/reduxsauce

## What we like

## What we don't like

* The idea of mapping actions to specific reducers is premature optimization and precludes a lot of perfectly valid patterns.
* `resetReducer` on a classical reducer with a switch is just `default: return myReducer()`