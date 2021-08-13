RustPython has special attributes to support easy python object building.

## pyfunction, pymethod, pyclassmethod

These attributes are very common for every code chunk. They eventually turn into `builtin_function_or_method` as `Fn(&VirtualMachine, FuncArgs) -> PyResult`.

The common form looks like this:
```rust
    #[pyfunction]
    pub fn ascii(obj: PyObjectRef, vm: &VirtualMachine) -> PyResult<String> {
        let repr = vm.to_repr(&obj)?;
        let ascii = to_ascii(repr.as_str());
        Ok(ascii)
    }
```

The `vm` paramter is just suffix. We add it as the last parameter unless we don't use `vm` at all - very rare case. It takes an object `obj` as `PyObjectRef`, which is a general python object. It returns `PyResult<String>`, which will turn into `PyResult<PyObjectRef>` the same representation of `PyResult`.

Every return value must be convertable to `PyResult`. This is defined as `IntoPyResult` trait. So any return value of them must implement `IntoPyResult`. It will be `PyResult<PyObjectRef>`, `PyObjectRef` and any `PyResult<T>` when T implements `IntoPyObject`. Practically we can list them like:
- Any `T` when `PyResult<T>` is possible
- `PyObjectRef`
- `PyResult<()>` and `()` as `None`
- `PyRef<T: PyValue>` like `PyIntRef`, `PyStrRef`
- `T: PyValue` like `PyInt`, `PyStr`
- Numbers like `usize` or `f64` for `PyInt` and `PyFloat`
- `String` for `PyStr`
- And more types implementing `IntoPyObject`.

Just like the return type, parameters are also described in simiar way.

```rust
fn math_comb(n: PyIntRef, k: PyIntRef, vm: &VirtualMachine) -> PyResult<BigInt> {
    ...
}
```

For this function, `n` and `k` are defined as `PyIntRef`. This conversion is supported by `TryFromObject` trait. When any parameter type is `T: TryFromObject` instead of `PyObjectRef`, it will call the conversion function and return `TypeError` during the conversion. Practically, they are `PyRef<T: PyValue>` and a few more types like numbers and string.

Note that all those conversions are done by runtime, which are identical as manual conversions when we call the conversion function manually from `PyObjectRef`.

`#[pyfunction]` is used to create a free function. `#[pymethod]` is used to create a method which can be bound. So here can be usually another prefix parameter `self` for `PyRef<T: PyValue>` and `&self` for `T: PyValue`.

```rust
#[pyimpl(...)]
impl PyStr {
    ...

    #[pymethod(magic)]
    fn contains(&self, needle: PyStrRef) -> bool {
        self.value.contains(needle.as_str())
    }

    ...
}
```

These paramters are mostly treated just same as other parameter, especially when `Self` is `PyRef<T>`. `&self` for `T` is sometimes a bit different. The actual object for `self` is always `PyRef<Self>`, but the features are limited when it is represented as just `&Self`. Then there will be a special pattern like `zelf: PyRef<Self>`.

```
...

    #[pymethod(magic)]
    fn mul(zelf: PyRef<Self>, value: isize, vm: &VirtualMachine) -> PyRef<Self> {
        ...
    }

...
```

This pattern is just same as `self` for `PyRef<T>`. So nothing special. Just a different notation.

## pyclass, pyimpl

### pyproperty

### pyslot

## pymodule
