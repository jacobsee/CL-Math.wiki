# Function Overview

***

## CreateSquareMatrix

Creates a square matrix object of single-precision floating-point values.

### Definition
```c++
Matrix CreateSquareMatrix(int side_length, int type);
```

### Arguments
1. `side_length` - _An integer representing the length of a single side of a square matrix._
2. `type` - _Initialization type. Either INIT_ZEROES or INIT_RANDOM._

***

## PrintMatrix

Prints the contents of a square matrix object to the console's standard output.

### Definition
```c++
void PrintMatrix(Matrix m, int side_length);
```

### Arguments
1. `m` - _The matrix object to be printed._
2. `side_length` - _The length of one side of the input matrix._

***

## CLSquareMatrixMultiply

Multiplies two input matrices using OpenCL, either on the CPU or on an available GPU.

### Definition
```c++
void CLSquareMatrixMultiply(Matrix src_a_matrix, Matrix src_b_matrix, Matrix &dest_h, int side_length, int device_type);
```

### Arguments
1. `src_a_matrix` - _First matrix object to be multiplied._
2. `src_b_matrix` - _Second matrix object to be multiplied._
3. `dest_h` - _The matrix object to be populated with the multiplication result._
4. `side_length` - _The length of one side of one of the square input matrices._
5. `device_type` - _The target device to perform the multiplication. Either DEVICE_TYPE_CPU or DEVICE_TYPE_GPU._

***

## Free

Frees the memory occupied by a matrix object.

### Definition
```c++
void Free(Matrix m, int size);
```

### Arguments
1. `m` - _The matrix object to be freed._
2. `size` - _The length of one side of the square matrix object to be freed._