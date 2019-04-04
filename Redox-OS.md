[Redox](https://redox-os.org) is an operating system written entirely in Rust. It allows running userspace Rust programs inside of it without needing to know details of its internals, and this guide will take you through adding RustPython to a Redox build.

## Setting up

### If you don't have a Redox checkout

Run these commands in a shell:

```
git clone --recursive https://github.com/RustPython/redox.git
cd redox
./bootstrap.sh -d
make all
```

If something goes wrong, look through the ["Preparing the build"](https://doc.redox-os.org/book/getting_started/preparing_the_build.html#manual-setup) section of the Redox tutorial, specifically installing nightly Rust and `xargo`.

### If you already have a Redox checkout

Simply add this recipe in `cookbook/recipes/rustpython/recipe.sh`:

```sh
GIT=https://github.com/RustPython/RustPython.git
BRANCH=redox
```

and then add `rustpython = {}` to your `filesystem.toml` and rerun `make all`.

## Running

Just run `make qemu`, and Redox should boot up. Open up a terminal, type `rustpython`, and there you are!