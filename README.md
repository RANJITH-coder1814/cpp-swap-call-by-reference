# cpp-swap-call-by-reference
C++ 
# C++ Swap Using Call by Reference

This repository contains a simple C++ program that demonstrates swapping two variables using **call by reference** in C++.

## Concepts Covered
- Call by reference
- Reference variables
- Function parameter passing
- Swapping variables

## Source Code
```cpp
#include<iostream>
using namespace std;

void swap(int &x, int &y) {
    int temp = x;
    x = y;
    y = temp;
}

int main() {
    int a = 10, b = 48;
    swap(a, b);
    cout << a << " " << b << endl;
    return 0;
}
