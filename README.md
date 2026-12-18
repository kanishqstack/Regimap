# RegiMap

**A market-access screening model for generic drug portfolios and an honest account of how it
performed when tested.**

> **We are asking for criticism, not applause.** This model has been backtested once and it
> failed. It is published in that state deliberately. If you are an analyst, a student, or anyone
> who has to assess a business with or without being a pharmaceutical regulatory specialist, the questions
> at the bottom of this page are the ones we want answered.

---

## The problem, in plain terms

A generic drug company sells the same medicine in a number of countries. It could probably sell it
in more. **Which other countries, and how much work would each one take?**

That question matters most when somebody is buying the company. A private equity buyer wants to
know whether the growth story 'we'll expand into new markets' is real or decorative. Expanding
into a new country can mean anything from filing paperwork you already have, to running a fresh
clinical study costing six figures and eighteen months. The difference between those two is the
difference between a good deal and a bad one.

The usual way to answer it is to pay a consultant, or buy a commercial database and still pay an
analyst to interpret it. RegiMap asks whether you can get a useful first answer from **public
regulatory data alone**.

## What the model does

For each **product × country** pair, it estimates how much work entry would take, on a ladder:

| | Meaning |
|---|---|
| **A** | No extra product work, existing evidence is accepted as it stands |
| **B** | Bridging: you have a study, it needs re-presenting for this regulator |
| **C** | Packaging and artwork changes |
| **D** | A factory inspection is likely |
| **E** | New clinical or quality data needed — a fresh bioequivalence study |
| **F** | Not plausible |

It works this out from things like: where the product is already approved, what climate zone the
country sits in (which decides whether existing stability data carries over), whether the
regulator accepts a study run against a foreign reference product, and whether it is likely to
inspect the factory.

Seven countries are modelled: **India** (home market), **Malaysia, Singapore, Indonesia, Vietnam,
Saudi Arabia and Australia**.

## Honest status

**The model fails its own backtest.** Run against a real company's real expansion using only
information available at a 2021 cut-off, it got **4 of 7 predictions broadly right — 57%**,
against a 70% pass mark set in advance.

Three findings from that test matter more than the score:

1. **The model predicts *work*; the only public evidence is *approval dates*.** The gap between
   the two is the company's own filing queue, which no regulator publishes. One product was
   predicted hardest and arrived fastest i.e. 11 months. This may mean the test was the wrong test,
   rather than the model being wrong, and we have not resolved which.

2. **Nine of its eleven country fields change nothing.** Of eleven researched and sourced fields
   per country, only one moves the effort answer at all, and a second moves a separate
   inspection flag. The rest are inert. We found this by flipping each input and counting how many
   of 102 results changed.

3. **The verdict rests on one contested classification.** Reclassify a single ingredient, a call
   that the European Medicines Agency's own guidance declines to settle, and the score moves from
   57% to 71%, failing to passing. At a second reclassification it reaches 86%. A pass mark that
   swings on that is not yet a pass mark.

The first backtest attempt failed outright, before scoring: the company chosen turned out to have
registered most of the test products *before* the cut-off date, leaving nothing to score. That
protocol is published too, with its change log, in `backtest`. It is the most instructive document
here.

## What's in this repository

| Path | What it is | Start here if… |
|---|---|---|
| `docs/Management_Discussion_Guide.docx` | Plain-language guide to the whole model, written for non-specialists | **you are new to this** |
| `model/RegiMap_Requirement_Matrix.xlsx` | The model itself — 11 sheets, country rules, worked examples | you want to see the mechanics |
| `backtest/Backtest_Result.docx` | One page: every prediction, what happened, why it missed | you want the evidence |
| `backtest/Failed_First_Attempt_Protocol.md` | The design that failed, and its change log | you care about method |
| `registers/what-each-register-publishes.md` | What six national drug registers publish, and their traps | you work with regulatory data |
| `docs/Comprehensive_Annex.docx` | Full working, sources and reasoning | you want to check our work |
| `docs/Source_Map.docx` | Primary-source links per market, dated | you want to verify a claim |
| `docs/Cluster_Matrix.docx` | How countries were grouped, with assumptions stated | you want the country logic |

The register reference in `registers/` is useful on its own, whatever you make of the model. It
documents, for example, that Vietnam publishes the specific manufacturing plant address for each
product — a link the US FDA withholds as confidential — and that Indonesia's visible date field is
the certificate *reissue* date rather than the original approval, which will silently corrupt any
analysis built on it.

## What we are asking you

Please open an issue, or comment on an existing one. Blunt is fine, and more useful than polite.

1. **Could you follow what the model does** from the Management Discussion Guide alone, without a
   pharmaceutical background? Where did you get lost?
2. **Does the A–F effort ladder match how you would think about the problem?** If you were sizing
   up this business, is "how much work to enter country X" the question you'd want answered, or
   would you want something else?
3. **Does the backtest read as evidence, or as excuse making?** We think a documented failure is
   worth more than an untested model. Tell us if that reads as self-serving.
4. **Would any of this be usable in a case competition or a first- ass commercial assessment?**
   If not, what would have to change?
5. **What is obviously missing?** One known gap: the model has no dimension for patents or market
   exclusivity, which plausibly explains some of what it got wrong.

## Limitations we already know about

- Backtested on **one company, two markets, seven scored pairs** — below the ten-pair minimum we
  set, so the result is indicative, not conclusive.
- Saudi Arabia could not be scored: its dated approvals list only reaches back to October 2025.
- Australia was in the design but incomplete — the regulator rate-limited access mid-run.
- The decisive input, which reference product a company's existing bioequivalence study used, is
  **not published by any regulator**. It could be established for 4 of 12 candidate molecules, and
  only because that company happened to hold European authorisations with public dates.
- The real company named in the backtest is identified only from public register data. Nothing
  here is a judgement about that company; it was selected because its data was datable.

## Attribution and licence

Developed at **[Easihman Pharma]** under the direction of **Eaishvarya Prakash**, by
**[Kanishq Pandey]**. Published with permission.

Licensed **CC BY 4.0** — use it, adapt it, please credit it.

Nothing here is regulatory, legal, investment or commercial advice. Regulations change; every
source is dated, and dated sources go stale.
