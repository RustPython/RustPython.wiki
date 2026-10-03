# RustPython text signature interfaces

RustPython derives `__text_signature__` from native argument declarations, so contributors can describe Python calls where they define argument handling. Use ordinary Rust parameters for simple positional-only inputs, and `#[derive(FromArgs)]` for keyword arguments, defaults, and reusable argument groups.

This guide covers upstream [ada43c4f](https://github.com/RustPython/RustPython/commit/ada43c4f82b9df4e260f1368038c31cd55c4a61e), checked on October 3, 2026. All source links are pinned to that commit. Examples omit surrounding modules and imports; other omissions are labeled.

## 1. Inline Rust parameters

The actual [`len` declaration](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/stdlib/builtins.rs#L908-L911):

```rust
#[pyfunction]
fn len(obj: PyObjectRef, vm: &VirtualMachine) -> PyResult<usize> {
    obj.length(vm)
}
```

```text
len.__text_signature__       → ($module, obj, /)
str(inspect.signature(len))  → (obj, /)
```

Plain parameters are positional-only. The interpreter-provided `vm` is excluded, and `inspect` removes the bound `$module` marker. See the [signature tests](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/extra_tests/snippets/builtin_signature.py#L7-L29).

## 2. Argument structs with FromArgs

The [`sum` declarations](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/stdlib/builtins.rs#L1206-L1216), with one explanatory comment and the function body omitted:

```rust
#[derive(FromArgs)]
pub(super) struct SumArgs {
    #[pyarg(positional)]
    iterable: ArgIterable,
    #[pyarg(any, default = 0)]
    start: PyObjectRef,
}

#[pyfunction]
fn sum(SumArgs { iterable, start }: SumArgs, vm: &VirtualMachine) -> PyResult {
    // Body omitted.
}
```

```text
sum.__text_signature__       → ($module, iterable, /, start=0)
str(inspect.signature(sum))  → (iterable, /, start=0)
```

The struct contributes its fields, rather than a single `args` parameter. `iterable` is positional-only; `start` accepts either a position or a keyword. `default = 0` supplies the runtime default and its displayed value. Both outputs are [asserted upstream](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/extra_tests/snippets/builtin_signature.py#L61-L66).

## 3. Mix inline parameters and argument structs

[`sorted`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/stdlib/builtins.rs#L1196-L1203) combines a plain `iterable` with [`SortOptions`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/builtins/list.rs#L180-L187). Simplified excerpt showing only argument-related attributes; body omitted:

```rust
#[derive(FromArgs)]
struct SortOptions {
    #[pyarg(named, optional)]
    key: Option<PyObjectRef>,
    #[pyarg(named, default)]
    reverse: bool,
}

#[pyfunction]
fn sorted(iterable: PyObjectRef, opts: SortOptions, vm: &VirtualMachine) -> PyResult<PyList> {
    // Body omitted.
}
```

```text
sorted.__text_signature__       → ($module, iterable, /, *, key=None, reverse=False)
str(inspect.signature(sorted))  → (iterable, /, *, key=None, reverse=False)
```

## 4. Choose parameter kinds, names, and defaults

The [`FromArgs` attribute reference](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/derive/src/lib.rs#L10-L42) documents:

- `positional`: positional-only; `any`: positional or keyword; `named`: keyword-only. Unannotated struct fields [default to `any`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/derive-impl/src/from_args.rs#L9-L18)
- `flatten`: include another `FromArgs` group's parameters
- `name = "..."`: override the Python parameter name. For example, [`pow` exposes `modulus` as `mod`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/stdlib/builtins.rs#L1055-L1064)
- `default = <expr>`: supply the omitted argument's value. Bare `default` uses `Default::default()`; primitive zero values display as `0`, `False`, or `0.0`
- `optional`: with `Option<T>`, display `None`. With `OptionalArg<T>`, preserve a distinct missing state and display `<unrepresentable>`; see the [type choices](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/derive/src/lib.rs#L75-L85)
- `default = ::NAME`: display the constant's name. Custom types can provide a `const fn py_default()`; see [typed defaults](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/derive/src/lib.rs#L29-L72)

`py_default` changes only the displayed default. The actual [`print` field](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/stdlib/builtins.rs#L1082-L1094) below displays `sep=' '` while retaining `None` as its internal default:

```rust
#[pyarg(named, default, py_default = "' '")]
sep: Option<PyStrRef>,
```

## 5. Methods and specialized interfaces

- `#[pymethod]` and `#[pyclassmethod]` mark receivers as `$self` and `$type`; bound inspection removes them. The [tests](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/extra_tests/snippets/builtin_signature.py#L55-L59) show `list.__dir__` as `(self, /)` and `[].__dir__` as `()`
- Classes obtain constructor signatures from [`Initializer::Args` and `Constructor::Args`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/derive-impl/src/pyclass.rs#L2632-L2649)
- Variadics use [`PosArgs`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/function/argument.rs#L818-L829) and [`KwArgs`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/function/argument.rs#L732-L743), with an [`ArgName` type](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/function/argument.rs#L591-L624) to customize their names
- Handwritten parsers can provide [`FromArgs::PARAMS`](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/builtins/property.rs#L15-L40). Callable objects can expose a [`__text_signature__` getter](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/vm/src/stdlib/_operator.rs#L381-L386)
- `#[pyfunction(name = "...")]` renames the function. A `text_signature = "..."` macro option is not supported by the [current attribute interface](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/crates/derive-impl/src/util.rs#L308-L319)

**Scope:** CPython compatibility here concerns callable introspection. The project's [comparison](https://github.com/RustPython/RustPython/blob/ada43c4f82b9df4e260f1368038c31cd55c4a61e/scripts/whats_left.py#L503-L507) permits signatures where CPython provides none.
