
# GoxelCpp

C++ version (WIP) of original and great: [Goxel](https://github.com/guillaumechereau/goxel) by Guillaume Chereau.

Current code is still C99, using some gnu extensions, so it does not compile
with msvc.

## Licence

Goxel is released under the GNU GPL3 licence.

## Features

- 24 bits RGB colors.
- Unlimited scene size.
- Unlimited undo buffer.
- Layers.
- Marching Cube rendering.
- Procedural rendering.
- Export to obj, pyl, png, magica voxel, qubicle.
- Ray tracing.

## Usage

- Left click: apply selected tool operation.
- Middle click: rotate the view.
- right click: pan the view.
- Left/Right arrow: rotate the view.
- Mouse wheel: zoom in and out.


## Building

Current build system only supports linux and uses cmake:

### Debug

Generate
```
cmake -S . -B build/debug -G Ninja \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

Build
```
cmake --build build/debug
```

Run
```
./build/debug/GoxelCpp
```

### Release

Generate
```
cmake -S . -B build/release -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

Build
```
cmake --build build/release
```

Run
```
./build/release/GoxelCpp
```



