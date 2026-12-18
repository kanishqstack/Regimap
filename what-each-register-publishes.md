# What six drug registers actually publish

A practical reference for anyone trying to work out, from public sources, **which medicines a
given manufacturer has registered in a given country, and when**.

Every statement below was checked directly against the register itself between 29 November and
2 December 2026. Where something could not be confirmed, it says so. Registers change — re-check
before relying on any of this.

---

## Summary

| Register | Searchable by manufacturer? | Publishes a date? | Is that date the *original* grant? |
|---|---|---|---|
| **Vietnam** – DAV | Yes | Yes | **Yes, explicitly** |
| **Malaysia** – NPRA QUEST3+ | Yes (and by holder, separately) | Yes, encoded in the number | Yes |
| **Singapore** – HSA | Yes (in the CSV) | Yes | Not stated |
| **Australia** – TGA ARTG | **No** | Yes | Probably, not documented |
| **Saudi Arabia** – SFDA | Yes (filter only) | Yes, but in a *different* list | n/a |
| **Indonesia** – BPOM | **No** | Yes, but it is the **reissue** date | **No** |

---

## Vietnam — Drug Administration of Vietnam (DAV)

`dichvucong.dav.gov.vn/congbothuoc/index`

The richest of the six, by some distance. The advanced search (*Tra cứu nâng cao*) filters by
**Tên công ty sản xuất** (manufacturer), **Tên công ty đăng ký** (registrant), **Năm cấp** (date
of issue), active ingredient, dosage form and decision number.

Each record carries:

- registration number and expiry
- **date of issue** and the numbered approval decision (e.g. `798/QĐ-QLD`)
- active ingredient, strength, dosage form, packaging
- **shelf life in months**
- registrant: name, country, address
- manufacturer: name, country, **and the specific plant address**

Two things make this unusual:

**It publishes the plant-to-product link.** Records show, for example, `Indrad - 382 721,
Tal.- Kadi, District: Mehsana` for one product and `Plot No. Z/104 to 106, Dahej Sez Part-II` for
another from the same company. The US FDA withholds which facility makes which ANDA product as
confidential commercial information. Vietnam publishes it as standard.

**It states that its dates are original grants.** The page says the data is
`cấp số đăng ký lưu hành gốc` — original marketing-authorisation decisions, *excluding*
corrections, changes and supplements. None of the other five says this outright, and as Indonesia
below shows, it matters.

Results are paginated, 20 per page maximum through the UI.

---

## Malaysia — NPRA QUEST3+

`quest3plus.bpfk.gov.my/pmo2/index.php`

Search by **Product Name, Registration Number, Holder Name, Manufacturer Name, Importer** or
**Active Ingredient**. Minimum five characters. Results export to Excel, CSV or PDF, and the table
has a "show all entries" option.

**Holder and manufacturer are different searches, and you need both.** A product made elsewhere
but held by a local entity will not appear in a manufacturer search, and vice versa. Searching only
one of the two will silently give you an incomplete portfolio.

**The registration number encodes the date.** `MAL` + `YY` + `MM` + serial + suffix, so
`MAL23086007AZ` was registered in August 2023. This gives you a month-precision original
registration date without any separate date field.

Attachments are only available for products registered through QUEST3+ from 2017 onwards; older
records return "result not found" for documents, though the registration itself still shows.

---

## Singapore — HSA Register of Registered Therapeutic Products

Published as a downloadable CSV. 5,511 rows when checked. Columns: `LicenceNo`, `Productname`,
`Licenseholder`, `Approvaldate`, `Forensicclassification`, `ATCCode`, `Dosageform`,
`RouteofAdministration`, `Manufacturer`, `Countryofmanufacturer`, `Activeingredients`, `Strength`.

`Approvaldate` is **D/M/Y** — verify this yourself before parsing, since D/M/Y and M/D/Y are
indistinguishable for the first twelve days of any month. (Check the maximum value of the first
field: if it exceeds 12, the first field is the day.)

Manufacturer is given at **company and country level**, not plant address.

