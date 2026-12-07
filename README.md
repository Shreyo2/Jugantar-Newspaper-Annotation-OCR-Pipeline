# Jugantar-Newspaper-Annotation-OCR-Analysis

This repository contains the guidelines and workflow for annotating layout elements and verifying Optical Character Recognition (OCR) outputs for the *Jugantar* newspaper using **Label Studio**. All annotated images, along with their respective bounding boxes and OCR results, will be submitted in separate intern-wise folders for **quality checks** necessary for data preparation.

## Prerequisites & Tools

Before starting the annotation process, ensure you have the following set up:
* **Label Studio:** Running via your assigned server. LABEL_STUDIO_URL=<http://localhost:8080>
* **Python Terminal:** Running the backend OCR processing script connected to Label Studio.
* **Avro Keyboard:** Installed and active on your system for typing and correcting Bengali text.


## ⚠️ Critical Annotation Rules

1. **Select Proper Class Labels**: Always ensure you select the accurate, corresponding class label for every bounding box you draw.
2. **Strictly Exclude All Advertisements:** Do **not** draw bounding boxes around any advertisements whatsoever.
3. **Watch Out for Camouflaged Ads:** Be extra cautious of text-only advertisements. Some ads are intentionally formatted to blend in as regular news articles due to their all-text layout, font structure, and positioning on the newspaper page. Always read the content carefully to ensure you do not annotate disguised ads.
4. **Use Avro Bengali Keyboard for Edits:** All manual corrections to the generated Bengali OCR text must be typed using the **Avro Bengali keyboard** to maintain consistent character encoding.


## Step-by-Step Annotation Workflow

Follow these steps for each newspaper page:

1. **Draw Bounding Boxes:** Draw bounding boxes around all valid newspaper content on the page (carefully excluding all ads, including text-only ads disguised as news) and click **Submit**.
2. **Wait for OCR Processing:** Switch to your Python terminal and wait for the `"patched annotation .."` message to appear.
3. **Inspect OCR Results:** Return to Label Studio and allow some time before you click on each bounding box to inspect its generated OCR text.
4. **Correct & Update:** Using the **Avro Bengali keyboard**, correct any OCR errors you find, click **Update** to save your changes.
5. Move on to the next page and repeat the process.

---

## 💡 Quick Tips for Annotators
* **Box Everything First Before Submitting**: Do not hit **Submit** after drawing each individual bounding box. Complete all bounding boxes on the entire page first, and only click **Submit** once at the end to avoid maxing out the free daily API call limits (Sarvam / Gemini).
* **Double-Check Before Submitting:** Ensure no disguised advertisements were accidentally boxed before hitting **Submit**, as this triggers the backend OCR script.
* **Save Your Edits:** Always remember to click **Update** (not just close the box) after fixing Bengali text errors, otherwise your OCR corrections will not be saved.

---
# Preserving Bengali Historical Print: Newspaper Layout Analysis and OCR

A data quality control (QC) and exploratory data analysis (EDA) workflow for layout detection and optical character recognition (OCR) on historical Bengali newspaper scans, anchored by the **1946 *Jugantar*** archive (presented by Shreyosee Sen)[cite: 5, 6].

---

## Project Summary

This project establishes a standardized labeling pipeline, file convention, and statistical QC audit for historical newspaper page layout detection—prioritizing text regions (`BodyText`, `Headline`, `Subtitle`) to support archive preservation and Bengali OCR[cite: 5, 6].

### Workflow
1. **Scan:** Acquire newspaper page scans from the *Jugantar* archive[cite: 5].
2. **Annotate:** Label bounding boxes across **100 page scans per intern**[cite: 5, 6].
3. **Review:** Inspect bounding box orientation and Bengali OCR text in Label Studio using Gemini[cite: 5].
4. **Re-Collect:** Export annotation JSONs and extract per-intern label counts into the tracker[cite: 5, 6].
5. **Analyse:** Run reconciliation checks, consistency metrics, and distribution analyses[cite: 5, 6].

### Standardization & File Conventions
* **Five Label Classes:** `BodyText`, `Headline`, `Subtitle`, `Image`, and `Caption`[cite: 5, 6].
* **Advertisement Exclusion:** Commercial advertisements are omitted to reduce layout noise[cite: 5].
* **Metadata Cleanup:** Server IDs, user logs, and upload paths are stripped from annotation exports[cite: 5].
* **Standalone Exports:** High-resolution JPEG page images are embedded as inline Base64 URIs so each intern's JSON export works as a self-contained, one-click Label Studio asset across team setups[cite: 5].[cite: 5, 6]

---

## Dataset Overview

