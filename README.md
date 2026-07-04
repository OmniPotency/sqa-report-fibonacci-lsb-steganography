# SQA Report — Fibonacci LSB Steganography Tool

**Role: SQA Manager**

An independent Software Quality Assurance report I authored evaluating a Fibonacci LSB (Zeckendorf-based) steganography tool built by a separate development team, as part of a Software Engineering course project at Air University.

## ⚠️ Important note on scope
**This repository contains only the SQA report — not the tool itself.** The steganography tool was built by another development team and remains their intellectual property; it is not included or reproduced here in any form. This repo documents my independent analysis, testing, and quality evaluation of that external system, conducted from the outside as an assigned SQA reviewer — not my own codebase.

## What this report covers
- Full IEEE 730-style SQA plan and management structure
- Execution of all 14 SRS-defined test cases (black-box testing + source inspection)
- Algorithm verification: exhaustive round-trip testing of the core Fibonacci LSB embed/extract logic
- A formal defect ledger — 23 cataloged defects across code, sample assets, and documentation, each with severity ratings and required corrective actions
- A Functional Requirements Traceability Matrix (FRTM)
- A final release recommendation based on findings

## Why this project matters
This wasn't just "does it run" testing — it involved verifying a non-trivial algorithm (Zeckendorf/Fibonacci-based LSB encoding) at the bit level across all possible pixel/bit combinations, tracing every requirement back to a specific test case, and documenting defects with the same rigor as a professional QA audit.

**Note:** Some names have been withheld from this public version out of respect for teammates who did not choose to have their coursework publicly attached to their names.

---
*Part of the "OmniPotency" journey — starting with where I came from.*
