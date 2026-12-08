# La Línea

A family history site that follows one family's line back through northern Mexico (Nuevo León, Coahuila, Tamaulipas) to colonial New Spain, Spain, Portugal and the Canary Islands.

**Live site:** https://amandafluharty.github.io/la-linea/

## What's on the site

- **Family tree.** Browse about 26,000 people, starting from one person and moving up through parents and down through children.
- **Direct line.** See only the direct ancestors, or ask how any two people are connected, including through marriage.
- **Find anyone.** Search the tree by name.
- **Map of places.** Birth, marriage and death places plotted on a map.
- **Casta (as recorded).** The colonial casta label a priest or official wrote for a person before 1822: español, mestizo, indio, mulato, coyote and others. Each label says where it came from:
  - read from a parish record, with the source cited
  - probable, from a close relative's record
  - inferred from both parents' labels

  A casta label records what someone else wrote down at the time. It is not a statement about a person's ancestry or DNA.
- **Heritage & demographics.** Groups that cut across the tree, each with its own icon: conquistadors and settlers, nobility, crypto-Jewish and Morisco heritage, Canary Islanders, people born in Spain or Portugal, and Indigenous (Mexican and Guanche) and African ancestry. Some groups also have a "DNA-consistent" label, which means the group fits the DNA results; it does not prove descent from that group.
- **Cousin marriages.** Couples in the line who were related to each other, and how. A small symbol marks people whose parents were cousins.
- **Researched links.** Everyone in the line who has a link to an article, summary or record, filterable by picture type.

## Privacy

Living people are shown only as "Living", with no dates, places, pictures or links. Private research notes and pages that need the local server are not published (see `.gitignore`).

## How it works

The site is static. `la_linea.html` loads the CSV files in this folder and builds everything in the browser. There is no server or database behind the public site. `index.html` only redirects to `la_linea.html`.

| File | Contents |
|---|---|
| `people.csv` | People: names, sex, estimated birth year, FamilySearch ID |
| `families.csv`, `children.csv` | Couples and their children |
| `events.csv` | Births, christenings, marriages, deaths and burials |
| `places.csv`, `places_geo.csv` | Place names and map coordinates |
| `categories.csv` | Casta and heritage labels, each with a note on its evidence |
| `cousin_marriages.csv` | Related couples |
| `summaries.csv`, `articles.csv`, `research_links.csv` | Summaries, articles and research links for notable people |
| `stories.csv`, `story_sources.csv` | Family stories and their sources |
| `pictures.csv`, `images/` | Pictures linked to people |

## Updating

These files are exported from a private SQLite database that is kept off GitHub. To publish changes, run the export and then commit and push this folder (`Publish La Linea.bat` does all three). Don't edit the CSVs here by hand; the next export overwrites them.

## Sources

Most records come from FamilySearch collections, chiefly the Mexican Catholic parish registers (1544–1982) and civil registrations. Casta labels and their sources are noted person by person on the site. The earliest generations come from published genealogies and online family trees, which are less reliable than parish records.
