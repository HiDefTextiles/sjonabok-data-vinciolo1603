# Les Secondes Oeuvres, et Subtiles Inventions De Lingerie du Seigneur Federic de Vinciolo Venitien (1603)

The [draft TXT gallery](https://hideftextiles.github.io/sjonabok-data-vinciolo1603/) contains 130 draft grids from 36 pages. The first-pass report covers all 77 scan pages. Candidate grid fit and motif boundaries still need review.

Federico de Vinciolo’s Secondes Oeuvres is a distinct work from the 1588 Les Singuliers. This pass covers visibly counted designs. Archive leaf numbers refer to the digital scan and may combine more than one original page.

[Scan and copy IDs](books/scans.csv) identify each physical copy and its scan. [Chart source links](books/chart_sources.csv) attach readings to the source page. Future scans of this edition can be added to the same tables using a different scan ID.

We read the [Internet Archive scan](https://archive.org/details/Vinciolo1603SecondesMET) through its page download endpoint, requesting scale 2 for selected chart readings. The [coverage ledger](metadata/coverage.json) records actual resolutions, exclusions and reader results. The [Sjónabók woodcut reader](https://github.com/HiDefTextiles/Sjonabok/tree/b01139c3b76e56953350c69b91016346e196ed89/books/woodcut.py) produced counted-grid candidates. The chart ledger identifies the layout per grid.

[Edition candidates](books/edition_candidates.csv) lists the 1603 Met folios cited in *Vinciolo—36 Years*. Folio and cell-level matching remain to be reviewed. The [1588 dataset](https://github.com/HiDefTextiles/sjonabok-data-vinciolo1588) covers a separate work.

Public-domain designs. Met Open Access source scans (CC0), linked here. [Holding institution record](https://www.metmuseum.org/art/collection/search/358421).



The gallery shows 89 visually checked pairs from the 2016
reconstruction. Their scan grids were fitted with inverted contrast and
independent horizontal and vertical cell pitches. The
[comparison ledger](books/comparisons.csv) records the source links,
index folios where available, and draft grid agreement. Pairs with
uncertain cell alignment appear without a difference overlay.

The [coverage checklist](books/vinciolo36-coverage.csv) tracks all 269 numbered
CEPR chart IDs across the four digitised editions. Lettered variants are grouped
under their numbered chart. The comparison ledger records the observed scan leaf
and the index citation separately, since the same motif may appear on several leaves.

The small square motifs on leaves n52 and n58–n65 were read with
independent fits for each panel. Coverage records the pixel crop, deskew
angle, cell pitch, and cell window for each reading. The comparisons
record the PDF grid and panel used for the CEPR transcription. The
cross-edition checklist also records separately published frame matches
as component matches and identifies their original scan leaves.

The [CEPR index transcription](books/vinciolo36-index.csv) covers all 269
numbered charts and preserves the printed folio citations for 15 copies.
For entries split across PDF pages, the reading-page link leads to the page
with the actual citations. The [scan locations](books/vinciolo36-index-locations.csv)
link those citations to individual scan leaves when a folio crosswalk is
available. The [coverage checklist](books/vinciolo36-coverage.csv) records
index-linked locations separately from visually reviewed draft grid pairs.

The main match for R37 is the left border on I ii j (scan n37), with
604 of 616 aligned cells agreeing. The left border on K ii j (scan n41)
is a possible variant. It shares the same repeat and agrees in 553 of 616
cells across the full window. The coverage checklist links to the main match,
and the comparison ledger records both. CEPR gives no historical folio for R37.

Additional scan matches include the mirrored RC16 and RC17 panels on
leaf n56 and a 36-cell excerpt of the R56 repeat on leaf n58.

### Reconstruction submotifs

CEPR labels S09a, S10a, S21a, and S22a identify submotifs of S09, S10, S21,
and S22. Each parent counts once in the coverage checklist. The
[1587](https://github.com/HiDefTextiles/sjonabok-data-vinciolo1587/blob/main/books/component_references.csv)
and [1588](https://github.com/HiDefTextiles/sjonabok-data-vinciolo1588/blob/main/books/component_references.csv)
component ledgers already record the separate centres and frames for S21
and S22.

The proposed colour-layer TXT encoding uses `0` for background, `1` for
the frame, `2` for the submotif, and `3` for a cell shared by both layers.
Colours would identify components in the comparison. A layered grid would
be a derived view alongside the binary transcription of the original.

[Vinciolo’s Lace](https://guillochon.github.io/vinciolo-lace/) independently
traces 19 panels from the Met’s 1603 *Secondes Oeuvres* (accession 39.30).
The [panel-to-scan crosswalk](books/vinciolo-lace-scan-crosswalk.csv) links
each panel to its Internet Archive leaf. The website’s page numbers in
this set are two lower than the Archive leaf numbers. For example, its
page 37 recto corresponds to Archive leaf n39.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
