# About C++
## C++11
## nullptr over NULL
## Warning as errors
Current CMake configuration match all warning as errors. Please, fix all warnings.

# Code
## Blocks
Use trailing braces when defining blocks (Examples: Classes, namespaces, if, while, ...).

Bad:
```cplusplus
class MyClass {
};
```

Good:
```cplusplus
class MyClass
{
};
```

## Always use blocks

Bad:
```cplusplus
while (i < 0)
   i--;
```

Good:
```cplusplus
while (i < 0)
{
   i--;
}
```