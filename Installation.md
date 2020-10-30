To install MBL library please follow these steps:

```
git clone https://github.com/sier0t/MBL.git
mkdir MBL/build
cd MBL/build
cmake -DCMAKE_INSTALL_PREFIX=/where/to/install/path ..
make install
```

To use in CMakeLists.txt need to first find the library:

```cmake
find_package(MBL REQUIRED)
```

Then link it to you executable (static library):

```cmake
target_link_libraries(executable MBL::MBL_Static)
```

or use (shared library):

```cmake
target_link_libraries(executable MBL::MBL_Shared)
```