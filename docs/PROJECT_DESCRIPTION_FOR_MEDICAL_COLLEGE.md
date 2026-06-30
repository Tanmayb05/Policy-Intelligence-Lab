# PolicyPilot Project Description

## Overview

PolicyPilot is a medical benefit policy intelligence platform designed to help healthcare teams understand insurance coverage requirements for specialty drugs. The system ingests payer policy documents, structures the coverage criteria, compares requirements across payers, and uses AI to answer policy questions with source-backed evidence.

The project focuses especially on prior authorization workflows, where clinicians, staff, researchers, and patients often need to understand whether a drug is covered, what criteria must be met, and what documentation may still be missing.

## Problem Being Addressed

Medical benefit drug policies are often published as long PDF documents across different payer websites. These policies can vary by payer, drug, diagnosis, preferred product, prior therapy requirement, step therapy rule, and documentation requirement. Because the information is fragmented and frequently updated, it can be difficult for healthcare teams to quickly answer practical questions such as:

- Is this drug covered under a specific payer policy?
- Does the policy require prior authorization?
- What diagnosis, lab, imaging, prior therapy, or documentation criteria are required?
- How do policies differ across payers?
- What changed between two versions of a policy?
- Does a patient appear ready for prior authorization submission based on available documentation?

PolicyPilot is intended to make these policy rules more searchable, comparable, and transparent.

## What the System Does

PolicyPilot currently supports the following capabilities:

- **Policy document ingestion:** Upload payer policy PDFs and extract policy text into structured records.
- **Drug coverage search:** Search payer coverage for drugs and drug families.
- **Prior authorization criteria extraction:** Identify coverage requirements, preferred products, step therapy rules, and supporting evidence.
- **Cross-payer comparison:** Compare coverage rules side by side across multiple insurers.
- **Evidence-backed Q&A:** Ask natural language questions about a policy and receive answers tied back to source policy evidence.
- **Policy evidence explorer:** Search the underlying policy documents and view relevant excerpts.
- **Policy version tracking:** Compare policy versions and identify operational or clinical changes.
- **Patient readiness evaluation:** Compare patient facts against policy criteria and return a checklist showing which requirements are met, missing, unknown, or need review.
- **Next-step generation:** Suggest role-specific next steps for clinic staff, analysts, or patient-facing explanations.

The central design principle is that AI-generated answers should not stand alone. PolicyPilot is built to show the underlying source evidence used for each policy answer or patient-readiness assessment.

## Potential Value for Medical College Research

PolicyPilot may be useful for research groups studying access to specialty medications, prior authorization burden, payer policy variation, and evidence requirements for treatment approval. Possible research applications include:

- Studying how coverage criteria differ across payers for the same drug or indication.
- Tracking how payer policies change over time and whether changes affect clinical access.
- Comparing documentation requirements for biologics, oncology drugs, infusions, and other specialty therapies.
- Measuring policy complexity and administrative burden across therapeutic areas.
- Building datasets of structured payer criteria from unstructured policy PDFs.
- Supporting research into how AI can safely assist with policy interpretation while preserving source transparency.
- Exploring patient-readiness workflows using synthetic or de-identified clinical cases.

The platform could be adapted to specific departments or therapeutic areas, such as rheumatology, oncology, neurology, gastroenterology, dermatology, or rare disease treatment pathways.

## Current Scope

The current prototype includes a working web application, backend API, structured policy storage, and AI-assisted tools. The sample data is focused on medical benefit drug policies and specialty medication coverage, including examples involving biologics and oncology-related drugs.

The system is not intended to make clinical decisions or replace clinician, payer, or compliance review. It is a research and workflow-support tool that organizes policy information, highlights evidence, and helps identify documentation gaps.

## Why This Matters

Prior authorization and payer policy review consume significant time for clinics, researchers, and administrative teams. Delays or unclear requirements can slow access to treatment. A tool that makes payer criteria easier to search, compare, and audit could support:

- Faster policy review.
- Better visibility into payer variation.
- More consistent documentation preparation.
- Research on insurance coverage barriers.
- More transparent use of AI in healthcare administrative workflows.

## Collaboration Opportunity

I am sharing PolicyPilot to see whether it may be useful for medical college faculty, research teams, or clinical operations groups working on payer policy, prior authorization, specialty drug access, health services research, or AI-assisted healthcare workflows.

I would be interested in feedback on:

- Which therapeutic areas or drugs would be most valuable to study.
- What policy questions researchers or clinicians most often need answered.
- Whether structured payer-policy datasets would be useful for ongoing research.
- How the system should handle evidence, uncertainty, and clinical disclaimers.
- Whether there are opportunities to test the tool using synthetic, public, or de-identified datasets.

## Short Summary

PolicyPilot is an AI-assisted medical benefit policy intelligence platform that turns payer drug policy documents into searchable, comparable, evidence-backed coverage information. It is designed to help users understand prior authorization criteria, compare payer rules, track policy changes, and evaluate whether available patient documentation appears to satisfy policy requirements. The project may be useful for research on specialty drug access, prior authorization burden, payer variation, and transparent AI support for healthcare administrative workflows.
