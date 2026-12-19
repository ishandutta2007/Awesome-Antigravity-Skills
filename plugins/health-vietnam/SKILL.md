---
name: health-vietnam
description: Evidence-based clinical calculators, lab result interpretation (SI mmol/L and mg/dL), WHO Asia-Pacific nutrition planning, and 8-language Southeast Asia medical Q&A workflows backed by Health Vietnam's zero-auth Remote MCP server.
license: CC-BY-4.0
compatibility: Google Antigravity >= 1.0.0
---

# Health Vietnam Clinical & Multilingual Wellness Skill

Provides deterministic clinical calculations, cited medical education, and bilingual health navigation across 8 live Southeast Asian and international editions (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) via Health Vietnam's read-only Streamable HTTP Remote MCP (`https://healthvietnam.com/mcp`, 5 MCP tools; CC BY 4.0 educational resource).

## Use this skill when
- A user asks evidence-based medical, condition, symptom, medication, or preventive care questions requiring cited Health Vietnam guides.
- A user shares routine lab values (`HbA1c`, lipid panel, creatinine/`eGFR` CKD-EPI 2021, liver `FIB-4`, `HOMA-IR`) and needs SI (`mmol/L`, `µmol/L`) vs conventional (`mg/dL`) unit verification and deterministic formulas.
- A user asks for `WHO Asia-Pacific` BMI (`>= 23.0` overweight / `>= 25.0` obesity), `BMR`/`TDEE`, waist-to-height ratio, protein/macro targets, pregnancy due dates, `VNHA`/`ESC` blood pressure staging, 90-minute sleep cycles, or `MET` exercise heart-rate zones.
- A user needs cross-language clinical topic discovery across Health Vietnam's 28 specialties and 961 A-Z hubs.

## Do not use
- As a substitute for licensed clinician evaluation, diagnosis, prescription, or emergency care.
- For identifiable patient records or protected health information (PHI); always strip personal identifiers before sending anonymous calculator inputs over Remote MCP.
- When emergency red-flag symptoms are present without immediately prioritizing local emergency services (`115`, `911`, `1669`).

## Instructions

### 1. Screen for acute red flags & detect language
- Identify the user's language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`; default `en`).
- If acute emergency warning signs are mentioned (chest pain, sudden FAST neurological deficits, severe dyspnea, anaphylaxis, uncontrolled bleeding, suicidal crisis, or BP `>= 180/120` mmHg with symptoms), lead immediately with urgent emergency care guidance before any educational material.

### 2. Connect to `https://healthvietnam.com/mcp` (5 read-only MCP tools)
Configure the zero-auth Streamable HTTP Remote MCP endpoint at `https://healthvietnam.com/mcp`:
- `calculate_health_metric`: Executes stateless clinical formulas (`bmi`, `hba1c`, `egfr`, `lipid`, `fib4`, `homa-ir`, `waist-body-fat`, `protein`, `macro`, `due-date`, `blood-pressure`, `sleep`, `exercise-calories`, and more across 37 callable calculator endpoints).
- `get_clinical_methodology`: Inspects formula versions, required input bounds, and clinical guideline references before calling a calculator.
- `search_medical_guides`: Searches curated evidence-based guides by clinical keywords and `lang`.
- `get_medical_knowledge_graph`: Expands related conditions, medications/supplements, diet plans, and calculators around a returned `slug` or specialty `topic`.
- `list_health_topics`: Maps the 28 specialties, 131 sub-specialties, and localized canonical URLs in the chosen language.

### 3. Verify units & clinical exceptions
- Always verify whether lab reports use SI (`mmol/L`, `µmol/L`, `mmol/mol`) or US (`mg/dL`, `%`) units; printed laboratory reference intervals always take precedence.
- State key exceptions: Friedewald LDL is invalid if triglycerides `>= 400 mg/dL` (`4.52 mmol/L`); CKD staging requires persistent eGFR `< 60` for `>= 3` months and/or albuminuria; `HbA1c` can mislead in anemia/thalassemia/pregnancy; `WHO Asia-Pacific` BMI (`>= 23.0` / `>= 25.0`) applies to Asian adults, whereas adult BMI/protein formulas do not apply directly to pediatrics, pregnancy, or non-dialysis CKD without clinician oversight.

### 4. Cite canonical URLs & educational scope
- Include only exact `canonicalUrl` and `methodologyUrl` links on `https://healthvietnam.com` returned by the MCP tools (or link `https://healthvietnam.com/en/tools` for browser-private interactive calculators).
- Close with an explicit reminder that content is educational (`CC BY 4.0`) and non-diagnostic.
