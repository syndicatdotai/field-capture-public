# Field Capture

**Hands-free, conversational AI for construction.**

Field Capture explores how a construction professional can keep working while using a voice assistant to capture measurements, dictate notes, recall earlier readings, and consult project information. The primary prototype has been tested using a Bluetooth headset connected to a phone running ChatGPT Dot in a live voice call.

It is a workflow reference, not a standalone mobile app, a background recording service, or a fully deployed multi-user product.

## Getting started

1. Connect a Bluetooth headset to your phone and start a voice session with a compatible assistant.
2. Provide the [reference protocol](protocol.txt) and select a private storage destination if you want persistent records. Actual connector access and permissions vary by assistant.
3. Start in standby. Say `measurement mode` or `transcript` when ready to capture.

### Example

> New measurement batch. Left of opening, twenty-three and one quarter inches. Right of opening, thirty-one and seven eighths inches. End batch.

Assistant: “Two captured.”

Say “verify” to check both readings at a natural speaking pace, or “replay without labels” to hear the numbers at a working pace. See the [synthetic session](examples/synthetic-session.txt).

## Design goals

- Minimal spoken feedback and clear mode switches.
- Intentional capture, context-aware holds, labels, exact fractions, and reliable recall.
- Private, recoverable records with explicit save status and corrections.
- A portable core; project notes, calculations, drawings and collaboration are separate integrations.

See [architecture](docs/architecture.md) and [limitations](docs/limitations.md).

## Status

Early-stage reference, developed through hands-free workflow experiments. This repository contains newly written documentation and fictitious examples only. No live work records, client configurations, drawings, audio, credentials, or private repository history are included. Independent client setup and integration testing remain necessary.

Field Capture is part of Daniel M. Powell's Reasoning on Site work. This is an independent project, not an official OpenAI product.

Public reference; reuse and distribution licensing to be decided separately.
