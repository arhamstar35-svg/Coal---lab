# COAL --- Recursion in MASM Assembly

**32-bit MASM + Irvine32 study notes**

Recursion means a procedure calls itself to solve a smaller version of
the same problem.

In assembly, every recursive call creates another stack frame. Each call
has its own arguments, return address, saved registers, and local data.

------------------------------------------------------------------------

## 1. The two essential parts of recursion

Every recursive procedure needs:

### Base case

The condition that stops further recursive calls.

Example:

``` text
If n = 0, stop.
```

### Recursive case

The procedure calls itself with a smaller or simpler input.

Example:

``` text
factorial(n) = n * factorial(n - 1)
```

Without a base case, recursion would keep calling itself until the
program ran out of stack space.

------------------------------------------------------------------------

## 2. How the stack works during a recursive call

Consider:

``` asm
push 3
call Factorial
```

Inside a procedure:

``` asm
Factorial PROC

    push ebp
    mov ebp, esp

    ; [EBP+8] contains the argument

    pop ebp
    ret 4

Factorial ENDP
```

Every call has its own return address and stack frame.

For example, the calls may be:

``` text
Factorial(3)
    Factorial(2)
        Factorial(1)
            Factorial(0)
```

Each call pauses while the next call runs. Once the base case returns,
the paused calls continue in reverse order.

This is called **unwinding the recursion**.

------------------------------------------------------------------------

## 3. Example 1: factorial

Mathematical definition:

\[ n! = n `\times `{=tex}(n-1)
`\times `{=tex}`\cdots `{=tex}`\times 1`{=tex} \]

Base case:

\[ 0! = 1 \]

Recursive case:

\[ n! = n `\times `{=tex}(n-1)! \]

### Complete MASM code

``` asm
INCLUDE Irvine32.inc

.data
number DWORD 5

.code
main PROC

    push number
    call Factorial

    call WriteDec
    call Crlf

    exit
main ENDP


Factorial PROC

    push ebp
    mov ebp, esp

    mov eax, [ebp+8]

    cmp eax, 0
    jne recursiveCase

    mov eax, 1
    jmp finish

recursiveCase:

    dec eax

    push eax
    call Factorial

    ; EAX now contains factorial(n-1).

    mov ebx, [ebp+8]
    mul ebx

finish:

    pop ebp
    ret 4

Factorial ENDP

END main
```

### Dry run for factorial(5)

``` text
Factorial(5)
    5 * Factorial(4)
        4 * Factorial(3)
            3 * Factorial(2)
                2 * Factorial(1)
                    1 * Factorial(0)
                        returns 1
```

Now the calls return:

``` text
Factorial(0) = 1
Factorial(1) = 1 * 1  = 1
Factorial(2) = 2 * 1  = 2
Factorial(3) = 3 * 2  = 6
Factorial(4) = 4 * 6  = 24
Factorial(5) = 5 * 24 = 120
```

Output:

``` text
120
```

### Why do we save EBP?

Each recursive call must have its own stack frame. `EBP` gives the
current call a stable reference point for its argument.

When a deeper call returns, the previous call's EBP is restored.

### Why is `ret 4` used?

The caller pushed one DWORD argument (4 bytes). `RET 4` removes that
argument after returning.

------------------------------------------------------------------------

## 4. Example 2: sum from 1 to n

Mathematical definition:

\[ sum(n) = n + sum(n-1) \]

Base case:

\[ sum(0) = 0 \]

### Complete code

``` asm
INCLUDE Irvine32.inc

.data
number DWORD 5

.code
main PROC

    push number
    call SumNumbers

    call WriteDec
    call Crlf

    exit
main ENDP


SumNumbers PROC

    push ebp
    mov ebp, esp

    mov eax, [ebp+8]

    cmp eax, 0
    jne recursiveCase

    mov eax, 0
    jmp finish

recursiveCase:

    dec eax
    push eax
    call SumNumbers

    add eax, [ebp+8]

finish:

    pop ebp
    ret 4

SumNumbers ENDP

END main
```

Dry run:

``` text
SumNumbers(5)
= 5 + SumNumbers(4)
= 5 + 4 + SumNumbers(3)
= 5 + 4 + 3 + SumNumbers(2)
= 5 + 4 + 3 + 2 + SumNumbers(1)
= 5 + 4 + 3 + 2 + 1 + SumNumbers(0)
= 15
```

------------------------------------------------------------------------

## 5. Example 3: Fibonacci

The Fibonacci sequence is:

``` text
0, 1, 1, 2, 3, 5, 8, 13, ...
```

Definition:

\[ F(0)=0,`\quad `{=tex}F(1)=1 \]

\[ F(n)=F(n-1)+F(n-2) \]

### Complete code

``` asm
INCLUDE Irvine32.inc

.data
number DWORD 6

.code
main PROC

    push number
    call Fibonacci

    call WriteDec
    call Crlf

    exit
main ENDP


Fibonacci PROC

    push ebp
    mov ebp, esp
    push ebx

    mov eax, [ebp+8]

    cmp eax, 0
    je baseZero

    cmp eax, 1
    je baseOne

    dec eax
    push eax
    call Fibonacci

    mov ebx, eax

    mov eax, [ebp+8]
    sub eax, 2

    push eax
    call Fibonacci

    add eax, ebx
    jmp finish

baseZero:
    mov eax, 0
    jmp finish

baseOne:
    mov eax, 1

finish:
    pop ebx
    pop ebp
    ret 4

Fibonacci ENDP

END main
```

