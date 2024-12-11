.# Functions and Lambdas in QueueLang

QueueLang supports both functions and lambdas to handle reusable blocks of code. Functions are defined using the `func` keyword, and lambdas are defined in a more compact form. This section explains how to create and use functions and lambdas in QueueLang.

## 1. **Defining Functions**

To define a function in QueueLang, use the `func` keyword followed by the function name and parameters inside `{}`. The function body is enclosed within `{}` as well.

### Example:

```
func greet(name) {
    return "Hello, " + name
}
```

Once defined, the function can be called by using its name and passing the required parameters.

### Example:

```
print(greet("Alice"))
```

### Output:

```
Hello, Alice
```

---

## 2. **Lambda Functions**

Lambda functions in QueueLang are defined using a shorter syntax. A lambda can be assigned to a variable and passed around like any other value. Use the `->` symbol to define a lambda function.

### Example:

```
greet_lambda = lambda name: "Hello, " + name
print(greet_lambda("Bob"))
```

### Output:

```
Hello, Bob
```

---

## 3. **Returning Functions from Functions**

QueueLang allows functions to return other functions, which can be useful for creating higher-order functions.

### Example:

```
func outer_function() {
    func inner_function() {
        return "Inside the inner function!"
    }
    return inner_function
}

inner_func = outer_function()
print(inner_func())
```

### Output:

```
Inside the inner function!
```

---

## 4. **Function Parameters**

Functions in QueueLang can accept any number of parameters, and those parameters can be used in the body of the function as needed. You can also have default values for parameters.

### Example:

```
func add(a = 10, b = 10) {
    return a + b
}

print(add(5))       # Output: 15
print(add(5, 20))   # Output: 25
```

### Output:

```
15
25
```

---

## Conclusion

Functions and lambdas in QueueLang provide flexibility for creating reusable and modular code. By using the `func` keyword, you can define regular functions, return functions, or create anonymous lambdas with minimal syntax. These features enable efficient and concise programming in QueueLang.
