# Field Capture

## Hands-free, conversational AI for the jobsite

**Created by [Daniel M. Powell](https://danielmpowell.com/)**  
*Reasoning on Site · Public workflow reference · CC0 1.0 Universal*

[**Website**](https://fieldcapture.danielmpowell.com/) · [**Quick start**](QUICKSTART.md) · [**Voice commands**](docs/commands.md) · [**Example**](examples/synthetic-session.txt) · [**Architecture**](docs/architecture.md) · [**Advanced workflows**](docs/advanced-workflows.md) · [**Calculations**](docs/calculations.md) · [**Crew messaging (experimental)**](docs/crew-messaging.md) · [**About Daniel**](ABOUT.md) · [**License**](LICENSE)

---

Field Capture explores a simple idea: **keep your hands free and your attention on the work, rather than constantly reaching for your phone.**

A Bluetooth headset paired with a phone is strongly recommended. With a live voice connection, you can dictate measurements, capture site notes, preserve intended transcripts, and retrieve earlier information while your hands remain available for the job.

The primary prototype uses **ChatGPT Dot in a live voice call on a phone paired with a Bluetooth headset**. It is a portable workflow reference, not an independent recording application or an official OpenAI product.

### The core: a field dictation and memory module

Capture what you observe now; verify that it is correct; store and recall it by batch, label, or project. The core is useful without connecting another construction application.

### The extension: a voice interface for your business

A connected assistant can also research drawings, update project knowledge, coordinate work on your computer, draft copy, prepare marketing material, and work on your website. You do not have to wait until you return to the office to start these tasks. They are optional extensions of the same hands-free operating model, not features installed by the basic protocol.

## 01 / Getting started

```text
  BLUETOOTH HEADSET
          |
          v
  PHONE + LIVE VOICE ASSISTANT
          |
          v
  INTENTIONAL CAPTURE / VERIFICATION
          |
          v
  OPTIONAL PRIVATE STORAGE
```

1. Pair a Bluetooth headset with your phone and start a voice session with a compatible assistant. Keep the phone out of your hands where practical; maintain situational awareness and pause the call when attention or hearing is needed for safety.
2. Provide the [reference protocol](protocol.txt). Select a private storage destination if persistent records are needed.
3. Start on standby. Say `measurement mode` or `transcript` when ready.

Actual voice, connector and storage capabilities vary by assistant and account. For a short first-session checklist, see [Quick Start](QUICKSTART.md).

## 02 / A conversation, not a form

> **You:** New measurement batch. Left of opening, twenty-three and one quarter inches. Right of opening, thirty-one and seven eighths inches. End batch.
>
> **Assistant:** Two captured.

Say **“verify”** to read the batch back naturally. Say **“replay without labels”** for the numbers alone at a working pace.

| Command | Behavior |
| :--- | :--- |
| [Standby / hold](docs/commands.md#standby--hold) | Pause capture and queue unsolicited spoken updates until resume |
| [Transcript](docs/commands.md#transcript) | Capture intentional dictation |
| [Measurement mode](docs/commands.md#measurement-mode--new-batch) | Capture a new numbered batch |
| [End batch](docs/commands.md#end-batch) | Close the group and confirm count |
| [Verify](docs/commands.md#verify) | Natural-speed readback |
| [Replay](docs/commands.md#replay) | Recall values with labels, or paced numbers if unlabeled |
| [Replay without labels](docs/commands.md#replay-without-labels) | Numbers and stated units only, working pace |
| [Read raw transcript](docs/commands.md#read-raw-transcript--replay-with-commentary) | Recall intended wording and measurement commentary |
| [Snapshot](docs/commands.md#snapshot) | Checkpoint the current capture |
| [Backup status](docs/commands.md#backup-status) | Report last verified durable save |
| [Replay slow](docs/commands.md#replay-slow) | Slower numbers-only readback |
| [Calculate](docs/calculations.md#commands) | Exact executable arithmetic; preserve original readings |
| [Crew messaging](docs/crew-messaging.md#commands-experimental-manual-pull) | Experimental addressed messages, batch handoff and receipts |
| [Ending call now](docs/commands.md#ending-call-now) | Close and finish authorized pending saves when supported |

Measurements can include natural labels and observations without a rigid form. The extracted numbers remain separately available; the intended surrounding commentary stays in the batch transcript. Explore the [command guide](docs/commands.md) for a breakdown of why each command exists, how it works, and when to use it. The [assistant protocol](protocol.txt) contains the operational instructions; see also the [synthetic example](examples/synthetic-session.txt).

## 03 / Principles

- Keep spoken feedback short and allow direct mode changes.
- Capture intended speech, not nearby unrelated conversations.
- Preserve exact dimensions, units, labels and corrections.
- Separate acknowledged readings from verified saves.
- Keep the workflow portable; connect project knowledge and other tools as separate, versioned integrations.

## 04 / Beyond measurement capture

Field Capture can serve as the voice interface to an existing working environment. With the appropriate permissions and supported connections, you can:

- Load a current drawing set from Dropbox or another document library, then ask questions with sheet and revision references.
- Read and explicitly update your project notes, including an Obsidian vault or other private job records.
- Ask the assistant to work with files and approved tools on your connected office computer.
- Delegate research, calculation, document comparison or software work to separate cloud tasks while you stay on site.
- Connect independent construction applications rather than copy their code into the capture system.
- Dictate and revise website copy, a project article, a marketing idea, or an email draft from the field; review before publishing or sending.

The [advanced workflow guide](docs/advanced-workflows.md) explains the setup choices, sample voice requests, verification and links to official provider instructions. These capabilities depend on the assistant, account permissions and integrations you configure.

### Calculations and crew messaging

[Deterministic calculations](docs/calculations.md) use an available executable runtime for exact fractions, totals, clearance offsets and conversions. Original measurements remain separate from derived cut lists. [Experimental crew messaging](docs/crew-messaging.md) explores passing labeled measurements and commentary between assistants using a private shared job channel. A synthetic GitHub polling test succeeded; automatic live voice delivery has not been tested.

## 05 / Development status

Early-stage reference developed through hands-free workflow experiments. Immediate field dictation, measurement capture, recall and recoverable memory are the foundation. Calculation, drawing consultation, permanent project notes, business administration and shared-job messaging are independent integration tracks; no turnkey deployment is provided.

Review [architecture](docs/architecture.md) and [limitations](docs/limitations.md), including dated field observations about interruption latency and service availability, before using the workflow with real projects. No live work records, private configuration, client drawings, audio, credentials or private repository history are in this repository.

---

## 06 / Use it. Adapt it. Share it.

The original material published in this public repository is dedicated to the public domain under **[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)**, to the extent permitted by law. Copy, modify, redistribute, or use it commercially without requesting permission or providing attribution.

**Credit is appreciated, never required.** Suggested reference:

> Field Capture — Daniel M. Powell, Reasoning on Site  
> [danielmpowell.com](https://danielmpowell.com/)

This dedication applies only to the original material in this public repository; it does not extend to private repositories, third-party services, trademarks or other rights. Do not imply endorsement. See the [full legal text](LICENSE).

---

```text
FIELD CAPTURE / PUBLIC REFERENCE
Daniel M. Powell  |  Reasoning on Site
```
