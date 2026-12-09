# meccog-h1-4936649
Method

MecCog Step 1 submission.

Team: 4936649
Hypothesis: H1: Lower endosome pH
Submission date: 2026-12-09
1. Who did the work

A person and an agent (both). The agent searched the web, read the open-access full texts, drafted the finding rows and built the spreadsheet from the official template. The person (team leader) supplied the task, and is responsible for checking every row against the papers (see section 5).

2. Model and version

claude-sonnet-5-5 (Anthropic), run in the Claude chat interface with web search and file tools.

3. How papers were found

Started from the starting reference for H1 (Prasad & Rao, PNAS 2018, PMID 29946028). Then ran web searches combining APOE4, endosomal pH, astrocytes, NHE6 and lysosomal pH. Only two searches were run, so the paper list is short and not exhaustive. Other candidate papers surfaced (for example work on lysosomal alkalinization in APOE4 neurons) but were not extracted for lack of time.

4. How full text was obtained

Both papers were read in full from their open-access PubMed Central versions (PMC6048470 and PMC12357307). Supplementary files were not opened, so any value that exists only in the SI Appendix (for example the fibroblast data, P1.F2) is not recorded and carries not_found_in_source. 0 of 2 papers were unreachable.

5. What a human checked

A human opened the first paper (Prasad & Rao 2018, PMC6048470) and compared the values in five findings (P1.F1, P1.F3, P1.F4, P1.F5, P1.F6: effect sizes where given, P values and sample sizes) with the Fig 3 and Fig 4 legends, and checked that the P1.F1 quote appears in the Fig 3 legend. Two findings were not independently checked: P1.F2 (supplement data, not opened) and P2.F1 (second paper).

6. Anything else
Effect sizes given by the paper in pH units (P1.F1, P1.F5, P1.F6) do not fit the allowed formats, so they are N/A and the pH-unit value is in the finding description.
Finding quotes are given for one finding per paper and N/A for the rest.
P1.F5, P1.F6 and P2.F1 measure other compartments (lysosome, cytoplasm) and are included only as context, with low relevance.
Known weakness: mouse knock-in astrocytes and mouse neurons dominate; only P1.F2 and P1.F4 involve human material.
Code and prompts

No code beyond a short script that fills the official template. No separate prompts are archived.
