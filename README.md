*This project has been created as part of the 42 curriculum by aayasrah.*

# ft_printf

My own version of the C function `printf`, built as a small library.

## What it can print

| Conversion | Prints |
|---|---|
| `%c` | one character |
| `%s` | a string |
| `%p` | an address |
| `%d` `%i` | a number |
| `%u` | a number without sign |
| `%x` `%X` | a hexadecimal number |
| `%%` | a percent sign |

Like the original, it returns how many characters it printed.

## How to use it

```bash
make                                    # builds libftprintf.a
cc main.c -L. -lftprintf -o program
```

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("Hello %s, %d in hex is %x\n", "42", 42, 42);
	return (0);
}
```
