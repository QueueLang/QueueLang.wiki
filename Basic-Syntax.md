# QueueLang Syntax Guide

Welcome to the QueueLang syntax guide! Below are the key syntax elements you'll need to get started with QueueLang.

## 1. **Variable Declaration**

In QueueLang, variables are declared simply by assigning a value to a name.

### Example:

```queuelang
x = 5
name = "John"
```

### Possible Output:

```text
x: 5
name: "John"
```

---

## 2. **Functions**

Functions are defined with the `func` keyword, followed by the function name and parameters in parentheses.

### Example:

```queuelang
func greet (name) {
    print("Hello, " + name)
}
    
greet("Alice")
````

### Output:

```text
Hello, Alice
```

---

## 3. **Conditionals**

QueueLang uses simple `if` statements to handle conditional logic.

### Example:

```queuelang
queue x = 10
if x > 5 {
    print("x is greater than 5")
} else {
    print("x is less than or equal to 5")
}
```

### Output:

```text
x is greater than 5
```

---

## 4. **Importing Packages**

QueueLang uses the `import` keyword to bring in external packages.

### Example:

```queuelang
import math
queue x = math.sqrt(16)
print(x)
```

### Output:

```text
4
```

---

## 5. **Comments**

Comments in QueueLang start with `#`.

### Example:

```queuelang
# This is a single-line comment
x = 5  # This is an inline comment
```

### Output:

```text
# No output for comments
```

---

## Conclusion

With these basic syntax rules, you can start writing and running QueueLang programs. Remember, QueueLang is designed to be simple and readable, so don't hesitate to experiment and build your programs!
