# QuickCalculator User Guide

This wiki page will serve as a user guide for the QuickCalculator object. Kernel execution through this object does not necessarily require all matrices to be pre-loaded into memory, unlike MemoryCalculator, but it does support that functionality. This object is desgined for repeat calculations where some arguments are shared but not others, and chaining the outputs together is not required. This struct will likely be more memory efficient than [MemoryCalculator](MemoryCalculator-User-Guide), and can be more versatile due to the ability to load matrices on the fly for a single calculation.

## Prerequisites

Prerequisites for use of the QuickCalculator object include imports and initialization.

### Imports
```rust
use gpurs::linalg::Matrix; // Required for use of QuickCalculator
use gpurs::gpu::{
    QuickCalculator, // Required for use of QuickCalculator
    QuickParameterFunction, // Only required if you plan on executing a custom kernel
};
```

### Initialization

QuickCalculator objects require a precision parameter, either f32 or f64 (float vs double in other languages). Choose the option that best suits you, just make sure your matrices and kernel code match up with your choice. 

When initializing your QuickCalculator object, make sure to make it mutable. Otherwise you will not be able to store matrices to GPU memory or execute kernels. The init() method can also return an error, so make sure to handle that accordingly.

```rust
let mut calc: QuickCalculator<f64> = QuickCalculator::<f64>::init()?;
```

## Storing Matrices to GPU Memory

QuickCalculator's kernels do not necessarily require all matrices to be pre-loaded for use in kernel execution, but if you plan on re-using some matrices but not others it could be advantageous. All buffers are cleared when the QuickCalculator exits scope.

To store a matrix in QuickCalculator, use the store_matrix() method. This will return an index of type usize that will be used to reference this matrix for future kernel execution. This method can return an error.

```rust
let memory_index: usize = calc.store_matrix(matrix)?;
```

## Executing a Pre-made gpurs Kernel

In this example we will use the halfquick_mat_mul() method on our QuickCalculator object. This method takes two arguments: the memory index corresponding to the left matrix, and a reference to the right matrix. Calling halfquick_mat_mul() will output the resulting matrix from the multiplication operation. This method can return an error.

```rust
let matrix_c: Matrix<f64> = calc.halfquick_mat_mul(memory_index_a, &matrix_b)?;
```

## Using your own Kernel

The QuickCalculator object also allows you to store your own custom kernels for use with the assisted memory management provided by your QuickCalculator instance.

You will need 3 things to get started:

1. A str reference containing your kernel function (using the format shown in the code snippet below).
Ensure that your arguments are listed in the order shown in the code snippet, otherwise your kernel will not execute properly. Your output should be the first argument, then all input floats, then all input ints, then all pre-loaded input matrices, then all temporarily loaded matrices.

```rust
let kernel: &str = r#"
kernel void kernel_name (
    global double* output, // This will be the output of your kernel
    const double input_doubles, // List any doubles (if any) your kernel needs to run here
    const int input_int, // List any ints (if any) your kernel needs to run here
    const global double* input_loaded_matrix, // List any pre-loaded Matrices your kernel needs to run here
    const global double* input_quick_matrix, // List any temporarily loaded Matrices your kernel needs to run here
) {
    // Insert your kernel code here
}
"#;
```

2. A str reference containing your kernel name (this is the same as your function name in your kernel code)

```rust
let kernel_name: &str = "kernel_name";
```

3. An instance of the QuickParameterFunction type. This is a boxed closure that inputs two Option<Vec<&Matrix>> and outputs a Result<(usize, usize, Vec<usize>)>. The inputs are all of your input matrices (first the pre-loaded ones, then the temporarily loaded ones), and the outputs are the number of rows in your output matrix, the number of columns in your output matrix, and a vector of your work sizes. This function is also your opportunity to do error checking for your custom kernel.

```rust
let parameter_function: MemoryParameterFunction<f64> = Box::new(
    | input_stored_mats: Option<Vec<&Matrix<f64>>>, input_temp_mats: Option<Vec<&Matrix<f64>>> |
        -> Result<(usize, usize, Vec<usize>)>
    {
        // Do your error checking

        // Do any needed calculations

        return Ok((output_rows, output_cols, work_sizes))
    }
);
```

Next, load the custom function into your QuickCalculator instance using the load_custom_fn() method. This will return an index of type usize that will be used to reference this custom kernel execution. This method must be executed within an unsafe block, and can return an error.

```rust
let custom_fn_index: usize = unsafe {
    calc.load_custom_fn(kernel, kernel_name, parameter_function)?
};
```

To execute your custom kernel, use the exec_custom_fn() method. This method takes 4 arguments: the index of your custom kernel, an optional vector of your input floats, an optional vector of your input ints, an optional vector of your pre-loaded input matrix indices, and an optional vector of references to your temporarily loaded matrices. Calling exec_custom_fn() will output the resulting matrix from the multiplication operation. This method must be executed within an unsafe block, and can return an error.

```rust
let output_matrix: Matrix<f64> = unsafe {
    calc.exec_custom_fn(
        custom_idx,
        input_floats,
        input_ints,
        input_stored_mats,
        input_temp_mats
    )?
};
```