Experiment No. 8

Name: Pranav Menon

PRN No.: 25070123085

Batch: ENTC - B1

Aim: To study For Loop in Python and understand iteration structures, loop control mechanisms, and their practical applications.

THEORY:

1) Introduction to For Loop

The for loop in Python is a control flow statement used to iterate over a sequence (such as a list, tuple, string, or range) or any iterable object. It executes a block of code repeatedly for each element in the sequence, making it ideal when the number of iterations is known in advance. Unlike while loops, for loops automatically handle the iteration variable, reducing the chance of infinite loops.

Key Characteristics:
• Definite Iteration – Executes a fixed number of times based on the sequence
• Automatic Traversal – Iterates through each element without manual index management
• Works with Iterables – Compatible with lists, tuples, strings, ranges, dictionaries, and more
• Supports Nesting – Multiple for loops can be nested for multi-dimensional traversal
• Indentation-Based – Code blocks are defined by consistent indentation

2) Syntax of For Loop

The basic syntax of a for loop in Python is straightforward. The loop variable takes the value of each element in the sequence one by one, and the code block inside is executed for each iteration.

Syntax:
for variable in sequence:
    statement(s)

Example:
for i in range(1, 6):
    print(i)
Output: 1 2 3 4 5

3) The range() Function

The range() function is commonly used with for loops to generate a sequence of numbers. It accepts up to three arguments: start, stop, and step. The stop value is exclusive, meaning the sequence goes up to but does not include it.

Syntax:
range(stop)
range(start, stop)
range(start, stop, step)

Example:
for i in range(2, 11, 2):
    print(i)
Output: 2 4 6 8 10

4) Iterating Over a List

A for loop can directly iterate over the elements of a list without needing index-based access. Each element is assigned to the loop variable in sequence.

Syntax:
list = [1, 2, 3, 4, 5]
for i in list:
    print(i)

Example Output: 1 2 3 4 5

5) Nested For Loops

A nested for loop is a for loop placed inside another for loop. The inner loop completes all its iterations for every single iteration of the outer loop. Nested loops are especially useful for working with multi-dimensional data structures like matrices.

Syntax:
for i in range(rows):
    for j in range(cols):
        statement(s)

Example:
for i in range(3):
    for j in range(3):
        print(A[i][j], end=" ")
    print()

6) For-Else Construct

Python's for loop supports an optional else clause. The else block executes after the loop finishes all its iterations normally (i.e., without encountering a break statement). This is particularly useful in search operations such as prime number generation.

Syntax:
for variable in sequence:
    statement(s)
    if condition:
        break
else:
    statement(s)   # Executes only if loop was not broken

Example:
for num in range(2, 50):
    for i in range(2, num):
        if num % i == 0:
            break
    else:
        print(num)

7) To Print First 5 Numbers Using For Loop

This program uses the range() function to iterate from 1 to 5 inclusive and prints each number. Two approaches are demonstrated: using range() and using a list.

Logic: Iterate i from 1 to 5; print i at each step

Syntax:
for i in range(1, 6):
    print(i)
    
    OR
    
i = 1
list =[1,2,3,4,5] ---> List Creation
for i in list:
  print(i)
  
8) To Print Even Numbers from 2 to 10

This program uses the step parameter of range() to skip odd numbers and print only even values between 2 and 10.

Logic: Iterate from 2 to 10 with step 2; print each value

Syntax:
for i in range(2, 11, 2):
    print(i)

9) To Add First Five Numbers

This program accumulates a running sum by iterating from 1 to 5 using range() and adding each number to a sum variable.

Logic: Initialize sum = 0; for each i in 1 to 5, sum = sum + i; print sum

Syntax:
sum = 0
for i in range(1, 6):
    sum = sum + i
print("The sum is : ", sum)

10) To Add First N Numbers (User Input)

This program extends the previous one by accepting n from the user via input() and computing the sum of the first n natural numbers.

Logic: Accept n; initialize sum = 0; for each i in 1 to n, sum = sum + i; print sum

Syntax:
n = int(input("Enter the number : "))
sum = 0
for i in range(1, n + 1):
    sum = sum + i
