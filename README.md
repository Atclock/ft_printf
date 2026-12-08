*This project has been created as part of the 42 curriculum by yabuzano.*

# ft_printf

## Description

`ft_printf` is a recreation of the standard C `printf()` function.

It supports the following conversions:

```text
%c  %s  %p  %d  %i  %u  %x  %X  %%
```

The project focuses on variadic functions, formatted output, number conversion, and building a static library.

## Instructions

Compile the library with:

```bash
make
```

This creates:

```text
libftprintf.a
```

Example usage:

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("Hello %s, number: %d\n", "world", 42);
	return (0);
}
```

Compile a program using the library:

```bash
cc main.c libftprintf.a
```

## Algorithm

`ft_printf()` reads the format string character by character.

When `%` is found, the next character determines the conversion type. The corresponding argument is retrieved using `va_arg()` and sent to the appropriate output function.

Numbers are converted recursively using the required base, such as decimal or hexadecimal.

## Resources

- 42 `ft_printf` subject
- `man printf`
- `man stdarg`
- 42 Norm

### AI Usage

AI was used to explain variadic functions, review the implementation, debug linker and edge-case issues, and help prepare this README. All suggestions were reviewed and tested before use.