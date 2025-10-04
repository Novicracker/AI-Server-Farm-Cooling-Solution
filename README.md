# AI Server Farm Cooling Solution — Two-Phase Geothermal System

## Overview
This repository presents a conceptual and scalable cooling solution for high-density server farms, crypto mining facilities, or AI data centers. The system is based on sealed two-phase evaporators, underground accumulator/condenser tanks, and optional pumped glycol loops, with passive and emergency cooling strategies.

## Components
- **Server Rack Evaporators (sealed two-phase)**: Primary heat extraction
- **Local Header & Manifold Vault**: Short-run vapor collection and knock-out
- **Main Vapor Collector**: Staged mains for vapor transport
- **Accumulator / Condenser Tank Bank**: Buried, serviceable, scalable for MW loads
- **Emergency Fin Packs + Fans**: Tunnel-based, triggered at high temperatures
- **Optional Pumped Glycol Loop**: Ground coil/borefield or dry cooler
- **Liquid Buffer Tank & Supply Pumps**: Gravity-fed primary return; pumps as backup

## Files Included
- `docs/full_scale_ai_server_farm_pid.pdf`: Full-scale conceptual P&ID
- `docs/pilot_p&id_schematic.pdf`: Pilot 80 kW P&ID
- `spreadsheets/pilot_sizing_and_bom.xlsx`: Pilot sizing and BOM
- `scripts/pilot_sizing.py`: Python script to recalc sizing for different loads
- `scripts/fluid_selection.py`: Example fluid comparison calculations
- `images/conceptual_diagrams/`: Placeholder for diagrams

## Usage
1. Open PDFs in `docs/` for schematic review.
2. Use `spreadsheets/pilot_sizing_and_bom.xlsx` for scaling reference.
3. Run `scripts/pilot_sizing.py` to simulate different load scenarios.
4. Modify or expand the repository for multi-MW deployments.
5. Always review with a licensed engineer before implementation.

## Notes
- System is air-gapped by design for security.
- Emergency systems are fully redundant and scalable.
- This repository is intended for conceptual, educational, and RFQ purposes.
