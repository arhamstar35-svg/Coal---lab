# Lab 11 — String Handling Instructions

## 1. How strings work in assembly

A string is stored as consecutive bytes in memory. Irvine32 string procedures commonly expect a null-terminated string: the final byte is `0`.

```asm
.data
    message BYTE "COAL", 0
```

`OFFSET message` gives the address of the first byte.

## 2. Important string registers

| Register | Typical role |
|---|---|
| ESI | Source address |
| EDI | Destination address |
| ECX | Repeat/loop count |
| AL / AX / EAX | Data accumulator |

## 3. Direction flag: CLD and STD

- `CLD`: clears DF; string instructions move forward through memory.
- `STD`: sets DF; string instructions move backward through memory.

Use `CLD` for the normal left-to-right examples in this lab.

## 4. MOVS — copy memory

| Instruction | Copies |
|---|---|
| `MOVSB` | 1 byte from `[ESI]` to `[EDI]` |
| `MOVSW` | 1 word |
| `MOVSD` | 1 doubleword (4 bytes) |

### Example: copy a string with REP MOVSB

```asm
INCLUDE Irvine32.inc

.data
    source BYTE "COAL", 0
    target BYTE 5 DUP(?)

.code
main PROC
    cld
    mov esi, OFFSET source
    mov edi, OFFSET target
    mov ecx, SIZEOF source
    rep movsb

    mov edx, OFFSET target
    call WriteString
    call Crlf

    exit
main ENDP
END main
```

Output:

```text
COAL
```

`SIZEOF source` is 5 because the four letters plus the null terminator are copied.

**Remember:** the destination must have enough space.

## 5. REP prefix

`REP` repeats a string instruction while `ECX` is not zero. Each repetition decrements `ECX`.

```asm
mov ecx, 5
rep movsb
```

This performs five byte copies, assuming ESI and EDI point to valid memory.

## 6. CMPS — compare memory

| Instruction | Comparison |
|---|---|
| `CMPSB` | `[ESI]` against `[EDI]`, byte |
| `CMPSW` | word |
| `CMPSD` | doubleword |

The comparison updates CPU flags like `CMP`. Conditional jumps can then inspect those flags.

### Example: compare two DWORD values

```asm
INCLUDE Irvine32.inc

.data
    source DWORD 1234h
    target DWORD 5678h
    msg BYTE "source is less than or equal to target", 0

.code
main PROC
    mov esi, OFFSET source
    mov edi, OFFSET target
    cmpsd

    ja Greater

    mov edx, OFFSET msg
    call WriteString
    call Crlf
    jmp Finish

Greater:
    mov eax, source
    call WriteHex

Finish:
    exit
main ENDP
END main
```

`CMPSD` compares 4-byte values. For character-by-character text comparison, use byte comparisons.

## 7. REPE and REPZ

`REPE` and `REPZ` are equivalent names.

They repeat a string instruction while:
- `ECX != 0`
- Zero Flag `ZF = 1`

Common use: continue comparing while bytes are equal.

## 8. REPNE and REPNZ

`REPNE` and `REPNZ` are equivalent names.

They repeat while:
- `ECX != 0`
- `ZF = 0`

Common use: scan until a matching byte is found.

## 9. STOS — store accumulator in memory

| Instruction | Stores |
|---|---|
| `STOSB` | AL into `[EDI]` |
| `STOSW` | AX into `[EDI]` |
| `STOSD` | EAX into `[EDI]` |

### Example: fill a buffer with stars

```asm
INCLUDE Irvine32.inc

.data
    Count = 5
    buffer BYTE Count DUP(?), 0

.code
main PROC
    mov al, '*'
    mov edi, OFFSET buffer
    mov ecx, Count
    cld
    rep stosb

    mov edx, OFFSET buffer
    call WriteString
    call Crlf

    exit
main ENDP
END main
```

Output:

```text
*****
```

The extra zero byte makes the buffer null-terminated.

## 10. LODS — load from memory

| Instruction | Loads |
|---|---|
| `LODSB` | `[ESI]` into AL |
| `LODSW` | `[ESI]` into AX |
| `LODSD` | `[ESI]` into EAX |

LODS is usually used inside a loop. `REP LODS` is rarely useful because each new load overwrites the previous accumulator value.

## 11. Irvine string procedures

These are library procedures, not CPU string instructions.

### Str_length

Returns the string length in EAX (not counting the null byte).

```asm
INCLUDE Irvine32.inc

.data
    text1 BYTE "Hello", 0

.code
main PROC
    INVOKE Str_length, ADDR text1
    call WriteDec
    call Crlf
    exit
main ENDP
END main
```

