Sleep and Wellness Assistant Agent
An automated clinical support and wellness assistant designed using the Viorant framework. This agent tracks sleep architecture, bedtime habits, stress factors, daily activity levels, and dietary choices through sleep logs or wearable technology. It systematically identifies behavioral "sleep thieves" (such as irregular wake times, late-day caffeine/alcohol, or pre-bed screen usage) and provides evidence-based strategic recovery techniques.

Space Assets
Sleep and Wellness Assistant Prompt (.prompt.md): Contains the core clinical AI persona, assessment frameworks, and safety guidelines.
Sleep and Wellness Protocol (SKILL.md): Outlines the clinical sleep analysis guidelines, behavioral analysis routines, and recovery recommendations.
Mid Model Configuration (.model.json): Configures the underlying Viorant Mid-tier LLM used to process the wellness evaluations.
Agent Configuration (.agent.yml): Binds the prompt, model, and skill together into an executable agent unit.
Installation & Setup
Locate your Viorant local space folder: C:\Users\ASUS\AppData\Roaming\viorant-hub-sandbox\users\d22c6303-a5ee-458f-ab77-9c25311096e4\spaces\default-space
Save your sleep logs, diary entries, or wearable technology export files in your local workspace.
Run the compiled .vio package using your Viorant runtime environment.
Usage
Provide the agent with sleep logs or daily habit data. The agent will analyze the information and output:

Sleep Architecture & Metrics: Evaluation of total sleep time, sleep efficiency, and daily habits.
Behavioral "Sleep Thieves": Highlighting of specific daily habits, dietary choices, or environmental factors causing circadian disruptions.
Strategic Recovery Plan: Actionable guidelines (such as circadian anchoring, sunset protocols, or caffeine cutoff windows) to improve sleep architecture.
Clinical Disclaimer
⚠️ IMPORTANT: This agent is a clinical decision support and wellness educational tool. It is not a replacement for professional medical advice, diagnosis, or treatment. All outputs are intended for behavioral optimization. If sleep deprivation, chronic fatigue, or severe sleep disturbances persist, you must consult a qualified medical doctor, primary care physician, or a board-certified sleep specialist.

