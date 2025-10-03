# Matrix Operations Library

This project provides a **custom Matrix class** implemented in Python with NumPy.  
It includes methods for performing common linear algebra operations such as:

- Row Reduced Echelon Form (RREF)  
- Determinant calculation  
- Matrix Inverse (via Gauss-Jordan elimination)  
- LU Decomposition  
- Gram-Schmidt Orthonormalization  

---

## 📂 Project Structure
project-folder/
│
├── function.py # Contains the Matrix class implementation
├── main.py # Example usage of the Matrix class
└── README.md # Project documentation


---

## 🚀 Features
### 1. RREF
Reduces a matrix to its row-reduced echelon form.

### 2. Determinant
Computes the determinant using Gaussian elimination with pivoting.  
Handles **singular matrices** safely.

### 3. Inverse
Computes the inverse using **Gauss-Jordan elimination**.  
Raises an error if the matrix is singular.

### 4. LU Decomposition
Performs LU decomposition with partial pivoting.  
Returns **L** (lower triangular) and **U** (upper triangular).  

### 5. Gram-Schmidt
Performs **Gram-Schmidt orthonormalization** on a set of column vectors.  
Returns an orthonormal basis.

---

## 📦 Requirements
- Python 3.8+  
- NumPy  

Install dependencies:
```bash
pip install numpy
