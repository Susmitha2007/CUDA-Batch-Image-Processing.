# CUDA-Batch-Image-Processing.


# GPU-Accelerated Batch Image Processing Using CUDA

## 1. Project Overview

This project demonstrates GPU-accelerated batch image processing using NVIDIA CUDA and C++.

The main objective is to process multiple images efficiently by utilizing GPU parallel computing instead of relying entirely on CPU processing.

The project focuses on applying image processing operations to multiple input images and saving the processed results.

## 2. Project Objectives

- Understand GPU parallel computing using CUDA.
- Perform image processing using GPU acceleration.
- Process multiple images in batches.
- Explore CUDA memory management and CPU-GPU data transfers.
- Understand the practical applications of GPU computing.

## 3. Technologies Used

- **Programming Language:** C++
- **GPU Computing Platform:** NVIDIA CUDA
- **GPU Library:** CUDA NPP (NVIDIA Performance Primitives)
- **Build Tool:** Makefile
- **Execution Environment:** Linux with NVIDIA GPU support

## 4. Image Processing Operations

The project focuses on the following operations:

### RGB to Grayscale Conversion
Converts RGB color images into grayscale images using GPU-based processing.

### 3×3 Box Filtering
Applies a 3×3 box filter to images to demonstrate image smoothing using GPU acceleration.

### Batch Image Processing
Processes multiple input images and saves the corresponding processed output images.

## 5. Project Workflow

1. Load the input images.
2. Initialize the CUDA processing environment.
3. Allocate the required GPU memory.
4. Transfer image data from CPU memory to GPU memory.
5. Perform image processing operations using GPU-based functions.
6. Transfer the processed data back to CPU memory.
7. Save the processed images.
8. Verify the output results.

## 6. Project Structure

Organize the repository to include the following files, where applicable:

- `src/` – CUDA and C++ source code
- `include/` – Header files
- `input/` – Input images
- `output/` – Processed images
- `screenshots/` – Execution evidence
- `Makefile` – Build instructions
- `run.sh` – Execution script
- `README.md` – Project documentation

## 7. Requirements

- NVIDIA GPU
- Compatible NVIDIA GPU driver
- NVIDIA CUDA Toolkit
- CUDA NPP library
- C++ compiler
- GNU Make

## 8. Installation and Execution

First, clone the repository:

```bash
git clone https://github.com/Susmitha2007/CUDA-Batch-Image-Processing.git
cd CUDA-Batch-Image-Processing
```

Check the CUDA installation:

```bash
nvcc --version
```

Build the project using the provided Makefile:

```bash
make
```

Run the application using the actual execution command provided by the project:

```bash
./run.sh
```

Note: Adjust these commands according to the actual project files and execution scripts.

## 9. Expected Output

The application should generate processed image files corresponding to the input images.

The results demonstrate the application of GPU-based image processing operations, including grayscale conversion and box filtering.

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- CUDA programming fundamentals.
- GPU parallel processing.
- CPU-GPU memory management.
- Image processing using CUDA libraries.
- Compiling and executing CUDA applications.
- Applying parallel computing concepts to real-world applications.

## 11. Conclusion

This project helped me understand how GPU acceleration can be applied to image processing tasks. It provided practical exposure to NVIDIA CUDA, parallel computing, and GPU memory management.

It also helped me connect the concepts learned in the CUDA specialization with a practical programming application.

## 12. Author

**Nara Guna Susmitha**

GPU-Accelerated Batch Image Processing Using CUDA

GitHub: https://github.com/Susmitha2007/CUDA-Batch-Image-Processing
