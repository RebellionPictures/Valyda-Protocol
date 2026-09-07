# VALYDA AI PROTOCOL — How to use it

**Article 50 Regulation (EU) 2024/1689 · short guide for users**

This plugin writes a record of the AI you used. It follows Article 50 of the EU AI Act. You can hand that record to a client or a broadcaster.

It changes nothing in your pictures. It reads along the workflow you actually ran, and writes down what it finds.

---

## What you get

After every run, in the folder of your production:

```
ComfyUI/output/valyda/<production>/
```

- a PDF you can print and sign
- a data file with the same information, machine-readable
- the preview image and the reference images
- for ARD Degeto and ARD Das Erste also the Erklärungsbogen KI, the declaration sheet from the delivery contract

---

## Three nodes. Pick one.

### Creator — one clip, for your own publishing

Put it at the end of your workflow, behind the save node.
Fill in the fields, choose one disclosure type, press Run.
You get one page, ready to sign.

### Broadcast — one clip, for delivery to a broadcaster

Same place, same way.
It asks for more: scene, reason for the AI use, timecode. Delivery contracts demand those.

### Project — one production, many clips

This one works differently. Please read the next section.

---

## The Project node

It has no cables. It does not take your clip from the workflow. It reads the records from disk — from the folder of the production you choose.

### Before you can use it

The folder of your production must exist. It is created when you record your first clip with the Creator or Broadcast node. So record at least one clip first.

### Where to put it

Not in the workflow that generates your clips. Give it a place of its own.

### Three ways to run it

1. **Its own tab** — the simplest. Open a new, empty workflow. Put only the Project node in it, choose your production, press Run. Nothing is generated. Save this workflow once and reuse it for every production.
2. **Its own run button.** Every node has a small run button. Press the one on the Project node. Because it has no cables, nothing else runs.
3. **With the rest muted.** Select the generating nodes, press Ctrl+M, then press Run. Only the Project node works.

### If a clip appears twice

Open the folder of your production. Record, PDF, preview and reference images of one run share the same file stem — `valyda_<date>_<time>_<id>`. You will find two such stems for that clip; delete the **later** one, with everything that carries it. Then run the Project node again.

> **Do not press the big Run button while your generating nodes are active.**
> Your clip would be generated a second time — it costs again, and the same clip then appears twice in the record.

---

## The production name is the bracket

Production is the first field of every node — and the most important one. What you write there creates the folder, on the very first run:

```
ComfyUI/output/valyda/<production>/
```

Everything you record under the same production name goes into that folder. The Project node looks for exactly that name — that is how it finds the clips that belong together.

So write it the same way every time. "Harbour Lights" and "harbour lights" are two different productions, in two different folders.

Spaces and special characters become underscores in the folder name. If you leave the field empty, everything goes to `_ohne_projekt`.

---

## Good to know

- Typing in the fields does nothing on its own. The record is written when the workflow runs.
- Every run writes a **new** file. Nothing is ever overwritten. If you keep an older PDF open, it still shows the old state.
- Writing takes less than a second. There is nothing to wait for.
- After the run the node shows the time and the name of the file it just wrote.
- Keep the PDF and the data file together. The data file holds the same information in machine-readable form.

---

## Limits — named honestly

- This is your own declaration. It is not a proof of authenticity, and it is not legal advice.
- The record shows what the workflow did. It cannot see what happened outside ComfyUI.
- Cloud services such as Kling or Veo are named in the record, but without a checksum — no model file was loaded. The record says so.
- It does not detect AI in other people's material. It records your own work.
- A muted VALYDA node writes no record at all, and cannot say so. Check before you deliver.

---

*VALYDA AI PROTOCOL · © 2026 Rebellion Pictures · Self-declaration by the producer, not a proof of authenticity*

*Diese Anleitung auf Deutsch: [SO-WIRD-ES-BENUTZT_DE.md](SO-WIRD-ES-BENUTZT_DE.md)*
