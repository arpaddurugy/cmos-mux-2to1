CMOS 2-TO-1 MULTIPLEXER (MUX2to1)
LTspice simulation project - Árpád Durugy, Technical University of Cluj-Napoca, 2025/2026
 
 
REPOSITORY STRUCTURE
--------------------
README.md
MUX2to1.asc
MUX2to1_Documentation.pdf
simulation.jpg
 
WHAT IT DOES
------------
The circuit selects one of two digital inputs (A or B) and passes it to the
output, depending on the select line S:
 
  - S = 0  ->  out = A
  - S = 1  ->  out = B
 
Boolean equation:   out = A·S' + B·S      (S' = NOT S)
 
It is built entirely from MOSFETs: 12 transistors (6 NMOS, 6 PMOS) in static
CMOS logic, running from a 5 V supply.
 
 
HOW IT WORKS (STEP BY STEP)
---------------------------
1. Select inverter (M9, M10)
   A standard CMOS inverter generates S' from S, so both polarities of the
   select signal are available.
 
2. Pull-down network (M1-M4)
   Two series NMOS pairs connected in parallel: M1-M2 (gates A, S') and
   M3-M4 (gates B, S). They pull the internal node X low when
   A·S' + B·S = 1.
 
3. Pull-up network (M5-M8)
   The exact dual of the pull-down network: M7 || M8 (gates A, S') in series
   with M5 || M6 (gates B, S). For every input combination exactly one of the
   two networks conducts, so the logic is fully static, with no floating or
   contending states.
 
4. AOI22 core
   Steps 2 and 3 together form an AND-OR-Invert gate, so node X holds the
   inverted result: X = NOT(A·S' + B·S).
 
5. Output inverter (M11, M12)
   Inverts X to restore the true polarity and isolates the AOI node from the
   load. The output swings rail to rail, from 0 V to 5 V.
 
 
HOW IT WAS TESTED
-----------------
One transient simulation (.tran 16m) in LTspice with three PULSE sources:
 
  - A: 0 -> 5 V, high for 4 ms, period 8 ms
  - B: 5 -> 0 V, high for 4 ms, period 8 ms (the complement of A)
  - S: 0 -> 5 V, high for 8 ms, period 16 ms
 
Results:
  - 0-8 ms  (S = 1): the output follows B.
  - 8-16 ms (S = 0): the output follows A.
  - Output levels are about 5 V (HIGH) and 0 V (LOW), with no threshold loss.
 
Note on coverage: because B is the complement of A, only the 4 input
combinations where A and B differ are tested. To test all 8 combinations,
drive the inputs as a 3-bit binary counter:
 
  A: PULSE(0 5 0 1n 1n 1m 2m)
  B: PULSE(0 5 0 1n 1n 2m 4m)
  S: PULSE(0 5 0 1n 1n 4m 8m)
  .tran 8m
 
 
HOW TO RUN
----------
1. Install LTspice (free):
   https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html
2. Clone the repo:
   git clone https://github.com/<your-username>/cmos-mux-2to1.git
3. Open simulation/MUX2to1.asc and press Run.
4. Probe S, A, B and out to reproduce the waveforms.
 
 
SKILLS DEMONSTRATED
-------------------
- Static CMOS logic design (pull-up / pull-down duality)
- Complex-gate (AOI22) implementation at transistor level
- CMOS inverter design for signal complementing and output buffering
- Boolean function derivation and truth-table verification
- SPICE transient simulation and waveform analysis
- Technical writing and documentation
 
 
AUTHOR
------
Durugy Árpád - Telecommunications student, Technical University of Cluj-Napoca
LinkedIn: https://www.linkedin.com/in/durugy-%C3%A1rp%C3%A1d-633156245/
Email:    arpaddurugy@gmail.com
 
University project, Systems with Digital Integrated Circuits, 2025/2026.