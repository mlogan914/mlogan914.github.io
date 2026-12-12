---
title: "We Had the Blueprint the Whole Time: Why Clinical Data Hasn't Automated (Yet)"
permalink: /why-clinical-data-hasnt-automated-yet/
last_modified_at: 2026-12-12
excerpt: "If the study build already tells us what a field means, why are we still asking programmers to piece it back together? I tried using CDISC ODM to generate part of an SDTM program."
categories:
  - Modernization in Pharma & Clinical Data
# tags:
#   - metadata-as-infrastructure

layout: single
# classes: wide

header:
  teaser: /assets/images/article_image_5.png
---

*Originally published July 20, 2025. Updated December 12, 2026 with an example from my working prototype.*

<img src="/assets/images/article_image_5.png" alt="article image 5" class="center-image" />

<p align="center">Image created by the author</p>

I keep coming back to a fairly simple question. How many times do we need to document the same field before we can use it?

Take a subject identifier. Someone defines the field when they build the study. It shows up in the raw data as `SUBJECT`. A programmer puts it in a mapping spreadsheet next to `DM.SUBJID`. Then someone writes the code to make that assignment.

Writing that line of code is probably the easiest part of the whole exercise. What frustrates me is how often we have to piece the relationship back together, study after study, when someone may have already established it during the study build.

That's what got me interested in the CDISC Operational Data Model (ODM).

## Why I started with ODM

An electronic data capture (EDC) system can export a study definition in ODM. That file can tell us which items appear on a form, how they're identified, what type of data they collect and which codelists they use. A spreadsheet of raw data alone doesn't give us all of that context.

I wanted to see how much of the work we do when writing Study Data Tabulation Model (SDTM) specifications could start with that file. So I built a small example.

Here's an actual item from the [VEXIN-03 example study](https://github.com/mlogan914/sdtm-blueprint-as-a-service/blob/main/odm-2-0/studies/VEXIN-03/inputs/odm/VEXIN-03/odm.xml).

```xml
<ItemDef OID="IT.DM.SUBJID" Name="SUBJECT" DataType="text" Length="200" />
```

There are two decisions tucked into that one line. In my example, `Name` matches the column in the raw data. I also chose an object identifier (OID) that tells me the intended SDTM domain and variable.

My program reads `DM` and `SUBJID` from the identifier, checks that combination against the SDTM Implementation Guide (SDTMIG) reference metadata and proposes a mapping. Here's the expression it generates for the dbt model.

```sql
dm_input.subject AS SUBJID
```

The interesting part to me is **who got to choose that identifier**. In this example, I did. ODM doesn't require anyone to name an item that way.

If the same item came out of an EDC system as `IT.48721`, it could still identify the field perfectly well. My program would have no way to get `DM.SUBJID` from that identifier alone.

## Where clinical and programming expertise still matters

When I first wrote this article, I used a pain severity question as an example. If the codelist tells me that `MOD` means Moderate, I can use that information to decode the response. What I can't tell from the codelist alone is whether the questionnaire calls for a numeric score.

If it does, the clinical team can confirm which scoring instructions apply. A programmer can then write the derivation and test it against examples with known scores. My question is, if the next study uses the same questionnaire, scoring rules and input structure, why write that code all over again?

Here's how I've approached reuse in [SDTM Blueprint-as-a-Service (BaaS)](https://github.com/mlogan914/sdtm-blueprint-as-a-service). A programmer can configure a standard derivation for a rule that carries across studies or supply custom SQL for a particular study. Either way, the team can review the generated SQL and check the results.

In my Demographics (DM) example, several checkboxes contribute to one variable, `RACE`. The ODM aliases identify which fields contribute. I wrote the [study-specific SQL](https://github.com/mlogan914/sdtm-blueprint-as-a-service/blob/main/odm-2-0/studies/VEXIN-03/overrides/custom/dm/derive_race.sql) that returns `MULTIPLE` when more than one of those boxes is checked. You can [compare the results for two subjects](https://github.com/mlogan914/sdtm-blueprint-as-a-service/blob/main/docs/sample-output.md).

On the next study, I'd want to spend my time checking whether the form collects the same information and whether the rule still applies. If both hold, I should be able to reuse the work.

## Who controls what comes out of the EDC?

This is the part I can't answer by building my own example. I controlled both ends of it.

If I were working with a sponsor's global library, could the study builder assign an identifier like `IT.DM.SUBJID`? If they could, would it come through unchanged in the ODM export? What would happen after an amendment or when the form was reused in another study?

I'd also like to know what happens when a platform generates its own identifiers. Could a sponsor supply an alias that survives the export? Is there a stable field identifier I could use to look up an approved mapping elsewhere?

Those answers would change where I'd put the mapping logic. They'd also tell me how much work a study team would have to do to maintain it.

If you build studies or work with ODM exports, **I'd love to see one field make the trip.** Pick a field in a synthetic study, show me what you can set in the study builder, then show me the corresponding `ItemDef` in the export. A short excerpt from a synthetic study export, along with the platform and export method, would help.

You can [reach me on LinkedIn](https://www.linkedin.com/in/mlogan914/). I'm especially curious to hear from people who've tried to carry the same field definition from one study to the next.

---

> **Disclaimer:** This article reflects my personal views only and is for informational purposes. It does not represent professional advice or the positions of any past or current employer. No confidential or proprietary information is shared, and I disclaim all liability for how you use its content. Third-party links or tool mentions are not endorsements.
