# Medical Imaging Diagnosis Agent

An automated clinical assistant designed using the Viorant framework. This agent analyzes descriptions or reports of medical imaging findings (such as X-rays, MRIs, and CT scans), identifies key abnormalities, categorizes them by clinical significance, and provides structured differential diagnoses and recommended follow-up steps.

## Space Assets

- **Medical Imaging Diagnosis Prompt (`.prompt.md`):** Contains the core system instructions, reasoning frameworks, and clinical reporting templates the agent uses.
- **Mid Model Configuration (`.model.json`):** Configures the underlying Viorant Mid-tier LLM used to process the analyses.
- **Agent Configuration (`.agent.yml`):** Binds the prompt and model together into an executable agent unit.

## Installation & Setup

1. Locate your Viorant local space folder:
   `C:\Users\ASUS\AppData\Roaming\viorant-hub-sandbox\users\d22c6303-a5ee-458f-ab77-9c25311096e4\spaces\default-space`
2. Place your imaging reports or text findings into the workspace.
3. Run the compiled `.vio` package using your Viorant runtime environment.

## Usage

Provide the agent with clinical imaging findings. The agent will output:
1. **Primary Abnormalities:** Key pathological findings prioritized by clinical urgency.
2. **Differential Diagnosis:** Likely underlying conditions ranked by probability.
3. **Recommended Next Steps:** Suggested follow-up imaging, specialist referrals, or urgent interventions.

## Clinical Disclaimer

> **IMPORTANT:** This agent is a clinical decision support tool designed to assist healthcare professionals. It is **not** a replacement for professional medical judgment, official radiological reads, or direct clinical evaluation. All outputs should be validated by a qualified medical professional prior to making diagnostic or treatment decisions.
