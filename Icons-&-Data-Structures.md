
## 🏛️ `Icons-&-Data-Structures.md`

### Icons (Structs)
You can define custom data structures known as **Icons**.

#### Definition
```logos
icon Disciple {
    name: Text;
    age: HolyInt;
} amen
```

#### Writing (Instantiation)
Use the `write` keyword to create an instance of an Icon.

```logos
inscribe peter = write Disciple {
    name = "Peter",
    age = 30
};
```

#### Access & Amendment
Access fields using dot notation.

```logos
proclaim peter.name;

// Update a field
amend peter.age = 31;
```

### Processions (Lists)
Ordered lists of items.

```logos
inscribe numbers = [10, 20, 30];

// Access
proclaim numbers[0]; // 10

// Mutation
amend numbers[1] = 99;
```