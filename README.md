Experiment No. 8

Name: Pranav Menon

PRN No.: 25070123085

Batch: ENTC - B1

Aim: To study for loop in Python and understand its syntax, iteration techniques, nested loops, and practical applications.

THEORY:

1) Introduction to for Loop

A for loop iterates over a sequence (list, range, string, etc.) executing the loop body for each element. Used when the number of iterations is known or determined by the sequence length.
Key Characteristics:
• Sequence-Based – Iterates over any iterable (list, range, string, tuple)
• Definite Loop – Number of iterations is determined by the iterable
• Automatic Iteration – No manual increment required
• Supports break/continue/else – Loop flow can be controlled
Syntax: for variable in iterable: statement(s)

2) The range() Function

Generates a sequence of numbers used to control loop iterations.
- range(stop) – 0 to stop-1
- range(start, stop) – start to stop-1
- range(start, stop, step) – start to stop-1 with given step
Example: range(1,6) → 1,2,3,4,5 | range(2,11,2) → 2,4,6,8,10

3) Nested for Loop

A for loop inside another for loop. The inner loop completes all its iterations for each iteration of the outer loop. Used for matrix operations, pattern printing, and combinations.
Syntax: for i in range(n):
            for j in range(m): statement(s)

4) The break and continue Statements

- break: Exits the loop immediately; used in for-else to signal a found condition.
- continue: Skips the current iteration and moves to the next.
- for-else: The else block executes only if the loop completes without a break.

5) Matrix Operations using for Loop

A 2D list (matrix) is traversed using nested loops. Outer loop selects the row, inner loop selects the column element. Matrix multiplication uses three nested loops (i, j, k).
Example: A[i][j] accessed via for i in range(rows): for j in range(cols)

6) Pattern Printing

Patterns (triangles, pyramids) are printed using nested loops. The outer loop controls rows and the inner loop controls the number of characters per row. Spaces and characters are combined to create shapes.
Example: print(" "*(rows-i) + "* "*i) produces a pyramid shape.

7) Prime Number Generation

A number is prime if divisible only by 1 and itself. The for-else construct is ideal — the inner loop breaks if a divisor is found; if no divisor is found the else block prints the number.
Example: for num in range(2,50): for i in range(2,num): if num%i==0: break → else: print(num)

8) Permutations using for Loop

All unique arrangements of elements can be generated using three nested loops. A condition (d[i]!=d[j] and d[i]!=d[k] and d[j]!=d[k]) ensures no repetition, producing 6 permutations for 3 distinct elements.

ALGORITHMS

Algorithm 1: Print First 5 Numbers Using range()
Step 1: Start
Step 2: Initialize loop variable
   - Command: for i in range(1,6):
   - Function: range() - Built-in function that generates a sequence of numbers
   - Source: Built-in Python function (no import required)
Step 3: Print current value of i
   - Command: print(i)
   - Function: print() - Built-in function for console output
   - Source: Built-in Python function (no import required)
Step 4: Stop

Algorithm 2: Print First 5 Numbers Using a List
Step 1: Start
Step 2: Initialize list
   - Command: list = [1,2,3,4,5]
   - Function: [] - List literal creation
   - Source: Built-in Python data structure (no import required)
Step 3: Iterate over list
   - Command: for i in list:
   - Function: for-in - Iterates over each element of the list
   - Source: Built-in Python keyword (no import required)
Step 4: Print current value
   - Command: print(i)
   - Function: print() - Built-in function for console output
   - Source: Built-in Python function (no import required)
Step 5: Stop

Algorithm 3: Print Even Numbers from 2 to 10
Step 1: Start
Step 2: Loop with step 2
   - Command: for i in range(2,11,2):
   - Function: range(start,stop,step) - Generates even numbers from 2 to 10
   - Source: Built-in Python function (no import required)
Step 3: Print current value
   - Command: print(i)
   - Function: print() - Built-in function for console output
   - Source: Built-in Python function (no import required)
Step 4: Stop

Algorithm 4: Sum of First 5 Numbers
Step 1: Start
Step 2: Initialize sum variable
   - Command: sum = 0
   - Function: Variable assignment
   - Source: Built-in Python operation (no import required)
Step 3: Loop and accumulate
   - Command: for i in range(1,6): sum = sum + i
   - Function: range() - sequence generator; + - Addition operator
   - Source: Built-in Python function and operator (no import required)
Step 4: Display result
   - Command: print("The sum is : ", sum)
   - Function: print() - Built-in function for console output
   - Source: Built-in Python function (no import required)
Step 5: Stop

Algorithm 5: Sum of First N Numbers (User Input)
Step 1: Start
Step 2: Accept input from user
   - Command: n = int(input("Enter the number : "))
   - Function: input() - user input; int() - integer conversion
   - Source: Built-in Python functions (no import required)
Step 3: Initialize sum and loop
   - Command: sum = 0 ; for i in range(1,n+1): sum = sum + i
   - Function: range() - sequence generator; + - Addition operator
   - Source: Built-in Python function and operator (no import required)
Step 4: Display result
   - Command: print("The sum is : ", sum)
   - Function: print() - Built-in function for console output
   - Source: Built-in Python function (no import required)
Step 5: Stop

Algorithm 6: Print Matrix Using Nested for Loop (Index Method)
Step 1: Start
Step 2: Define 3x3 matrix
   - Command: A=[[1,2,3],[4,5,6],[7,8,9]]
   - Function: [] - Nested list (2D matrix)
   - Source: Built-in Python data structure (no import required)
Step 3: Outer loop for rows
   - Command: for i in range(0,3):
   - Function: range() - generates row indices 0,1,2
   - Source: Built-in Python function (no import required)
