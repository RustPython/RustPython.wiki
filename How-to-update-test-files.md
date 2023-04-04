If you are looking for how to create a new test file, see
[How to contribute to RustPython using CPython's unit tests](https://rustpython.github.io/blog/2020/04/04/how-to-contribute-by-cpython-unittest.html)

Because we have many `# TODO: RUSTPYTHON` marks in the test code, updating is not trivial but still straightforward with a few tricks.

I am going to reproduce [#3448](https://github.com/RustPython/RustPython/pull/3448) again to show the process.

## Checkout CPython source code

We prefer to use version-tagged CPython source code than untagged one.

In the CPython repository,
```sh
$ git checkout v3.11.2
```

## Copy CPython source code to RustPython

```sh
$ cp ../cpython/Lib/test/test_math.py Lib/test/test_math.py
```

## Partial update

![image](https://user-images.githubusercontent.com/69878/143731641-8a2962d5-fa96-4e74-b9fc-75e377f90318.png)

This is the current state. Because we replaced the whole file with a new CPython one, we have the updated parts of the file but we've also lost our original edits.

Don't worry. Just run `git add -p`.

Type `y` to accept any updates from CPython

<img width="436" alt="image" src="https://user-images.githubusercontent.com/69878/143731698-f68383bc-ce32-4d3e-9a5c-f84195f9f6d8.png">

We have 31 parts for this file. Keep going until you hit the original RustPython-specific edits.

<img width="528" alt="image" src="https://user-images.githubusercontent.com/69878/143731724-90a84a22-1c03-463d-8793-f2bdc061b563.png">

Here, we're finally on one of the original edits. Press `s` to split it.

<img width="567" alt="image" src="https://user-images.githubusercontent.com/69878/143731746-a317cc66-fb44-4bc5-8ecb-eb58ff1cf49f.png">

And `n` to reject our original edit to be lost.

<img width="481" alt="image" src="https://user-images.githubusercontent.com/69878/143731766-efd29aab-c208-4b4d-9391-c6f899e9dbf4.png">

And `y` to accept CPython update again.

<img width="551" alt="image" src="https://user-images.githubusercontent.com/69878/143731786-6b918665-126a-47dc-baed-4dd4ea8c2a47.png">

Keep going. Basically, `n` for any lines with `TODO: RUSTPYTHON` and `y` for everything else.

## Commit and reset

Now `git diff` shows only `TODO: RUSTPYTHON` related changes

<img width="446" alt="image" src="https://user-images.githubusercontent.com/69878/143731841-6e036a77-6903-4acc-8977-bb5a2867b19b.png">

Commit it

```sh
$ git commit -m "Update test_math.py from CPython v3.10.0"
```

And reset to restore our original edits.

```sh
$ git reset --hard
```

Now the test file is updated, but we don't know if it passes yet - because there are newly added tests now.

Run the tests again
```sh
$ cargo run Lib/test/test_math.py 
```

If there are failing tests, follow the instructions from [How to contribute to RustPython using CPython's unit tests](https://rustpython.github.io/blog/2020/04/04/how-to-contribute-by-cpython-unittest.html) for the newly failing tests.

## Done!

Please create a Pull Request with these changes. Thank you!