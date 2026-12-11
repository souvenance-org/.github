# Souvenance

A Box holds what you know about a subject as a knowledge graph of ordinary files. Every item (a person, place, event,
note, picture, link, record) is a file, with a small JSON file beside it for its details. The relations between items
are in text files of their own. Packed, a Box is a `.mem` file: a zip that is also an
[RO-Crate](https://www.researchobject.org/ro-crate/), with a page inside that opens in any browser.

The repositories here read, check, make and catalogue Boxes without the app.

**Try it:** [open the Apollo Box in your browser](https://sunshine-it.eu/souvenance/viewer/?box=https://raw.githubusercontent.com/souvenance-org/box-examples/develop/Apollo.mem).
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
