## MBL library API

## MBL

```cpp
MBL::MBL(const std::string& filename, Time_unit time_unit = Time_unit::seconds);
```
`MBL::MBL` is main class of library. It is a context for all measurements. Moment of creating the object will be seen as a start time of the benchmark.

#### Parameters:

```
[in] filename  - file name of benchmark result in json format
[in] time_unit - time unit to use in the result file
```

## Measure

```cpp
MBL::Measure(MBL& mbl, const std::string& name);
```
`MBL::Measure` object creation starts function time measure. It must be created at the beginning of the function or scope that will be measured.

#### Parameters:

```
[in] mbl  - MBL context
[in] name - measure name
```

## Time_unit

```cpp
enum class Time_unit {
    nanoseconds,
    microseconds,
    milliseconds,
    seconds,
    minutes,
    hours
};
```
It is time unit passed to MBL constructor. This time unit will be used in benchmark result file.