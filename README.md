# Switch Debouncer: Analog and Digital

When a mechanical switch is pressed or released, its contacts bounce for a few milliseconds and produce several false transitions. This project removes the bounce in two ways: an RC filter with a Schmitt trigger, simulated in LTspice, and a counter-based design in Verilog.

## Analog version (LTspice)

![Analog debouncer circuit](Analog_Debouncer/AD_Ckt.png)

- **Pull-up:** R1 (10 kΩ) pulls the switch node to 5 V when the switch is open.
- **RC filter:** R2 (10 kΩ) and C1 (1 µF) smooth out the bounce. The time constant is 10 ms when the switch closes, and 20 ms when it opens because C1 then charges through both resistors.
- **Schmitt trigger:** an inverting trigger with thresholds at 1.5 V and 3.5 V. The gap between them stops the output from chattering while the capacitor voltage changes slowly.

The switch bounces between 10 ms and 13 ms, and the output makes one clean transition.

![Analog waveforms](Analog_Debouncer/AD_Waveform.png)

## Digital version (Verilog)

- **Synchronizer:** two flip-flops bring the switch signal into the clock domain and reduce the risk of metastability.
- **Counter:** counts how long the input has differed from the output. It resets if the input bounces back.
- **Output:** changes only after the input has stayed the same for the full count. The default of 100,000 cycles is about 10 ms with a 10 MHz clock.

The testbench uses a count of 5 to keep the simulation short, and applies bounces on both press and release. The output changes once for each.

![Digital simulation](DIgital_Debouncer/DD_simulation.png)

## Run it

- **Analog:** open `Analog_Debouncer/Analog_Debouncer.asc` in LTspice, click **Run** and plot `Vout`.
- **Digital:** add both Verilog files to a Vivado project, set `debounce_tb` as the simulation top and run the simulation.
