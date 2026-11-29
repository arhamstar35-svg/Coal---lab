# COAL Lab 11 --- String Manipulation, 2D Arrays, and Procedures

**MASM 32-bit + Irvine32 reference notes**

These notes cover the main ideas used in string and array questions:
byte strings, string instructions, indexing, 2D arrays, stack arguments,
and procedures. Examples use MASM syntax with `Irvine32.inc`.

------------------------------------------------------------------------

## 1. Strings in assembly

A string is a sequence of bytes. In MASM, a string is commonly declared
with `BYTE`.

``` asm
.data
message BYTE "Hello World", 0
```

-   Each character occupies one byte.
-   The final `0` is the null terminator.
-   Irvine's `WriteString` prints characters until it reaches the null
    terminator.

### Reading a string

``` asm
.data
buffer BYTE 100 DUP(0)
prompt BYTE "Enter text: ",0

.code
mov edx, OFFSET prompt
call WriteString

mov edx, OFFSET buffer
mov ecx, SIZEOF buffer - 1
call ReadString
```

`ReadString` places the input in the buffer and returns the number of
characters read in `EAX`. The buffer is null-terminated.

### Printing a string

``` asm
mov edx, OFFSET buffer
call WriteString
```

### Accessing characters by index

``` asm
mov al, buffer[0]       ; first character
mov al, buffer[1]       ; second character
```

If `buffer` contains `"CAT"`, then `buffer[0]` is `'C'`, `buffer[1]` is
`'A'`, and `buffer[2]` is `'T'`.

------------------------------------------------------------------------

## 2. String instructions

These instructions work with memory addresses held in registers.

  -----------------------------------------------------------------------
  Instruction             Meaning                 Main registers
  ----------------------- ----------------------- -----------------------
  `MOVSB`                 Copy byte from `[ESI]`  ESI, EDI
                          to `[EDI]`              

  `LODSB`                 Load byte from `[ESI]`  ESI, AL
                          into `AL`               

  `STOSB`                 Store `AL` into `[EDI]` AL, EDI

  `CMPSB`                 Compare byte at `[ESI]` ESI, EDI, flags
                          with byte at `[EDI]`    

  `SCASB`                 Compare `AL` with byte  AL, EDI, flags
                          at `[EDI]`              
  -----------------------------------------------------------------------

For word and doubleword operations, the suffix changes:

-   `B` = byte (8 bits)
-   `W` = word (16 bits)
-   `D` = doubleword (32 bits)

### Direction flag: `CLD` and `STD`

The Direction Flag controls how the string indexes move.

``` asm
cld
```

-   Clears DF.
-   ESI and EDI move forward after each string operation.
-   For byte operations, each index increases by 1.

``` asm
std
```

-   Sets DF.
-   ESI and EDI move backward after each string operation.
-   For byte operations, each index decreases by 1.

Use `CLD` for normal left-to-right processing. If you use `STD`, restore
forward direction with `CLD` before returning to ordinary string work or
calling code that expects DF clear.

### Example: copy a byte string using `MOVSB`

``` asm
.data
source BYTE "HELLO",0
destination BYTE 6 DUP(0)

.code
cld
mov esi, OFFSET source
mov edi, OFFSET destination
mov ecx, 6
rep movsb
```

What happens:

1.  `ESI` points to the source.
2.  `EDI` points to the destination.
3.  `ECX` contains the number of bytes to copy.
4.  `REP MOVSB` copies one byte per iteration and repeats until `ECX`
    becomes zero.

We copy 6 bytes because `"HELLO"` has 5 characters plus its null
terminator.

### Example: load and store one character

``` asm
mov esi, OFFSET source
lodsb                   ; AL = [ESI], then ESI advances
mov edi, OFFSET destination
stosb                   ; [EDI] = AL, then EDI advances
```

`LODSB` and `STOSB` use the direction flag to decide whether the index
increases or decreases.

### Example: compare two strings

``` asm
.data
first BYTE "CAT",0
second BYTE "CAR",0

.code
cld
mov esi, OFFSET first
mov edi, OFFSET second
mov ecx, 3
repe cmpsb
```

