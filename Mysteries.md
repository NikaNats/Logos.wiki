## 🔮 `Mysteries.md`

Functions in Logos are called **Mysteries**.

### Definition
A mystery is defined with a name, optional parameters, and an optional return type arrow (`->`). It must end with `amen`.

```logos
mystery calculate_penance(sins: HolyInt) -> HolyInt {
    offer sins * 2;
} amen
```

### Offering (Return)
To return a value from a mystery, use the `offer` keyword.

### The Main Mystery
If you define a mystery named `main`, it will be automatically executed when the program starts.

```logos
mystery main() {
    proclaim calculate_penance(5);
} amen
```

### Recursion & TCO
Logos optimizes tail calls. You can write recursive functions without fear of stack overflow ("Pride").

```logos
mystery count_down(n) {
    proclaim n;
    discern (n > 0) {
        // This tail call is optimized
        offer count_down(n - 1);
    } otherwise {
        silence;
    } amen
} amen
```
