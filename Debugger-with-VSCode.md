With LLDB plugin, we can use [VSCode](https://code.visualstudio.com/) debugger GUI with a rust software.

## Interaction mode

![image](https://user-images.githubusercontent.com/69878/129373759-0fb9360f-4701-4f16-b6ef-ecf72ce99ec3.png)

RustPython project repository includes pre-defined debugger settings. In this guideline, we mostly will use the first one. By default, it will run an interpreter with interaction mode. This is useful when we want to test a small snippet; or when interpreter even doesn't start.

![image](https://user-images.githubusercontent.com/69878/129374102-349e3937-9299-43ee-9ac0-003f7910d8f3.png)

## Run a single file

For the most of cases, we want to repeat the test a few more times. Open settings and edit `args` field to your test file.

![image](https://user-images.githubusercontent.com/69878/129375267-5a8a42e1-5869-4776-858b-3bc1d5471e4b.png)


## Run a CPython unit test

Here is a tip. Because we must run RustPython in debug mode, it will be slow. Cutting down the running time will be more pleasant if possible. Rather than using `test` command, running a test file will be a little bit better.

Suppose we want to run,
```rust
cargo run Lib/test/test_dict.py -k test_literal_constructor -v
```

Then the settings will be like:

![image](https://user-images.githubusercontent.com/69878/129376024-3b6c7f75-0e6c-42e3-8687-a68e238338c0.png)

Sometimes it is not possible. Then running `test` command is easier option.
```rust
cargo run -- -m test test_json -v
```

![image](https://user-images.githubusercontent.com/69878/129377619-76c5a564-9602-4083-9cda-1660f2e21b68.png)

## IMPORTANT TIP
Don't forget to set break point. Sometimes panic is not very useful. If you are new to debuggers, please search for "VSCode breakpoint" for details.
If you are already familiar with debuggers, click left side of line numbers to set breakpoints.
Simple tip: Simply, click line 