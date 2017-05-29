
### Repeater
```Assembly
mov ports, 0010b
start:
mov pf, pb
jmp start
```

### 3 Input AND Gate
```Assembly
mov ports, 1110b
start:
mov a, pb
and a, pl
and a, pr
mov pf, a
jmp start
```

### Dispenser Double-Pulser
```Assembly
mov ports, 0010b
start:
cmp pb, 0
jz start
mov pf, 1
mov pf, 0
mov pf, 1
mov pf, 0
wait:
cmp pb, 1
jz wait
jmp start
```

### Enabled-clock Pulse Multiplier
```Assembly
mov ports, 0010b
start:
cmp pb, 0
jz off
not pf
jmp start
off:
mov pf, 0
jmp start
```