# Traffic Light Controller with Pedestrian Request (VHDL)

This repository contains a VHDL implementation of a dual-direction traffic light controller featuring pedestrian request sensors and dynamic timing. The design is targeted for the **Basys 3 FPGA board**.

## Features

* **Dual-Street Control:** Manages traffic for Street A and Street B.
* **Pedestrian Integration:** Dedicated "Walk" and "Don't Walk" indicators for both streets.
* **Smart Timing:** Includes a minimum green time for Street A and a base green time for Street B that can be extended if sensors detect traffic.
* **Synchronous Design:** Uses a clock divider to generate a 1-second pulse (`sec_tick`) from the onboard 100MHz clock for accurate timing.



---

## Hardware Configuration

The design is mapped to the Basys 3 board using the provided `.xdc` constraint file.

### Input Mapping

| Signal | Component | Description |
| --- | --- | --- |
| `clk` | Onboard Clock | 100MHz system clock.

| `rst` | Center Button (U18) | System reset.

 
| `Sa` | Switch 0 (V17) | Vehicle sensor for Street A.

 
| `Sb` | Switch 1 (V16) | Vehicle sensor for Street B.

 
| `PA` | Right Button (T17) | Pedestrian request for Street A.

 
| `PB` | Left Button (W19) | Pedestrian request for Street B.

 

### Output Mapping (LEDs)

| Signal | LED Pin | Description |
| --- | --- | --- |
| `A_R`, `A_Y`, `A_G` | U16, E19, U19 | Traffic Lights (Red, Yellow, Green) for Street A.

 
| `B_R`, `B_Y`, `B_G` | V19, W18, U15 | Traffic Lights (Red, Yellow, Green) for Street B.

 
| `P_A_Walk` / `Dont` | V13 / V3 | Pedestrian Walk/Don't Walk for Street A.

 
| `P_B_Walk` / `Dont` | U14 / V14 | Pedestrian Walk/Don't Walk for Street B.

 

---

## Finite State Machine (FSM) Logic

The controller cycles through six primary states:

1. **S_A_GREEN:** Street A traffic flows. Transitions if `A_GREEN_MIN` is met and a car is detected on Street B (`Sb`).


2. **S_A_YELLOW:** Transition state for Street A.


3. **S_PB_WALK:** Pedestrian walk phase for Street B if a request (`PB`) was recorded.


4. **S_B_GREEN:** Street B traffic flows. Includes an extension request logic if Street B has cars and Street A is empty.


5. **S_B_YELLOW:** Transition state for Street B.


6. **S_PA_WALK:** Pedestrian walk phase for Street A if a request (`PA`) was recorded.



---

## How to Use

1. **Load Project:** Import `fsm.vhd` and `basys3.xdc` into your FPGA development environment (e.g., Vivado).
2. **Synthesize and Program:** Generate the bitstream and program the Basys 3 board.
3. **Operation:** * Toggle **Switch 1** (`Sb`) to request a light change for Street B when Street A is green.


* Press the **Left/Right buttons** to simulate pedestrian crossing requests.


* Observe the **LEDs** to monitor the state of the traffic and pedestrian signals.
