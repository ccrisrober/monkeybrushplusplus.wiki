# About C++
## C++11
## nullptr over NULL
We use a modern C++ version. Please, don't use NULL.
## Warning as errors
Current CMake configuration match all warning as errors. Please, fix all warnings.

# Code
## Blocks
Use trailing braces when defining blocks (Examples: Classes, namespaces, if, while, ...).

Bad:
```c++
class MyClass {
};
```

Good:
```c++
class MyClass
{
};
```

## Always use blocks

Bad:
```c++
while (i < 0)
   i--;
```

Good:
```c++
while (i < 0)
{
   i--;
}
```