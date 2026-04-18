# Semantic-Analyzer
NLP pipeline for detecting and indexing AI-related disclosures in Fortune 500 annual reports. Outputs a composite AI Buzz Index with multi-dimensional scoring (volume, depth, breadth, tone, specificity, salience).
# AISA — AI Semantic Analyser

> Detect, classify, and index AI-related disclosures in corporate annual reports.

AISA is a research-grade NLP pipeline built to analyze how Fortune 500 companies
disclose AI adoption in their annual reports. It extracts AI references, classifies
them across a pluggable taxonomy, filters false positives via semantic scoring, and
produces a composite **AI Buzz Index** for each company-year pair.

---

## What it does

- **Extracts** AI-related text fragments from PDF annual reports
- **Classifies** each fragment across two dimensions: *Application* (what AI is used for) and *Technology* (what AI tech is used)
- **Filters false positives** using keyword tiers + regex patterns + sentence-transformer semantic scoring
- **Deduplicates** references across pages and sections
- **Scores** each company-year with a composite AI Buzz Index (7 sub-dimensions)
- **Tracks** longitudinal adoption via Adoption Memory (Portfolio A/B + event timeline)
- **Exports** results to Excel, SQLite, and interactive HTML dashboards
- **Supports** multilingual documents (English + Chinese)

---

## Architecture
