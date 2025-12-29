## 📚 `The-Canon-Standard-Library.md`

The standard library ("The Canon") provides essential utilities. To use them, you must import the tradition files located in the `lib/` folder.

### Genesis (System & Time)
**Import:** `tradition "lib/genesis.lg";`

| Function | Description |
| :--- | :--- |
| `now()` | Returns current epoch time in milliseconds. |
| `rest(ms)` | Pauses execution for `ms` milliseconds. |
| `depart(code)` | Exits the program with status `code`. |
| `open_scroll(path, mode)` | Opens a file (0=Read, 1=Write, 2=Append). |
| `write_line(fd, text)` | Writes text to a file descriptor. |
| `close_scroll(fd)` | Closes a file descriptor. |

### Numeri (Mathematics)
**Import:** `tradition "lib/numeri.lg";`

| Function | Description |
| :--- | :--- |
| `abs(n)` | Absolute value. |
| `max(a, b)` | Returns the larger of two numbers. |
| `min(a, b)` | Returns the smaller of two numbers. |
| `power(base, exp)` | Calculates `base` to the power of `exp`. |
| `is_even(n)` | Returns `Verily` if even, `Nay` if odd. |

### Psalms (Text Processing)
**Import:** `tradition "lib/psalms.lg";`

| Function | Description |
| :--- | :--- |
| `is_empty(text)` | Returns `Verily` if length is 0. |
| `contains(haystack, needle)` | Returns `Verily` if `needle` is in `haystack`. |
| `first_char(text)` | Returns the first character. |

### Built-ins (No Import Needed)
| Function | Description |
| :--- | :--- |
| `measure(obj)` | Returns the length of a String or Procession. |
| `extract(list)` | Pops the last item from a Procession. |