`CMPSB` compares `[ESI]` with `[EDI]` and updates the flags. `REPE`
repeats while the bytes are equal and `ECX` is not zero.

After the loop: - `ZF = 1` means the last comparison was equal. -
`ZF = 0` means a mismatch was found. - `ECX` tells how many repetitions
remain.

For general null-terminated strings of different lengths, compare
lengths as well; comparing a fixed count alone is not a complete
string-equality check.

### Example: search for a character using `SCASB`

`SCASB` compares `AL` with the byte at `[EDI]`. It does not search for a
value in `EAX`; it specifically uses `AL`.

``` asm
.data
letters BYTE "COMPUTER"
lettersLen = LENGTHOF letters

.code
cld
mov al, 'T'
mov edi, OFFSET letters
mov ecx, lettersLen
repne scasb

jnz notFound

; Found: EDI now points one byte AFTER the matching character.
; The matching character is at EDI - 1.
jmp done

notFound:
; Character was not found.

done:
```

`REPNE SCASB` repeats while the compared bytes are not equal and `ECX`
is not zero.

Afterward: - If found, `ZF = 1` and `EDI` has advanced past the matching
byte. - If not found, `ZF = 0` and `ECX = 0`.

### What do REP prefixes mean?

  Prefix              Repetition condition
  ------------------- --------------------------------------
  `REP`               Repeat while `ECX != 0`
  `REPE` / `REPZ`     Repeat while `ECX != 0` and `ZF = 1`
  `REPNE` / `REPNZ`   Repeat while `ECX != 0` and `ZF = 0`

For string instructions, `ECX` is the repeat counter in 32-bit mode.

------------------------------------------------------------------------

## 3. Example solution: reverse a string in place

This example swaps the first and last characters, then moves inward.

``` asm
INCLUDE Irvine32.inc

.data
textBuffer BYTE "COMPUTER",0

.code
main PROC

    mov esi, OFFSET textBuffer
    mov edi, OFFSET textBuffer

    ; Find the null terminator.
findEnd:
    cmp BYTE PTR [edi], 0
    je endFound
    inc edi
    jmp findEnd

endFound:
    dec edi                 ; point to last actual character

reverseLoop:
    cmp esi, edi
    jae displayText

    mov al, [esi]
    mov bl, [edi]

    mov [esi], bl
    mov [edi], al

    inc esi
    dec edi
    jmp reverseLoop

displayText:
    mov edx, OFFSET textBuffer
    call WriteString
    call Crlf

    exit
main ENDP
END main
```

Core idea: - `ESI` points to the left character. - `EDI` points to the
right character. - Exchange the two characters. - Move both indexes
toward the middle. - Stop when they meet or cross.

------------------------------------------------------------------------

## 4. Example solution: count a character in a string

This version counts how many times the character in `searchChar` occurs.

``` asm
INCLUDE Irvine32.inc

.data
textBuffer BYTE "ASSEMBLY LANGUAGE",0
searchChar BYTE 'A'
charCount DWORD 0

.code
main PROC

    mov esi, OFFSET textBuffer

countLoop:
    mov al, [esi]
    cmp al, 0
    je showCount

    cmp al, searchChar
    jne nextChar

    inc charCount

nextChar:
    inc esi
    jmp countLoop

showCount:
    mov eax, charCount
    call WriteDec
    call Crlf

    exit
main ENDP
END main
```

The null terminator tells us where the string ends.

------------------------------------------------------------------------

## 5. Example solution: longest palindromic substring

A substring is a continuous part of the original string. A palindrome
reads the same forward and backward.

Example:

``` text
Input:  forgeeksskeegfor
Output: geeksskeeg
```

The simple brute-force approach checks every possible substring:

1.  Choose a start index.
2.  Choose an end index.
3.  Compare characters from the two ends, moving toward the middle.
4.  If all pairs match, the substring is a palindrome.
5.  If it is longer than the best palindrome so far, save its start and
    length.

