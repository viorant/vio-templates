# Diet Plan for Diabetes Patient Agent

An expert clinical AI agent built on the **CrewAI** framework designed to assist healthcare professionals, dietitians, and clinical teams in evaluating diabetes patient data and generating personalized, evidence-based nutrition plans.

---

## Overview

The **Diet Plan for Diabetes Patient** agent automates and structures clinical diabetes nutrition therapy. By integrating patient-specific lab metrics, medication regimens, and dietary logs, the agent performs clinical assessments and formulates tailored carbohydrate management strategies to reduce hypoglycemia risks and improve glycemic control.

### Key Capabilities
- **Biochemical Data Analysis:** Evaluates fasting/postprandial glucose logs, continuous glucose monitor (CGM) trends, and HbA1c values.
- **Medication & Meal Synchronization:** Aligns meal timing and carbohydrate distribution with insulin dosing, sulfonylureas, GLP-1 receptor agonists, or metformin to avoid glycemic swings.
- **Comorbidity-Aware Planning:** Tailors micronutrient and macronutrient targets based on associated conditions such as hypertension, chronic kidney disease (CKD), and dyslipidemia.
- **Practical Meal Framing:** Employs proven clinical frameworks including **Carbohydrate Counting**, **Glycemic Index (GI) / Glycemic Load (GL) Optimization**, and the **Diabetes Plate Method**.

---

## Agent Configuration & Architecture

| Parameter | Specification |
| :--- | :--- |
| **Agent Name** | Diet Plan for Diabetes Patient |
| **Agent ID** | `01M49YX6SFJXFF85X0K65W2WCA` |
| **Framework** | CrewAI |
| **Model Provider** | `openai-compatible / viorant-managed-mid` |
| **Built-in Skill** | `diabetes-diet-management-skill` |
| **Creation Date** | `2026-10-07` |

---

## Clinical Workflow Protocol

The agent executes a structured two-step clinical workflow for every assessment:
              ┌──────────────────────────────────────────┐
              │        Patient Input & Lab Metrics                     │
              └────────────────────┬─────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Medical & Biochemical Assessment                                                        │
├─────────────────────────────────────────────────────────────────────┤
│ • Glycemic Metrics: HbA1c, fasting & postprandial logs                                     │
│ • Medication Synchronization: Correlate meal timing with therapy                           │
│ • Comorbidity Screening: eGFR, microalbuminuria, lipid panel, BP                           │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 2. Strategic Carbohydrate Management                                                       │
├─────────────────────────────────────────────────────────────────────┤
│ • Carbohydrate Counting: Precise gram targets per meal/snack                               │
│ • GI / GL Optimization: Low-GI complex carbs & high dietary fiber                          │
│ • Plate Method Framing: 50% non-starchy veg | 25% protein | 25% carbs                      │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │
                                   ▼
              ┌──────────────────────────────────────────┐
              │    Optimized Clinical Diabetes Plan                    │
              └──────────────────────────────────────────┘

---

## Repository Structure & Artifacts

```text
.
├── manifest.yaml                    # Agent metadata and runtime deployment details
├── prompts/
│   └── prompt_01M49Z9S4QWE4NENVHHBEB5CG0.yaml  # System & user chat instructions
├── skills/
│   └── diabetes-diet-management-skill/        # Clinical guidelines & protocols
└── agent.yaml                       # CrewAI agent definition & dependency map