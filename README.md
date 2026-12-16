*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 07

## Description

Eighth module of the C++ series at 42. It introduces templates, from three small functions to a generic array class.

**What it covers:** function templates, class templates, template argument deduction, deep copy.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `beautifulTemplates` | Generic `swap`, `min` and `max` functions. |
| `ex01` | `ohMyTemplates` | `iter`, which applies a function to every element of an array, `const` or not. |
| `ex02` | `classyTemplates` | `Array<T>`, a fixed-size array with deep copy and bounds checking. |

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp07.git
cd cpp07/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./beautifulTemplates
...
min( a, b ) = 2
max( a, b ) = 3
...
```

## Resources

- [ISO C++ FAQ: templates](https://isocpp.org/wiki/faq/templates)
- [cppreference: templates](https://en.cppreference.com/w/cpp/language/templates)
- [Subject of the module](en.subject.cpp07.pdf) (PDF)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
