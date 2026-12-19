# Souvenance

**A knowledge graph you can argue with.**

Every researcher knows the moment: a sentence in the draft says something you are fairly sure is true, but the source is gone — a paper from March, a talk, a remark over coffee. Most tools store conclusions and discard the reasoning. Notes keep the sentence; the evidence evaporates.

Souvenance takes the opposite habit. A **Box** holds what you know about one subject as a semantic knowledge graph of ordinary files: things (people, places, events, samples, papers, pictures, links, records) and the relations between them, in words you choose. Model first, facts second. Because the relations are explicit, a Box answers questions a folder of documents cannot — which claims rest on this paper, what connects this author to that dataset, which samples came from sites that also yielded this mineral. Search finds mentions; a graph finds structure.

What makes it an instrument rather than an opinion is **provenance**. Facts cite their sources, and material written by a language model stays marked "Checked: no" until a human has verified it. When a source is retracted or a measurement superseded, you ask the graph which claims cite it — those, and only those, need revisiting. An agent given a Box answers by looking in the Box, following relations back to sources, instead of half-remembering.

A Box is finite and curated — one subject, human scale, every relation inspectable — and it is yours: each item is a file, with a small JSON file beside it, the relations in text files of their own. Packed, a Box is a `.mem` file: a zip that is also an [RO-Crate](https://www.researchobject.org/ro-crate/), with a page inside that opens in any browser. No account, no server. Boxes export to the formats research already speaks — OWL, SKOS, SHACL, LinkML, CSV/CSVW, SQLite, PostgreSQL, Cypher, BibTeX, CSL-JSON, RO-Crate and more — and the repositories here read, check, make and catalogue Boxes without the app. The format is the product; the app is one way to work with it.

**Try it:** [open the Apollo Box in your browser](https://sunshine-it.eu/souvenance/viewer/?box=https://raw.githubusercontent.com/souvenance-org/box-examples/main/Apollo.mem).
The Box is read in the page and is not uploaded.

| Repository | What |
|---|---|
| [box_cli](https://github.com/souvenance-org/box_cli) | Command-line tool: validate, diff, pack and unpack a Box, find the path between two items, export an RO-Crate, run an MCP server over your Boxes. Python 3.9+, standard library only: `pip install box-cli` |
| [box-viewer](https://github.com/souvenance-org/box-viewer) | A Box in the browser as Records, Connect (graph and list) and Data. Plain JavaScript: no framework, no dependencies, no build step |
| [box-examples](https://github.com/souvenance-org/box-examples) | Nine Boxes to open: birds, painters, the periodic table, Apollo, Kubernetes and more |
| [box-maker](https://github.com/souvenance-org/box-maker) | A Claude skill that makes a Box about any topic, with every fact cited |
| [box-reader](https://github.com/souvenance-org/box-reader) | An Agent Skill that reads a Box and answers from it, saying how far each fact can be trusted |
| [librarians-desk](https://github.com/souvenance-org/librarians-desk) | Drop a Box on the page for a report and a catalogue record: DataCite, InvenioRDM (Zenodo), IEEE LOM or Dublin Core |
| [box-fixtures](https://github.com/souvenance-org/box-fixtures) | The format (`Format.md`) and the fixtures another reader of it is tested against |

## The app

[Souvenance](https://sunshine-it.eu/souvenance/) is the app, for iPhone, iPad and Mac. It keeps Boxes private and on
your device: no account, and every item is a plain file.

More for developers: <https://sunshine-it.eu/souvenance/developers/>