``` asm
INCLUDE Irvine32.inc

.data
strBuffer BYTE 101 DUP(0)
strLen DWORD ?

currentLen DWORD ?
bestLen DWORD 0
bestStart DWORD 0

prompt BYTE "Enter a string: ",0
resultMsg BYTE "Longest palindrome: ",0

.code
main PROC

    mov edx, OFFSET prompt
    call WriteString

    mov edx, OFFSET strBuffer
    mov ecx, 100
    call ReadString
    mov strLen, eax

    mov esi, 0

outerLoop:
    cmp esi, strLen
    jae displayResult

    mov edi, esi

innerLoop:
    cmp edi, strLen
    jae nextStart

    mov eax, edi
    sub eax, esi
    inc eax
    mov currentLen, eax

    mov ebx, esi
    mov edx, edi

checkPalindrome:
    cmp ebx, edx
    jae palindromeFound

    mov al, strBuffer[ebx]
    cmp al, strBuffer[edx]
    jne nextSubstring

    inc ebx
    dec edx
    jmp checkPalindrome

palindromeFound:
    mov eax, currentLen
    cmp eax, bestLen
    jbe nextSubstring

    mov bestLen, eax
    mov bestStart, esi

nextSubstring:
    inc edi
    jmp innerLoop

nextStart:
    inc esi
    jmp outerLoop

displayResult:
    mov eax, bestStart
    add eax, bestLen
    mov BYTE PTR strBuffer[eax], 0

    mov edx, OFFSET resultMsg
    call WriteString

    mov edx, OFFSET strBuffer
    add edx, bestStart
    call WriteString

    call Crlf
    exit

main ENDP
END main
```

Important registers: - `ESI`: start of the selected substring. - `EDI`:
end of the selected substring. - `EBX`: left comparison index. - `EDX`:
right comparison index. - `bestStart`: starting position of the longest
palindrome. - `bestLen`: length of the longest palindrome.

The algorithm is easy to understand but takes `O(n^3)` time in the worst
case.

------------------------------------------------------------------------

## 6. Two-dimensional arrays

A 2D array has rows and columns, but memory is still a continuous
sequence of bytes.

Example:

``` asm
.data
tableB BYTE 10, 20, 30, 40
       BYTE 50, 60, 70, 80
       BYTE 90, 100, 110, 120

RowSize = 4
TotalElements = 12
```

This represents:

``` text
10   20   30   40
50   60   70   80
90  100  110  120
```

`RowSize = 4` and `TotalElements = 12` are assembler-time numeric
constants. They do not reserve memory.

### Row-major order

MASM stores the first row, then the second row, then the third row.

The memory order is:

``` text
10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120
```

### Formula for accessing an element

For a zero-based array:

\[ `\text{Offset}`{=tex} = (`\text{row}`{=tex}
`\times `{=tex}`\text{number of columns}`{=tex}) + `\text{column}`{=tex}
\]

For a BYTE array:

``` asm
mov al, tableB[esi]
```

where `ESI` contains the calculated byte offset.

For a DWORD array, each element is 4 bytes:

\[ `\text{Byte Offset}`{=tex} = ((row `\times `{=tex}columns) + column)
`\times 4`{=tex} \]

### Example: access row 1, column 2

Rows and columns start at zero.

``` text
Row 1: 50  60  70  80
             ↑
          column 2
```

Calculate:

``` text
Offset = (1 * 4) + 2
       = 6
```

Then:

``` asm
mov esi, 6
mov al, tableB[esi]
```

AL becomes 70.

### Example: nested loops to display a 2D BYTE array

``` asm
INCLUDE Irvine32.inc

.data
tableB BYTE 10, 20, 30, 40
       BYTE 50, 60, 70, 80
       BYTE 90, 100, 110, 120

Rows = 3
Cols = 4

.code
main PROC

    mov esi, 0              ; row index

rowLoop:
    cmp esi, Rows
    je finished

    mov edi, 0              ; column index

columnLoop:
    cmp edi, Cols
    je nextRow

    mov eax, esi
    imul eax, Cols
    add eax, edi

    movzx eax, tableB[eax]
    call WriteDec

    mov al, ' '
    call WriteChar

    inc edi
    jmp columnLoop

nextRow:
    call Crlf
    inc esi
    jmp rowLoop

finished:
    exit
main ENDP
END main
```

