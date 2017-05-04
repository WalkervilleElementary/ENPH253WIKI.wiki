**C++ Code Style**

Good book on C++ [App nee's c++ primer](http://appnee.com/c-primer-5th-edition-hd-pdf-download/), it is a long book.

Read [Google's Guide](https://google.github.io/styleguide/cppguide.html) (Very Long) if possible.

Tools that can be helpful [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint) it is a python script. \*nix only.

----

#### Table of Contents

- [General Information](#General-Information)
    - [Naming Scheme](#Naming-Scheme)
    - [Project Tree](#Project-Tree)
- [Common Mistakes](#Common-Mistakes)
    - [Bracket Placement for Keywords](#Bracket-Placement-for-Keywords)
    - [Header Guard](#Header-Guard)
    - [Marcos](#Macros)
    - [Namespaces](#Namespaces)

---

# General Information

- Please use 2 space instead of tab characters when indenting.
- Please use the keyword `explicit` when defining a constructor. Useless you know what you want.
- I still have mixed feelings between:

```
func() { // save 1 line, more popular
}

func() // works better when folding (when you click that tiny arrow between a scope)
{
}
```

## Naming Scheme

- Variables names are lowercase separated by underscore
     - For Class level variables add an extra underscore at the end of the variable
     - Try to avoid abbreviations
     - Constant variables should have a k prefix.
- Class names are done in UpperCaseCamel
     - This is true for structs, typedef, using, enum, functions

## Project Tree

- meta project
    - meta project
        - CMakeLists.txt
    - project
        - CMakeLists.txt
        - include
            - package
                - header files
        - src
           - cpp files // some people seem to like to also include package folder.
    - travis.yaml

if there is no need for a meta project, then move the travis.yaml into the project folder.

---

# Common Mistakes

## Bracket Placement for Keywords

**bad**

`if(true){`

**good**

`if (true) { // space between keyword and the bracket and no space between the bracket and the variable` 

## Header Guard

Please use this for all your header files.

```
#ifndef ORGANIZATION_PROJECT_PATH_FILE_H_
#define ORGANIZATION_PROJECT_PATH_FILE_H_
...
#endif  // ORGANIZATION_PROJECT_PATH_FILE_H_
```

Make sure it is all caps. If the file is found within the folders include or src, please do not add that in the PATH section.

## Macros

This section is not relevant for header guards.

**bad**

```
#define MULTICORE // also bad #define MULTICORE 1
#ifdef MULTICORE
#endif
```

**good**

``` 
#define MULTICORE() 1 // Use functions instead of macros
#ifdef MULTICORE() // This will cause the preprocessor to throw an error if it is not defined.
#endif
```

## Namespaces

**so bad i want to die**

```
using namespace std;
```

**good**

```
namespace organization_project { // all lower case separate by underscore
... 
}  // namespace organization_project
```

Please note that there are 2 spaces between the closing braces and the comment. This comment is extremely useful for understanding scopes . Please use this for all Class and namespace scopes. It can be useful for other scopes like `for`, `if` that does not not naturally fit on the screen (~50 lines). Make sure to replace namespace with whatever was relevant. 
