# MemoryCalculator User Guide

This wiki page will serve as a user guide for the MemoryCalculator object. Kernel execution through this object requires matrices to be pre-loaded into memory, and arguments to the execution method are memory indices rather than the matrices themselves. This object is designed for chaining multiple matrix calculations together, and will hold the result of each kernel execution in GPU memory as well as outputting the resulting matrix. This struct will likely be less memory efficient than [QuickCalculator](QuickCalculator-User-Guide), but can have advantages in terms of speed due to the reuse of read buffers as write buffers behind the scenes.

## Prerequisites

Prerequisites for use of the MemoryCalculator object include imports and initialization.

### Imports
```rust
use gpurs::linalg::Matrix; // Required for use of MemoryCalculator
use gpurs::gpu::{
    MemoryCalculator, // Required for use of MemoryCalculator
    MemoryParameterFunction, // Only required if you plan on executing a custom kernel
};
```

### Initialization

MemoryCalculator objects require a precision parameter, either f32 or f64 (float vs double in other languages). Choose the option that best suits you, just make sure your matrices and kernel code match up with your choice. W

When initializing your MemoryCalculator object, make sure to make it mutable. Otherwise you will not be able to store matrices to GPU memory or execute kernels. The init() method can also return an error, so make sure to handle that accordingly.

```rust
let mut calc: MemoryCalculator<f32> = MemoryCalculator::<f32>::init()?;
```

## Storing Matrices to GPU Memory

MemoryCalculator's structure requires all matrices that will be used in kernel execution to be pre-loaded into GPU memory. The outputs of each kernel execution will also be held in GPU memory, allowing operations to be chained together without further memory management. All buffers are cleared when the MemoryCalculator exits scope.

To store a matrix in MemoryCalculator, use the store_matrix() method. This will return an index of type usize that will be used to reference this matrix for future kernel execution. This method can return an error.

```rust
let memory_index: usize = calc.store_matrix(matrix)?;
```

## Executing a Pre-made gpurs Kernel

In this example we will use the mat_mul() method on our MemoryCalculator object. This method takes two arguments, each a memory index corresponding to one of the matrices being multiplied together. Calling mat_mul() will output two values: the resulting matrix from the multiplication operation, and the memory index for that new matrix. This index can then be used in future kernel executions. This method can return an error.

```rust
let (matrix_c, memory_index_c) = calc.mat_mul(memory_index_a, memory_index_b)?;
```

## Using your own Kernel

The MemoryCalculator object also allows you to store your own custom kernels for use with the assisted memory management provided by your MemoryCalculator instance.

You will need 3 things to get started:

1. A str reference containing your kernel function (using the format shown in the code snippet below).
Ensure that your arguments are listed in the order shown in the code snippet, otherwise your kernel will not execute properly. Your output should be the first argument, then all input floats, then all input ints, then all input matrices.

```rust
let kernel: &str = r#"
kernel void kernel_name (
    global float* output, // This will be the output of your kernel
    const float input_float, // List any floats (if any) your kernel needs to run here
    const int input_int, // List any ints (if any) your kernel needs to run here
    const global float* input_matrix, // List any Matrices your kernel needs to run here
) {
    // Insert your kernel code here
}
"#;
```

2. A str reference containing your kernel name (this is the same as your function name in your kernel code)

```rust
let kernel_name: &str = "kernel_name";
```

3. An instance of the MemoryParameterFunction type. This is a boxed closure that inputs a Vec<&Matrix> and outputs a Result<(usize, usize, Vec<usize>)>. The inputs are all of your input matrices, and the outputs are the number of rows in your output matrix, the number of columns in your output matrix, and a vector of your work sizes. This function is also your opportunity to do error checking for your custom kernel.

```rust
let parameter_function: MemoryParameterFunction<f32> = Box::new(
    | input_matrices: Vec<&Matrix<f32>> | -> Result<(usize, usize, Vec<usize>)> {
        // Do your error checking

        // Do any needed calculations

        return Ok((output_rows, output_cols, work_sizes))
    }
);
```

Next, load the custom function into your MemoryCalculator instance using the load_custom_fn() method. This will return an index of type usize that will be used to reference this custom kernel execution. This method must be executed within an unsafe block, and can return an error.

```rust
let custom_fn_index: usize = unsafe {
    calc.load_custom_fn(kernel, kernel_name, parameter_function)?
};
```

To execute your custom kernel, use the exec_custom_fn() method. This method takes 4 arguments: the index of your custom kernel, an optional vector of your input floats, an optional vector of your input ints, and a vector of your input matrix indices. Calling exec_custom_fn() will output two values: the resulting matrix from the multiplication operation, and the memory index for that new matrix. This index can then be used in future kernel executions. This method must be executed within an unsafe block, and can return an error.

```rust
let output_matrix: Matrix<f32> = unsafe {
    calc.exec_custom_fn(
        custom_idx,
        input_floats,
        input_ints,
        input_matrices,
    )?
};
```