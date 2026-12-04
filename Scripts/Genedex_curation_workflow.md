# Genedex curation workflow: Curator → Ingestor

Two system prompts turn a facet into new Genedex lists. You work between them.

| Stage | Who | Input | Output |
|---|---|---|---|
| 1 Curation| **Genedex_Curator** (LLM) | one facet | Candidate Summary Table |
| 2 Revision| **Human curator** | the table | paper PDF + supplementary file(s) |
| 3 Ingestion| **Genedex_Ingestor** (LLM) | paper + supplementary file(s) | `.txt` gene files + new CSV rows + report |
| 4 Add | **Human curator** | the Ingestor's output | lists in Genedex |

Prompts: `Curation/Genedex_Curator_system_prompt.docx` and `Ingestion/Genedex_Ingestor_system_prompt.docx`.

---

## 0. Set-up 

1. Create **two Projects** in in your preferred LLM, one for each prompt.
2. Copy each prompt's full text, from the first heading to "END OF SYSTEM PROMPT", into that project's **instructions**.
3. Turn on **web search** in both.
4. Attach these files to **both** projects:
   - the facet vocabulary: `Input/Metadata/Facets_list_with_definitions_and_mappings.docx`.
   - the master collection: `Input/Metadata/Gene_list_collection.csv`. Both prompts use it to check for duplicates, and the Ingestor uses it to pick the next GL ID. 

---

## 1. Find candidates (Curator)

Use one facet per chat. For example:

```
Facet: Cognitive resilience
Scope (optional): Cellular facet = Astrocytes; Tissue = Prefrontal Cortex; Direction = Up; Species = human only
```

- The facet name must match a Functional facet exactly. If it doesn't, the Curator suggests the closest ones and asks you to confirm.
- The Curator searches PubMed, Rummagene, Gemma and Dimensions. It scores each list 0–8 and keeps those scoring 4 or more.
- **You get:** a Candidate Summary Table (CAND-001, CAND-002, …) with DOI, facets, direction, star rating and access status . Each row says **where the list is in the paper**, gives a download link, and has notes on which column and filter to use.


## 2. Choose and download (human curator)

For each candidate you want:
1. Open the DOI. Check that the paper exists and that the named supplementary table says what the Curator claims.
2. Download the **paper PDF** and the **supplementary file**.
3. Note the CAND-ID and the Curator's notes on column and filter.

## 3. Build the records (Ingestor)

Attach the paper and the supplementary files and say which lists you want:

```  
Paper: attached PDF
Supplementary file: attached xlsx
Lists to ingest: Supplementary Table 4, sheet "Ast_DEG"
```

- If you send only one of the two files, the Ingestor asks for the other.
- If the file holds several lists, it lists them all and asks which to take.
- **You get:**
  - one `.txt` per list, with a `GENE_SYMBOL` header and one symbol per line
  - the new CSV rows, with the next GL IDs after the highest in the CSV 
  - a report with a summary table, gene counts and thresholds, flagged symbols, proposed new facets, possible duplicates and next steps
- A record gets Status = 1 only when it is complete. Unknown facets appear as `[PROPOSED: name]`. Mouse symbols are flagged, not converted.

## 4. Check and add to Genedex (human curator)

1. **Check the report.** Make sure the Notes give the threshold and the comparison. Resolve flagged symbols and possible duplicates.
4. **Save the `.txt` files** 
5. **Add the rows.** Back up `Gene_list_collection.csv` first. Paste the new rows at the end.

---

## Watch out for

- **Invented details.** Both prompts forbid made-up references, gene symbols and table numbers, but can't prevent them. 
- **Unreachable sources.** The Curator often can't reach Rummagene or Gemma. It then uses PubMed or GEO, and the table should say so.
- **An out-of-date copy.** The projects hold copies of the collection and vocabulary. Re-upload them after adding lists or facets, or the duplicate checks and GL IDs will be out of date.

