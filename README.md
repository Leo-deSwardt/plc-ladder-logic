# PLC Ladder Logic Projects

Five ladder logic programs built in **CODESYS V3.5** and tested in the CODESYS simulator, each with its own operator screen (HMI) made with CODESYS Visualization. Together they cover the main PLC building blocks: latching, timers, counters, compare blocks, maths blocks and program jumps.

The `codesys/` folder holds the full projects. Open them in CODESYS V3.5 SP22 or newer and run them in simulation mode. The screenshots below show the logic for anyone without CODESYS.

## 1. Timed light sequence
`codesys/01_light_sequence.project`

A start/stop latch runs three pilot lights in turn. Each light comes on for 5 seconds and switches the one before it off. A fourth timer resets the cycle so it repeats until the stop button is pressed.

**Uses:** seal-in (latching) circuit, on-delay timers (TON), interlocks.

![Light sequence ladder](images/01_light_sequence_ladder.png)

<img src="images/01_light_sequence_hmi.png" width="250" alt="Light sequence HMI">

## 2. Rising and falling bar graph
`codesys/02_bar_graph.project`

Eight lamps fill up one by one and then empty again over 16 seconds, like a level meter. A self-resetting 1 second timer makes a clock pulse, an up-counter (CTU) counts the pulses to 16 and restarts, and each lamp uses a pair of compare blocks to decide whether the count is in its range.

**Uses:** pulse generator, up-counter, greater-or-equal and less-or-equal compare blocks.

![Bar graph ladder](images/02_bar_graph_ladder.png)

<img src="images/02_bar_graph_hmi.png" width="200" alt="Bar graph HMI">

## 3. Compare and logic lights
`codesys/03_compare_lights.project`

A slider on the HMI sends a value from 0 to 240. Lamps react to exact values (EQ), to any value except one (NE), to a range (GE with LE) and to either of two values (two EQ blocks in parallel). Three more lamps only light for one exact pattern of eight switches, like a simple code lock.

**Uses:** EQ, NE, GE and LE compare blocks, series and parallel contact logic.

![Compare lights ladder](images/03_compare_lights_ladder.png)

<img src="images/03_compare_lights_hmi.png" width="400" alt="Compare lights HMI">

## 4. Arithmetic chain
`codesys/04_arithmetic.project`

One rung runs a chain of maths blocks: move 45 into A and 286 into B, then C = A + B, D = 785 - C, E = D x 25 and F = E / 2. The HMI shows every result (331, 454, 11350 and 5675).

**Uses:** MOVE, ADD, SUB, MUL and DIV blocks with EN/ENO chaining.

![Arithmetic ladder](images/04_arithmetic_ladder.png)

<img src="images/04_arithmetic_hmi.png" width="220" alt="Arithmetic HMI">

## 5. Pump and valve station
`codesys/05_pump_station.project`

A timed process sequence for a pump station: flush, then drain, then suction with the main pump running, then feed. Timers set the length of each stage (10 s, 5 s, 30 s and 300 s). The stop button resets every valve and the pump, and a jump instruction lets a low-power mode skip straight to the feed stage.

**Uses:** sequential control with timers, normal and negated coils, jump (JMP) and labels, start/stop safety latch.

![Pump station ladder](images/05_pump_station_ladder.png)

<img src="images/05_pump_station_hmi.png" width="300" alt="Pump station HMI">

## Built with

CODESYS V3.5 SP22, IEC 61131-3 Ladder Diagram, CODESYS Visualization and the CODESYS SoftPLC simulator.

## Author

**Leo de Swardt** · Robotics and AI graduate · [GitHub](https://github.com/Leo-deSwardt) · [LinkedIn](https://www.linkedin.com/in/leo-de-swardt-14a83b422)
