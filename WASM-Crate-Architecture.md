## WASMVirtualMachine

The core of the `rustpython_wasm` crate is the `WASMVirtualMachine` class. All
it contains is a single `id` field:

```rust
struct WASMVirtualMachine {
    id: String,
}
```

It has a few methods, most notably `eval()`, `exec()`, and `execSingle()`, which
each take a source string and correspond to the different compilation modes
`Eval`, `Exec`, and `Single`. There's also `setStdout()`, which takes a JS
function or the string `"console"` and sets the `print()` function in the Python
builtin module to either call that function or print using `console.log()`.
There's `addToScope()`, which takes an identifier string and a JS value and sets
that name to that value. Lastly, there's `injectModule()`, which takes a module
name string and a JS object and injects that object as a module into the
`stdlib_inits` on the VM.

But where is the VM? All that `WASMVirtualMachine` stores is an id string. Well,
what id corresponds to a key in a static[1] `HashMap` `STORED_VMS`.

```rust
static STORED_VMS: RefCell<HashMap<String, Rc<RefCell<StoredVirtualMachine>>>>
```

Yeah, four closing braces at the end, yikes. You may notice that the innermost
value type isn't a `rustpython_vm::VirtualMachine`, it's a
`StoredVirtualMachine`. That's defined as such:

```rust
struct StoredVirtualMachine {
    pub vm: VirtualMachine,
    pub scope: Scope,
    held_rcs: Vec<Rc<dyn HeldRcInner>>,
}
```

There's the `rustpython_vm::VirtualMachine`! `held_rcs` I'll come back to later,
but why is the `Scope` necessary to be stored with a WASM VM?

In RustPython, scopes are stored separately from the VM, so if we want to have a
persistent across `vm.exec()` calls, we need to store that scope somewhere. If
we wanted to, we could store a Vec or HashMap of scopes, and allow JS users to
choose which scope they want to execute in for a given `exec()`, but this is
fine for now.

So, when we call one of the WASMVM (very catchy) methods from JS, it makes sure
that there is a VM for that id (in case the VM had been deleted since the JS
caller got the VM), gets that VM, manipulates its scope or its `VirtualMachine`,
and returns. Fairly simple.

## Converting from JS to Python

This functionality is in the fn `convert::js_to_py`, in `wasm/lib/convert.rs`.

Strings, numbers, arrays, `null`, `undefined`, and TypedArrays can all be mapped
one-to-one to Python types. Functions are garbage collected, so all that's
necessary is to convert each of the arguments to the Python function that's
being called, and make the kwargs the `this` argument. Objects are sort of
tricky, because in JS they can be used as maps, classes, "modules",or what have
you, so just converting it to a Python dict as we are right now probably isn't
the easiest way to use objects from Python

## Converting from Python to JS

This functionality is in the fn `convert::py_to_js`, in `wasm/lib/convert.rs`.

This is mostly the same as JS to Python for dicts, numbers, bytes, etc. The one
spot this is more tricky is for functions. I'd recommend reading the
[wasm-bindgen documentation for passing closures to JS](https://rustwasm.github.io/docs/wasm-bindgen/reference/passing-rust-closures-to-js.html#heap-allocated-closures)
before continuing with this section, to give you a background on the pitfalls
with this. Essentially, we have to create a `wasm_bindgen::closure::Closure`
that contains inside a reference to the `PyObjectRef` for the function and a
reference to a VM in order to execute that function. The first part is pretty
easy, and we use the `held_rcs` field in StoredVirtualMachine from before while
keeping a Weak reference in order to ensure that the reference to the function
object is only held until the VM it belongs to is deallocated. However, having
access to a VM is trickier, as the StoredVirtualMachine is stored inside a
RefCell, so we have to be conscious about not calling `borrow_mut()` while it's
already borrowed, in case of this situation:

    > we call a Python function "pyfn1" from JS
    > a JS function "jsfn1" is passed as an argument
    > in calling the "pyfn1", we borrow_mut() the VM RefCell
    > the "pyfn1" calls the "jsfn1" it got as an argument
    > "jsfn1" calls another Python function "pyfn2"
    > the wasm_bindgen Closure for "pyfn2" tries to borrow_mut() the VM again
    > it's already been borrowed in calling "pyfn1"
    > panic: BorrowMutError
    > tfw

Jokes aside, essentially it's possible to pass execution back to JS and call a
separate Python function while the `RefCell<VM>` is mutably borrowed. To rectify
this, we define ANOTHER static[1] HashMap:

```rust
static ACTIVE_VMS: RefCell<HashMap<String, *mut VirtualMachine>>
```

This time, the value is a raw pointer to a VirtualMachine. So, in the `Closure`
for a Python function, we check if the id for our VM is already stored in
`ACTIVE_VMS`. If it isn't, we `borrow_mut()` the RefCell and go on our merry
way, because we know that it hasn't been mutably borrowed. After we're done, we
remove it from `ACTIVE_VMS`. If the VM _is_ in `ACTIVE_VMS` when we check, we
use unsafe code to dereference it because we know that it's been along the path
of execution from a Python function -> JS function -> other Python function.

---

[1]: It's actually a thread_local variable, so that the borrow checker doesn't
complain about VirtualMachine not being `Send + Sync` as is necessary for a
`static`
