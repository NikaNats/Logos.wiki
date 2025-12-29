
## 📜 `The-Apocrypha-FFI.md`

Logos includes a powerful Foreign Function Interface (FFI) called the **Apocrypha**. This allows you to call functions from shared libraries (`.dll`, `.so`, `.dylib`).

### Security Note
By default, the Apocrypha is **forbidden**. To use it, you must run the interpreter with specific flags.

### Syntax
```logos
apocrypha "library_name" mystery function_name(arg: Type) -> ReturnType;
```

### Example: Calling C Math
```logos
// Bind 'cos' from the C standard math library
// Windows: msvcrt, Linux: m
apocrypha "msvcrt" mystery cos(x: HolyFloat) -> HolyFloat;

mystery main() {
    inscribe val = cos(3.14159);
    proclaim val;
} amen
```

### Running with Permissions
To allow FFI execution:

```bash
# Allow generic math libraries (m, msvcrt)
python logos.py script.lg --unsafe-ffi

# Whitelist a specific library
python logos.py script.lg --allow-lib user32
```