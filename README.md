# Lab 12 — Assembly and C++ Interoperability

> Preliminary notes only. These topics are based on the Lab 12 study discussion, not a verified copy of the official manual. Upload the Fall 2026 Lab 12 PDF to complete and check this section.

## 1. Inline assembly in C++

Inline assembly places assembly instructions inside a C++ function using `__asm` in 32-bit MSVC.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    int b = 20;
    int result;

    __asm
    {
        mov eax, a
        add eax, b
        mov result, eax
    }

    cout << result << endl;
    return 0;
}
```

Output:

```text
30
```

Explanation:
- `mov eax, a`: loads `a` into EAX.
- `add eax, b`: adds `b` to EAX.
- `mov result, eax`: stores the answer in the C++ variable.

**Important:** MSVC inline assembly is supported for x86 builds, not x64 builds.

## 2. Calling C++ functions from Assembly

A C++ function can be declared in MASM using a prototype that matches its calling convention and parameter types.

Conceptual C++ function:

```cpp
int AddTwo(int x, int y)
{
    return x + y;
}
```

MASM declaration and call:

```asm
AddTwo PROTO C, x:DWORD, y:DWORD

.code
main PROC
    INVOKE AddTwo, 10, 20
    ; integer return value is in EAX
    exit
main ENDP
```

The C++ object file must be linked with the MASM object file. The calling convention and symbol naming must match.

## 3. PROTO vs PROC

### PROTO

A declaration that tells MASM a procedure's name, calling convention, and parameters.

```asm
AddTwo PROTO C, x:DWORD, y:DWORD
```

### PROC

The actual procedure definition.

```asm
AddTwo PROC C, x:DWORD, y:DWORD
    mov eax, x
    add eax, y
    ret
AddTwo ENDP
```

**Remember:** PROTO announces the procedure; PROC defines its implementation.

## 4. INVOKE

`INVOKE` calls a procedure and passes its arguments according to the declared calling convention.

```asm
INVOKE AddTwo, 10, 20
```

It is commonly used with procedures declared using `PROTO`.

## 5. Calling Assembly from C++

The general workflow is:

1. Declare the assembly function in a C++ header or source file using a compatible declaration.
2. Define the matching procedure in MASM.
3. Assemble the `.asm` file.
4. Compile the C++ file.
5. Link both object files together.
6. Ensure calling conventions and parameter types agree.

Example declaration for a C-linkage function:

```cpp
extern "C" int AddTwo(int x, int y);
```

A matching MASM procedure must use the corresponding 32-bit calling convention and symbol naming.

## 6. Calling convention checklist

Before linking C++ and MASM, verify:

- Is the project building as x86 or x64?
- Do the C++ and MASM declarations use the same calling convention?
- Do parameter sizes and order match?
- Is the return value expected in EAX?
- Is the correct object file included in the linker inputs?

Upload the official Lab 12 manual to add every remaining topic, code example, expected output, and manual-specific detail.
