### **Basics of C** 🛠️

C is a foundational language in computer programming, offering features that allow precise control over data and memory. This section covers the building blocks of C, including data types, control structures, and basic programming constructs.

---

#### **Why Basics Matter**
Understanding the basics of C helps you:
- Grasp the concepts of data representation and manipulation.
- Write efficient and error-free code.
- Build a foundation for advanced topics like pointers, memory management, and data structures.

---

### **1. Data Types in C** 📦

In C, **data types** describe the kind of value a variable can hold and determine its representation and behavior in memory.

---

#### **What is a Data Type?**
A **data type** defines:
1. **The kind of data** a variable can store (e.g., integers, characters, floating-point numbers).
2. **The operations** that can be performed on that data (e.g., addition, concatenation).
3. **Memory requirements**, influencing how data is stored in the computer's memory.

> **Why is this important in C?**  
> - C introduced explicit data types (absent in the B language) to enable more efficient memory management and precise control over operations.  
> - Every variable in C is assigned a specific data type, which affects its size and alignment in memory.

---

#### **Memory Representation** 🧠

1. **Primitive Data Types**:
   - **Integer (`int`)**: Typically uses 4 bytes (32 bits) on modern architectures.  
     Example:  
     ```c
     int number = 42; // Stored as a binary representation of 42 in 32 bits.
     ```
   - **Character (`char`)**: Occupies 1 byte (8 bits). It stores:
     - A single character or symbol.
     - Its corresponding ASCII value in binary form.  
     Example:  
     ```c
     char letter = 'A'; // Stored as 65 in binary (ASCII value).
     ```
   - **Floating Point (`float`, `double`)**: Uses the IEEE 754 standard for representing decimals in binary.  
     Example:  
     ```c
     float pi = 3.14; // Stored as a 32-bit approximation.
     ```

2. **Derived Data Types**:
   - **Arrays**: Contiguous memory allocation for elements of the same type.  
     Example:
     ```c
     int arr[3] = {1, 2, 3}; // Stored sequentially in memory.
     ```
   - **Pointers**: Store the memory address of another variable.  
     Example:
     ```c
     int *ptr = &number; // Points to the memory address of 'number'.
     ```

---

#### **Categories of Data Types** 🗂️

1. **Primitive Data Types** (Simple):
   - **`int`**: Whole numbers (positive and negative).
   - **`char`**: Single character or small integers.
   - **`float`**: Single-precision floating-point numbers.
   - **`double`**: Double-precision floating-point numbers.
   - **`void`**: No value (used for functions returning nothing).

2. **Derived Data Types** (Complex):
   - **Arrays**: Collection of elements of the same type.
   - **Pointers**: Variables holding memory addresses.
   - **Structures**: User-defined grouping of variables.
   - **Enumerations**: A list of named integer constants.

---

#### **Behavior and Representation**

The type of data a variable holds determines:
1. **The range of values** it can store:
   - Example: `int` can store from **-2,147,483,648 to 2,147,483,647** (on a 32-bit system).
2. **How it operates in expressions**:
   - Example: Adding two integers differs from adding two floating-point numbers.
3. **How it is stored in memory**:
   - Example: A `char` uses 1 byte, while a `double` typically uses 8 bytes.

> **Illustration**:  
> Consider the integer `5`. It is stored in binary as:
> ```
> 00000000 00000000 00000000 00000101 (in 4 bytes).
> ```

---

### **2. Variables and Declarations**

#### **Variables**
A variable is a named storage location in memory where data of a specific type is stored.

**Declaration Syntax**:
```c
type variable_name;
```

**Example**:
```c
int age = 25; // Declares an integer variable 'age' and assigns 25 to it.
```

#### **Constants**
Constants are variables whose values cannot change during execution.

**Example**:
```c
const float PI = 3.14; // Declares a constant floating-point variable.
```

---

### **3. Control Structures** 🌐

C provides constructs to control the flow of the program:

1. **Conditional Statements**:
   - `if`, `else`, `switch`.
   Example:
   ```c
   if (x > 0) {
       printf("Positive number");
   } else {
       printf("Non-positive number");
   }
   ```

2. **Loops**:
   - **For Loop**:
     ```c
     for (int i = 0; i < 5; i++) {
         printf("%d ", i);
     }
     ```
   - **While Loop**:
     ```c
     int count = 0;
     while (count < 5) {
         printf("%d ", count++);
     }
     ```

---

### **4. Input and Output**

1. **`printf`**:
   - Prints formatted output.
   Example:
   ```c
   printf("Hello, %s!", "World");
   ```

2. **`scanf`**:
   - Reads formatted input.
   Example:
   ```c
   int age;
   scanf("%d", &age);
   ```

---

#### **Conclusion**
C’s data types are a key innovation, offering programmers a way to write efficient and memory-conscious code. By understanding how data is represented and manipulated in memory, you can fully harness the power of C. 

**Next Steps**:  
- Explore [Advanced Topics in C](/Advanced-C.md).  
- Learn about [Type Modifiers](/C-Extras/Type-Modifiers.md).