# Algorithms Checkpoint

## Problem 1: Sum of Distinct Elements

### Algorithm

Start

- Set set1 = [3, 1, 7, 9]
- Set set2 = [2, 4, 1, 9, 3]
- Set sum ← 0

For each element in set1:
    If element is not in set2:
        Add it to sum

For each element in set2:
    If element is not in set1:
        Add it to sum

Print sum

End

### Example
Set1 = [3, 1, 7, 9]  
Set2 = [2, 4, 1, 9, 3]  

Distinct elements = 7, 2, 4  
Sum = **13**

---

## Problem 2: Dot Product

### Procedure

Procedure dot_product(v1, v2, n, Var ps)

- Set ps ← 0
- For i from 0 to n-1:
    ps ← ps + (v1[i] * v2[i])

End

---

### Algorithm (Procedure)

Start

Read number of pairs

For each pair:
    Read n
    Read vector v1
    Read vector v2

    Call dot_product(v1, v2, n, ps)

    If ps = 0:
        Print "Orthogonal"
    Else:
        Print "Not Orthogonal"

End

---

### Function Version

Function dot_product(v1, v2, n)

- Set ps ← 0
- For i from 0 to n-1:
    ps ← ps + (v1[i] * v2[i])

Return ps

End

---

### Algorithm (Function)

Start

Read number of pairs

For each pair:
    Read n
    Read vector v1
    Read vector v2

    ps ← dot_product(v1, v2, n)

    If ps = 0:
        Print "Orthogonal"
    Else:
        Print "Not Orthogonal"

End

---

## Description

- Problem 1 uses arrays and nested loops to find distinct elements and calculate their sum.
- Problem 2 uses arrays to represent vectors and calculates the dot product.
- If the dot product equals zero, the vectors are orthogonal.