print("The sum is : ", sum)

11) To Print a Matrix

This program demonstrates two methods of printing a 3×3 matrix. Method 1 uses nested for loops with index-based access. Method 2 directly iterates over rows.

Logic (Method 1): Outer loop over rows; inner loop over columns; print A[i][j]
Logic (Method 2): Iterate directly over each row in the matrix and print it

Syntax (Method 1):
for i in range(0, 3):
    for j in range(0, 3):
        print(A[i][j], end=" ")
    print()

Syntax (Method 2):
for row in A:
    print(row)

12) To Multiply Two Matrices Using For Loop

This program performs matrix multiplication of two 3×3 matrices using triple nested for loops. The result matrix is initialized to all zeros, and each element is computed using the dot product formula.

Logic: For each i and j, Result[i][j] += A[i][k] * B[k][j] for all k

Syntax:
for i in range(3):
    for j in range(3):
        for k in range(3):
            Result[i][j] += A[i][k] * B[k][j]
for row in Result:
    print(row)

13) To Determine All Combinations of Three Numbers

This program generates all permutations of three given numbers using triple nested for loops. An if condition ensures no digit is repeated in a single combination.

Logic: For each combination of indices i, j, k: if d[i], d[j], d[k] are all distinct, print them

Syntax:
for i in range(0, 3):
    for j in range(0, 3):
        for k in range(0, 3):
            if(d[i] != d[j] and d[i] != d[k] and d[j] != d[k]):
                print(d[i], d[j], d[k])

14) To Design a Right Angled Triangle Pattern

This program prints a right-angled triangle of asterisks. Two variations are shown: one that builds up from 1 star to n stars, and another that counts down.

Logic (Method 1): Outer loop controls rows; inner loop prints (i+1) stars per row
Logic (Method 2): Iterate from 5 down to 1; print i stars per row

Syntax (Method 1):
for i in range(rows):
    for j in range(i + 1):
        print("*", end=" ")
    print()

Syntax (Method 2):
for i in range(5, 0, -1):
    print("*" * i)

15) To Design a Pyramid Shaped Triangle

This program prints a symmetric pyramid of asterisks by combining spaces and stars. The number of leading spaces decreases while the number of stars increases each row.

Logic: For row i (1 to rows): print (rows - i) spaces followed by i stars

Syntax:
rows = 5
for i in range(1, rows + 1):
    print(" " * (rows - i) + "* " * i)

16) To Generate Prime Numbers

This program uses a for-else construct to identify and print all prime numbers between 2 and 49. For each candidate number, it checks divisibility; if any divisor is found, the break statement exits the inner loop and the else block is skipped.

Logic: For each num in 2 to 49: test divisibility by all i in 2 to num-1; if no divisor found (else block runs), print num

Syntax:
for num in range(2, 50):
    for i in range(2, num):
        if num % i == 0:
            break
    else:
        print(num)

ALGORITHMS:

Algorithm 1: Print First 5 Numbers (Using range())

Step 1: Start

Step 2: Initialize loop variable i

Command: for i in range(1, 6):
Function: range() - Built-in function to generate a sequence from 1 to 5 (inclusive)
Source: Built-in Python function (no import required)

Step 3: Print current value of i

Command: print(i)
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 4: Stop

Algorithm 2: Print First 5 Numbers (Using a List)

Step 1: Start

Step 2: Create a list of numbers 1 to 5

Command: list = [1, 2, 3, 4, 5]
Function: [] - List literal; stores elements in order
Source: Built-in Python data structure (no import required)

Step 3: Iterate over each element in the list

Command: for i in list:
Function: for...in - Iterates through each element of the list sequentially
Source: Built-in Python keyword (no import required)

Step 4: Print current element

Command: print(i)
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 5: Stop

Algorithm 3: Print Even Numbers from 2 to 10

Step 1: Start

Step 2: Initialize loop with step of 2 starting from 2

Command: for i in range(2, 11, 2):
Function: range(start, stop, step) - Generates numbers 2, 4, 6, 8, 10 by incrementing with step 2
Source: Built-in Python function (no import required)

Step 3: Print current value of i

