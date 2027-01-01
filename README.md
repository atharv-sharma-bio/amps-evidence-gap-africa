
# AMPS evidence gap in Africa

CREST Gold Award project by Atharv Sharma, Grade 10, UWC East Africa (Moshi Campus). Planned start: 1 February 2027.

## Research question

What does published research say about amplified musculoskeletal pain syndrome (AMPS) in children, and how much of it comes from, or applies to, sub-Saharan Africa?

## What this project does

AMPS is a long-term pain condition in children with no injury or inflammation to explain the pain, and it appears in research under many names (such as juvenile fibromyalgia and chronic widespread pain). This project uses Python to:

1. Search PubMed with a repeatable set of queries.
2. Clean the results and remove duplicates.
3. Tag each paper by region, study type and treatment studied.
4. Check the tags against 100 abstracts labelled by hand.
5. Build a gap map comparing AMPS research worldwide with research in sub-Saharan Africa.
6. Write a plain-language evidence summary.
7. Publish an interactive evidence map (Plotly): each dot is a study, coloured by treatment, with filters for year, country and study type.

## Repository layout

- data/: search queries and processed tables (see data/README.md)
- docs/session-log.md: what I did each session
- docs/problem-log.md: problems I hit and how I solved them
- notebooks/: Colab or Jupyter notebooks (added as I write them)
- requirements.txt: Python packages

## Ethics

Only published papers are used. No patient data are collected and no children are interviewed or surveyed. The summary describes published evidence and is not medical advice. For pain that worries you, speak to a doctor.

## Status

Planning stage. Coding starts in February 2027.

## Tools

Python, Biopython (Bio.Entrez for PubMed), pandas and matplotlib.
