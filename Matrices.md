# Matrices <!-- omit in toc -->

Matrix operations are supported in `JISA` by use of `Matrix` objects.

### Contents
1. [Creating a Matrix](#creating-a-matrix)
2. [Extracting Values and Submatrices](#extracting-values-and-submatrices)
3. [Populating a Matrix](#populating-a-matrix)
4. [Multiplication](#multiplication)
5. [Addition](#addition)
6. [Mapping](#mapping)

## Creating a Matrix

Creating a matrix simply requires you to instantiate a `Matrix` object. This can be done in a number of different ways, but to simply create an "empty" matrix (ie full of zeroes), you need only to specify the dimensions:

```java
Matrix matrix = new Matrix(numRows, numCols);
```

For instance, if we were to write:

```java
Matrix matrix = new Matrix(4, 5);
```

then we will have just created:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\end{bmatrix}" title="\begin{bmatrix}0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\end{bmatrix}" /></p>

Alternatively, you can create row and column matrices by using the `RowMatrix` and `ColumnMatrix` classes respectively:

```java
Matrix matrix = new RowMatrix(1, 2, 3, 4, 5);
```

would create:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3&4&5\end{bmatrix}" title="\begin{bmatrix}1&2&3&4&5\end{bmatrix}" /></p>

or writing

```java
Matrix matrix = new ColumnMatrix(1, 2, 3, 4, 5);
```

would create:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1\\2\\3\\4\\5\end{bmatrix}" title="\begin{bmatrix}1\\2\\3\\4\\5\end{bmatrix}" /></p>

## Extracting Values and Submatrices

Inidividual matrix elements can be extracted by use of `get(...)` like so:

```java
double value = matrix.get(row, column);
```

Entire rows and columns can also be extracted a arrays like so:

```java
double[] row    = matrix.getRow(row);
double[] column = matrix.getColumn(column);
```

You can also extract rows and columns as sub-matrices by use of:

```java
Matrix row    = matrix.getRowMatrix(row);
Matrix column = matrix.getColumnMatrix(column);
```

Any arbitrary sub-matrix can be extraced by use of `getSubMatrix(...)`:

```java
Matrix sub = matrix.getSubMatrix(startRow, endRow, startCol, endCol);
```

For instance, if `matrix` was:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}" title="\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}" /></p>

then calling:

```java
Matrix sub = matrix.getSubMatrix(1, 2, 0, 1)
```

will result in `sub` containing:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}&space;\rightarrow&space;\begin{bmatrix}4&5\\7&8\end{bmatrix}" title="\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix} \rightarrow \begin{bmatrix}4&5\\7&8\end{bmatrix}" /></p>

## Populating a Matrix

You can set the value of individual elements (or "entries") by use of `set(...)`:

```java
matrix.set(row, col, value);
```

For instance, if `matrix` was the following:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}0&0\\0&0\end{bmatrix}" title="\begin{bmatrix}0&0\\0&0\end{bmatrix}" /></p>

then by calling:

```java
matrix.set(1, 0, 2.3);
```

our matrix then becomes:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}0&0\\0&0\end{bmatrix}\rightarrow\begin{bmatrix}0&0\\2.3&0\end{bmatrix}" /></p>

You can set entire rows and columns at once by use of:

```java
matrix.setColumn(colNum, val1, val2, val3, ...);
matrix.setRow(rowNum, val1, val2, val3, ...);
```

For instance, if we were to call:

```java
matrix.setRow(0, 11, 4.3);
```

then our matrix becomes:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}0&0\\2.3&0\end{bmatrix}\rightarrow\begin{bmatrix}11&4.3\\2.3&0\end{bmatrix}" title="\begin{bmatrix}0&0\\2.3&0\end{bmatrix}\rightarrow\begin{bmatrix}11&4.3\\2.3&0\end{bmatrix}" /></p>

You can also set the value of all elements at once by use of `setAll(...)`. This works by setting elements by going along each row. For instance:

```java
Matrix matrix = new Matrix(2, 2);
matrix.setAll(1, 2, 3, 4);
```

will result in:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2\\3&4\end{bmatrix}" title="\begin{bmatrix}0&0\\0&0\end{bmatrix}\rightarrow\begin{bmatrix}1&2\\3&4\end{bmatrix}" />

This can be used to make your code look more like the resulting matrix by splitting rows onto new lines like so:

```java
Matrix matrix = new Matrix(3, 4);

matrix.setAll(
    1,  2,  3,  4,
    5,  6,  7,  8,
    9, 10, 11, 12
);
```

resulting in:

<p align="center"><img src="https://latex.codecogs.com/svg.latex?\begin{bmatrix}1&2&3&4\\5&6&7&8\\9&10&11&12\end{bmatrix}" title="\begin{bmatrix}1&2&3&4\\5&6&7&8\\9&10&11&12\end{bmatrix}" /></p>

## Multiplication

Matrix multiplication is performed by use of the `multiply(...)` method. For instance if we have two matrices `A` and `B`, then we can multiply them by use of:

```java
Matrix A = ...;
Matrix B = ...;
Matrix C = A.multiply(B);
```

Also, multiplication by a scalar can be achieved by use of the same method. For example, to multiply every element by 3:

```java
Matrix result = matrix.multiply(3.0);
```

## Addition

Matrix addition is done by use of `add(...)` which can be used either to add another, equal-sized, matrix:

```java
Matrix C = A.add(B);
```

or to add a scalar value to every element:

```java
Matrix result = matrix.add(12.0);
```

## Mapping

If we wanted to create a new matrix, `B`, where each element is a function of the same element in a previous matrix, `A`, then we can use the `map(...)` method. This needs to be supplied with a `Function` object/lambda that represents the mapping between `A` and `B`:

```java
Matrix B = A.map(Function mapping);
```

For example, if we wanted `B` such that

<p align="center"><img src="https://latex.codecogs.com/svg.latex?B_{ij}=A_{ij}^2 + 2" /></p>

then we would write
```java
Matrix B = A.map(x -> x*x + 2);
```

For example, taking a 3x3 matrix

<p align="center"><img src="https://latex.codecogs.com/gif.latex?\begin{matrix}&space;A&space;&&space;&&space;B&space;\\&space;\begin{bmatrix}&space;1&space;&&space;3&space;&&space;5\\&space;4&space;&&space;2&space;&&space;7\\&space;2&space;&&space;3&space;&&space;6&space;\end{bmatrix}&space;&&space;\rightarrow&space;&&space;\begin{bmatrix}&space;3&space;&&space;11&space;&&space;27&space;\\&space;18&space;&&space;6&space;&&space;51\\&space;6&space;&&space;11&space;&&space;38&space;\end{bmatrix}&space;\end{matrix}"/></p>

You can also map with `(row,col)` indices present:

```java
Matrix B = A.map((row,col,x) -> ...);
```

For example, you may want to use different mappings on every other row:

```java
Matrix B = A.map((row, col, x) -> {

    if (row % 2 == 0) {
        return x*x;    // x^2 if even
    } else {
        return x*x*x;  // x^3 if odd
    }

});
```