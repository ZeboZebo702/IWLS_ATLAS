# IWLS Authors Atlas

**Open the atlas: https://zebozebo702.github.io/IWLS_ATLAS/**

A map of the people of the **International Workshop on Logic & Synthesis (IWLS)**.

- Every circle is a person who wrote a paper, gave a talk or chaired a session at IWLS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's IWLS papers, talks and co-authors.
Type a name or a word of a title in the search box.

## What is inside

| | |
|---|---|
| Workshops with a programme | 35 of 36 (IWLS 1987 to 2026) |
| Papers | 918 |
| Posters (poster sessions; counted apart from papers) | 439 |
| Keynotes, invited talks, other talks, panels | 134 |
| Authors of papers | 1572 |
| Speakers and session chairs without a paper | 87 |
| Co-author links | 3449 |

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

From **public programme pages** and one public proceedings archive:
- IWLS 2000-2026: the page of each workshop on [iwls.org](https://www.iwls.org/iwls2027/)
  (IWLS 2020: https://iwls20.cade.utah.edu/program/);
- IWLS 1987-1999, and the full author lists of IWLS 2020: the archive of IWLS programmes
  kept by Tsutomu Sasao on [logic-synthesis.com](https://www.logic-synthesis.com/).
- Papers that are in the proceedings but not on the programme page (IWLS 1987, 1989,
  1998, 2005, 2007, 2009): the IWLS proceedings archive [iwls.infoname.org](https://iwls.infoname.org/).
  Most of them are listed under the session "Papers in the proceedings only"; the 1989
  poster papers stay in their poster session.

Each programme was copied by hand into a small text file in
[`data/programs/`](data/programs/); the first lines of every file say which page
it was copied from, when, and which typos of the page were corrected.
Dates and places of the workshops are in [`data/workshops.yaml`](data/workshops.yaml).

## What is missing

- **IWLS 1987, 1989, 1991**: the programmes give no session titles and no chairs.
- **IWLS 1995**: the programme gives no dates.
- **IWLS 1999**: many papers name only one person, probably the presenter, so co-authors may be missing.
- **Counting**: the proceedings archive iwls.infoname.org counts 1424 contributions. It also counts
  keynotes and invited talks (here they are talks, not papers) and does not keep posters
  apart from papers (here they are counted apart); it lists some 1987 papers twice;
  in turn, some papers on the programmes (for example 15 of IWLS 1993) are not in that archive.
- **IWLS 2027** (Shanghai, May 17-19, 2027): the programme is not out yet.
- Affiliations are not recorded.

If you have an old programme or the proceedings, please open an issue.

## How a person is found

IWLS papers are not listed in dblp, so a person is found **by the name as printed**.

1. The same name (ignoring accents, dots and capital letters) is the same person.
2. Short and long spellings of one name are joined: "R. Brayton", "Robert Brayton" and
   "Robert K. Brayton" are one circle. This happens only when there is exactly one way to do it:
   "Y. Li" would stay alone if the atlas had both a "Yinghua Li" and a "Yingjie Li".
3. Cases that a computer cannot decide were checked by hand (co-authors, topic, university)
   and written in [`data/people.yaml`](data/people.yaml) with the evidence:
   `same` joins spellings, `different` keeps them apart.
4. Names that may still need a look are written by the build to `data/name-review.md`, a working list kept out of this repository.

Every person has a label **"How sure"**:
- **sure**: one spelling, or short and long spellings that share co-authors, or checked by hand;
- **check**: a short spelling joined to the only matching full name, but with no shared
  co-author; or a speaker / session chair with no paper;
- **unsure**: initials that fit several people.

Found a mistake (two people joined, or one person split in two)? Open an issue or
a pull request that adds a line to `data/people.yaml`.

## One of several conference atlases

This atlas is built with the same tools and the same data format as the
[IWSBP Authors Atlas](https://github.com/ZeboZebo702/IWSBP_Atlas). Every build also writes
[`docs/exchange.json`](docs/exchange.json) in the shared format described in
[`CONFERENCE-ATLAS.md`](CONFERENCE-ATLAS.md), so that a combined atlas can follow one person
across conferences.

## Files

| File | What it is |
|---|---|
| `data/atlas.yaml` | settings of this atlas: name, links, texts of the page |
| `data/programs/iwls<year>.txt` | the programme of one workshop ([format](data/programs/README.md)) |
| `data/workshops.yaml` | number, year, dates, place and web page of every IWLS |
| `data/people.yaml` | decisions checked by hand: same person / different people |
| `data/authors.csv` | one line per person: name, other spellings, papers, co-authors, group |
| `data/papers.csv` | one line per paper, talk or session |
| `data/layout.json` | positions of the circles (kept between builds) |
| `docs/index.html`, `docs/atlas.js` | the web page (served by GitHub Pages) |
| `docs/exchange.json` | all data in the shared format of the conference atlases |
| `tools/` | the scripts below |

## Building it again

```
pip install -r requirements.txt
python3 tools/check_atlas.py           # are the data files correct?
python3 tools/build_atlas.py           # build docs/atlas.js, docs/exchange.json, data/*.csv, data/stats.json
python3 tools/build_atlas.py --layout  # the same, with new positions for everyone
```

The page uses [vis-network](https://visjs.github.io/vis-network/) for the drawing.
The same method is used for an atlas of the authors of the IEEE Symposium on Computer Arithmetic (ARITH).

## Visit counter

The page counts visits with [GoatCounter](https://www.goatcounter.com/). It sets no cookies and
stores no personal data: only the page, the site a visitor came from, the country, the browser
and the screen size.