* **Total Page Scans:** 600 scans (100 pages each across 6 QC-passed interns: Abhinav Dey, Shreyosee Sen, Advay Mishra, Gaurav Vyas, Rajdip Dhar, and Sritama Kolay; 0 excluded)[cite: 5, 6].
* **Total Bounding Boxes:** 35,798 across all 6 interns[cite: 5, 6].
* **Primary Text Boxes (OCR Core):** 35,109 boxes (**98.08%**, ~98%) spanning `BodyText`, `Headline`, and `Subtitle`[cite: 5, 6].
* **Auxiliary Boxes (Set Aside for Phase 1):** 689 boxes (**1.92%**, ~1.9%) across `Image` (356 boxes) and `Caption` (333 boxes)[cite: 5, 6].
* **Reconciliation Status:** All 6 interns' label counts reconcile with both `Total bboxes` and `News Bounding Boxes`[cite: 6].[cite: 5, 6]

---

## Key Findings

### 1. Class Composition & Consistency (Within Text Classes)
Evaluating each intern's share among primary text boxes (`BodyText`, `Headline`, `Subtitle`) via Coefficient of Variation (**CV**, where lower CV indicates higher consistency across interns):

| Class | Total Raw Count | Raw Mean (SD) | Raw CV | Share Mean % | Share Range % | Share CV | Consistency Assessment |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **BodyText** | 22,209 | 3,701.50 (753.80) | 0.20 | 63.07% (63.1%) | 58.49% – 69.93% | 0.07 | **High stability** — unified understanding of body paragraphs[cite: 5, 6] |
| **Headline** | 5,566 | 927.67 (253.72) | 0.27 | 15.75% (15.8%) | 10.30% – 18.08% | 0.18 | **Moderate stability** — slightly lower share for Advay (~10.3% / 10%)[cite: 5, 6] |
| **Subtitle** | 7,334 | 1,222.33 (314.69) | 0.26 | 21.18% (21.2%) | 13.87% – 28.59% | 0.26 | **Least consistent** — ~2x spread across interns; needs clearer boundary rules[cite: 5, 6] |

### 2. Why `Image` and `Caption` Are Set Aside
* Together, `Image` and `Caption` account for only **1.92%** of all annotated boxes (356 `Image` and 333 `Caption` boxes), with higher raw count dispersion (`CV = 0.47` and `0.41`, respectively)[cite: 5, 6].
* Because they are rare, labeled less consistently across interns, and outside the immediate OCR text focus, they are set aside as low-priority labels for this phase[cite: 5, 6].

### 3. Per-Intern Annotation Density
Across the 6 interns (100 pages each), text box density averages **58.5 boxes/page** (median: **58.3 boxes/page**)[cite: 5, 6]:

| Intern | Total Bboxes | News Bounding Boxes | Text Boxes / Page |
| :--- | :---: | :---: | :---: |
| **Abhinav Dey** | 5,789 | 5,644 | 56.4 |
| **Shreyosee Sen** | 4,427 | 4,341 | 43.4 |
| **Advay Mishra** | 5,426 | 5,233 | 52.3 |
| **Gaurav Vyas** | 6,575 | 6,484 | 64.8 |
| **Rajdip Dhar** | 7,463 | 7,388 | 73.9 |
| **Sritama Kolay** | 6,118 | 6,019 | 60.2 |

Differences in page density (from 43.4 to 73.9 boxes/page) may reflect differences in box granularity (such as paragraph- vs. line-level boxing), missed or extra boxes, or natural variation in page complexity and text density[cite: 5, 6].

---

## Readiness & Next Steps

* **Core Dataset Ready:** The 600 QC-validated pages (35,798 total boxes; 35,109 primary text boxes) provide a clean, text-heavy foundation for initial layout modeling and Bengali OCR workflows[cite: 5, 6].
* **Refine Label Guidelines:** Tighten definitions separating `Subtitle` from `Headline` to reduce the 26% share CV[cite: 5, 6].
* **Standardize Granularity:** Align conventions on line-level vs. paragraph-level bounding boxes[cite: 5].
* **Expand Scope in Later Phases:** Incorporate advertisements, charts, tables, and visual/caption elements as coverage and rules mature[cite: 5].

---
## 1946 *Jugantar* Newspaper Ad Story

An ad story from the 1946 *Jugantar* newspaper highlighting the formats, craft, and layouts of Bengali advertisements set in the ink-heavy columns—serving as a historical time capsule of the era.

### Slide 1
![Slide 1](Slides/Slide1.PNG)

### Slide 2
![Slide 2](Slides/Slide2.PNG)

### Slide 3
![Slide 3](Slides/Slide3.PNG)
