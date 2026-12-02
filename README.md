*This project has been created as part of the 42 curriculum by v4lth3r*.

## Description

`get_next_line` is a C function that reads and returns one line at a time from a file descriptor (`fd`).

Each call returns the next line, including the newline character (`\n`) when present. If the end of the file is reached without a trailing newline, the remaining characters are returned.

The main objective of this project is to understand **file descriptors, buffered reading, static variables, and dynamic memory allocation** in C.

The implementation uses the `read()` system call to read data in chunks of `BUFFER_SIZE` bytes, stores unread data between successive calls, and extracts lines without losing any characters.

The bonus part extends the implementation to support multiple file descriptors simultaneously.

## Instructions

### Compilation

Since `get_next_line` is a function rather than a standalone program, it must be compiled together with a `main()` function.

**Mandatory part:**

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line.c get_next_line_utils.c main.c -o gnl_test
```

**Bonus part (multiple file descriptors):**

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl_bonus_test
```

If `BUFFER_SIZE` is not specified during compilation, a default value can be defined in the header using `#ifndef BUFFER_SIZE`.

### Execution Example

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
    int     fd;
    char    *line;

    fd = open("example.txt", O_RDONLY);
    if (fd < 0)
        return (1);

    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }

    close(fd);
    return (0);
}
```

## Algorithm & Justification

### How It Works

The function follows a simple process:

1. **Validate the input:** Check whether the file descriptor is valid and `BUFFER_SIZE` is greater than zero.

2. **Read data:** Use `read()` to read up to `BUFFER_SIZE` bytes from the file descriptor.

3. **Store the data:** Append the newly read characters to a persistent buffer (stash).

4. **Find the newline:** Continue reading until a newline (`\n`) is found or the end of the file is reached.

5. **Extract the line:** Allocate memory for the next line, including the newline character when present.

6. **Update the stash:** Preserve any remaining characters for the next function call.

7. **Return the line:** Return the extracted line to the caller, who is responsible for freeing the allocated memory.

### Justification of Design Choices

**Static Variable**

A static variable allows the function to preserve unread data between calls. This is necessary because one `read()` operation can retrieve multiple lines at once.

**BUFFER_SIZE**

Using `BUFFER_SIZE` makes the function adaptable to different reading sizes. The implementation must work correctly whether the buffer size is 1, 42, or much larger.

**Dynamic Memory Allocation**

`malloc()` and `free()` are used to manage memory dynamically because the length of a line is not known in advance.

**Multiple File Descriptors (Bonus)**

The bonus implementation maintains separate reading states for different file descriptors. This allows the function to alternate between multiple files without mixing their contents.

**Memory Management**

Every allocated memory block must be handled correctly to avoid memory leaks, invalid accesses, and double frees.

## Resources

### Documentation

- `man 2 read` — Understanding the `read()` system call.
- `man 2 open` — Opening files and obtaining file descriptors.
- `man 2 close` — Closing file descriptors.
- `man 3 malloc` — Dynamic memory allocation.
- `man 3 free` — Releasing allocated memory.

### Learning Resources

- 42 get_next_line subject — Project requirements and edge cases.

## Use of AI

AI was used as a learning and documentation assistant to help organize this README, explain the algorithm, and identify potential edge cases.

The implementation, debugging, and final testing of the source code were carried out as part of the learning process.