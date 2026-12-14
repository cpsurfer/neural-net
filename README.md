# Nueral-Net

A simple header-only C library for educational neural networks (`nn.h`), paired with a raylib-based visualization helper (`gym.h`) and interactive demos.

## Requirements

- `clang`
- `pkg-config`
- `raylib`
- `glfw`

## Build & Run

```console
$ ./build.sh
```

Run any of the compiled demos from the project root:

```console
$ ./build/demos/xor
$ ./build/demos/adder
$ ./build/demos/shape
$ ./build/demos/layout
$ ./build/demos/img2nn ./mnist/training/8/10057.png ./mnist/training/6/10032.png
```
