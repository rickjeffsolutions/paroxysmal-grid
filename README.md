# ParoxysmalGrid
> A prototype tool for mapping EEG monitoring events to billing codes in real time

ParoxysmalGrid is an early-stage concept for epilepsy monitoring units that need to close the gap between EEG telemetry and medical billing. The idea: ingest raw EEG event data and surface the CPT codes that belong with it, before unbillable gaps reach the clearinghouse. It is built for neurology revenue cycle teams and EMU administrators who currently reconcile monitoring logs by hand.

## Features
- Ingests EEG event telemetry from Level 3 epilepsy monitoring units
- Maps seizure events, electrode impedance flags, and overnight monitoring segments to CPT codes
- Cross-references neurologist attestation timestamps against EEG record timestamps to flag unbillable gaps
- Surfaces billing discrepancies before claims are submitted

## Integrations
None yet.

## Architecture
The project is a prototype codebase organized around an event ingestion layer and a rules-based CPT mapping engine. Data flows from EEG event records through timestamp reconciliation logic to a billing output view. No external database or clearinghouse connection is wired up at this stage.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT