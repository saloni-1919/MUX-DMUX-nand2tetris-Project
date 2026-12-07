# Multiplexer and Demultiplexer | Nand2Tetris

A foundational digital logic project exploring single-bit signal selection and routing through hierarchical hardware design in Nand2Tetris HDL.

## Overview

The project contains a two-input multiplexer (MUX), a one-to-two demultiplexer (DMUX), and an OR gate constructed from NAND gates.

## Circuit Design

| Chip | Purpose | Components |
| --- | --- | --- |
| Mux | Select one of two input signals | NOT, two AND gates, OR |
| DMux | Route one input to one of two outputs | NOT, two AND gates |
| Or | Inclusive OR operation | Three NAND gates |

## Boolean Expressions

The multiplexer combines two selector-controlled signal paths using AND, NOT and OR gates.

The demultiplexer implements `a = in AND NOT sel` and `b = in AND sel`.

The OR gate uses De Morgan's law to implement `a OR b` using NAND gates alone.

## Expected Truth Tables

### MUX (original implementation)

| a | b | sel | out |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

### DMUX

| in | sel | a | b |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

## Engineering Highlights

- Combinational circuit design and selector-controlled signal routing.
- Hierarchical composition of primitive logic gates.
- Application of Boolean algebra and De Morgan's law.
- Hardware modeling with Nand2Tetris HDL.

## Technology Stack

Nand2Tetris HDL, Boolean algebra, digital logic design and computer architecture.

## Project Files

- `Mux.hdl` — multiplexer definition.
- `DMux.hdl` — demultiplexer definition.
- `or.hdl` — NAND-based OR gate.
- `not.hdl` — auxiliary repository file.

## Project Screenshots

![Screenshot 446](Screenshot%20%28446%29.png)

![Screenshot 447](Screenshot%20%28447%29.png)

![Screenshot 448](Screenshot%20%28448%29.png)

![Screenshot 449](Screenshot%20%28449%29.png)

![Screenshot 450](Screenshot%20%28450%29.png)

![Screenshot 460](Screenshot%20%28460%29.png)

![Screenshot 461](Screenshot%20%28461%29.png)

![Screenshot 462](Screenshot%20%28462%29.png)

![Screenshot 463](Screenshot%20%28463%29.png)

**Topics:** `computer-architecture`, `digital-logic`, `nand2tetris`, `hdl`, `multiplexer`, `demultiplexer`, `boolean-algebra`, `combinational-logic`

## Acknowledgments

Based on the Nand2Tetris Project 1 chip specifications and *The Elements of Computing Systems* by Noam Nisan and Shimon Schocken.

## Author

**Saloni Nathani**

- [GitHub](https://github.com/saloni-1919)
- [LinkedIn](https://www.linkedin.com/in/saloninathani)
- [Portfolio](https://saloni-1919.github.io/saloni-portfolio/)
