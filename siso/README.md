# SISO Shift Register using Verilog

## Description

A SISO (Serial-In Serial-Out) Shift Register is a sequential digital circuit
that accepts data one bit at a time through a serial input and shifts the data
through a series of flip-flops.

The data is also read out one bit at a time through a serial output.

This project implements a 4-bit SISO shift register using Verilog HDL.

## Features

* 4-bit shift register
* Serial data input
* Serial data output
* Synchronous operation
* Active-high reset
* Verilog testbench included
* Simulation waveform generation included

## Block Diagram

```text
Serial Input
     |
     v
+----+----+    +----+----+    +----+----+    +----+----+
|  FF3    | -> |  FF2    | -> |  FF1    | -> |  FF0    |
+---------+    +---------+    +---------+    +---------+
                                                |
                                                v
                                           Serial Output
```

## Working Principle

On every positive edge of the clock:

```text
shift_reg[3] <= serial_in
shift_reg[2] <= shift_reg[3]
shift_reg[1] <= shift_reg[2]
shift_reg[0] <= shift_reg[1]
```

The serial output is taken from the last flip-flop:

```text
serial_out = shift_reg[0]
```

For example, if the input data sequence is:

```text
1 0 1 1
```

the bits are shifted through the register one clock cycle at a time.

## Files

| File                       | Description                |
| -------------------------- | -------------------------- |
| `README.md`                | Project documentation      |
| `siso_shift_register.v`    | SISO shift register design |
| `siso_shift_register_tb.v` | Verilog testbench          |
| `simulation_output.txt`    | Expected simulation output |

## Simulation

The project can be simulated using:

* Icarus Verilog
* ModelSim
* QuestaSim
* Vivado
* EDA Playground

### Compile

```bash
iverilog -o siso_sim siso_shift_register.v siso_shift_register_tb.v
```

### Run

```bash
vvp siso_sim
```

### View Waveform

```bash
gtkwave siso_shift_register.vcd
```

## Applications

SISO shift registers are used in:

* Serial data transmission
* Data storage
* Digital communication
* Delay circuits
* Serial-to-serial data transfer
* FPGA and digital systems

## Advantages

* Simple hardware structure
* Requires fewer input/output connections
* Useful for serial data processing
* Easy to implement using flip-flops