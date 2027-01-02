# Field Capture command guide

**What to say, when to say it, and why it matters**

A live assistant can remain connected for the duration of a jobsite task. The difficulty is that a hands-free conversation does not have a permanent button or form to distinguish instructions, intended dictation, and ordinary conversation. Field Capture's commands make those boundaries clear without forcing the user to reach for the phone. Commands work when they are clearly directed to the assistant. They are preferences for a capable voice workflow, not guarantees about audio capture or storage.

[Quick Start](../QUICKSTART.md) · [Assistant protocol](../protocol.txt) · [Advanced workflows](advanced-workflows.md)

---

## Standby / hold

**Say:** "Standby" or "hold."  
**Confirmation:** "Holding."

**Why it exists:** A live call normally invites the assistant to respond when it hears speech. On a construction site you may turn to a coworker, speak to a supplier, or have an unrelated conversation. Without a clear boundary, the assistant could interpret those words as instructions, interrupt with answers in your ear, or mistake unrelated numbers for measurements.

**What it does:** Keep the voice call connected, but pause capture and assistant responses to nearby speech. The current measurement batch remains available. If already authorized office or cloud work finishes during a hold, queue its spoken update until you resume or ask for status. No need to hang up, open the phone, or start another call. This behavior does not guarantee control of separate platform notifications.

**Example:** Say "hold" before discussing an installation with a coworker. When ready, say "resume" to continue the previous batch or "transcript" to switch directly to dictation.

The protocol also asks the assistant to enter a silent context hold when speech clearly changes to an unrelated conversation. Do not rely on it to infer every change correctly. Standby is a behavioral pause, not a physical microphone mute; mute or disconnect when audio privacy is required.

## Transcript

**Say:** "Transcript" or "transcript mode."  
**Confirmation:** "Transcribing."

**Why it exists:** During an inspection, the value is often the observation itself rather than an AI response. Without a dictation mode, a conversational assistant may answer every sentence, summarize prematurely, or interrupt a train of thought.

**What it does:** Capture intended dictation as received, with minimal interruption. You may describe conditions, defects, decisions, or reminders in ordinary sentences. The assistant does not need to paraphrase each observation.

**Example:** "Transcript. The sill is weathered on the north side. The existing molding is to remain. End transcription." Later, ask to read the captured text or an identified snapshot. "End transcription" returns to standby.

## Measurement mode / new batch

**Say:** "Measurement mode" or "new measurement batch."  
**Confirmation:** "Measuring."

**Why it exists:** A sequence of dimensions needs a defined scope and order. Otherwise the assistant might mix an earlier measurement with a new one, misinterpret a quantity as a dimension, or read back an entire day's measurements when you only need the current opening.

**What it does:** Create a distinct batch, retain exact spoken fractions and stated units, and record natural labels and relevant commentary. No fixed verbal form is required. A single reading gets a short exact confirmation; a series of readings can receive only a count. Do not invent units or turn every number in a narrative into a measurement.

**Example:** "New measurement batch, front opening. Left of door, twenty-three and one quarter inches. Right of door, thirty-one and seven eighths inches. The trim needs repair. End batch." The assistant returns "Two captured." The trim observation stays in the intended transcript.

## End batch

**Say:** "End batch."  
**Confirmation:** A brief count, such as "Two captured."

**Why it exists:** A clear endpoint keeps the next job, opening, or conversation from bleeding into a completed group. It creates a useful checkpoint without requiring the phone.

**What it does:** Close the current group and stop accepting new measurements until clearly reactivated. If supported, checkpoint the closed batch. The count confirms recognized entries, not successful permanent storage.

**Example:** Finish measuring a window, close its batch, and start a named batch for the next window.

## Verify

**Say:** "Verify" or "verify measurements."

**Why it exists:** Speech recognition can confuse fractions, values or units, especially in a noisy environment. A fast readback detects mistakes before acting on or reusing the readings. This is not meant to be the slow pace used when cutting material.

**What it does:** Read the current or selected batch at natural speaking speed, including labels when present. "Verify without labels" gives the same quick check with only values and stated units.

**Example:** After dictating ten measurements, say "verify" and listen for transposed or misunderstood readings. Correct an error before proceeding. Verification does not by itself establish a durable save or confirm that the field measurement is physically correct.

## Replay

**Say:** "Replay."

**Why it exists:** Measurements are often recalled while paced through a physical task, such as checking a series of openings. A long, rushed readout defeats the purpose of hands-free use.

**What it does:** Replay the current or selected batch in order. When labels exist, read labels and values naturally; otherwise use working pauses of about two seconds between values. Labels already add speaking time, so unnecessary pauses are avoided.

**Example:** Move back through a series of measured locations and hear the labels alongside each dimension. "Replay with labels" explicitly includes the labels.

## Replay without labels

**Say:** "Replay without labels" or "replay measurements only."

**Why it exists:** Sometimes you need only a sequence of dimensions, not the associated door descriptions, room names, or narrative. Repeating that language can add time and make a cut-list readback more cumbersome.

