The individual Brainfuck instructions are translated to

# +
The basic translation of the value increment operation is
```
ADD r2, #$
```
where `$` is the number of consecutive additions. 
Therefore, the code sequence `++++++++++++` translates to:

```
ADD r2, #12
```

# -
The basic translation of the value decrement operation is
```
SUB r2, #$
```
where `$` is the number of consecutive subtractions. 
Therefore, the code sequence `------------` translates to:

```
SUB r2, #12
```

# >
The basic translation of the address increment operation is
```
STRB r2, [r7]
ADD  r7, #$
LDRB r2, [r7]
```
where `$` is the number of consecutive > operations multiplied by 4.
Therefore, the code sequence `>>>>` translates to:

```
STRB r2, [r7]
ADD  r7, #16
LDRB r2, [r7]
```

# &lt;
The basic translation of the address increment operation is
```
STRB r2, [r7]
SUB  r7, #$
LDRB r2, [r7]
```
where `$` is the number of consecutive &lt; operations multiplied by 4.
Therefore, the code sequence `&lt;&lt;&lt;&lt;` translates to:

```
STRB r2, [r7]
SUB  r7, #16
LDRB r2, [r7]
```

# [
The basic translation of the loop start operation is
```
PUSH {pc}
```
Pushing the program counter (**pc**) onto the stack means we can just pop it off again into **pc** and subtract 8 to jump back to the loop start.

# ]
The basic translation of the loop start operation is
```
CMP   r2, #0
POP {r8}
SUBNE {r8}, #8
MOVNE pc
```
Pushing the program counter (**pc**) onto the stack means we can just pop it off again into **pc** and subtract 8 to jump back to the loop start.

# .
The basic translation of the output operation is
```
PUSH {lr}
MOV  r6, r0
MOV  r4, r2
BL   putchar
MOV  r0, r6
MOV  r2, r4
POP  {lr}
```

# ,
The basic translation of the input operation is
```
PUSH {lr}
MOV  r5, r0
BL   getchar
MOV  r2, r0
MOV  r0, r5
POP  {lr}
```



