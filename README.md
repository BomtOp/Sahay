# SAHAY
### A frontline health-worker companion for low-connectivity care

**SAHAY** is a local-first Android companion for trained frontline health workers who need to consult public-health protocols, recognise situations that require escalation, and keep household follow-ups organised when mobile connectivity is weak or unavailable.

> **Team:** Silent Void  
> **Challenge:** ZENITH 2K26 · HC-05 — Frontline Health-Worker Companion for Low Connectivity Areas

SAHAY is a hackathon prototype for decision support. It does not replace a doctor, make independent diagnoses, or connect to a government health system.

## The field problem

An ASHA or ANM worker may visit many households with only a phone and intermittent 2G access. During those visits, the worker needs reliable guidance for antenatal care, newborn and child danger signs, immunisation, nutrition, and chronic-disease follow-up. Carrying protocol books is difficult, searching them takes time, and a network-dependent assistant may be unavailable exactly when it is needed.

SAHAY is designed to keep core workflows on the device, make the source of guidance visible, and direct the worker to an approved clinician or supervisor when the evidence is insufficient or a danger sign is detected.

## Product goals

- Find relevant instructions in an approved protocol pack and show the exact source section.
- Check configured danger-sign rules before any model reasoning.
- Ask one focused follow-up question when required information is missing.
- Abstain when a supported answer cannot be produced, and refuse unsupported medication-dose requests.
- Make a due-visit list from a household register and preserve visit continuity offline.
- Keep optional online inference separate from the core local workflow.
- Support concise referral preparation without silently sending sensitive information.

## How a question is handled

```text
Question and optional recent context
              │
              ▼
   Deterministic safety screening
       ├─ matched rule → escalation path
       └─ no match
              │
              ▼
  Local protocol retrieval and scope checks
       ├─ missing/weak evidence → ask back or abstain
       └─ supported evidence
              │
              ▼
  Local inference, or optional configured provider
              │
              ▼
 Citation and EvidenceLock validation
              │
              ▼
 Structured guidance, or safe refusal
```

Every displayed clinical answer must be linked to a citation in the active local protocol pack. EvidenceLock checks response structure, citation membership, and conservative lexical support. It is a source-linkage safeguard; it does not independently establish clinical correctness or medical entailment.

## Prototype capabilities

### Protocol intelligence and safety

- Local protocol pack import with version, provenance, document, passage, citation, safety-rule, and optional decision-pathway metadata.
- Local lexical retrieval with script transliteration for supported search matching. The prototype does not include a trained semantic embedding model.
- Deterministic pre-model screening, including a maternal-bleeding demonstration rule, plus support for rules supplied in a reviewed pack.
- Structured answer, clarification, refusal, and abstention paths.
- Citation display with expandable source excerpts and retrieval-match details.
- Local conversation history with bounded recent context.

A protocol pack must be supplied and reviewed by the responsible authority before it can be used for clinical guidance. A pack's `APPROVED` metadata is not, by itself, evidence that the content was clinically reviewed or authenticated.

### Offline and hybrid operation

- The Android prototype bundles Qwen2.5 0.5B Instruct Q4_K_M and runs it on ARM64 Android using llama.cpp on CPU.
- The local-first path is available without a network connection.
- Online inference is optional and off by default. A worker may configure an HTTPS OpenAI-compatible endpoint, model identifier, and API credential in Settings.
- Force-offline mode blocks the remote inference adapter.
- The optional provider receives only the grounded question/context/evidence prompt needed for inference. Do not include direct identifiers; review provider data-retention terms and applicable approval before enabling it.

### Household, visits, and referrals

- Import and search a household CSV register stored locally on the device.
- Review due dates, mark visits complete or missed, and reschedule follow-ups.
- Create household-linked activities and reminders in the local care calendar.
- Generate register-derived calendar suggestions that require worker confirmation.
- Create and review a local referral draft, then hand it to the device SMS composer.
- Demo Lab presents clearly labelled simulations for service states such as sync conflicts and delivery receipts. These simulations do not contact a server, send a message, or modify a real household/referral record.

### Voice and accessibility

- Optional on-device speech recognition and offline text-to-speech use the language services installed on the Android phone. Availability depends on installed offline language packs.
- Voice transcription is shown for worker review before submission.
- The UI includes large-text and reduced-motion preferences and is designed for touch use on a phone.

## Challenge context

HC-05 describes a frontline worker operating in low-connectivity areas and specifies these challenge resources:

- Simplified official protocol documents covering antenatal care, immunisation, pregnancy/newborn danger signs, malnutrition screening, hypertension, diabetes, ORS, and fever.
- 200 realistic worker questions in code-mixed language, with hidden expected answers and must-escalate labels.
- A small offline language model and embedding model supplied for the challenge.
- A synthetic household register of 500 families with due-date and immunisation-due information.

The challenge objective requires a protocol-grounded answer with section citations, an offline demonstration with measured CPU footprint, a deterministic danger-sign layer that runs before model reasoning, a due-visit list, and clear refusal of out-of-scope questions. Its escalation criterion calls for detection of every item in the organizer's must-escalate set. Offline regional-language voice and queued SMS referral are stretch goals.

The organizer corpus, hidden question labels, challenge evaluator, cached challenge model/embedding assets, and synthetic 500-family register were not available in the project workspace. The public reference PDFs collected during development are supplementary research sources; they are not the challenge corpus, have not been reconciled or approved for clinical use, and are not activated as protocol content. No benchmark score or complete-set escalation result is claimed.

## Recorded device measurement

One diagnostic probe was recorded on **3 December 2026**:

| Measurement | Observed value |
| --- | --- |
| Device | vivo I2305 |
| Android version | 36 |
| Model | Qwen2.5 0.5B Instruct Q4_K_M, llama.cpp CPU |
| Packaged model asset | 491,400,032 bytes (491.4 MB / 468.6 MiB) |
| Model state | Already loaded; warm process |
| Fixed non-clinical probe output | `READY` |
| Probe generation time | 322 ms |
| App PSS after model load | 682.2 MiB |

This is one warm-process, non-clinical diagnostic run. It does not measure cold load time, sustained throughput, clinical-question latency, or performance on a low-end phone. The timing is not a clinical benchmark. Measurements should be repeated on the intended device and reported with the device, model state, and test scope.

## Data and clinical-use boundaries

- Use only synthetic household data in a demonstration. Do not add real patient records, private tokens, or credentials to this repository.
- Do not invent clinical thresholds, medication instructions, danger-sign rules, or referral wording.
- Do not present guidance without a valid citation from the active reviewed protocol pack.
- Do not use the supplementary PDFs as patient-care guidance until a responsible clinical authority approves the specific excerpts and intended workflow.
- Do not claim government-system integration or real SMS delivery.
- This prototype is for a hackathon demonstration, not a public clinical deployment. It must not be used for patient care without approved content, clinical review, and validation for the intended setting.

## Project structure

The Android application is maintained separately from this project-context repository for the hackathon demonstration. This repository records the product context, design intent, operating boundaries, and current prototype status.

---

**Built by Silent Void for ZENITH 2K26.**