Being a flat file, this is the easiest of the six to analyse in bulk — no scraping, no pagination.

---

## Australia — TGA, Australian Register of Therapeutic Goods (ARTG)

`tga.gov.au/resources/artg`

Each record shows `ARTG ID`, `ARTG Name`, `ARTG Date`, `Sponsor`, `Ingredients`, licence category
and status.

**There is no manufacturer field, and the search does not reach manufacturers.** TGA's own text
says you can search "by name, ID or sponsor". The sponsor is the Australian entity that holds the
registration — often a local distributor rather than the maker. A company selling into Australia
under a distributor's brand is therefore **invisible** to this search, and an absence of results
does not demonstrate absence from the market. This is the single biggest trap in the six.

**The search is fuzzy.** A query for `MSN` returns 1,580 results dominated by `Mun Australia Pty
Ltd`. Short company names are close to unusable.

**`ARTG Date` is not formally defined.** TGA's search guidance describes results as sorted by "the
date on which the goods were started on the ARTG", which implies original entry, and entries from
2008 and 2010 do retain those dates while still current. But no TGA document states outright
whether a variation updates it. Treat as original entry; verify before scoring anything on it.

The site rate-limits sustained automated access, and will refuse the homepage once triggered.

---

## Saudi Arabia — SFDA

The data you need is split across **two lists that do not join**.

**Drugs List** (`sfda.gov.sa/en/drugs-list`) — filterable by Scientific Name, **Agent**,
**Manufacturer Name** and Reg No, via a URL parameter (`?ManufacturerName=...`). The detail page
per product is rich:

- Register number, trade and scientific name, strength, dosage form, route
- **Shelf life** and **storage conditions** (e.g. "store below 25°c")
- **Manufacturers** — name and country, several where applicable
- Marketing company and country, and **Agents**
- ATC codes, authorisation and marketing status, price

But it carries **no registration or approval date**.

**Drug Approvals** (`sfda.gov.sa/en/new-sfda-drug-approvals`) — filterable by Scientific Name,
Trade Name and Approval Date, and it does show **Approval Date**, request type and drug type.

But it carries **no manufacturer or company field**, and — checked by paging to the end — the
earliest record is **1 October 2025**. Roughly fourteen months of history. Anything older cannot
be dated from this source.

So Saudi products can be found by manufacturer, or dated, but not both at once except by matching
trade names across the two lists, and only for the recent window.

---

## Indonesia — BPOM

`cekbpom.pom.go.id`

Searchable by product name, brand, NIE number or **Pendaftar** (registrant). Around 20,960 drugs
registered when checked.

**No manufacturer field.** The record shows the Indonesian registrant only. Since Indonesia
requires a domestic registrant, foreign manufacturers are not directly findable — you must already
know the local partner's name. Hetero's products, for instance, appear under *Amarox Pharma
Global*.

**`Tanggal Terbit` is the current certificate issue date, not the original approval.** The same NIE
appears repeatedly with different dates — one product showed `2026-07-01` and `2026-03-31` against
the same number. Scoring anything on this field will produce systematically wrong answers.

**The original year is in the NIE itself.** `GKL` + two digits for the registration year + serial.
`GKL1705056910B1` is a 2017 registration, whatever its `Terbit` date now says. Observed consistent
across the records checked, though BPOM does not document it on the search page — confirm against
BPOM's own numbering guidance before relying on it.

---

## General notes

**Molecule, not brand.** The same company often sells one molecule under different brands in
different countries, and sometimes under two brands in the same country through different
partners. Count molecules, not registrations, or your numbers will be inflated.

**Strength counts inflate too.** Four strengths of one product are four registrations and one
regulatory decision.

**A registration appearing after a given date does not mean the molecule is new to that market.**
Check whether the company already held it there — re-registrations and added strengths look
identical to new entries in a register listing.

**Filing dates are published nowhere.** All six publish approval or grant dates only. The interval
between submission and approval — which is where most of the interesting variation lives — is not
public in any of them.

---

*Compiled as part of the RegiMap project. Corrections welcome — please open an issue.*
