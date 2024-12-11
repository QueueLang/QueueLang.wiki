# QueueLang Plugin System

QueueLang supports the use of external plugins to extend functionality. This page covers how to create and use plugins in QueueLang.

## 1. **Creating a Plugin**

To create a plugin, you will write a QueueLang script just like a normal program. The key difference is that the file will be saved with a `.qlpkg` extension. 

### Example:

```
# plugin.qlpkg
func greet(name) {
    return "Hello, " + name
}
```

Once this file is written, it can be imported into any other QueueLang program using the `import` statement.

---

## 2. **Using Plugins**

To use a plugin, you can import it into your main QueueLang script. If the plugin is stored in a `.qlpkg` file, you can simply reference its name without the file extension.

### Example:

```
import plugin
print(plugin.greet("Alice"))
```

### Output:

```
Hello, Alice
```

---

## 3. **Loading External QueueLang Libraries in Plugins**

QueueLang allows you to use other  libraries in your plugins. Simply import the module within your `.qlpkg` file.

### Example:

```
# math_plugin.qlpkg
import another_plugin

func calculate_square_root(x) {
    return math.sqrt(x)
}
```

Then, you can use this plugin just like any other QueueLang function.

### Example:

```
import math_plugin
print(math_plugin.calculate_square_root(25))
```

### Output:

```
5.0
```

---

## 4. **Installing Plugins**

Plugins can be manually added by placing the `.qlpkg` file in the correct directory, or they can be installed via the command line once the plugin system is fully integrated.

### Example:

```
queuelang install plugin_name
```

This will download and install the plugin so it can be used within your projects.

---

## 5. **Managing Dependencies**

If your plugin depends on other plugins or external packages, you can list those dependencies in a `.dependencies` file. This will ensure all necessary components are available when the plugin is used.

### Example of `.dependencies` file:

```
plugin_name
math
external_package
```

When the main program runs, QueueLang will automatically check and load the required dependencies before executing the plugin.

---

## Conclusion

QueueLang's plugin system allows you to expand your programs with external functionality, making it easy to share and reuse code. By creating `.qlpkg` files and managing dependencies, you can build powerful, modular programs in QueueLang.
