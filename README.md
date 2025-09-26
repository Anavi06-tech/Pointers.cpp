🎯 Pointers in C++

🧭 AIM

To understand and implement pointers in C++, exploring their behavior, arithmetic, and applications in memory manipulation and data access.


---

📚 THEORY

📌 What Are Pointers?

A pointer is a variable that stores the memory address of another variable. It allows indirect access to data, enabling dynamic memory management and efficient handling of arrays and functions.

Declared using * (example: int *ptr)

Initialized with address using & (example: ptr = &a)

Dereferenced using *ptr to access the value stored at that memory location



---

📌 Pointer Arithmetic

Pointers support arithmetic operations, especially useful for array traversal.

Increment (ptr++) → moves pointer to the next element in memory (size depends on data type)

Decrement (ptr--) → moves pointer to the previous element

Subtraction (ptr1 - ptr2) → gives the number of elements between two pointers



---

🔄 Common Operations with Pointers

Operation	Description

Dereferencing	Access the value at the memory location pointed by the pointer
Address Access	Using & operator to get the address of a variable
Pointer Arithmetic	Incrementing, decrementing, or subtracting pointer positions
Swapping Values	Exchanging values using pointers without extra memory
Array Traversal	Iterating over array elements using pointers instead of indices



---

⚙️ Best Practices and Tips

✅ Always initialize pointers before use to prevent undefined behavior.
✅ Use pointer arithmetic carefully and stay within memory boundaries.
✅ Prefer smart pointers (like unique or shared pointers) in modern C++ for safety.
✅ Avoid dangling pointers (accessing memory that has been freed).
✅ Use pointers for efficient operations like swapping, reversing arrays, or traversing memory.


---

📋 Algorithms

✅ Reverse an Array Using Pointers

1. Declare an array.


2. Set a pointer to the first element (start) and another to the last element (end).


3. While start < end:

Swap the values at start and end.

Increment start and decrement end.



4. Print the reversed array.




---

✅ Reverse a String Using Pointers

1. Take input string.


2. Calculate its length.


3. Set a pointer to the last character of the string.


4. While the pointer is greater than or equal to the start:

Print the character at the pointer.

Decrement the pointer.





---

✅ Pointer Arithmetic Across Data Types

1. Declare variables of types int, float, char, and bool.


2. Assign a pointer to each variable.


3. Print the pointer address before increment.


4. Increment the pointer.


5. Print the pointer address after increment.


6. Observe that the memory jump depends on the data type size.




---

✅ Value Difference vs Pointer Distance

1. Declare an array, for example {10, 20, 30, 40, 50}.


2. Set one pointer to the last element and another to the second element.


3. Calculate value difference → subtract the values stored at both pointers.


4. Calculate index difference → subtract the pointer positions.


5. Print both results.




---

🧠 CONCLUSION

Pointers in C++ provide direct access to memory, making them powerful for tasks such as dynamic memory allocation, array manipulation, and passing data to functions efficiently.
Mastering dereferencing, pointer arithmetic, and safe usage builds the foundation for advanced programming concepts such as linked lists, trees, memory management, and system-level programming.
