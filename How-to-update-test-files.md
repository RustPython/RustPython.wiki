If you are looking for how to create a new test file, see
[How to contribute to RustPython using CPython's unit tests](https://rustpython.github.io/blog/2020/04/04/how-to-contribute-by-cpython-unittest.html)

> [!NOTE]
> Unless stated otherwise, all commands needs to run from the RustPython directory.

## Checkout CPython source code (initial setup)

This guide assumes that you have a copy of CPython on your machine, and for the rest of the guide we are going to assume that our CPython clone is at `~/cpython/`.

If you don't have a copy of CPython you can get one by running:
```sh
git clone https://github.com/python/cpython.git ~/cpython
```

> [!NOTE]
> We prefer to use a tagged version for the library updates, to do so run the following:
> ```sh
> cd ~/cpython
> git checkout v3.13.9
> ```

## Updating the library

Is as simple as:
```shell
cp -a ~/cpython/Lib/base64.py Lib/
```

> [!IMPORTANT]
> While we try to avoid it as much as possible, we have some libraries that were patched by us.
> Run:
> ```sh
> git diff
> ```
> 
> Search for `RUSTPYTHON`, and reapply the patches manually (if there are any)

## Updating the tests

Because we have many `# TODO: RUSTPYTHON` marks in the test code, we have written [our own tool](https://github.com/RustPython/RustPython/blob/main/scripts/lib_updater.py) to update test files.

The tool aims to automate the processes of transferring test marks (`# TODO: RUSTPYTHON`) from our current version of the test, to the upstream version from CPython.

Simply run:
```shell
./scripts/lib_updater.py --from Lib/test/test_os.py --to ~/cpython/Lib/test/test_os.py -o Lib/test/test_os.py
```

The tool will:
- Read the patches from `Lib/test/test_os.py` (`--from`)
- Apply those patches to `~/cpython/Lib/test/test_os.py` (`--to`)
- Write the results to `Lib/test/test_os.py` (`-o`)

> [!IMPORTANT]
> We might have patched some tests by commenting unsupported syntax, or [changing test behavior because of an implementation detail](https://github.com/RustPython/RustPython/blob/2b90e826ec89a75253fca0fd09927811f555d91c/Lib/test/test_bytes.py#L1582-L1597) that needs to be reapplied manually.

Now the test file is updated, but we don't know if it passes yet - because there are newly added tests now.

Run the tests again:
```sh
crgo run -- Lib/test/test_math.py 
```

If there are failing tests, follow the instructions from [How to contribute to RustPython using CPython's unit tests](https://rustpython.github.io/blog/2020/04/04/how-to-contribute-by-cpython-unittest.html) for the newly failing tests.

## Done!

Please create a Pull Request with these changes. Thank you!