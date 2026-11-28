# Libft - @42Firenze
*This project has been created as part of the 42 curriculum by eldsahag.*

My implementation of some of the Standard C Library functions including additional utility and linked list functions.

### TOC
* [What is libft?](#what-is-libft)
* [What's in it?](#whats-in-it)
* [How does it work?](#how-does-it-work)
* [How do I use the library?](#how-do-i-use-the-library)
* [How do I test it?](#how-do-i-test-it)
* [Resources & AI Usage](#resources--ai-usage)

### What is libft?
**Libft** is an individual project at [42 Firenze](https://42firenze.it) that requires us to re-create standard C library functions, including additional utility and linked-list functions that can be used later to build a personal library for the rest of the cursus. Compiling this repository produces **`libft.a`**, a static C library. Because standard C libraries are often restricted in future 42 projects, building a reliable, Norminette-compliant personal library is essential. This **`libft.a`** static library will serve as a core toolkit throughout the rest of the 42 cursus.

Disclaimer: *Reinventing the wheel is bad, 42 makes us do this just so we can have a deeper understanding of data structures, memory management, and basic algorithms. At 42 we're not allowed to use most standard libraries on our projects, so we have to keep growing this library with our own functions as we go farther in the program.*

### What's in it?

As outlined in the project subject, there are 3 main sections:

1. **Libc Functions:** Standard C library functions re-implemented with the `ft_` prefix.
2. **Additional Functions:** Utility functions not in `libc` (or in a different form) that 42 deems useful for later projects.
3. **Linked List Functions:** Functions for creating and manipulating singly linked lists (`t_list`).

| Libc Functions | Additional Functions | Linked List Functions |
| :--- | :---: | ---: |
| `ft_memset` | `ft_substr` | `ft_lstnew` |
| `ft_bzero` | `ft_strjoin` | `ft_lstadd_front` |
| `ft_memcpy` | `ft_strtrim` | `ft_lstsize` |
| `ft_memmove` | `ft_split` | `ft_lstlast` |
| `ft_memchr` | `ft_itoa` | `ft_lstadd_back` |
| `ft_memcmp` | `ft_strmapi` | `ft_lstdelone` |
| `ft_strlen` | `ft_striteri` | `ft_lstclear` |
| `ft_strdup` | `ft_putchar_fd` | `ft_lstiter` |
| `ft_strlcpy` | `ft_putstr_fd` | `ft_lstmap` |
| `ft_strlcat` | `ft_putendl_fd` | |
| `ft_strchr` | `ft_putnbr_fd` | |
| `ft_strrchr` | | |
| `ft_strnstr` | | |
| `ft_strncmp` | | |
| `ft_atoi` | | |
| `ft_isalpha` | | |
| `ft_isdigit` | | |
| `ft_isalnum` | | |
| `ft_isascii` | | |
| `ft_isprint` | | |
| `ft_toupper` | | |
| `ft_tolower` | | |
| `ft_calloc` | | |

Notes:
* All files and function names are namespaced with an **`ft_`** prefix, which stands for **Forty Two**.
* All source files are located in the root directory and strictly follow the **42 Norm (Norminette)**.
* Every function file includes comments detailing its **DESCRIPTION** and **RETURN VALUE**.
* Several function files also include a commented-out `int main(void)` that can be uncommented to test that specific function directly.


### How does it work?

The goal is to compile all the `.c` source files into a static library called **`libft.a`** so it can be linked in future 42 projects.

### Prerequisite
* A C compiler (`cc`, `gcc`, or `clang`)

To build the library, clone this repository, `cd` into the directory, and run `make`:

```bash
git clone https://github.com/eldysahagun/libft.git
cd libft
make
```

You should see a **`libft.a`** archive file and compiled object files (`.o`).

* To remove the `.o` object files:
  ```bash
  make clean
  ```
* To remove both `.o` files and `libft.a`:
  ```bash
  make fclean
  ```
* To recompile everything from scratch:
  ```bash
  make re
  ```

### How do I use the library?

Include the header in your C source file (for example, `main.c`):

```c
#include "libft.h"

int	main(void)
{
	ft_putendl_fd("DON'T PANIC", 1);
	return (0);
}
```

If you try to compile it with `cc main.c`, you will get an *undefined reference* error for `ft_putendl_fd`. You have to tell the compiler where your library resides and which library to link:

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o my_program
```

* `-L.` tells the compiler to look for libraries in the current directory (`.`).
* `-lft` links `libft.a` (the characters that come after `lib` and before `.a`).

Now run your program:

```bash
./my_program
```

### How do I test it?

To verify edge cases, memory leaks, and Norm compliance, you can use popular 42 community testers such as [Francinette](https://github.com/xicodomingues/francinette), [libftTester](https://github.com/Tripouille/libftTester), or [libft-unit-test](https://github.com/alelievr/libft-unit-test).

#### Using Tripouille's `libftTester`
1. Clone this repository and enter the folder:
   ```bash
   git clone https://github.com/eldysahagun/libft.git
   cd libft
   ```
2. Clone the tester inside your `libft` folder and run it:
   ```bash
   git clone https://github.com/Tripouille/libftTester.git
   cd libftTester
   make m
   ```

#### Using `Francinette`
From inside your `libft` root directory, simply run:
```bash
paco
```

### Resources & AI Usage

* **Man Pages:** Linux manual pages (`man 3 atoi`, `man 3 calloc`, `man 3 bzero`, etc.) were used to match standard return values and edge-case behaviors.
* **42 Intranet:** Official Libft subject PDF and Norminette v4 documentation.
* **Testing Frameworks:** Verified edge cases against *Francinette*, *libftTester* (Tripouille), and *libft-unit-test*.
* **AI Usage:** AI tools were used to review edge cases (such as integer overflow handling in `ft_calloc` and negative limits in `ft_itoa`) and to structure this README. All C source code was written and debugged manually in accordance with 42 rules.