The important calculation is:

``` asm
mov eax, esi
imul eax, Cols
add eax, edi
```

This calculates:

``` text
row * number_of_columns + column
```

Since the array elements are BYTEs, this value is already the byte
offset.

### Example: sum all elements of a 2D array

``` asm
INCLUDE Irvine32.inc

.data
tableB BYTE 10, 20, 30, 40
       BYTE 50, 60, 70, 80
       BYTE 90, 100, 110, 120

TotalElements = 12
total DWORD 0

.code
main PROC

    mov esi, 0

sumLoop:
    cmp esi, TotalElements
    je displaySum

    movzx eax, tableB[esi]
    add total, eax

    inc esi
    jmp sumLoop

displaySum:
    mov eax, total
    call WriteDec
    call Crlf

    exit
main ENDP
END main
```

This works because all 12 elements are stored consecutively in memory.

------------------------------------------------------------------------

## 7. Procedures and stack arguments

A procedure is a reusable block of code.

Arguments can be passed through the stack using `PUSH`.

Example:

``` asm
push 20
push 10
call AddNumbers
```

Procedure:

``` asm
AddNumbers PROC

    push ebp
    mov ebp, esp

    mov eax, [ebp+8]
    mov ebx, [ebp+12]

    add eax, ebx

    pop ebp
    ret 8

AddNumbers ENDP
```

### Why `[EBP+8]` and `[EBP+12]`?

After:

``` asm
push 20
push 10
call AddNumbers
```

The stack frame looks like:

``` text
[EBP+12] = 20
[EBP+8]  = 10
[EBP+4]  = return address
[EBP]    = saved EBP
```

The first argument is at `[EBP+8]` because the `CALL` instruction pushes
the return address and the procedure saves the old EBP.

`RET 8` returns to the caller and removes 8 bytes of arguments from the
stack.

### Local variables

A procedure can reserve local stack space:

``` asm
MyProc PROC

    push ebp
    mov ebp, esp
    sub esp, 4

    mov DWORD PTR [ebp-4], 0

    ; Use [ebp-4] as a local variable.

    mov esp, ebp
    pop ebp
    ret

MyProc ENDP
```

-   `[EBP-4]` is a local DWORD.
-   `sub esp,4` reserves 4 bytes.
-   `mov esp,ebp` releases the local stack space.

### `USES`

MASM's `USES` clause automatically saves and restores the registers you
list.

``` asm
MyProc PROC USES ebx esi edi

    ; Procedure code

    ret

MyProc ENDP
```

MASM generates the required register-saving and restoring instructions.

Do not manually pop registers that MASM's `USES` clause already
restores.

### `PUSHAD` and `POPAD`

``` asm
pushad
; Code that changes general-purpose registers
popad
```

`PUSHAD` saves the 32-bit general-purpose registers. `POPAD` restores
them. These are different from `PUSHFD` and `POPFD`, which save and
restore EFLAGS.

------------------------------------------------------------------------

## 8. Exam reminders

-   `SCASB` compares `AL` with `[EDI]`.
-   `CMPSB` compares `[ESI]` with `[EDI]`.
-   `LODSB` loads `[ESI]` into `AL`.
-   `STOSB` stores `AL` into `[EDI]`.
-   `MOVSB` copies `[ESI]` to `[EDI]`.
-   `CLD` makes string indexes move forward.
-   `STD` makes string indexes move backward.
-   `REP` uses `ECX` as the repetition counter in 32-bit mode.
-   A null-terminated string ends with byte `0`.
-   A 2D array is stored linearly in row-major order.
-   For a BYTE array, the element offset equals the calculated element
    index.
-   For a DWORD array, multiply the element index by 4 to get the byte
    offset.
-   `RET n` returns and removes `n` bytes of arguments from the stack.
-   `EQU` and `=` define assembler-time constants; they do not allocate
    memory.