Command: print(i)
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 4: Stop

Algorithm 4: Sum of First Five Numbers

Step 1: Start

Step 2: Initialize sum to 0

Command: sum = 0
Function: = - Assignment operator
Source: Built-in Python operator (no import required)

Step 3: Iterate from 1 to 5 and accumulate sum

Command: for i in range(1, 6): sum = sum + i
Function: range() - Built-in sequence generator; + - Addition operator
Source: Built-in Python function and operator (no import required)

Step 4: Print the result

Command: print("The sum is : ", sum)
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 5: Stop

Algorithm 5: Sum of First N Numbers (User Input)

Step 1: Start

Step 2: Accept input from user

Command: n = int(input("Enter the number : "))
Function: input() - Built-in function for user input; int() - Built-in function for type conversion
Source: Built-in Python functions (no import required)

Step 3: Initialize sum to 0

Command: sum = 0
Function: = - Assignment operator
Source: Built-in Python operator (no import required)

Step 4: Iterate from 1 to n and accumulate sum

Command: for i in range(1, n + 1): sum = sum + i
Function: range() - Built-in sequence generator
Source: Built-in Python function (no import required)

Step 5: Print the result

Command: print("The sum is : ", sum)
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 6: Stop

Algorithm 6: Print Matrix Using Nested For Loop (Index-Based Method)

Step 1: Start

Step 2: Define matrix A

Command: A = [[1,2,3],[4,5,6],[7,8,9]]
Function: List of lists - 2D data structure
Source: Built-in Python data structure (no import required)

Step 3: Outer loop over rows

Command: for i in range(0, 3):
Function: range() - Built-in sequence generator
Source: Built-in Python function (no import required)

Step 4: Inner loop over columns

Command: for j in range(0, 3):
Function: range() - Built-in sequence generator
Source: Built-in Python function (no import required)

Step 5: Print element without newline

Command: print(A[i][j], end=" ")
Function: print() with end parameter - Suppresses default newline
Source: Built-in Python function (no import required)

Step 6: Print newline after each row

Command: print()
Function: print() - Outputs empty line (newline character)
Source: Built-in Python function (no import required)

Step 7: Stop

Algorithm 7: Print Matrix (Direct Row Iteration Method)

Step 1: Start

Step 2: Define matrix A

Command: A = [[1,2,3],[4,5,6],[7,8,9]]
Function: List of lists - 2D data structure
Source: Built-in Python data structure (no import required)

Step 3: Iterate directly over each row in the matrix

Command: for row in A:
Function: for...in - Iterates through each sublist (row) in the outer list
Source: Built-in Python keyword (no import required)

Step 4: Print the current row

Command: print(row)
Function: print() - Built-in output function; prints the entire sublist
Source: Built-in Python function (no import required)

Step 5: Stop

Algorithm 8: Matrix Multiplication

Step 1: Start

Step 2: Define matrices A, B, and initialize Result to zeros

Command: Result = [[0,0,0],[0,0,0],[0,0,0]]
Function: List of lists
Source: Built-in Python data structure (no import required)

Step 3: Outer loop over rows of A (index i)

