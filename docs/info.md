## How it works

This project implements a 4-bit Arithmetic Logic Unit (ALU) in Wokwi for Tiny Tapeout. It takes two 4-bit operands (`A1–A4` and `B1–B4`) and control/mode inputs to perform arithmetic and bitwise logic operations:

* **Arithmetic block:** Four cascaded full-adder stages (`XOR`, `AND`, `OR`) computing sum outputs and carry propagation.
* **Logic block:** Bitwise `AND`, `OR`, and `XOR` gate stages along with additional `XOR` logic for sign/subtraction handling.
* **4-to-1 multiplexers:** `NAND`-based 4-to-1 multiplexers that select between the active operation modes before driving the outputs.
* **Negative value converter & flags:** Logic stages for negative-value conversion and status flag generation (`Cout`, `Zero`, and `N`), routed through `ttout6` and bidirectional pins (`uio`).

## How to test

1. Open the project in Wokwi and start the simulation (`RUN`).
2. Select the clock source (`clock1` or stepped button `btn1` via `sw2`) and pulse `RESET` (`btn2`) if needed.
3. Set the two 4-bit operands (`A1–A4` and `B1–B4`) using `sw1` and configure the operation/mode controls (`sw3` and `uio` pins).
4. Observe the resulting outputs and status flags (`Cout`, `Zero`, `N`) on the output indicators and `ttout6` pins, verifying expected results for addition/subtraction, `AND`, `OR`, and `XOR`.

## External hardware

* 8-position DIP switches (`sw1`, `sw3`) and slide/push switches (`sw2`, `btn1`, `btn2`) for operand, mode, clock, and reset control
* Clock generator (`clock1`), pull-up/pull-down resistors, and `VCC`/`GND` references
* Output LEDs for result bits and status flags (`Cout`, `Zero`, `N`)
