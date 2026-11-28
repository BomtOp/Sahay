# SAHAY
### Protocol Intelligence & Safety Engine

**SAHAY** is a proposed offline-first clinical guidance companion for frontline health workers operating in low-connectivity areas. It helps workers find guidance from approved public-health protocols, recognise situations that require escalation to a doctor, and organise essential household follow-ups.

> **Project team:** Silent Void  
> **Problem statement:** ZENITH 2K26 — HC-05, Frontline Health-Worker Companion for Low Connectivity Areas

## The problem

Frontline health workers often need quick answers from protocol documents while visiting households in areas with unreliable or no internet connectivity. They also need clear guidance on danger signs, appropriate referrals and follow-up priorities.

## What SAHAY aims to provide

- **Protocol-grounded answers:** Answers based on the supplied public-health protocols, with the relevant section cited.
- **Safety-first escalation:** A deterministic danger-sign rules layer that runs before AI-generated responses and flags cases requiring medical attention.
- **Evidence-linked guidance:** Each answer is designed to show its supporting protocol source and rule trace.
- **Safe clarification and refusal:** Ask for missing information when needed, and redirect out-of-scope questions (such as medication dosing) to a qualified doctor.
- **Offline-first operation:** Core question-answering and safety workflows designed to function without network access on low-end Android devices.
- **Daily visit planning:** Prioritised household visit lists based on due dates and immunisation information in the provided register.
- **Referral summaries:** Compact referral information that can be queued offline for transmission when connectivity returns.
- **Regional-language access:** Voice and code-mixed language support as an intended extension.

## Core design

SAHAY is designed around four components:

1. **RedFlag Firewall** — deterministic emergency and danger-sign checks before model reasoning.
2. **ProtocolGraph** — structured protocol pathways for consistent, traceable guidance.
3. **EvidenceLock** — checks generated instructions against retrieved protocol evidence and exposes citations.
4. **AskBack** — requests missing or ambiguous information and abstains when a safe answer cannot be supported.

## Intended technology

The implementation is planned around an Android-friendly offline application, a pre-cached compact language model and embedding model, local protocol retrieval, and a deterministic rules engine. The final framework and model choices will be confirmed during implementation and device benchmarking.

## Evaluation focus

The project will be evaluated against the HC-05 requirements, including:
- Detection of all cases in the supplied escalation test set.
- Correct protocol grounding and section citations.
- Appropriate refusal of out-of-scope questions.
- Offline operation on a low-end CPU-only Android device.
- Measured model size, memory footprint and response time.
- Useful prioritisation of household visits.

Performance targets will be reported only after testing against the supplied evaluation data and target device.

## Project status

This repository currently contains the project overview. Implementation, integration and benchmark results will be added as they are completed and verified.

---
**Built by Silent Void for ZENITH 2K26.**