Command: for i in range(3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 4: Middle loop over columns of B (index j)

Command: for j in range(3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 5: Inner loop over shared dimension (index k)

Command: for k in range(3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 6: Accumulate dot product into result element

Command: Result[i][j] += A[i][k] * B[k][j]
Function: += - Augmented assignment; * - Multiplication
Source: Built-in Python functions and operators (no import required)

Step 7: Print result matrix row by row

Command: for row in Result: print(row)
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 8: Stop

Algorithm 9: All Permutations of Three Numbers (With Distinctness Check)

Step 1: Start

Step 2: Define three numbers and store in a list

Command: d1 = 1; d2 = 2; d3 = 3; d = [d1, d2, d3]
Function: List - Built-in data structure
Source: Built-in Python (no import required)

Step 3: Outer loop over first position index

Command: for i in range(0, 3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 4: Middle loop over second position index

Command: for j in range(0, 3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 5: Inner loop over third position index

Command: for k in range(0, 3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 6: Check all three indices refer to distinct values

Command: if(d[i] != d[j] and d[i] != d[k] and d[j] != d[k]):
Function: != - Inequality operator; and - Logical AND
Source: Built-in Python operators (no import required)

Step 7: Print valid combination

Command: print(d[i], d[j], d[k])
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 8: Stop

Algorithm 10: All Arrangements of Three Numbers (Without Distinctness Check — Demonstrates Incorrect Output)

Step 1: Start

Step 2: Define three numbers and store in a list

Command: d1 = 5; d2 = 2; d3 = 8; d = [d1, d2, d3]
Function: List - Built-in data structure
Source: Built-in Python (no import required)

Step 3: Outer loop over first position index

Command: for i in range(0, 3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 4: Middle loop over second position index

Command: for j in range(0, 3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 5: Inner loop over third position index

Command: for k in range(0, 3):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 6: Print every combination including those with repeated digits (no condition applied)

Command: print(d[i], d[j], d[k])
Function: print() - Built-in output function
Source: Built-in Python function (no import required)

Step 7: Stop

Note: Without the if condition, the triple nested loop produces all 3³ = 27 ordered arrangements including repetitions (e.g., 5 5 5, 5 5 2, etc.). This demonstrates why the distinctness check in Algorithm 9 is essential — omitting the if condition yields incorrect results for permutation generation.

Algorithm 11: Right Angled Triangle Pattern (Ascending — User Input Rows)

Step 1: Start

Step 2: Accept number of rows from user

Command: rows = int(input("Enter the number of rows: "))
Function: input() - User input; int() - Type conversion
Source: Built-in Python functions (no import required)

Step 3: Outer loop for each row

Command: for i in range(rows):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 4: Inner loop to print (i+1) stars in current row

Command: for j in range(i + 1): print("*", end=" ")
Function: range(); print() with end parameter - Suppresses newline between stars
Source: Built-in Python functions (no import required)

Step 5: Move to next line after each row

Command: print()
Function: print() - Outputs newline
Source: Built-in Python function (no import required)

Step 6: Stop

Algorithm 12: Right Angled Triangle Pattern (Descending — Fixed 5 Rows)

Step 1: Start

Step 2: Loop from 5 down to 1

Command: for i in range(5, 0, -1):
Function: range(start, stop, step) - Generates values 5, 4, 3, 2, 1 using step -1
Source: Built-in Python function (no import required)

Step 3: Print i stars on the current row

Command: print("*" * i)
Function: * - String repetition operator; print() - Built-in output function
Source: Built-in Python operators and function (no import required)

Step 4: Stop

Algorithm 13: Pyramid Shaped Triangle

Step 1: Start

Step 2: Set number of rows

Command: rows = 5

Step 3: Loop through each row from 1 to rows

Command: for i in range(1, rows + 1):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 4: Print leading spaces followed by stars to form pyramid shape

Command: print(" " * (rows - i) + "* " * i)
Function: * - String repetition operator; + - String concatenation; print() - Output
Source: Built-in Python operators and function (no import required)

Step 5: Stop

Algorithm 14: Generate Prime Numbers (For-Else)

Step 1: Start

Step 2: Outer loop for candidate numbers from 2 to 49

Command: for num in range(2, 50):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 3: Inner loop to test divisibility by all numbers from 2 to num-1

Command: for i in range(2, num):
Function: range() - Sequence generator
Source: Built-in Python function (no import required)

Step 4: Check if num is divisible by i; if so, break inner loop

Command: if num % i == 0: break
Function: % - Modulo operator; == - Equality; break - Loop termination
Source: Built-in Python operators and keyword (no import required)

Step 5: Print num only if inner loop completed without a break (else block)

Command: else: print(num)
Function: else - Executes when loop completes without break; print() - Output
Source: Built-in Python keyword and function (no import required)

Step 6: Stop

CONCLUSION

The study of the for loop in Python was completed successfully. multiplication, pattern printing, permutation generation (correct and incorrect approaches), and prime number generation were explored and understood. The comparison between the permutation programs with and without the distinctness condition clearly illustrated the importance of proper conditional logic in nested loop structures.
