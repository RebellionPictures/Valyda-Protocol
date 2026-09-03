# locales - translations of the node interface

This folder follows ComfyUI's own layout for custom-node translations
(`app/custom_node_manager.py`, `build_translations`): one folder per
language code, inside it `main.json` and `nodeDefs.json`. ComfyUI merges
them into the frontend's messages at start-up and serves them under `/i18n`.

    locales/
      en/  main.json   nodeDefs.json
      de/  main.json   nodeDefs.json

`nodeDefs.json` carries, per node class, the display name, the description,
per input its label and tooltip (and, for dropdowns, a display label per
value), and per output its label - outputs are addressed by index
(`"0"`, `"1"`), not by name.

## What is translated - and what is deliberately NOT

Only the **displayed** texts are translated. The **stored values** of the
dropdowns (for example `both / beide`, `show prompt / Prompt zeigen`,
`andere / other`) stay exactly as they are: ComfyUI
writes the chosen value into the saved workflow and checks it against the
list when the workflow runs ("Value not in list"), and the publication
channel (`Published_On`) is written into the record and the PDF. Renaming a
value would break every saved workflow and detach existing records from the
code. The `options` tables in `nodeDefs.json` map each stored value to its
display label; **measured on frontend 1.49.6, the frontend does not read
`options` yet** - the values are shown as stored. The tables are in place for
the day it does.

One exception, decided on 03.09.2026: the first entry of the Project node's
production list is now `— latest project —` (formerly `— neuestes Projekt —`).
That value never reaches a record or a PDF, is compared in two places of
nodes.py only, and `web/valyda.js` resets an unknown saved value to the first
entry when a workflow loads - so old workflows keep working.

The generated documents (PDFs, the ARD Degeto declaration form, the
`.valyda-akte.json` records) are **not** part of this folder and remain
German by design.

## German is NOT a ComfyUI interface language today

**ComfyUI does not offer German as an interface language.** Measured on the
installed frontend package 1.49.6: the bundled locales are `ar`, `en`, `es`,
`fa`, `fr`, `he`, `ja`, `ko`, `pt-BR`, `ru`, `tr`, `zh`, `zh-TW` (thirteen;
the frontend's main branch additionally names `it`). There is no `de`.
Because the frontend only merges a custom node's translations for languages
it knows, **`locales/de` is never loaded at present.** It is kept ready for
the day German is added upstream. Nobody may assume that the German texts
appear anywhere in ComfyUI today; the interface is English.

`pruefung/sprache.py` guards this folder: valid JSON, every key points to an
existing node, input, value or output, `en` matches the source word for
word, and the stored dropdown values are byte-identical to release 2.3.2.

---

## Deutsch

**ComfyUI kennt Deutsch heute NICHT als Oberflächensprache.** Gemessen am
installierten Frontend-Paket 1.49.6 sind dreizehn Sprachen gebündelt (ar,
en, es, fa, fr, he, ja, ko, pt-BR, ru, tr, zh, zh-TW; der Hauptzweig nennt
zusätzlich it) - Deutsch ist nicht dabei. Das Frontend übernimmt die
Übersetzungen eines Plugins nur für Sprachen, die es selbst kennt.
**`locales/de` wird deshalb zur Zeit nicht geladen.** Der Ordner liegt bereit
für den Fall, dass Deutsch dazukommt. Niemand darf annehmen, dass die
deutschen Texte irgendwo erscheinen - die Oberfläche ist englisch.

Übersetzt wird nur die Anzeige. Die gespeicherten Auswahlwerte der
Klappmenüs bleiben Zeichen für Zeichen, wie sie sind (siehe oben, und
`pruefung/sprache.py`). Die erzeugten Dokumente bleiben deutsch.
