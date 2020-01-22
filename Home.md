Welcome to the RCWT wiki!

# Summary
a small virtual machine which is
- **R**egister Machine
- **C**ISC

and whose instruction-set are
- **W**ord Code
- **T**hree-Addressed Code
## Contents
```cpp
vector<uint32_t> stack;
uint32_t* heap;
vector<uint32_t> registers;
vector<vm_function*> vm_functions;
vector<uint32_t> constant_pool;
uint32_t* stack_pointer;
uint32_t* base_pointer;
uint32_t* free_pointer;
uint32_t* limit_pointer;
```
- JIT Compiler(Windows, Linux: x86)
## Note
- RCWT supports only little endian
- RCWT requires Clang when JIT-compiling
## Instruction Set(Unimplemented)
```
/* 00 */ &&L_NOP,   /* 01 */ &&L_EXIT,  /* 02 */ &&L_DEBUG,  /* 03 */ &&L_NOP,
/* 04 */ &&L_NOP,   /* 05 */ &&L_NOP,   /* 06 */ &&L_NOP,    /* 07 */ &&L_NOP,
/* 08 */ &&L_NOP,   /* 09 */ &&L_NOP,   /* 0a */ &&L_NOP,    /* 0b */ &&L_NOP,
/* 0c */ &&L_NOP,   /* 0d */ &&L_NOP,   /* 0e */ &&L_NOP,    /* 0f */ &&L_NOP,

/* 10 */ &&L_CPUSH, /* 11 */ &&L_IPUSH, /* 12 */ &&L_NOP,    /* 13 */ &&L_NOP,
/* 14 */ &&L_POP,   /* 15 */ &&L_NOP,   /* 16 */ &&L_RET,    /* 17 */ &&L_NOP,
/* 18 */ &&L_SOUT,  /* 19 */ &&L_NOP,   /* 1a */ &&L_NOP,    /* 1b */ &&L_NOP,
/* 1c */ &&L_NOP,   /* 1d */ &&L_NOP,   /* 1e */ &&L_STORE,  /* 1f */ &&L_LOAD,

/* 20 */ &&L_IADD,  /* 21 */ &&L_ISUB,  /* 22 */ &&L_IMUL,   /* 23 */ &&L_IDIV,
/* 24 */ &&L_ILT,   /* 25 */ &&L_ILE,   /* 26 */ &&L_IGT,    /* 27 */ &&L_IGE,
/* 28 */ &&L_IOUT,  /* 29 */ &&L_NOP,   /* 2a */ &&L_IEQ,    /* 2b */ &&L_NOP,
/* 2c */ &&L_ZERO,  /* 2d */ &&L_ONE,   /* 2e */ &&L_NOP,    /* 2f */ &&L_NOP,

/* 30 */ &&L_BAND,  /* 31 */ &&L_BOR,   /* 32 */ &&L_BNOT,   /* 33 */ &&L_GOTO,
/* 34 */ &&L_NOP,   /* 35 */ &&L_NOP,   /* 36 */ &&L_NOP,    /* 37 */ &&L_NOP,
/* 38 */ &&L_BOUT,  /* 39 */ &&L_NOP,   /* 3a */ &&L_BEQ,    /* 3b */ &&L_NOP,
/* 3c */ &&L_TRUE,  /* 3d */ &&L_FALSE, /* 3e */ &&L_NOP,    /* 3f */ &&L_NOP,

/* 40 */ &&L_NEW,   /* 41 */ &&L_NOP,   /* 42 */ &&L_NOP,    /* 43 */ &&L_NOP,
/* 44 */ &&L_NOP,   /* 45 */ &&L_NOP,   /* 46 */ &&L_SETD,   /* 47 */ &&L_GETD,
/* 48 */ &&L_NOP,   /* 49 */ &&L_CALLD, /* 4a */ &&L_NOP,    /* 4b */ &&L_NOP,
/* 4c */ &&L_SELF,  /* 4d */ &&L_NOP,   /* 4e */ &&L_NOP,    /* 4f */ &&L_NOP,
```
## Type(Unimplemented)
- number
- address<T>
- character
- array<T> = structure{ number length, address<T> body }
- structure{...}
## Call Stack
```cpp
CASE(CALL) {
    push((uint32_t) base_pointer);
    base_pointer = stack_pointer;
    for (uint32_t u; u < pc->operand2; u++) push(0u);
    push((uint32_t) pc);
    push((uint32_t) &registers[pc->operand0]);
    pc = (instruction*) functions + pc->operand1;
} JUMP;
CASE(RET) {
    *(uint32_t*) pop() = registers[pc->operand0];
    pc = (instructions*) pop();
    stack_pointer = base_pointer;
    base_pointer = (uint32_t*) pop();
} JUMP;
```
|stack frame|
|:-:|
|back|
|...|
|retval(sp)|
|retaddr|
|...|
|locals[1]|
|locals[0]|
|ebp(bp)|
|args[0]|
|args[1]|
|...|
|front|