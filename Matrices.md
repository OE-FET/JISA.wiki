# Matrices <!-- omit in toc -->

Matrices are represented in `JISA` as `Matrix<T>` objects. `Matrix` employs a generic type, `T`, to allow for matrices "of" different types of elements.

There are three implementations built-in to `JISA`:

- `RMatrix` for real numbers
- `CMatrix` for complex numbers
- `MatrixMatrix` for making matrices of matrices

### Contents
1. [Creating a Real Matrix](#creating-a-real-matrix)
2. [Creating a Complex Matrix](#creating-a-complex-matrix)
3. [Matrix of Matrices](#matrix-of-matrices)
4. [Creating Matrices of Other Types](#creating-matrices-of-other-types)
5. [Populating a Matrix](#populating-a-matrix)
   1. [Setting All Elements at Creation](#setting-all-elements-at-creation)
   2. [Setting One Element](#setting-one-element)
   3. [Set Entire Rows or Columns](#set-entire-rows-or-columns)
   4. [Setting All Elements at Once](#setting-all-elements-at-once)
6. [Extracting Values and Submatrices](#extracting-values-and-submatrices)
7. [Multiplication and Division](#multiplication-and-division)
8. [Determinant, Singularity, Inversion and Left-Division](#determinant-singularity-inversion-and-left-division)
9. [Addition and Subtraction](#addition-and-subtraction)
10. [Kotlin Operator Overloading](#kotlin-operator-overloading)
11. [Mapping](#mapping)

## Creating a Real Matrix

To create a matrix of real numbers, you just instantiate an `RMatrix` object like so:

```java
RMatrix matrix = new RMatrix(numRows, numCols);
```

For instance, if we were to write:

```java
RMatrix matrix = new RMatrix(4, 5);
```

then we will have just created:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\end{bmatrix}" title="\begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\end{bmatrix}" /></p>

`RMatrix` objects implement `Matrix<Double>` so, if needed, you can type them as such:

```java
Matrix<Double> matrix = new RMatrix(2, 3);
```

You can create row and column matrices by using the `Row` and `Column` sub-classes like so:

```java
RMatrix matrix = new RMatrix.Row(1, 2, 3, 4, 5);
```

would create:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3&4&5\end{bmatrix}" title="\begin{bmatrix}1&2&3&4&5\end{bmatrix}" /></p>

or writing

```java
RMatrix matrix = new RMatrix.Col(1, 2, 3, 4, 5);
```

would create:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1\\2\\3\\4\\5\end{bmatrix}" title="\begin{bmatrix}1\\2\\3\\4\\5\end{bmatrix}" /></p>

You can also create an identity matrix of size `n` by using:

```java
RMatrix identity = new RMatrix.Identity(n);
```

For instance:

```java
RMatrix matrix = new RMatrix.Identity(4);
```

would create:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&0&0&0\\0&1&0&0\\0&0&1&0\\0&0&0&1\end{bmatrix}" /></p>

## Creating a Complex Matrix

Creating a matrix of complex numbers can be done by instantiating the `CMatrix` class like so:

```java
CMatrix matrix = new CMatrix(numRows, numCols);
```

Much like with `RMatrix` you can also create `Row`, `Col` and `Identity` matrices:

```java
CMatrix row = new CMatrix.Row(elements...);
CMatrix col = new CMatrix.Col(elements...);
CMatrix idn = new CMatrix.Identity(size);
```

For instance:

```java
CMatrix A = new CMatrix.Row(
    new Complex(1.0, 3.0),
    new Complex(0.2, 1.2),
    new Complex(1.4, 9.2)
);

CMatrix B = new CMatrix.Col(
    new Complex(1.0, 3.0),
    new Complex(0.2, 1.2),
    new Complex(1.4, 9.2)
);

CMatrix C = new CMatrix.Identity(3);
```

will result in the following:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\\&space;A&space;=&space;\begin{bmatrix}&space;1.0&space;&plus;&space;3.0i&space;&&space;0.2&space;&plus;&space;1.2i&space;&&space;1.4&space;&plus;&space;9.2i&space;\end{bmatrix}\\\\&space;B&space;=&space;\begin{bmatrix}&space;1.0&space;&plus;&space;3.0i&space;\\&space;0.2&space;&plus;&space;1.2i&space;\\&space;1.4&space;&plus;&space;9.2i&space;\end{bmatrix}\\\\\\&space;C&space;=&space;\begin{bmatrix}&space;1&space;&plus;&space;0i&space;&&space;0&space;&plus;&space;0i&space;&&space;0&space;&plus;&space;0i\\&space;0&space;&plus;&space;0i&space;&&space;1&space;&plus;&space;0i&space;&&space;0&space;&plus;&space;0i\\&space;0&space;&plus;&space;0i&space;&&space;0&space;&plus;&space;0i&space;&&space;1&space;&plus;&space;0i\\&space;\end{bmatrix}"/></p>

## Matrix of Matrices

You can create a matrix of matrices by using the `MatrixMatrix<Type>` class like so:

```java
Matrix<Matrix<Type>> = new MatrixMatrix<Type>(zero, unity, numRows, numCols);
```

where `zero` and `unity` are the matrices to be considered as zero and unity respectively (ie zero matrix and identity matrix).

For example:

```java
Matrix<Matrix<Double>> matrix = new MatrixMatrix(
    new RMatrix(2,2), new RMatrix.Identity(2),
    3, 3
);
```

creates a `Matrix` that looks like this:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}\\&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;&&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;&&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;\\&space;\\&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;&&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;&&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;\\&space;\\&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;&&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;&&space;\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}\\\\&space;\end{bmatrix}" /></p>

Then we can do something like:

## Creating Matrices of Other Types

You can create matrices that contain any type of object you wish. However, you need to define what it means to perform the following operations on such objects:

- Addition
- Subtraction
- Multiplication
- Division
- Copying / Cloning

as well as defining what values correspond to zero and unity for these objects.

To create such a matrix, we will first need to create a so-called "factory" object. We can then use our factory object to create as many of these custom matrices as we like without having to re-define the operations each time. Creating such a factory is done like so:

```java
MatrixFactory<Type> factory = new MatrixFactory<>(
    zeroValue,
    unityValue,
    (a, b) -> // How to add b to a
    (a, b) -> // How to subtract b from a
    (a, b) -> // How to multiply a by b
    (a, b) -> // How to divide a by b
    (a)    -> // How to create a copy of a
);
```

```kotlin
val factory = MatrixFactory<Type>(
    zeroValue,
    unityValue,
    { a, b -> ... }, // Add b to a
    { a, b -> ... }, // Subtract b from a
    { a, b -> ... }, // Multiply a by b
    { a, b -> ... }, // Divide a by b
    { a    -> ... }  // Copy a
)
```

```python
factory = MatrixFactory(
    zeroValue,
    unityValue,
    lambda a, b : ..., # Add b to a
    lambda a, b : ..., # Subtract b from a
    lambda a, b : ..., # Multiply a by b
    lambda a, b : ..., # Divide a by b
    lambda a : ...     # Copy a
)
```

You can then create matrices like so:

```java
Matrix<Type> matrix = factory.create(numRows, numCols);
```

For instance, let's say we wanted to create matrices of fractional values represented as `Fraction` objects (from the apache commons maths library), ie values like:

```java
Fraction twoThirds = new Fraction(2.0, 3.0);
```

then we would create a factory like so:

```java
MatrixFactory<Fraction> factory = new MatrixFactory<>(
    Fraction.ZERO,
    Fraction.ONE,
    (a, b) -> a.add(b),
    (a, b) -> a.subtract(b),
    (a, b) -> a.multiply(b),
    (a, b) -> a.divide(b),
    (a) -> new Fraction(a.getNumerator(), a.getDenominator())
);
```

then we can create `Fraction` matrices using `create(...)`. For example:

```java
Matrix<Fraction> matrixA = factory.create(2, 2,
    new Fraction(2, 3), new Fraction(3, 11),
    new Fraction(1, 6), new Fraction(5, 9)
);
```

will result in:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}\\&space;&\dfrac{2}{3}&space;&&space;&&space;\dfrac{3}{11}&&space;\\\\&space;&\dfrac{1}{6}&space;&&space;&&space;\dfrac{5}{9}&\\\\&space;\end{bmatrix}"/></p>

You can also create row, column and identity matrices:

```java
Matrix<Fraction> row = factory.createRow(new Fraction(1,3), new Fraction(1,6), ...)
Matrix<Fraction> col = factory.createCol(new Fraction(1,3), new Fraction(1,6), ...)
Matrix<Fraction> idn = factory.createIdentity(4); // 4x4 identity matrix
```

Alternatively, you can extend the `AbtractMatrix<Type>` abstract class to create your own `Matrix` classes. 

```java
public class FractionMatrix extends AbstractMatrix<Fraction> {

    public FractionMatrix(int rows, int cols) {
        super(Fraction.ZERO, Fraction.ONE, rows, cols);
    }

    public Fraction add(Fraction a, Fraction b) {
        return a.add(b);
    }

    public Fraction subtract(Fraction a, Fraction b) {
        return a.subtract(b);
    }

    public Fraction multiply(Fraction a, Fraction b) {
        return a.multiply(b);
    }

    public Fraction divide(Fraction a, Fraction b) {
        return a.divide(b);
    }

    public Fraction copy(Fraction a) {
        return new Fraction(a.getNumerator(), a.getDenominator());
    }

}
```

thus allowing:

```java
Matrix<Fraction> matrix = new FractionMatrix(numRows, numCols);
```

## Populating a Matrix

The first thing you will likely want to do is populate your matrix with values. By default, newly constructed matrices will contain all zeros to being with. To set what you want the values to be there are several methods available:

```java
matrix.set(...);          // Set one element
matrix.setRow(...);       // Set all elements in one row
matrix.setCol(...);       // Set all elements in one column
matrix.setDiagonal(...);  // Set all elements in leading diagonal
matrix.setAll(...);       // Set all elements at once
```

In this section `T` is used in place of the type of value being stored in the matrix (ie `Double` for real matrices or `Complex` for complex).

### Setting All Elements at Creation

You can define the value of each element when creating most types of matrix by listing them in order. For example, when creating an `RMatrix`:

```java
RMatrix matrix = new RMatrix(int numRows, int numCols, T... elements);
```

where `T...` indicates a variable number of arguments of type `T`. For instance we could create the following:

```java
RMatrix matrix = new RMatrix(3, 3, 1, 2, 3, 4, 5, 6, 7, 8, 9);
```

resulting in the following:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;1&space;&&space;2&space;&&space;3\\&space;4&space;&&space;5&space;&&space;6\\&space;7&space;&&space;8&space;&&space;9&space;\end{bmatrix}" title="\begin{bmatrix} 1 & 2 & 3\\ 4 & 5 & 6\\ 7 & 8 & 9 \end{bmatrix}" /></p>

To make the code more readable (and to make it look more like the matrix itself) you could split it over multiple lines like so:

```java
RMatrix matrix = new RMatrix(3, 3,
    1, 2, 3, 
    4, 5, 6, 
    7, 8, 9
);
```

Alternatively, you can define an `RMatrix` using a MATLAB-style string:

```java
RMatrix matrix = new RMatrix("[ 1, 2, 3; 4, 5, 6; 7, 8, 9 ]");
// or without [...]
RMatrix matrix = new RMatrix("1, 2, 3; 4, 5, 6; 7, 8, 9");
```

### Setting One Element

Setting the value of one element at a time can be achieved by use of `set(...)`:

```java
matrix.set(int row, int col, T value);
```

For example, if we have the following:

```java
RMatrix matrix = new RMatrix(2,2);
```

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}" title="\begin{bmatrix} 0 & 0\\ 0 & 0 \end{bmatrix}" /></p>

Then calling:

```java
matrix.set(0, 1, 3.5);
```

will cause the following change:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;0&space;&&space;0\\&space;0&space;&&space;0&space;\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}&space;0&space;&&space;3.5\\&space;0&space;&&space;0&space;\end{bmatrix}" title="\begin{bmatrix} 0 & 0\\ 0 & 0 \end{bmatrix} \rightarrow \begin{bmatrix} 0 & 3.5\\ 0 & 0 \end{bmatrix}" /></p>

### Set Entire Rows or Columns

Setting entire rows/columns can be achieved by use of the following methods:

```java
matrix.setRow(int rowIndex, T... values);
matrix.setCol(int colIndex, T... values);
```

Where `T...` indicates a variable number of `T` arguments.

For instance, let's say we had the following:

```java
RMatrix matrix = new RMatrix(2, 5);
```

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0\\&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;\end{bmatrix}"/></p>

We could set the entire first row by calling:

```java
matrix.setRow(0, 4, 3, 7, 8, 4);
```

causing the following change:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0\\&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}&space;4&space;&&space;3&space;&&space;7&space;&&space;8&space;&&space;4\\&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;\end{bmatrix}"/></p>

Then, by calling:

```java
matrix.setCol(3, 2, 4);
```

we would get:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;4&space;&&space;3&space;&&space;7&space;&&space;8&space;&&space;4\\&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}&space;4&space;&&space;3&space;&&space;7&space;&&space;2&space;&&space;4\\&space;0&space;&&space;0&space;&&space;0&space;&&space;4&space;&&space;0&space;\end{bmatrix}"/></p>

You can also do this by supplying a row or column matrix respectively:

```java
RMatrix rowMatrix = new RMatrix.Row(1, 2, 3, 4, 5);
RMatrix colMatrix = new RMatrix.Col(12, 32);
RMatrix matrix    = new RMatrix(2, 5);

matrix.setRow(0, rowMatrix);
matrix.setCol(3, colMatrix);
```

resulting in the following changes:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0\\&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}&space;1&space;&&space;2&space;&&space;3&space;&&space;4&space;&&space;5\\&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;&&space;0&space;\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}&space;1&space;&&space;2&space;&&space;3&space;&&space;12&space;&&space;5\\&space;0&space;&&space;0&space;&&space;0&space;&&space;32&space;&&space;0&space;\end{bmatrix}"/></p>

### Setting All Elements at Once

Similar to how you can define all elements when creating most types of `Matrix`, you can set the value of all elements after creation by use of `setAll(...)`:

```java
matrix.setAll(T... values);
```

where `T...` indicates a variable number of `T` arguments. The number you supply should equal the number of elements there are in the matrix.

For example, if we have the following `Matrix`:

```java
RMatrix matrix = new RMatrix(3, 3);
```

then calling the following:

```java
matrix.setAll(
    1, 2, 3,
    4, 5, 6,
    7, 8, 9
);
```

will result in the matrix becoming:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}&space;1&space;&&space;2&space;&&space;3\\&space;4&space;&&space;5&space;&&space;6\\&space;7&space;&&space;8&space;&&space;9&space;\end{bmatrix}" title="\begin{bmatrix} 1 & 2 & 3\\ 4 & 5 & 6\\ 7 & 8 & 9 \end{bmatrix}" /></p>

## Extracting Values and Submatrices

In this section `Type` is a place-holder for whatever type of elements are stored in the matrix. (Replace with `Double` for real numbers or `Complex` for complex numbers).

Inidividual matrix elements can be extracted by use of `get(...)` like so:

```java
Type value = matrix.get(row, column);
```

Entire rows and columns can also be extracted a arrays like so:

```java
Type[] row    = matrix.getRowArray(row);
Type[] column = matrix.getColumnArray(column);
```

You can also extract rows and columns as sub-matrices by use of:

```java
Matrix<Type> row    = matrix.getRowMatrix(row);
Matrix<Type> column = matrix.getColumnMatrix(column);
```

Any arbitrary sub-matrix can be extraced by use of `getSubMatrix(...)`:

```java
Matrix<Type> sub = matrix.getSubMatrix(startRow, endRow, startCol, endCol);
```

For instance, if `matrix` was:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}" title="\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}" /></p>

then calling:

```java
Matrix<Double> sub = matrix.getSubMatrix(1, 2, 0, 1)
```

will result in `sub` containing:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}4&5\\7&8\end{bmatrix}" title="\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix} \rightarrow \begin{bmatrix}4&5\\7&8\end{bmatrix}" /></p>

## Multiplication and Division

Matrix multiplication is performed by use of the `multiply(...)` method. For instance if we have two matrices `A` and `B`, then we can multiply them by use of:

```java
Matrix<Type> A = ...;
Matrix<Type> B = ...;
Matrix<Type> C = A.multiply(B);
```

Similarly, matrix "division" (ie multiplying `A` by the inverse of `B`) can be done by calling:

```java
Matrix<Type> C = A.divide(B);
```

Both of these operations can be done element-wise instead. That is instead of performing matrix multiplication, a new matrix is instead created by multiplying the same elements in each matrix also known as the Hadamard product:

```java
Matrix<Type> C = A.elementMultuply(B);
Matrix<Type> D = A.elementDivide(B);
```

Mathematically this would be written as:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\\C_{ij}&space;=&space;A_{ij}&space;\cdot&space;B_{ij}\\&space;D_{ij}&space;=&space;A_{ij}&space;/&space;B_{ij}"/></p>

You can also multiply/divide all elements by a single value by supplying `multiply(...)` or `divide(...)` with a single value. For instance, if we had a real matrix we could multiply/divide all elements by 3 like so:

```java
Matrix<Double> A = ...;
Matrix<Double> B = a.multiply(3.0);
Matrix<Double> C = a.divide(3.0);
```

which would be written mathematically as:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\\B_{ij}&space;=&space;3A_{ij}\\\\&space;C_{ij}&space;=&space;\dfrac{A_{ij}}{3}"/></p>

## Determinant, Singularity, Inversion and Left-Division

You can easily calculate the determinant of a `Matrix`, whether it is singular and its inverse by use of the following methods:

```java
Type          detA     = A.getDeterminant();
boolean       sqaure   = A.isSquare();
boolean       singular = A.isSingular();
Matrix<Type>  inverse  = A.getInverse();
```

Further to this, if you have the following problem:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\mathbf{A}\vec{X}=\vec{B}"/></p>

where you know `A` and `B` but want to find `X`, then you can use the `leftDivide(...)` method like so:

```java
Matrix<Type> X = A.leftDivide(B);
```

## Addition and Subtraction

Adding and subtracting two matrices of equal size (ie subtracting each element) can be done by use of `add(...)` and `subtract(...)`.

```java
Matrix<Type> C = A.add(B);
Matrix<Type> D = A.subtract(B);
```

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\\C_{ij}&space;=&space;A_{ij}&space;&plus;&space;B_{ij}\\&space;D_{ij}&space;=&space;A_{ij}&space;-&space;B_{ij}" title="\\C_{ij} = A_{ij} + B_{ij}\\ D_{ij} = A_{ij} - B_{ij}" /></p>

These can also be used with scalar values. For instance, `12.0`:

```java
Matrix<Double> E = A.add(12.0);
Matrix<Double> F = A.subtract(12.0);
```

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\\E_{ij}&space;=&space;A_{ij}&space;&plus;&space;12\\&space;F_{ij}&space;=&space;A_{ij}&space;-&space;12" title="\\E_{ij} = A_{ij} + 12\\ F_{ij} = A_{ij} - 12" /></p>

## Kotlin Operator Overloading

If you are using `Matrix` objects in Kotlin then you can take advantage of Kotlin's operator overloading:

```kotlin
val A = RMatrix(...)
val B = RMatrix(...)
                        // Same as calling:
                        // ========================
A[r, c] = value         // A.set(r, c, value)
val element = A[r, c]   // val element = A.get(r,c)
  
val C = A + B           // A.add(B)
val D = A - B           // A.subtract(B)
val E = A * B           // A.multiply(B)
val F = A / B           // A.divide(B)
```

For example, if we had the following in Java:

```java
RMatrix A = new RMatrix(2, 2);
A.set(0, 0, 12);
A.set(1, 1, 25);

RMatrix B = new RMatrix(2, 2);
B.set(0, 1, 15);
B.set(1, 1, 12);

RMatrix C = A.multiply(B);
RMatrix D = A.add(B);
```

we could write this in Kotlin like so:

```kotlin
val A = RMatrix(2, 2)
A[0, 0] = 12.0
A[1, 1] = 25.0

val B = RMatrix(2, 2)
B[0, 1] = 15.0
B[1, 1] = 12.0

val C = A * B
val D = A + B
```

## Mapping

If we wanted to create a new matrix, `B`, where each element is a function of the same element in a previous matrix, `A`, then we can use the `map(...)` method. This needs to be supplied with a `Function` object/lambda that represents the mapping between `A` and `B`:

```java
Matrix<Type> B = A.map(GFunction<Type, Type> mapping);
```

For example, if `A` is a real matrix and we wanted `B` such that

<p align="center"><img src="https://latex.codecogs.com/svg.latex?B_{ij}=A_{ij}^2+2" /></p>

then we would write
```java
Matrix<Double> B = A.map(x -> x*x + 2);
```

For example, taking a 3x3 matrix

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{matrix}&space;A&space;&&space;&&space;B&space;\\&space;\begin{bmatrix}&space;1&space;&&space;3&space;&&space;5\\&space;4&space;&&space;2&space;&&space;7\\&space;2&space;&&space;3&space;&&space;6&space;\end{bmatrix}&space;&&space;\rightarrow&space;&&space;\begin{bmatrix}&space;3&space;&&space;11&space;&&space;27&space;\\&space;18&space;&&space;6&space;&&space;51\\&space;6&space;&&space;11&space;&&space;38&space;\end{bmatrix}&space;\end{matrix}"/></p>

You can also map with `(row,col)` indices present:

```java
Matrix<Type> B = A.map((row,col,x) -> ...);
```

For example, you may want to use different mappings on every other row:

```java
Matrix<Double> B = A.map((row, col, x) -> {

    if (row % 2 == 0) {
        return x*x;    // x^2 if even
    } else {
        return x*x*x;  // x^3 if odd
    }

});
```

You can map a matrix onto itself (instead of creating a new one) by using `mapSelf(...)` much in the same way:

```java
A.mapSelf(x -> ...);
// or
A.mapSelf((row, col, x) -> ...)
```

You can also map one type of matrix to another. In this case, you need to provide the destination matrix as an argument. 

```java
Matrix<V> mapFrom = ...; // NxM
Matrix<U> mapTo   = ...; // NxM

mapFrom.map(mapTo, GFunction<U,V> mapper);
```

For instance, say we have a matrix of complex numbers and we want a matrix of only the real parts:

```java
Matrix<Complex> comp = ...;
Matrix<Double>  real   = new RMatrix(comp.rows(), comp.cols());

comp.map(real, v -> v.getReal());
```

```java
comp.map(x -> x.pow(0.5));
```