# Runbook - Co-simulation startup

This runbook describes the exact order of operations to start the co-simulation between TIA Portal, PLCSIM and Factory I/O. Follow it strictly.

## Prerequisites

- Windows, TIA Portal V18 and S7-PLCSIM V18 SP2
- Factory I/O 2.5.10 Ultimate Edition with the Siemens S7-PLCSIM driver
- [Pipelined TIA Portal archive](../../tia-portal/exports/PLC_Sorting_2026-10-03_pipelined.zap18), retrieved in TIA Portal before startup

## Configure the Factory I/O scene

1. Open the built-in [Sorting by Height (Advanced) scene](factory-io-scene.md).
2. Select the Siemens S7-PLCSIM driver and the S7-1200 (V14-19) model.
3. Match the driver addresses to the [simulation I/O mapping](io-mapping.md), including the emitter and the DInt counter at %QD30. The CPU's on-board I/O starts at address 100 to avoid overlap.
4. Configure the emitter for Box (S) and Box (L) only. The PLC controls emission via `Q_Emit`. Save a local copy of the configured scene.

## Startup sequence

1. Close any previous PLCSIM instance
   - Check the Windows Task Manager for leftover S7-PLCSIM processes
   - Kill them if needed

2. Open TIA Portal
   - Open the sorting line project
   - Compile the project with Ctrl+B
   - Confirm zero errors

3. Start PLCSIM from TIA Portal
   - Click the Start simulation button
   - Wait for PLCSIM to open
   - Download the program to the simulated PLC
   - Put the CPU in RUN
   - Confirm the green RUN LED in PLCSIM

4. Open Factory I/O
   - Open the sorting line scene
   - Open the Drivers menu
   - Select Siemens S7-PLCSIM
   - Click CONNECT
   - Confirm the green indicator

5. Test the co-simulation
   - Press Start in Factory I/O
   - Observe the scene
   - Confirm that the PLC outputs drive the actuators
   - Confirm that the sensors feed back into the PLC inputs
   - Verify one low box exits left and one high box exits right, then run the [manual test plan](plc-test-log.md)

## Shutdown sequence

1. Press Stop in Factory I/O
2. Disconnect the driver in Factory I/O
3. Save the Factory I/O scene
4. Put the PLC in STOP in PLCSIM
5. Close PLCSIM
6. Save and close the TIA Portal project

## Troubleshooting quick reference

| Symptom                                       | Likely cause                          | Action                                                 |
|-----------------------------------------------|---------------------------------------|--------------------------------------------------------|
| Driver reports multiple PLCSIM instances      | Several PLCSIM processes running      | Kill extra processes in Task Manager                   |
| Driver connects but no I/O responds           | Wrong I/O mapping                     | Check `docs/en/io-mapping.md`                          |
| PLC refuses to download                       | Compile errors or version mismatch    | Recompile and check TIA Portal and PLCSIM versions     |
| Factory I/O freezes on connect                | PLCSIM not in RUN                     | Put the CPU in RUN before connecting                   |