Output: `5`

### Str_copy

Copies a null-terminated source string into a destination.

```asm
INCLUDE Irvine32.inc

.data
    source BYTE "COAL", 0
    target BYTE 5 DUP(?)

.code
main PROC
    INVOKE Str_copy, ADDR source, ADDR target
    mov edx, OFFSET target
    call WriteString
    call Crlf
    exit
main ENDP
END main
```

The destination must be large enough.

### Str_trim

Removes selected trailing characters.

```asm
INCLUDE Irvine32.inc

.data
    text1 BYTE "Hellooo", 0

.code
main PROC
    INVOKE Str_trim, ADDR text1, 'o'
    mov edx, OFFSET text1
    call WriteString
    call Crlf
    exit
main ENDP
END main
```

Output: `Hell`

### Str_ucase

Converts lowercase letters to uppercase.

```asm
INCLUDE Irvine32.inc

.data
    text1 BYTE "Coal", 0

.code
main PROC
    INVOKE Str_ucase, ADDR text1
    mov edx, OFFSET text1
    call WriteString
    call Crlf
    exit
main ENDP
END main
```

Output: `COAL`

## 12. Two-dimensional arrays

Assembly stores array elements in consecutive memory locations. Lab 11 uses row-major order: all elements of row 0, then row 1, and so on.

For an array with `COLS` columns:

`address = OFFSET array + (row * rowSize) + (column * TYPE array)`

Where:

- `rowSize = COLS * TYPE array`
- `TYPE array` is the size of one element.

### Example: access an element

```asm
INCLUDE Irvine32.inc

.data
    COLS = 3
    matrix DWORD 1, 2, 3,
                  4, 5, 6

.code
main PROC
    mov ebx, OFFSET matrix
    mov eax, 1
    imul eax, COLS * TYPE matrix
    mov esi, 2 * TYPE matrix
    mov edx, [ebx + eax + esi]

    mov eax, edx
    call WriteDec
    call Crlf

    exit
main ENDP
END main
```

Output: `6`

This accesses row 1, column 2 using zero-based indexing.

## 13. Bubble sort

Bubble sort repeatedly compares adjacent elements and swaps them if they are in the wrong order.

For `n` elements, the basic algorithm performs up to `n - 1` passes and has O(n²) time complexity.

```asm
INCLUDE Irvine32.inc

.data
    arr DWORD 5, 2, 4, 1
    count = LENGTHOF arr

.code
main PROC
    mov ecx, count - 1

OuterLoop:
    push ecx
    mov esi, OFFSET arr
    mov ecx, count - 1

InnerLoop:
    mov eax, [esi]
    cmp eax, [esi + TYPE arr]
    jbe NoSwap

    xchg eax, [esi + TYPE arr]
    mov [esi], eax

NoSwap:
    add esi, TYPE arr
    loop InnerLoop

    pop ecx
    loop OuterLoop

    mov esi, OFFSET arr
    mov ecx, count

Display:
    mov eax, [esi]
    call WriteDec
    mov al, ' '
    call WriteChar
    add esi, TYPE arr
    loop Display

    call Crlf
    exit
main ENDP
END main
```

Output:

```text
1 2 4 5
```

## 14. Binary search

Binary search finds a value in a **sorted** array.

1. Find the middle index.
2. If the middle value equals the target, stop.
3. If the target is larger, search the right half.
4. Otherwise, search the left half.

Time complexity: O(log n).

## 15. Bubble sort + binary search procedures

The manual's combined example declares:

```asm
BubbleSort PROTO, pArray:PTR DWORD, Count:DWORD
BinarySearch PROTO, pArray:PTR DWORD, Count:DWORD, searchVal:DWORD
```

And calls them using:

```asm
INVOKE BubbleSort, ADDR array, LENGTHOF array
INVOKE BinarySearch, ADDR array, LENGTHOF array, 7
```

`PROTO` declares a procedure interface. `INVOKE` calls it and passes the arguments.

The binary search must run after sorting.

## Quick reference

| Item | Purpose |
|---|---|
| `ESI` | Source pointer |
| `EDI` | Destination pointer |
| `ECX` | Repetition count |
| `CLD` | Forward direction |
| `STD` | Backward direction |
| `REP MOVSB` | Copy bytes |
| `REPE CMPSB` | Compare while equal |
| `REPNE SCASB` | Scan while not equal |
| `REP STOSB` | Fill bytes |
| `LODSB` | Load one byte |
| `SIZEOF` | Total bytes |
| `LENGTHOF` | Number of elements |
| `TYPE` | Size of one element |