For `Fibonacci(6)`, the answer is `8`.

**Important:** This simple recursive Fibonacci implementation repeats
many calculations. It is useful for learning recursion, but it is not
efficient for large inputs.

------------------------------------------------------------------------

## 6. Example 4: power using recursion

Find:

\[ base\^{exponent} \]

For a nonnegative exponent:

\[ power(base,0)=1 \]

\[ power(base,n)=base `\times `{=tex}power(base,n-1) \]

### Complete code

``` asm
INCLUDE Irvine32.inc

.data
baseValue DWORD 2
exponent DWORD 4

.code
main PROC

    push exponent
    push baseValue
    call Power

    call WriteDec
    call Crlf

    exit
main ENDP


Power PROC

    push ebp
    mov ebp, esp

    mov eax, [ebp+12]       ; base
    mov ecx, [ebp+8]        ; exponent

    cmp ecx, 0
    jne recursiveCase

    mov eax, 1
    jmp finish

recursiveCase:

    dec ecx
    push ecx

    mov eax, [ebp+12]
    push eax

    call Power

    mov ebx, [ebp+12]
    mul ebx

finish:

    pop ebp
    ret 8

Power ENDP

END main
```

For base 2 and exponent 4:

``` text
2 * 2 * 2 * 2 = 16
```

------------------------------------------------------------------------

## 7. Example 5: recursively print an array

This example prints a DWORD array using recursion.

``` asm
INCLUDE Irvine32.inc

.data
arr DWORD 10, 20, 30, 40, 50
arrSize DWORD 5

.code
main PROC

    push arrSize
    push OFFSET arr
    call PrintArray

    call Crlf
    exit
main ENDP


PrintArray PROC

    push ebp
    mov ebp, esp

    mov esi, [ebp+12]       ; array address
    mov ecx, [ebp+8]        ; number of elements

    cmp ecx, 0
    je finish

    mov eax, [esi]
    call WriteDec

    mov al, ' '
    call WriteChar

    add esi, 4
    dec ecx

    push ecx
    push esi
    call PrintArray

finish:

    pop ebp
    ret 8

PrintArray ENDP

END main
```

Output:

``` text
10 20 30 40 50
```

The recursive call receives: - Address of the next element. - Number of
remaining elements.

The base case is reached when the remaining count becomes zero.

------------------------------------------------------------------------

## 8. Understanding stack frames with a small example

Suppose a procedure is called like this:

``` asm
push 5
call Factorial
```

At the start of `Factorial`:

``` asm
push ebp
mov ebp, esp
```

The stack frame is:

``` text
Higher addresses
---------------------
[EBP+8]   argument = 5
[EBP+4]   return address
[EBP]     saved old EBP
---------------------
Lower addresses
```

If the procedure reserves 4 bytes for a local variable:

``` asm
sub esp, 4
```

then:

``` text
[EBP-4]   local variable
[EBP]     saved old EBP
[EBP+4]   return address
[EBP+8]   argument
```

The argument is above EBP; local variables are below EBP.

------------------------------------------------------------------------

## 9. Common recursion mistakes

### Mistake 1: forgetting the base case

Without a stopping condition, the procedure keeps calling itself.

### Mistake 2: not making progress

The recursive call must move toward the base case.

Incorrect:

``` asm
push eax
call MyProc
```

If `EAX` never changes, the input never gets closer to the stopping
condition.

### Mistake 3: losing a value needed after the recursive call

A recursive call can change registers. If the current call needs a value
after the child call, preserve it in a stack local, a saved register, or
another appropriate location.

### Mistake 4: incorrect argument offsets

After the standard prologue:

``` asm
push ebp
mov ebp, esp
```

the first stack argument is `[EBP+8]`, the second is `[EBP+12]`, and the
third is `[EBP+16]` when each argument is a DWORD.

### Mistake 5: incorrect stack cleanup

If the caller pushes one DWORD and the procedure uses `RET 4`, the
argument is cleaned up by the callee. Do not also add 4 to ESP in the
caller for that same argument.

------------------------------------------------------------------------

## 10. Recursion exam checklist

For every recursive procedure, identify:

1.  What is the input?
2.  What is the base case?
3.  How does the input become smaller?
4.  What does the recursive call return in `EAX`?
5.  What work happens after the recursive call returns?
6.  Who cleans the arguments from the stack?
7.  Which registers or values must be preserved?

### Quick comparison

  Concept          Meaning
  ---------------- ---------------------------------------------
  Base case        Stops recursion
  Recursive case   Calls the same procedure again
  Stack frame      Stores information for one procedure call
  `CALL`           Pushes return address and transfers control
  `RET`            Returns to the saved return address
  `RET 4`          Returns and removes 4 bytes of arguments
  `[EBP+8]`        First DWORD stack argument
  `[EBP+12]`       Second DWORD stack argument
  `[EBP-4]`        Example location of a local DWORD

**Key idea:** Recursive calls do not overwrite the previous call's stack
frame. Each call gets its own frame, which is why the earlier calls can
resume correctly when deeper calls return.
