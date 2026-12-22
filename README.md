# Drugs of Abuse

<p align="center">
  <img src="cover.jpg" alt="Drugs of Abuse — A Public-Health Guide to Commonly Misused Substances" width="420">
</p>

**A public-health guide to commonly misused substances** — written in clear, plain English for educators, families, community readers, first responders, and primary health providers.

**Author:** Chaman Singh Verma

The current compiled edition ([`drugs_abuse.pdf`](drugs_abuse.pdf)) is **163 pages** and covers **49 substance topics** organized around the National Institute on Drug Abuse (NIDA) *Drugs A to Z* scope, plus framing chapters and two practical appendices.

> **Educational Disclaimer:** This book is an educational overview, not a diagnostic tool, prescribing manual, forensic protocol, or substitute for professional medical care. In a medical emergency, call local emergency services immediately (**112** or **108** in India).

---

## Key Features

- **Plain, everyday English:** Written to avoid unnecessary medical jargon so teachers, older students, parents, and community readers can understand risks, warning signs, and recovery options.
- **Consistent 13-section chapter format:** Every substance chapter follows the same predictable structure for quick reading and classroom or clinic reference.
- **Non-stigmatizing public-health tone:** Treats substance use disorder as a treatable health condition and emphasizes safety, prevention, and evidence-based support.
- **Practical appendices:**
  - **Appendix A — Field Identification, Testing Limits, and First-Responder Reference:** Presumptive vs. confirmatory testing, common false negatives/positives by drug class, scene-safety basics, and emergency response steps.
  - **Appendix B — Quick Reference for Primary Health Providers:** Validated screening tools (`AUDIT`/`AUDIT-C`, `WHO ASSIST`, `DAST-10`, `CRAFFT`), urgent referral red flags, high-value medication/interaction reminders, targeted lab testing cues, and links to clinical guidelines.
- **India emergency and support helplines:** Includes official Government of India emergency, de-addiction, mental-health, childline, and narcotics-reporting numbers.
- **Clean LaTeX build:** Compiles with `pdflatex` with zero errors and zero warnings.

---

## Book Structure

- **Frontmatter:** Title page, *About This Book*, *Urgent Safety* (with India emergency & support helplines), and Table of Contents.
- **Chapter 1:** *Understanding Substance Misuse*
- **Chapters 2–50:** 49 substance chapters covering alcohol, stimulants, sedatives and sleep medicines, opioids (including prescription, clinical, and synthetic opioids such as fentanyl and nitazenes), hallucinogens/psychedelics, dissociatives, cannabis and synthetic cannabinoids, inhalants, anabolic steroids, over-the-counter medicines (DXM, loperamide), and tobacco/nicotine.
- **Chapter 51:** *Getting Help and Supporting Recovery*
- **Appendix A:** *Field Identification, Testing Limits, and First-Responder Reference* ([`appendix_identification.tex`](appendix_identification.tex))
- **Appendix B:** *Quick Reference for Primary Health Providers* ([`appendix_providers.tex`](appendix_providers.tex))
- **Backmatter:** *Sources and Further Reading*

### Standard Chapter Template

Each of the 49 substance chapters in [`chapters/`](chapters/) uses the following 13 sections in order:

1. **Overview**
2. **Common Names**
3. **Distinctive Features**
4. **Medical Use**
5. **How It Is Made** *(high-level, educational, non-actionable)*
6. **How It Is Taken**
7. **Short-Term Effects**
8. **Long-Term Effects**
9. **Overdose, Interactions, and Withdrawal**
10. **Impact on Children and During Pregnancy**
11. **How It Is Identified (Police and Medical Labs)**
12. **Treatment and Recovery**
13. **References**

---

## India Emergency and Support Helplines

| Number | Service | Purpose |
| :--- | :--- | :--- |
| **112** | National Emergency Number | Police, Ambulance, and Fire (24/7) |
| **108** | Ambulance / Emergency Medical Services | Medical emergencies (many states, including Punjab) |
| **14446** | National Drug De-addiction Helpline | Ministry of Social Justice and Empowerment (toll-free) |
| **14416** | Tele-MANAS Mental Health Helpline | Ministry of Health and Family Welfare (24/7, toll-free) |
| **1098** | Childline | Support for children and teens under 18 in distress (24/7, toll-free) |
| **1933** | MANAS National Narcotics Helpline | Narcotics Control Bureau (reporting drug trafficking) |

---

## Repository Layout

```text
.
├── drugs_abuse.tex              # Main LaTeX book file
├── drugs_abuse.pdf              # Compiled PDF (163 pages, includes front cover)
├── cover.jpg                    # Front cover image (US Letter format)
├── appendix_identification.tex  # Appendix A: Field identification & testing limits
├── appendix_providers.tex       # Appendix B: Primary health provider quick reference
├── chapters/                    # 49 substance chapter .tex files (plus draft notes)
├── .gitignore                   # Ignores LaTeX auxiliary files and .DS_Store
└── README.md
```

---

## Building the PDF

Requires a standard TeX distribution (such as TeX Live or MiKTeX) with `pdflatex` and the packages `geometry`, `fontenc`, `lmodern`, `microtype`, `hyperref`, `enumitem`, `booktabs`, `array`, `graphicx`, `eso-pic`, and `xcolor`.

Run `pdflatex` twice so the table of contents and cross-references update properly:

```bash
pdflatex -interaction=nonstopmode -halt-on-error drugs_abuse.tex
pdflatex -interaction=nonstopmode -halt-on-error drugs_abuse.tex
```

The generated output is written to `drugs_abuse.pdf`. Auxiliary files (`*.aux`, `*.log`, `*.out`, `*.toc`) are ignored by Git.

---

## Primary Sources

- [NIDA — Drugs A to Z](https://nida.nih.gov/research-topics/drugs-a-to-z) and [Treatment Resources](https://nida.nih.gov/research-topics/treatment)
- [UNODC — World Drug Report 2025: Key Findings](https://www.unodc.org/documents/data-and-analysis/WDR_2025/WDR25_B1_Key_findings.pdf)
- [SAMHSA / NIDA — Medications for Opioid Use Disorder (TIP 63)](https://nida.nih.gov/sites/default/files/tip-63.pdf)
- [WHO — mhGAP Programme](https://www.who.int/teams/mental-health-and-substance-use/treatment-care/mental-health-gap-action-programme)
- [CDC — Stop Overdose](https://www.cdc.gov/stop-overdose/index.html)
- [MedlinePlus — Drug Information](https://medlineplus.gov/druginformation.html)
- [Ministry of Health and Family Welfare (MoHFW), Government of India](https://www.mohfw.gov.in/)
