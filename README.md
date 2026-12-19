# Mercedes-Benz W211 / S211 CAN Research

A public community workspace for documenting and independently validating CAN bus signals and instrument cluster networking on the Mercedes-Benz W211 sedan and S211 wagon. Initial research emphasizes the 2006 pre-facelift E500 4MATIC S211.

## Research wanted

- CAN-B and CAN-C message identifiers, payload lengths, signal locations, scaling, and update behavior.
- Instrument cluster and central gateway networking, including differences by model year and equipment.
- Evidence for speed, engine RPM, fuel level, coolant temperature, gear, cruise status, lighting and factory warning indications.
- Published technical documentation, legitimately shareable passive captures, and reproducible observations.

## How to contribute

Open an [issue](../../issues) for a finding, correction, or question. Include vehicle year/model/body style, network, CAN ID (hex), DLC, proposed signal interpretation, test conditions, and a source or reproducible evidence when available. State whether evidence is observed, published, inferred, or simulated. Flag uncertainty and conflicting observations. Pull requests for documentation are welcome.

## Research boundaries

- Passive, receive-only data acquisition; no vehicle message injection or safety-system modification instructions.
- Never publish VINs, personal information, restricted recordings, confidential manufacturer documents, or third-party content without permission. Link to legitimate sources rather than copying restricted material.
- Distinguish platform-specific findings from unverified cross-platform assumptions. Community reports are not automatically validated.
- Preserve original evidence provenance; avoid claiming safety-critical signals are production-ready without independent testing.

This repository is independent community research, not an official Mercedes-Benz resource. No private project source code or internal records are included.