Step 4: Inner loop for columns; print element
   - Command: for j in range(0,3): print(A[i][j], end=" ")
   - Function: print() with end=" " - prints element without newline
   - Source: Built-in Python function (no import required)
Step 5: Print newline after each row
   - Command: print()
   - Function: print() - moves to next line
   - Source: Built-in Python function (no import required)
Step 6: Stop

Algorithm 7: Print Matrix Using for-row Loop
Step 1: Start
Step 2: Define 3x3 matrix
   - Command: A=[[1,2,3],[4,5,6],[7,8,9]]
   - Function: [] - Nested list (2D matrix)
   - Source: Built-in Python data structure (no import required)
Step 3: Iterate over each row directly
   - Command: for row in A: print(row)
   - Function: for-in - Iterates over rows of the matrix directly
   - Source: Built-in Python keyword (no import required)
Step 4: Stop

Algorithm 8: Multiply Two Matrices
Step 1: Start
Step 2: Define matrices A, B and Result (initialized to zeros)
   - Command: A=[[1,2,3],[4,5,6],[3,2,1]] ; B=[[1,1,1],[6,5,4],[3,2,1]] ; Result=[[0,0,0],[0,0,0],[0,0,0]]
   - Function: [] - Nested list creation
   - Source: Built-in Python data structure (no import required)
Step 3: Three nested loops for multiplication
   - Command: for i in range(3): for j in range(3): for k in range(3): Result[i][j]+=A[i][j]*B[k][j]
   - Function: += - Augmented addition; * - Multiplication operator
   - Source: Built-in Python operators (no import required)
Step 4: Print result matrix
   - Command: for row in Result: print(row)
   - Function: print() - Built-in function for console output
   - Source: Built-in Python function (no import required)
Step 5: Stop

Algorithm 9: Permutations of 3 Numbers (d1=1, d2=2, d3=3)
Step 1: Start
Step 2: Define input values and list
   - Command: d1=1 ; d2=2 ; d3=3 ; d=[d1,d2,d3]
   - Function: [] - List literal creation
   - Source: Built-in Python data structure (no import required)
Step 3: Three nested loops with uniqueness condition
   - Command: for i,j,k in range(0,3) each: if(d[i]!=d[j] and d[i]!=d[k] and d[j]!=d[k]): print(d[i],d[j],d[k])
   - Function: != - Inequality; and - Logical AND; print() - console output
   - Source: Built-in Python operators and function (no import required)
Step 4: Stop

Algorithm 10: Permutations of 3 Numbers (d1=5, d2=2, d3=8)
Step 1: Start
Step 2: Define input values and list
   - Command: d1=5 ; d2=2 ; d3=8 ; d=[d1,d2,d3]
   - Function: [] - List literal creation
   - Source: Built-in Python data structure (no import required)
Step 3: Three nested loops with uniqueness condition
   - Command: for i,j,k in range(0,3) each: if(d[i]!=d[j] and d[i]!=d[k] and d[j]!=d[k]): print(d[i],d[j],d[k])
   - Function: != - Inequality; and - Logical AND; print() - console output
   - Source: Built-in Python operators and function (no import required)
Step 4: Stop

Note: Algorithm 11 demonstrates the wrong output when the uniqueness condition (if statement) is removed — all 27 combinations including repetitions are printed instead of 6 unique permutations.

Algorithm 12: Right-Angled Triangle (Ascending)
Step 1: Start
Step 2: Accept number of rows from user
   - Command: rows = int(input("Enter the number of rows: "))
   - Function: input() - user input; int() - integer conversion
   - Source: Built-in Python functions (no import required)
Step 3: Outer loop for rows
   - Command: for i in range(rows):
   - Function: range() - generates row indices
   - Source: Built-in Python function (no import required)
Step 4: Inner loop prints stars per row; newline after
   - Command: for j in range(i+1): print("*", end=" ") ; print()
   - Function: print() with end=" " - inline print; print() - newline
   - Source: Built-in Python function (no import required)
Step 5: Stop

Algorithm 13: Right-Angled Triangle (Descending)
Step 1: Start
Step 2: Loop from 5 down to 1
   - Command: for i in range(5,0,-1):
   - Function: range(start,stop,step) - decrements from 5 to 1
   - Source: Built-in Python function (no import required)
Step 3: Print stars using string multiplication
   - Command: print("*"*i)
   - Function: * - String repetition operator; print() - console output
   - Source: Built-in Python operator and function (no import required)
Step 4: Stop

Algorithm 14: Pyramid Shaped Triangle
Step 1: Start
Step 2: Set number of rows
   - Command: rows = 5
   - Function: Variable assignment
   - Source: Built-in Python operation (no import required)
Step 3: Loop through rows, print spaces and stars
   - Command: for i in range(1,rows+1): print(" "*(rows-i) + "* "*i)
   - Function: * - String repetition; + - String concatenation; print() - output
   - Source: Built-in Python operators and function (no import required)
Step 4: Stop

Algorithm 15: Generate Prime Numbers up to 50
Step 1: Start
Step 2: Outer loop iterates candidates from 2 to 49
   - Command: for num in range(2,50):
   - Function: range() - generates candidates for primality check
   - Source: Built-in Python function (no import required)
Step 3: Inner loop checks divisibility
   - Command: for i in range(2,num): if num%i==0: break
   - Function: % - Modulo operator; break - exits loop on divisor found
   - Source: Built-in Python operator and keyword (no import required)
Step 4: else block prints prime if no divisor found
   - Command: else: print(num)
   - Function: else - for-else clause; print() - console output
   - Source: Built-in Python keyword and function (no import required)
Step 5: Stop

CONCLUSION

The study of for loop in Python was successfully completed.
