### MBL::MBL
To create new macro benchmark just create `MBL` object:

```cpp
#include <MBL.h>

int main() {
    MBL::MBL mbl {"result.json"};
}
```
### MBL::Measure
To start measuring function just create `Measure` object:

```cpp
#include <MBL.h>

void function_to_measure(MBL::MBL& mbl) {
    MBL::Measure m {mbl, "function_to_measure"}
    // do some stuff..
}

int main() {
    MBL::MBL mbl {"result.json", MBL::Time_unit::microseconds}; // setting ms as time unit
    function_to_measure(mbl);
}
```

## Full example
```cpp
void inner_function(MBL::MBL& mbl, int size)
{
    MBL::Measure m1{mbl, "inner function (size: " + std::to_string(size) + ")"};
    std::unique_ptr<int[]> data {new int[size]};
    for (int i = 0; i < size; i++) {
        data[i] = 0;
    }
}

void outer_function(MBL::MBL& mbl)
{
    MBL::Measure m1{mbl, "outer function"};
    inner_function(mbl, 1024);
    inner_function(mbl, 2048);
}


int main() {
    MBL::MBL mbl("result.json", MBL::Time_unit::microseconds);
    MBL::Measure m {mbl, "main"};
    outer_function(mbl);
}
```

### Result.json
`result.json` from above example:

```json
[
  {
    "name": "main",
    "start": 1.973,
    "end": 46.367,
    "elapsed time": 44.394,
    "submeasurements": [
      {
        "name": "outer function",
        "start": 3.216,
        "end": 46.237,
        "elapsed time": 43.021,
        "submeasurements": [
          {
            "name": "inner function (size: 1024)",
            "start": 8.816,
            "end": 21.931,
            "elapsed time": 13.115,
            "submeasurements": [
            ]
          },
          {
            "name": "inner function (size: 2048)",
            "start": 22.452,
            "end": 46.046,
            "elapsed time": 23.594,
            "submeasurements": [
            ]
          }
        ]
      }
    ]
  }
]
```

### CMake
CMakeLists.txt used to build above example:

```cmake
cmake_minimum_required(VERSION 3.5)
project(MBL_example)

find_package(MBL REQUIRED)

add_executable(example example.cxx)
target_link_libraries(example MBL::MBL_Static)
```