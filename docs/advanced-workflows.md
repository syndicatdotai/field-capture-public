# Advanced workflows

**Field Capture / Practical connections for construction**  
*Daniel M. Powell · Reasoning on Site*

The base [voice protocol](../protocol.txt) is intentionally small: immediate field dictation, measurement capture, verification and recall. A Bluetooth headset and hands-free phone session are the recommended starting point. A connected assistant can also coordinate existing files, notes, computers and independent tools. These are optional capabilities, not installed features of this repository. The examples use fictional projects; adapt them to your own approved environment.

```text
                     FIELD CAPTURE
                  LIVE VOICE INTERFACE
                          |
     +--------------------+--------------------+
     |                    |                    |
 DOCUMENTS            PROJECT NOTES        WORK TASKS
 Dropbox / files      Private vault        Desktop / cloud
     |                    |                    |
 Read / inspect       Recall / update      Produce / verify
     +--------------------+--------------------+
                          |
                  PRIVATE JOB RECORD
```

## 01 / Connect a drawing and document library

A Dropbox job folder can become a searchable reference while you work on site. Connect the Dropbox app where your account supports it; alternatively use another approved file source or attach selected drawings in ChatGPT. Give the assistant the current project, relevant folder and the files it may access. Start with read-only work.

An assistant with a cloud workspace and the appropriate file-transfer capability can retrieve **working copies**, rather than move or alter the originals. It can stage the exact authorized PDF or document in that workspace, build a page-level index and inspect drawing sheets. This can make multiple questions about the same set more practical. It is still cloud processing, not inference running on the phone or a guarantee of instant answers.

Example questions:

- "Load the current architectural review set for this job. Tell me which revision you found."
- "On the new addition, how many exterior man doors are drawn, and what are their sizes?"
- "Find the dimension between those two openings on the plan. Tell me the sheet and whether the dimension is written or inferred."
- "Compare the cover-sheet door schedule against the plan, but don't change the drawings."

Use original revision/date, sheet/detail references, and a content hash when available. If text extraction misses dimension lines or symbols, inspect the actual drawing visually. Distinguish written dimensions from scaled estimates and do not invent a missing measurement. If documents conflict, report the discrepancy. A review set is not an approved construction issue. Download or cache only the files necessary for the authorized task; do not store them in this public repository. Confirm the current revision before material reliance. Use secure, supported file transfers; if access is unavailable, request the specific file rather than promising a transfer.

## 02 / Give the assistant access to your project notes

A private Markdown vault (for example, Obsidian), an approved shared job folder, or a connected project-management tool can serve as the long-term record. Obsidian itself does not need to be a special voice integration: the assistant may use authorized access to its Markdown files through a connected computer or private repository. It needs an appropriate write route if you want edits, not merely the ability to search notes.

- "What did we decide about the stair opening during the last site meeting?"
- "Find the last approved revision and summarize what's still outstanding."
- "Add this measurement batch to the job's field survey note, including today's date and labels."
- "Create a list of questions for the architect; keep it as a draft."

Ordinary measurement batches remain temporary capture records unless you explicitly ask to file them in the permanent job notes. Existing notes keep their organization and source of truth; the capture process should not create duplicates or overwrite issued records. Confirm the specific project, destination and exact material, then verify that any authorized update was saved. Define what temporary means: Git retains earlier revisions, so use an appropriately short-retention store instead when actual deletion is needed.

## 03 / Work with your own computer from the field

When using an eligible ChatGPT Dot, connect the intended computer through the ChatGPT desktop app and grant the relevant local access. Using Codex or enabling Work Sync by itself does **not** automatically give Dot access to the computer. Keep the computer online with the app running when a task needs local files or installed desktop software.

Examples:

- "On my connected office computer, find the latest PDF export for this project and tell me what revision it is."
- "Open the existing railing generator project and check which version is installed."
- "Prepare a draft cut list using the captured dimensions; return it for review, don't send it to production."

Keep local and cloud workspaces distinct. Ask the assistant to identify the actual source and current version before work begins, particularly if multiple clones or draft folders exist. Never assume a cloud task sees unsaved local edits, local licenses, or desktop application sessions. Grant only required access; do not expose credentials in the public reference or a prompt.

