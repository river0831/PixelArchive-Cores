# Reproducing the macOS ARM64 builds

The initial artifacts were built natively on Apple Silicon. The output filenames
below are the files attached to release `cores-dev-2026-12-15.1`.

## FCEUmm

```sh
git clone https://github.com/libretro/libretro-fceumm.git
cd libretro-fceumm
git checkout fb919fb6fa881aaa6279b765d480220579e5c606
make -f Makefile.libretro platform=osx
```

Output: `fceumm_libretro.dylib`

## Nestopia UE

```sh
git clone https://github.com/libretro/nestopia.git
cd nestopia
git checkout 42058b8d0dd3f1cad84dce3ada9cc42724b57e69
make -C libretro platform=osx
```

Output: `libretro/nestopia_libretro.dylib`

## Mesen

```sh
git clone https://github.com/libretro/Mesen.git
cd Mesen
git checkout db07fcfce64cb09e95b4c61bff39d94c457eeddb
make -C Libretro platform=osx
```

Output: `Libretro/mesen_libretro.dylib`

## Verification

Each binary must be a native ARM64 Mach-O library. Record its exact byte size and
SHA-256 digest in the corresponding manifest only after loading it successfully as
a libretro core.
