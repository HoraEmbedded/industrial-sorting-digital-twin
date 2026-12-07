# Industrial Sorting Digital Twin

A Siemens S7-1200 control program sorts boxes by height in Factory I/O. I designed the PLC sequence, tested it in co-simulation, and drew the electrical schematics for a proposed control cabinet.

[Français](README.fr.md) · [Technical report (PDF)](report/rapport.pdf) · [Co-simulation guide](docs/en/runbook-co-simulation.md)

![Industrial sorting line running in Factory I/O](screenshots/factory-io/02-factory-io-running.png)

## How the line works

A light curtain measures each box. A turntable sends low boxes left and high boxes right. The PLC releases the next box as soon as the previous one clears the turntable. An interlock holds the incoming box until the turntable returns home. A normal stop finishes the boxes already in transit.

| Result | Evidence |
| --- | --- |
| **+21% throughput in simulation** | 303 s to 250 s for 10 boxes, equivalent to about 119 to 144 boxes per hour. [Sorting sequence and measurements](docs/en/sorting-sequence.md#performance) |
| **29 documented manual test results** | Auto and Manual modes, stop behavior, sorting and pipelined emission. [PLC test log](docs/en/plc-test-log.md) |
| **Five electrical drawing sheets** | Theoretical cabinet design covering motor circuits, 24 V supply, emergency stop circuit and PLC wiring. [Electrical drawings](electrical/README.md) |

## Project files

- [TIA Portal V18 archive](tia-portal/README.md) and [PLC printout (PDF)](plc/printouts/PLC_Sorting_Ladder_and_KPI.pdf), including the Ladder sequence and the SCL KPI block.
- [PLC architecture](docs/en/plc-architecture.md) and [simulation I/O mapping](docs/en/io-mapping.md).
- [Co-simulation guide](docs/en/runbook-co-simulation.md) for TIA Portal V18, S7-PLCSIM V18 SP2 and Factory I/O 2.5.10.
- [Troubleshooting log](TROUBLESHOOTING.md) with commissioning findings and the full investigation history.

[MIT license](LICENSE)