## 04 / Delegate work to cloud tasks

A compatible assistant can hand off longer work to separate ChatGPT Work or Codex Cloud tasks while you continue the conversation. For coding projects, prepare a suitable cloud environment with the approved repository, required dependencies and appropriate access. Cloud tasks have their own workspace and may use the account's normal Work/Codex allowance; they do not bypass plan limits.

- "Start a cloud task to compare this week's revision set with last week's. Return a discrepancy list with sheet references."
- "Ask Codex to create a separate development branch and test this new drawing-export workflow. Don't touch main."
- "Have a cloud task calculate a material takeoff using these verified dimensions. Return the inputs, assumptions and results."

Set the expected output, deadline, source revision, permissions and review boundary. For coding, use isolated branches and saved checkpoints. For documents, use a controlled private output folder and preserve originals. Request a verified result and any unresolved errors. Parallel tasks can be useful, but may not finish during a live call; give them a place to save evidence before closing the workspace.

## 05 / Connect independent construction tools

A generation tool, calculator, drawing application or project-management system can remain in its own application. Field Capture supplies the structured input and asks for a supported, authorized operation. It should not copy the entire application into this public repository.

Example: capture and verify a railing's run, rise and landing measurements; distinguish overall dimensions from per-step values; explicitly select the intended calculation or supported drawing-generation workflow; preserve the version of the application and return a reviewable output. A calculation is best performed by deterministic code using exact fractions and explicit units, not improvised mental math. Save original inputs separately from derived dimensions. A drawing or cut list needs human review before fabrication.

## 06 / Continue your business work from the field

Once the core dictation and memory workflow is reliable, extend the same voice session to other work that would normally wait until you are back at a desk. A builder, designer or business owner might prepare a website update, marketing copy, a client-facing project explanation, a podcast outline or an internal process change during a suitable pause in the day.

- "Draft a short website paragraph about the project workflow we just discussed. Keep the client details out."
- "Turn my dictated ideas into a marketing outline. Save it as a draft for me to review."
- "Have Codex prepare a preview of the website change on a separate branch; don't publish it."
- "Draft tomorrow's follow-up email from my verified project notes."

These tasks can be carried out with the same hands-free voice interface if the necessary tools and permissions are available. They are not automatic modes or bundled website/marketing integrations. Use separate tasks and review boundaries for longer work; check the result before sending, publishing, or deploying it. Never expose client records or images without permission.

Hands-free is not distraction-free. Pause or disconnect whenever a conversation would interfere with safe equipment use, communication with coworkers, hearing protection, driving, or situational awareness.

## 07 / Experimental crew messaging

Two consenting users with separately authorized assistants may test an addressed shared-job inbox in a private storage channel. A synthetic GitHub polling transfer was verified; automatic voice delivery between active calls remains untested. See [crew messaging](crew-messaging.md) for commands and limits. For deterministic calculations and exact fraction examples, see [calculations](calculations.md).

## 08 / Assemble your own setup

Choose one reliable storage location, one approved sample job, and one optional integration first. Validate an end-to-end cycle: capture → verify → save → disconnect/reconnect → retrieve. Then test document questions and note updates. Add local or cloud tasks only when they improve a specific workflow. If the task or access is not available on the user's plan, workspace or device, use a manual file attachment or ordinary assistant conversation instead.

### Official setup references

These provider guides explain the current capabilities and account-specific requirements; the exact interface may change.

- [Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
- [Connect computers and apps to your dot](https://learn.chatgpt.com/docs/dots/computers-and-apps)
- [Connect and manage app accounts](https://help.openai.com/en/articles/20001494-connecting-and-managing-app-accounts-in-chatgpt)
- [Library and connected file sources, including Dropbox](https://help.openai.com/en/articles/20001052-using-library-to-manage-files-in-chatgpt)
- [Hand off tasks to ChatGPT and Codex](https://developers.openai.com/training/walkthroughs/dots/work-and-codex)
- [Using Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud)
- [Dots privacy and security](https://openai.com/security-and-privacy/dots-privacy/)

See [limitations](limitations.md) for consent, privacy and verification boundaries. No private connection, credential, data or actual construction set is distributed here.
