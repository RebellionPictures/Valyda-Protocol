# VALYDA AI PROTOCOL for ComfyUI

**The record that the EU AI Act and the broadcasters demand — straight from
the executed workflow.**
By [VALYDA](https://rebellion-pictures.de) · © Rebellion Pictures Berlin

![The VALYDA Broadcast node at the end of a ComfyUI workflow](images/valyda_protocol_in_comfyui.jpg)
*The Broadcast node at the end of a real workflow: the executed run becomes
the record under Article 50 EU AI Act — a JSON data file and a ready-to-sign
PDF, here with the Erklärungsbogen KI for ARD Degeto.*

The plugin changes no image. It hangs behind the save node, reads along the
actually executed workflow and writes two things from it: a record file as
JSON and a ready-to-sign PDF. On delivery to ARD Degeto or ARD Das Erste it
additionally produces the Erklärungsbogen KI (AI declaration sheet) as its own
document — automatically, no switch.

📄 **[HOW-TO-USE-IT.md](HOW-TO-USE-IT.md) — the quick guide, three pages, in
English.** The three nodes, how the Project node is run, where the files end
up. If you want to start quickly, read that instead of this page. The same
guide in German: **[SO-WIRD-ES-BENUTZT_DE.md](SO-WIRD-ES-BENUTZT_DE.md)**.

---

## Which node do I need?

| You publish … | Node | Effort |
|---|---|---|
| **Web, social media, YouTube, festival** | **VALYDA AI PROTOCOL · EU AI Act · Creator** | **one choice, one click** |
| **to a broadcaster — ARD, ZDF, RTL, BBC, Netflix …** | **VALYDA AI PROTOCOL · EU AI Act · Broadcast** | four fields per shot |
| several clips as one project | **VALYDA AI PROTOCOL · EU AI Act · Project** | once at the end |

**If you are not delivering to a broadcaster, you only ever need the Creator node.**
Connect it, choose one disclosure type, press run — one page, ready to sign.
Everything else (model, checksums, prompt, source footage) is read from the
workflow and stored in the record file, but it is not printed on that page.

The Broadcast node is the exception, not the rule: it exists because delivery
contracts additionally demand prompt, scene, reason for the AI use and
timecode. It is for delivery to **every** broadcaster — public service,
private, international; Article 50 applies to RTL and the BBC just as it does
to ARD. Only the Erklärungsbogen KI is a form of ARD Degeto and is produced
there alone.

---

## The three nodes

| Node | For | Scope |
|---|---|---|
| **EU AI Act · Creator** | creators worldwide who publish into the EU | one page, English |
| **EU AI Act · Broadcast** | every broadcaster — public service, private, international | one page per clip, with prompt |
| **EU AI Act · Project** | one production, one document | all records together |

### The fields

All field names are English; in the Broadcast and Project nodes the German
term is part of the label (`Production · Produktion`). All three nodes show
their fields in **the same order** — whoever knows one finds their way around
the others. This order is frozen with version 2.0: new fields only ever go to
the end, nothing is ever renamed or re-sorted again (otherwise the values
would shift in all workflows the users have saved).

**Creator**: no required field — so the fields appear in exactly the same
order as in the Broadcast node: `Production` · `Scene` ·
`Reason_for_AI_Use` · `Disclosure_Type` (default *not classified* — the
assessment under Article 50 (4), from which the transparency duty follows) ·
`Timecode_In` · `Timecode_Out` · `Source_Footage` · `Creator` · `Producer` ·
`Co_Producer` · `Published_On` · `Published_On_Name` · `Rights_Holder` ·
`Output_File` · `Label_Wording` · `Store_Prompt` · `Preview_In_Node`.

`Published_On` asks **where** the work is published — whoever delivers to a
broadcaster takes the Broadcast node; the Creator sheet deliberately stores no
plain-text prompt, a broadcaster record would be incomplete with it. The
choices are grouped into three categories (the prefix only sorts the list;
only the part behind it goes into the record):

| Category | Examples |
|---|---|
| **Social ·** | YouTube · Instagram · TikTok · … · andere Plattform |
| **Web ·** | Vimeo · Website / own site · Podcast · andere Seite |
| **Auswertung ·** | Festival · Kino · Ausstellung · Messe · andere Auswertung |
| **other / sonstiges** | whatever fits no category (intranet training, company presentation) |

Every category has its own "other". The second field always answers the same
question — **which one exactly?** — and stands in the document together with
the entry on **one** line:

```
Auswertung · Festival          →  Berlinale 2027          →  "Festival · Berlinale 2027"
Social · andere Plattform      →  Mastodon                →  "Mastodon"
Web · Website / own site       →  rebellion-pictures.de   →  "Website / own site · rebellion-pictures.de"
Social · YouTube               →  Kanal Rebellion Docs    →  "YouTube · Kanal Rebellion Docs" (optional)
```

The name is required for all "other" entries and for festival, cinema,
exhibition, trade fair, website and podcast — there the entry alone says
nothing. For named platforms it is optional. If it is missing, the message
quotes **both** lines. For festivals there is deliberately **no** dropdown:
there are thousands, and a festival is named by name **and** year.

`Store_Prompt` defaults to **hide prompt**: the prompt stays private, only
its checksum is recorded — nobody can read the prompt, but anyone can verify
that you did not change it afterwards. **show prompt** is the choice for
everyone who might later need a broadcast version — the public-service
broadcasters demand the prompt in plain text, and it cannot be reconstructed
afterwards. Whoever fills in the production fields can later produce a fully
fledged broadcast version from the same records via the Project node.

**Broadcast**: required `Production` · `Scene` · `Reason_for_AI_Use` ·
`Disclosure_Type`. Then: `Timecode_In` · `Timecode_Out` · `Source_Footage` ·
`Creator` · `Producer` · `Co_Producer` · `Broadcaster` · `Broadcaster_Name` ·
`Rights_Holder` · `Output_File` · `Store_Prompt` (default here:
**show prompt**) · `Prompt_Assignment` · `Preview_In_Node`.

`Broadcaster` is a selection across the whole range — the ARD stations, the
ZDF family, the joint programmes, the German private broadcasters,
ORF/ServusTV/SRF, the large European broadcasters from the BBC to YLE and the
streamers from Netflix to RTL+ — no more typo in the very field the
declaration sheet hangs on. `Broadcaster_Name` answers the same question as
with the Creator — **which one exactly?**: the editorial department or the
precise client, in the document together with the entry on one line
("ARD Degeto · Redaktion Fiktion"). If nothing is chosen in the dropdown, it
alone names any client — production companies, advertising clients, museums.
Only with **andere / other** is it required; chosen and left empty, the run
stops with a clear message. For clients that are not German-speaking (BBC,
Netflix, RAI …) the document is monolingual English — the small German line
only appears where someone reads it.

The choice values of the other fields are labelled bilingually
("show prompt / Prompt zeigen"); stored and compared is always the English
half.

**Project**: required `Production` and `Producer`. `Production` defaults to
**"— latest project —"** — the node then looks for the
project folder with the newest record at run time itself and writes to the
console which one it took. Render, then bundle works this way without any
reloading. The list behind it (existing folders under `output/valyda`, newest
first) is for deliberately picking an older project; it refreshes when the
node is clicked. On the right of the node header the running plugin version
is shown in small print — if it is missing, the browser is running an old
script: **Ctrl+F5**.
Then: `Co_Producer` · `Rights_Holder` · `Reference_File` (the finished
version this project protocol refers to — usually the delivery version) ·
`Version` · `Multiple_Runs` · `Output` · `External_1…5` · `Records_Folder`
(escape hatch for special cases). This node does **not** ask for a
broadcaster — it must not ask what the records already know: client and
publication channel come from the records and appear as their own lines, each
only if filled. Unanimous, the value stands; on dissent the values are
**named** — "mehrere - ARD Degeto (3), ZDF (1)" — so you see at once whether
it is a co-production or a typo (from four different ones: the three most
frequent and "und N weitere"). Producer, co-producer and rights holder come
from their own fields; if those are empty and the records unanimously name
the same value, it is adopted — on dissent it says "nicht angegeben"
(not stated).
The declaration sheet is produced as soon as **one** record goes to ARD
Degeto or ARD Das Erste — in mixed projects too.

### How the Project node is run

It has no cables. It reads from disk — from `output/valyda/<production>/` —
and the production has to be there already: record a clip first, that is what
creates the folder. So the node does **not** belong in the workflow that
generates the clips.

Three ways to start it:

- **Its own empty tab** — the simplest. A new workflow with nothing but this
  node in it; nothing else can run alongside.
- **Its own run button on the node.** It works because the node has no
  predecessors: ComfyUI runs it and nothing in front of it.
- **In the big workflow**, with the generating nodes muted: select them,
  Ctrl+M, then run.

**The warning:** pressing the big run button while the generating nodes are
active renders the clip a **second** time. A second record is written for it,
and the shot then stands **twice** in the project protocol. `Multiple_Runs`
("newest clip per scene") hides the older one, but only where the scene is
spelled identically — the files stay either way.

**How to clean that up:** in the production folder delete the **later** set —
record, PDF, preview and reference images share one file stem
(`valyda_<date>_<time>_<id>`), and the later set is the higher timestamp;
the declaration sheet, if there is one, belongs to the same stem. Then run the
Project node again.

### Language

The language is fixed, there is no choice field: the Creator sheet is
English. Broadcast and project documents are English first, with the German
version in small print — labels, section bands and sublines alike. The only
exception is the declaration sheet (section 4 of the project document and
the standalone sheet): there German is on top and English in small print
below — its wording is a quotation from the broadcaster's annex, and whoever
signs a translation signs something else.

### The Erklärungsbogen KI (AI declaration sheet)

For **ARD Degeto** and **ARD Das Erste** the Erklärungsbogen KI is produced
in addition — the form from the delivery contract, already filled in. Other
broadcasters have their own forms; there the main protocol serves as the
basis. The sheet is named `…_Erklaerungsbogen-KI….pdf` — identical in content
to Anlage 13 of ARD Degeto Film GmbH (dated 08.08.2025), the wording of the
declaration adopted unchanged, without the Degeto letterhead. The ticks
always come from the producer's statements; what was not decided stays empty
and is named as such. With more items than fit, the table runs onto
following sheets ("Blatt 1 von 2", the header row repeats).

---

## What is captured automatically

None of this is typed in. Everything comes from the executed workflow:

- **Status** — 100 % AI-generated · real footage modified · retouch.
  Derived from the structure: if an image source feeds the generating step,
  it is a modification; if only text feeds it, a full generation.
- **Model** and **checksum** of every loaded weight file, including LoRA,
  VAE, ControlNet and upscaler
- **Prompt** and negative prompt
- **References / keyframes** with checksum and a small preview image
- **Modifiers** — ControlNet, masking, inpainting, face processing …
- **Parameters** — seed, sampler, steps, CFG, denoise, resolution
- **Tool** — text-to-image, image-to-image, video-to-video
- **Preview image of the result** — so that in large projects you see at once
  which clip a record refers to
- **Time** and **creator**

## What you click

Few fields. On the Creator node, in the simplest case one:
`Disclosure_Type`. Everything else is optional. The end timecode
(`Timecode_Out`) applies if you set it; otherwise it is calculated from frame
rate and frame count where possible — one is never invented.

### What was created outside of ComfyUI

Photoshop, Topaz, DaVinci — and any service used in its own web app instead
of through a node: none of it passes through the workflow, so the plugin does
not see it. (Kling, Veo and Runway as **ComfyUI API nodes** are a different
case: they are captured, only without a checksum — see the limits at the end.)
The Project node has five fields `External_1` to `External_5` for what stays
outside. One line per item:

```
Scene | AI system | Reason | Timecode | transparency duty yes/no
Sequenz 2 Hafen | Kling 2.5 Pro | Establisher | 00:04:12:07 | nein
```

These items appear in the document as **MANUAL ENTRY** with the note that
they are not machine-verified. A protocol that concealed this difference
would be worthless.

---

## Important: the classification

The **status** is derived. The **disclosure type** (`Disclosure_Type`) under
Article 50 (4) is **never** derived — it is always your decision. An
automatically set "no duty" would be a legal statement a tool must not make.
The default value is therefore *not classified*. From your decision
everything else follows at exactly one place:

| Disclosure_Type | Transparency duty |
|---|---|
| Realistic content – visible label | yes |
| Artistic work – discreet notice | yes (the notice may be discreet, e.g. in the credits) |
| Clearly fantastical – no disclosure | no |
| not classified | undecided — **nothing is ticked** |

The definition is broad: covered are persons, objects, places and events
that **could** exist in reality. A realistic-looking car falls under it even
if that car never existed. Only what is obviously impossible stays outside —
dragons, freely flying people.

Even when no disclosure is needed, the record is written. It then proves
**why** nothing was disclosed — exactly the evidence the Commission's
guidelines demand from operators without a code of practice.

---

## Installation

Search the ComfyUI Manager for **VALYDA AI PROTOCOL**, or by hand:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/RebellionPictures/Valyda-Protocol valyda-protocol
pip install -r valyda-protocol/requirements.txt
```

### Where the results end up

```
ComfyUI/output/valyda/<production name>/
```

Four files per run — five on delivery to ARD Degeto or ARD Das Erste:

| File | Content |
|---|---|
| `..._VALYDA-AI-PROTOCOL_Creator.pdf` or `_Broadcast.pdf` | the document to hand over |
| `..._Erklaerungsbogen-KI….pdf` | the declaration sheet (ARD Degeto / ARD Das Erste only) |
| `....valyda-akte.json` | the same statements, machine-readable |
| `..._vorschau.jpg` | preview image of the result |
| `..._ref_*.jpg` | the detected references and keyframes |

The path is printed to the ComfyUI console after every run — and shown in
the node itself: the box
**PROTOCOL SAVED** labels every produced document and opens it via
**OPEN PDF**; clicking the preview image opens the protocol as well.

If `Production` is left empty on a per-clip node, everything goes to
`_ohne_projekt`.

### For developers

To work on it, copying or cloning the package root to
`ComfyUI\custom_nodes\valyda-protocol` is enough. Then restart
ComfyUI **and** press Ctrl+F5 in the browser — Python is read only at
startup, and the frontend otherwise keeps the old extension in its cache.

The test scripts live in `pruefung\` and run without ComfyUI (see
`pruefung\README.md`).

**Note for users of version 1.0:** Version 2.0 renamed the input fields
(English field names) — in saved workflows the VALYDA nodes have to be
re-inserted once. The **records** (`.valyda-akte.json`) remain fully
compatible; the Project node reads old and new alike.

---

## Running in the cloud

If you run a rented ComfyUI (RunPod, RunComfy, your own server), you should
know two things.

**What works unchanged:** everything the module does itself. It reads the
workflow, writes record and PDF, bundles — the server works on its own disk
and does not care where you sit.

**What is different:** the files sit on the rented machine, not with you.
The **"Folder"** button opens a window **on the server** — nobody sees it
there. It is therefore only shown when ComfyUI runs on the same machine as
your browser.

**How you get your document:** the **OPEN PDF** button fetches it into your
browser via ComfyUI. It works everywhere, locally as well as rented — so
does clicking the file name or the preview image when the server runs
elsewhere.

**What the button does not bring along:** the data record
(`.valyda-akte.json`), the preview images and the references. Whoever needs
everything — and for a broadcaster delivery you need everything — fetches
the folder `output/valyda/<production>/` via the provider's file manager,
JupyterLab, `scp` or whatever the service offers.

**A limit of the detection:** whether server and browser run on the same
machine is read from the address in the browser (`127.0.0.1`/`localhost`
versus everything else). In the direction that matters this is reliable: a
remote address is never your own machine. The other way round it can
deceive — whoever works through a tunnel (SSH, ngrok) sees `127.0.0.1`
although the server is elsewhere; then "Folder" stays visible and visibly
does nothing. That is exactly why OPEN PDF stands next to it.

### Comfy Cloud — the official service

The above applies to **rented servers** on which you install ComfyUI
yourself. **Comfy Cloud**, the official ComfyUI service, is a different
case: node packages are pre-installed there, listed at
`comfy.org/cloud/supported-nodes`. Being in the registry does not mean
running there automatically — it is a selection, not an automatism.

**As of 31.07.2026: VALYDA AI PROTOCOL is not on that list.** Technically
nothing is missing: the module has a single dependency, loads no models,
needs neither network nor GPU. What is missing is solely the admission to
the list. The page does not describe how a package gets there — that path is
still open.

A third kind: finished web frontends that only use ComfyUI in the
background. No nodes can be added there, so the module does not run.

---

## Limits — named honestly

- It is a **self-declaration**. It proves what the tool recorded — not that
  nothing else happened beside it.
- **A cloud model is named, but carries no checksum.** Services such as
  Kling, Veo or Runway run *inside* ComfyUI as API nodes: their model name is
  read from the executed workflow and goes into the record. What is missing is
  the file — nothing was loaded that a checksum could be taken from. Such
  entries therefore stand in their own group, *Models per workflow — no file,
  no checksum*, and each one says **"per workflow, no file — not verifiable"**.
  The document does not blur that difference.
- **What runs outside ComfyUI is not seen at all** — Photoshop, Topaz,
  DaVinci, or one of those same services used in its own web app instead of
  through a node. Nothing of it reaches the workflow; it has to be entered by
  hand in the Project node (`External_1…5`) and appears as a MANUAL ENTRY.
- The assessment of the transparency duty follows from your classification —
  it is **not legal advice**.
- It **does not detect AI** in third-party material. It records your own
  generation.
- A **muted node** (Ctrl+M, "Muted" in the title bar) is skipped by ComfyUI
  and **writes no protocol** — without a message, because skipped code
  cannot speak up. Before delivery, check that no VALYDA node is muted.

---

## Reporting a problem

Bugs and questions go into the issue tracker of this repository:
[github.com/RebellionPictures/Valyda-Protocol/issues](https://github.com/RebellionPictures/Valyda-Protocol/issues).
Helpful in every report: the ComfyUI version, the operating system, the
console output of the run that went wrong — and best of all a workflow that
reproduces it.

---

*Part of the VALYDA system: producer protocol (ComfyUI) → master seal
(VALYDA app) → broadcast delivery.*

---

## License

[MIT](LICENSE) — free to use, modify and redistribute, commercially too.
VALYDA and the VALYDA emblem are trademarks of Rebellion Pictures Berlin;
the licence covers the source code only, not the use of name or emblem —
see [TRADEMARK.md](TRADEMARK.md).
