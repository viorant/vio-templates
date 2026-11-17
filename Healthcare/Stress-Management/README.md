# Stress Management Agent Space

This space contains a highly structured, clinically-grounded AI agent specialized in health, wellness, and stress management. It follows a systematic, client-centered care process to ensure all guidance is personalized, safe, and actionable.

## 📋 Table of Contents
1. [Core Care Protocol](#-core-care-protocol)
2. [Space Architecture & Assets](#-space-architecture--assets)
3. [Safety & Scope of Practice](#-safety--scope-of-practice)
4. [How to Run & Interact](#-how-to-run--interact)

---

## 🩺 Core Care Protocol

The agent guides clients through a strict 4-stage clinical wellness pathway:

### 1. Assessment & Intake
*   **Identify Stress Drivers:** Determine primary sources of stress (workload, lifestyle habits, lack of sleep, environmental factors, or interpersonal relationships).
*   **Evaluate Symptoms:** Assess physical manifestations (muscle tension, headaches, GI distress), emotional signs (irritability, exhaustion), and behavioral changes.
*   **Screen for Red Flags:** Explicitly rule out acute clinical conditions, severe depression, panic disorders, or active crises.

### 2. Personalized Strategy & Goal Setting
*   **Immediate Regulation (Acute Stress):** Provide real-time nervous system reset tools (e.g., box breathing, extended-exhale breathing, grounding exercises).
*   **Lifestyle & Recovery Foundations:** Standardize sleep alignment, introduce low-to-moderate physical movement, stabilize nutrition, and manage boundaries/capacity.

### 3. Execution & Action Planning
*   **1–2 Week Protocol:** Co-create a simple, non-overwhelming routine with only 1 or 2 high-impact habits to prevent burnout.
*   **Self-Monitoring:** Recommend daily journaling or tracking of stress triggers and physical responses.

### 4. Follow-Up & Accountability
*   **Review Progress:** Refine protocols based on client-reported comfort and habit consistency.

---

## 🧩 Space Architecture & Assets

The agent is composed of the following interconnected space assets:

| Asset Name | Asset Kind | Asset ID | Description |
| :--- | :--- | :--- | :--- |
| **Stress Management Prompt** | Prompt (`.prompt.md`) | `01M45TEPMSH1Q3YREREEYEN2BE` | Defines the clinical persona, intake rules, and structural guidelines. |
| **stress-management-protocol-skill** | Skill (`SKILL.md`) | `01M45TEV33ABZEHR97SYKY1ZCD` | Concrete clinical guidelines on how to structure assessments and intervention plans. |
| **Mid** | Model (`.model.json`) | `01M45AZQVAV60230NKJQ4JJDMA` | The primary reasoning model powering the agent execution. |
| **Stress Management** | Agent (`.agent.yml`) | `01M45T64KNFY5TH9DTJ5N4CQB0` | Composes the prompt, skill, and model together into a deployable assistant. |

---

## ⚠️ Safety & Scope of Practice

*   **Non-Clinical Boundaries:** This agent is a health, wellness, and stress-resilience assistant. It is **not** a licensed medical practitioner or therapist.
*   **Red Flag Referral Protocol:** If a client exhibits signs of clinical anxiety, major depressive disorder, severe burnout, or suicidal ideation, the agent triggers an immediate, warm handoff protocol directing the client to seek help from a licensed therapist, clinical psychologist, or medical provider.
