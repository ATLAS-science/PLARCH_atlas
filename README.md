# PLARCH Authors Atlas

**Open the atlas: https://atlas-science.github.io/PLARCH_atlas/**

A map of the people of **PLARCH, the Workshop on Programming Languages for Architecture**: a workshop where people who design programming languages meet people who design processors.

- Every circle is a person who took part in PLARCH.
- The programme has talks only, no written papers, so a line joins people who organized the workshop or gave a talk together.

Click a circle to see what the person did at PLARCH.
Type a name or a word of a title in the search box.

## Where it was held

PLARCH has its own organizers. It met with PLDI and ISCA (the International Symposium on Computer Architecture) in 2023.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2023 |

## Where the data come from

- The programme comes from the pages of the workshop (https://pldi23.sigplan.org/home/plarch-2023). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the organizers of 2023, and later meetings.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
