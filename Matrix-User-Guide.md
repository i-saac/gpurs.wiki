# Matrix User Guide

This wiki page will serve as a user guide for the Matrix object. This object is one of the core elements of gpurs, encompassing a general array format similar to numpy's array in python or a general matrix in MATLAB.

## Prerequisites

Prerequisites for use of the Matrix object include imports and initialization.

### Imports
```rust
use gpurs::linalg::{
    Matrix, // Required for use of Matrices
    MatrixUtilities, // Provides some nice utility functions but is not strictly necessary
    Axis // Required for some of the functions packaged with MatrixUtilities
};
```

### Initialization
MemoryCalculator objects require a precision parameter, either f32 or f64 (float vs double in other languages). Choose the option that best suits you, most functions should work either way (if any do not, please let me know on github!). 

Matrix objects are created using the new() method, which requires an input vector, the desired number of rows for the output matrix, and the desired number of columns. For a row vector the number of rows would be 1, and for a column vector the number of columns would be 1. This method can return an error if the input vector's length doesn't match up with the target number of elements in the output matrix, so make sure to handle that accordingly.

```rust
let data: Vec<f32> = vec![1.0, 2.0, 3.0, 4.0];

let matrix: Matrix<f32> = Matrix::<f32>::new(data, 2, 2)?;
```

Matrices of zeros and ones as well as the identity matrix can be created using dedicated methods.

## Indexing

Matrices can be indexed using the format `matrix[[row, col]]`. This requires two sets of square brackets, using just one will not work. If your matrix has been declared as mutable, you can also change the value at an index.