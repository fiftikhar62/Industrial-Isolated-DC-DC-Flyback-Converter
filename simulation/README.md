# Reproduce the simulations

Use LTspice 24.0.12 on Windows, Alternate solver and Gear integration. Obtain the Würth 750315252 LTspice model from its vendor and place `750315252_Wurth_Electronics_Midcom.lib` beside each ASC file. The encrypted vendor file is deliberately excluded from this public candidate until redistribution permission is confirmed. Standard LTspice MOSFET and diode libraries are also required.

1. Open `closed-loop/10 Full Wired Closed Loop R2.asc` and run; Ctrl+L displays automatic measurements.
2. The reference `07 Input Filter Isolation.asc` is included for comparison. The fully wired revision reproduced its results on the user's laptop.
3. For the independent PWM sweep open `power-stage/01 Power Stage Sweep.asc`; this is the corrected C8 version from the user's archive. The six steps are already configured.

The closed loop contains functional approximations of LM5022, TL431 and VOS617A, not vendor validated models. A 0.02 Ω resistor bypasses the 3.3 µH input inductor. The gate resistor is 10 Ω in simulation versus 0 Ω in the Altium design. The simulation includes substitute component models; no hardware protection or compliance is certified. The original waveform captures were generated using circuit 07, not circuit 10; the two runs agree closely in the recorded metrics. The raw transient files are not included. The final log is a transcription of user-provided data.
