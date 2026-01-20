# SyntaX (for Java) 🚀

**SyntaX** is a lightweight, easy-to-use utility library designed to bring the **simplicity of Python's syntax** to the **Java Ecosystem**.

Are you tired of Java's verbose boilerplate code like `Scanner sc = new Scanner(System.in)` just to get a single line of input? **SyntaX** allows you to write cleaner, more readable code. It is the core engine behind the **VorteX File Explorer**, providing high-level abstractions for common tasks.

---

## 🌟 Key Features

* **Python-like Syntax:** Familiar functions like `print()`, `input()`, and `randint()`.
* **Safe Resource Management:** Built-in global `Scanner` handling to prevent "Resource Leak" and "System.in Closed" errors.
* **Zero Dependencies:** Uses only standard Java SE libraries (`java.util`, `java.io`, `java.nio`).
* **VorteX Engine Ready:** Includes optimized methods for file size formatting and directory scanning.
* **Human-Readable Math:** Simplified factorial, power, and square root functions.

---

## 🛠️ Usage & Examples

To keep this documentation clean, we have provided a dedicated example file. You can find comprehensive usage examples covering:

* **Simplified I/O** (print and input with prompts)
* **File Operations** (read_file and write_file using modern NIO)
* **List & Math Helpers** (contains, sum, average, factorial)
* **System Utilities** (clear screen and sleep)

👉 **Check out [samples.java](./samples.java) for ready-to-use code snippets!**

---

## 📂 Installation

1. Download the **bettersyntax.java** file.
2. Place it in your project's source directory (e.g., `E:\Developing\hypernova-developer\SyntaX\Java`).
3. Ensure your files are in the same package or use the `package Java;` directive if required.
4. Call methods using **bettersyntax.methodName()** or use `import static Java.bettersyntax.*;` for the cleanest look.

---

## 🚀 Advanced Installation (System-wide)

If you want to use **SyntaX** across multiple projects without copying the file:

1. Compile the file into a JAR: `jar cvf bettersyntax.jar bettersyntax.class`
2. Add `bettersyntax.jar` to your IDE's **Global Libraries** or **Classpath**.
3. Now you can use it in any project with a simple import!

---

## 💻 Technical Details

The library uses a `private static final Scanner` to maintain a single stream connection to `System.in`. This ensures that calling `input()` multiple times across different classes never crashes the input stream—a common pitfall in standard Java development.

---

## Development Comparison

| Feature | Standard Java (Vanilla) | **SyntaX for Java** (`bettersyntax`) |
| :--- | :--- | :--- |
| **Output** | `System.out.println(x + " " + y);` | `print(x, y);` |
| **User Input** | `Scanner sc = new Scanner(System.in); sc.nextLine();` | `String s = input("Name: ");` |
| **Random Number** | `new Random().nextInt((max - min) + 1) + min;` | `randint(min, max);` |
| **Sleep/Wait** | `Thread.sleep(1000); // with try-catch` | `sleep(1.0);` |
| **File Reading** | `Files.readString(Path.of(file)); // with try-catch` | `read_file("data.txt");` |
| **List Search** | `list.contains(element);` | `contains(list, element);` |
| **Math (Factorial)** | *(Requires manual loop or recursion)* | `factorial(n);` |
| **Clear Screen** | `new ProcessBuilder("cmd", "/c", "cls")...` | `clear();` |

---

### 👨‍💻 Programmer
**hypernova-developer**
