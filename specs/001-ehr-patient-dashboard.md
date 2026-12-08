# Spec 001: Functional medicine patient dashboard

**Status:** In progress (first version built, awaiting practitioner review)
**Date:** 2026-09-21

## Problem

Functional medicine physicians spend visit prep hunting through EHR tabs (intake, labs, notes,
messages) to rebuild one picture of the patient. The record is long, and the useful signal is
scattered. They need a one-screen summary they can trust, which means it cannot drop anything
concrete (a dose, a lab value, a date) to make itself shorter.

Evidence: none yet. No physician interview is linked. See open questions.

## What we're making

A single-patient dashboard, designed as a screen mockup, for a physician to scan before or
during a visit. It renders one synthetic patient across the seven EHR sections:

1. **Patient profile:** name, DOB, contact, insurance/billing status.
2. **Health background:** diagnoses, medications, supplements, allergies/sensitivities, family
   history.
3. **Intake / root cause:** chief complaints; diet, sleep, exercise, stress; symptom timeline
   laid out as an ATM (Antecedents, Triggers, Mediators) matrix.
4. **Labs:** standard labs and functional/specialty labs, each with value, unit, reference
   range, and flag, plus date drawn.
5. **Treatment plan:** current protocol (diet, supplements, lifestyle) and referrals.
6. **Visit history:** dated notes per visit (SOAP or FM format) and progress/status updates.
7. **Messages:** patient portal communication log.

How it stays summarized without losing information:

- Summary first, detail in place. Every section shows a scannable summary (counts, flags,
  latest values) and expands in the same spot to the full record. Nothing is truncated with an
  ellipsis and no data lives only behind a link.
- Safety-critical items (allergies, active medications, out-of-range labs) are always visible
  in a persistent header strip.
- Every field in the outline above has a visible home. Empty fields show "None recorded", not
  a missing row, so absence is distinguishable from omission.
- All data is invented. No real names, emails, phone numbers, or DOBs (per CLAUDE.md).

## Out of scope

- Real EHR integration, import, or any real patient data.
- Editing, saving, or writing back to a record.
- Auth, HIPAA compliance, audit logging.
- Clinical decision support, AI-generated interpretation, or recommendations.
- Multi-patient views, scheduling, billing workflows.

## Definition of done

- [ ] Every item in the seven-section outline appears in the mockup, with realistic
      concrete values (doses, lab numbers with ranges, dates).
- [ ] Nothing is truncated: each section expands to its full content.
- [ ] Allergies, meds, and flagged labs are visible without scrolling or clicking.
- [ ] Shipped: the artifact link is shareable with a functional medicine practitioner.
- [ ] How we'll know it's useful: a practitioner reviews it and says what is missing or
      misplaced (ask at least one).
