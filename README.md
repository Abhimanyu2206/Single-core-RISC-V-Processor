# Single-core-RISC-V-Processor
3-stage pipelined RISC-V processor in Verilog with secure interrupt and exception handling.

## Features
- 3-stage pipeline: Fetch, Decode, Execute/Write Back
- Trap detection and synchronization
- Privilege check using a 2-bit privilege register
- Separate handler address for each trap type
- PC and privilege mode saved outside the register file
- Pipeline flush on trap entry and FSM-based return

## How a trap is handled
1. The detection unit registers the trap request.
2. The privilege check allows or rejects it.
3. If allowed, the PC and privilege mode are saved.
4. The pipeline is flushed and the PC jumps to the handler.
5. The return FSM restores the saved state.

## Limitations and future work
- Instructions flushed on trap entry are not re-executed after return
- Load, store and branch support in the pipelined core
- Interrupt priority and nesting


## Results

### Simulation waveform
![Waveform](results/waveform.png)

### RTL schematic
![Schematic](results/schematic.png)

### Resource utilization
![Utilization](results/utilization.png)

### Timing summary
![Timing](results/timing.png)

### Power
![Power](results/power.png)