**What it does:** Read the extracted values in original order, with explicitly stated units and approximately two-second working pauses. Labels and commentary remain stored; they are omitted only from this readback.

**Example:** A carpenter who already knows the locations can call the batch back as a sequence of dimensions.

## Replay slow

**Say:** "Replay slow" or "replay slow without labels."

**Why it exists:** A medium pace may still be too quick when marking or handling material. A slower cadence lets the user finish each step before the next number is spoken.

**What it does:** Use approximately three-second gaps for numbers-only readback, about 50 percent longer than the normal working pause. Explicitly requesting a slower labeled readback is also possible. Actual timing depends on the voice interface.

**Example:** When verifying marked material individually, ask for "replay slow without labels." Stop or hold whenever you need more time.

## Read raw transcript / replay with commentary

**Say:** "Read raw transcript" or "replay with commentary."

**Why it exists:** A dimension alone may not explain what was measured, why it mattered, or what condition accompanied it. A label provides shorthand, while longer commentary can preserve the decision or physical observation behind the reading.

**What it does:** Read the available intentional text associated with the selected batch, including the measurement wording and surrounding commentary. This is not audio playback. It does not include unrelated nearby conversation. "Replay with commentary" is a convenient alias for raw text readback.

**Example:** Recall the front-opening batch to hear both the dimensions and the observation about damaged trim, rather than guessing what the numbers originally referred to.

## Snapshot

**Say:** "Snapshot."

**Why it exists:** A long dictated walkthrough or measurement session can span several areas. A user may want to isolate the current segment or create a checkpoint without ending the call.

**What it does:** Close and number a transcript segment, or request a checkpoint for the current measurement batch. A snapshot is only durably saved if the storage write succeeds. Say "read snapshot two" to retrieve a particular segment.

**Example:** Dictate observations about one room, say "snapshot," then continue the inspection and recall that room's segment later.

## Backup status

**Say:** "Backup status."

**Why it exists:** Hearing "captured" is not the same as a successful write to a private repository or other durable store. Connectivity may be interrupted, a connector may fail, or the service may not be able to save.

**What it does:** Report the last verified saved boundary, any pending material, and a genuine blocker if there is one. Do not claim a save without verification or pretend unreceived speech can be recovered.

**Example:** Before leaving a jobsite, check whether both morning measurement batches are durably saved.

## Ending call now

**Say:** "Ending call now."

**Why it exists:** The user may need to disconnect abruptly and cannot wait through a lengthy explanation or write confirmation.

**What it does:** Stop accepting new capture at that boundary and, where supported, finish already-authorized pending saves and verify them after disconnection. A minimal "Finishing" acknowledgment may be possible, but is not required for the request to take effect. It does not authorize new tasks or indefinite listening. On reconnect, check the verified saved boundary and recover only received intentional material.

**Example:** After the last batch, say "ending call now" and disconnect. On the next call, ask "backup status" or "verify the last batch." An unexpected disconnect may leave some speech unavailable; never assume recovery succeeded.

## Calculate / replay cut list

**Say:** “Subtract three-sixteenths of an inch from each”, or “Replay cut list.”

**Why:** Critical field arithmetic should be performed by an executable, verified calculation instead of mental estimates. The original measurements must survive the calculation.

**What it does:** Use deterministic exact fractions, explicit units and a separate derived set. Never guess missing units or rounding. See [the calculation guide](calculations.md).

## Crew messaging (experimental)

**Say:** “Send this batch to Alex”, “Check messages”, “Read message one”, or “Acknowledge message one.”

**Why:** A shared job channel could transfer a measurement batch between a measurer and a coworker without a separate phone call.

**What it does:** Explicitly addressed, permission-checked manual send and retrieval, with separate write/receipt/acknowledgment states. The synthetic polling test succeeded; automatic voice delivery is not implemented. See [crew messaging](crew-messaging.md).

---

## Related commands

| Command | Purpose |
| :--- | :--- |
| **Field Capture, start session** | Establish a fresh session in standby, optionally naming the project. |
| **Resume** | Return to the previous suspended mode and batch, avoiding accidental new groups. |
| **Wake up / normal mode** | Return to ordinary conversation without reopening capture. |
| **Still online?** | A short "Here" checks availability without changing standby. |
| **First two / read measurement three** | Recall a subset of the current batch, rather than everything today. |
| **First two today / batch name or number** | Explicitly change the scope of recall. |
| **Correct measurement two to ...** | Apply a traceable correction while retaining original evidence. |
| **Erase measurement two / erase measurements** | Remove specified entries from the current view; not an erasure of durable history. |
| **Stop** | End capture without starting another mode. |

All examples are synthetic and illustrate intended behavior. No special audio signals, continuous background recording, guaranteed timing or independent application are implied. For exact operational instructions, use the [protocol](../protocol.txt). For privacy, consent, physical verification and storage considerations, see [limitations](limitations.md).
