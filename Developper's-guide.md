## Views

## Preferences

## Modules

Modules are the interfaces for IOPs, i.e. image-processing filters stacked in the pixelpipe. IOPs can be found in
https://github.com/darktable-org/darktable/tree/master/src/iop and the IOP API can be found in the header https://github.com/darktable-org/darktable/blob/master/src/iop/iop_api.h. 

Most IOP have 3 variant of their pixel-filtering part:
1. a pure C implementation, in `process()`
2. a C optimized version, with SSE2 intrinsics, in `process_sse2()`
3. an OpenCL version, offloading the computation to the GPU, in `process_opencl()`.

An example of a dummy IOP can be found in https://github.com/darktable-org/darktable/blob/master/src/iop/useless.c.

If you add a new IOP, be sure to add the C file in https://github.com/darktable-org/darktable/blob/3fe1850e5126b9fd8ece3b3f16ed795fcd4a8f04/src/iop/CMakeLists.txt#L69 and deal with its priority in the pixelpipe by adding a new node in https://github.com/darktable-org/darktable/blob/master/tools/iop_dependencies.py

## Libs 