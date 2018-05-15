# INSTRUCTIONS
* Define a templated class that represents two dimensional arrays.
* Include (at least):
  * a constructor
  * an element access method
  * a resize method
  * a destructor
* Using your class, write a function that performs integer matrix multiplication.


# ERROR-CHECKING: 
_Make sure your program never crashes_
* Test your implementation of the class more thoroughly than just trying the one example.


# EXAMPLE: 
Here is an example that performs this matrix multiplication
```
   ( 1  2  1 )     ( 2  1 )     (  5  9 )
   ( 2  1  3 )  x  ( 0  3 )  =  ( 13 11 )
                   ( 3  2 )
```
Code for Above Example: 
```cpp
int main(){
  twoDarray<int> A(2, 3), B(3, 2), C(1, 1);

  A.get(0, 0) = 1;   A.get(0, 1) = 2;   A.get(0, 2) = 1;
  A.get(1, 0) = 2;   A.get(1, 1) = 1;   A.get(1, 2) = 3;

  B.get(0, 0) = 2;   B.get(0, 1) = 1;
  B.get(1, 0) = 0;   B.get(1, 1) = 3;
  B.get(2, 0) = 3;   B.get(2, 1) = 2;

  multiply(A, B, C);

  print(C); 
}
```