# Portable architecture

The voice interface is the entry point: headset → phone → compatible live assistant. Field Capture is an interaction and data contract on top of that interface, rather than a new voice model or audio transport. Its core purpose is immediate hands-free field dictation and recoverable memory. Connected work tasks are optional extensions, including non-construction business work such as drafting website copy or preparing marketing material for review.

- **Core:** intentional capture, mode and batch scope, labels, exact readings, corrections, recall and persistence receipts.
- **Storage:** use an authorized local file, private repository, or private database. A small text event log can reconstruct derived measurement lists. The public documentation repository never acts as a live data store.
- **Project knowledge:** adapt explicitly approved note and document systems. Drawings should be revision-aware; cite source sheets and distinguish a drawing annotation from an interpretation.
- **Calculations:** translate natural language to a structured operation, use deterministic arithmetic, and preserve original inputs.
- **Independent applications:** use supported interfaces, with an explicit client profile and versioned inputs/outputs. Do not duplicate application code or silently use stale releases.
- **Collaboration (experimental concept):** addressed shared job messages need identity, permissions, deduplication and safe delivery. A shared private record is not itself live voice transport.

Client deployments need their own access, retention, permissions, consent, configuration and integration tests. No production multi-tenant service or automatic integration is supplied in this repository.
