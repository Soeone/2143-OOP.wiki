# Exception Handling
Exception Handling lets a program catch and manage errors so it can continue running or fail safely.

# Memory Management (Garbage Collection, Pointers)
Memory Management refers to how a program allocates, uses, and frees memory during execution.

## Garbage Collection
Garbage Collections are used as a tool that automatically removes unused objects from memory to prevent memory leaks.

## Pointers
Pointers are used to store memory addresses instead of values by allowing direct control of memory in languages like C and C++.

<img width="1000" height="500" alt="PointersinC" src="https://github.com/user-attachments/assets/7f0ca293-1b33-497a-878c-59657220e0dd" />



# Automatic and Manual Memory Allocation

## Automatic Memory Allocation
Automatic Memory Allocation occurs when the system allocates and releases memory on behalf of the programmer which 
typically is used for local variables and managed environments.

## Manual Memory Allocation
Manual Memory Allocation is when the programmer explicitly requests and frees memory using functions such as 
new/delete in C++ in order to give them full control of the program but it also poses the risk of memory leaks and errors.


# Smart Pointers (C++ Specific)
Smart Pointers are objects in C++ that manage dynamic memory automatically for the user in order to be sure that they ensure memory is safely released 
when no longer needed.

(Sources Used) 
1. https://learn.microsoft.com/en-us/cpp/cpp/pointers-cpp?view=msvc-170
2. https://learn.microsoft.com/en-us/dotnet/standard/automatic-memory-management
3. https://learn.microsoft.com/en-us/windows/win32/memory/comparing-memory-allocation-methods
4. https://www.geeksforgeeks.org/cpp/cpp-dereferencing