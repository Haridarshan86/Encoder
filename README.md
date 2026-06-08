# Parameterized Encoder in Verilog

## Description

This project implements a parameterized binary encoder using Verilog HDL. The encoder converts a one-hot input signal into its corresponding binary output. The design is scalable through the use of a parameter `N`, allowing different encoder sizes without modifying the core logic.

A testbench is included to verify the functionality by applying all possible one-hot input combinations.

---

## Features

- Parameterized design
- Supports different encoder sizes
- Automatic output width calculation using `$clog2`
- Simple combinational implementation
- Automated testbench verification

---

## Module

### Encoder

#### Parameters

| Parameter | Description | Default |
|------------|-------------|---------|
| N | Number of input lines | 8 |

#### Inputs

| Signal | Width | Description |
|---------|--------|-------------|
| in | N | One-hot input |

#### Outputs

| Signal | Width | Description |
|---------|--------|-------------|
| out | $clog2(N) | Binary encoded output |

---

## Truth Table (N = 8)

| Input | Output |
|--------|--------|
| 00000001 | 000 |
| 00000010 | 001 |
| 00000100 | 010 |
| 00001000 | 011 |
| 00010000 | 100 |
| 00100000 | 101 |
| 01000000 | 110 |
| 10000000 | 111 |

---

## Testbench

The testbench applies one-hot input patterns sequentially:

```verilog
for(integer i=0;i<N;i=i+1)
begin
    in = 2**i;
    #10;
end
```

The output is monitored using `$monitor`.

---

## Simulation Output

```
time |   input    | output
0    | 00000001   | 000
10   | 00000010   | 001
20   | 00000100   | 010
30   | 00001000   | 011
40   | 00010000   | 100
50   | 00100000   | 101
60   | 01000000   | 110
70   | 10000000   | 111
```

## Simulation result

<img width="788" height="383" alt="image" src="https://github.com/user-attachments/assets/4229273a-195a-4a99-9b83-505227f5b753" />


## TCL Output


<img width="726" height="214" alt="image" src="https://github.com/user-attachments/assets/deb01f5c-0e04-4826-91c0-f6fbb005a5fa" />
