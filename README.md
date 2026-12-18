# dynajet

A MIPS to x86-64 dynamic recompiler support both JIT and AOT compilation, built with [xiao](https://github.com/acctress/xiao).

# Building From Source

Clone the repository, then configure and build with the CMake presets:

```sh
git clone https://github.com/acctress/dynajet.git
cd dynajet
cmake --preset clang
cmake --build --preset clang-debug
```

Available build presets (all share the `clang` configure preset, Ninja Multi-Config):

| Preset                 | Configuration  |
|------------------------|----------------|
| `clang-debug`          | Debug          |
| `clang-release`        | Release        |
| `clang-relwithdebinfo` | RelWithDebInfo |

# Requirements

At the minimum, you should have:
* CMake 4.5.0
* clang++ 23.1.5
* clangd 23.1.5
* ninja 1.13.2

# License

Licensed under the [Apache License 2.0](LICENSE).
