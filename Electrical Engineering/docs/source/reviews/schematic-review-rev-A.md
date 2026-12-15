# Sequoia rev-A — Schematic Review

| Item | Result |
|---|---|
| Title blocks and sheet names | Complete on every sheet; 13 single-feature sheets |
| ERC | 0 errors (`kicad-cli sch erc --severity-error`) |
| Netlist parity | verify_netlist passes; no inter-sheet unnamed nets |
| Power tree | All rails, feedback dividers and test points verified by check_power |
| Sequencing | PG/PERST#/PWRBTN nets and mitigation parts verified by check_sequence/backpower |
| Open items | DV-16..18 simplification logged; full passive restoration required for rev-B production |
