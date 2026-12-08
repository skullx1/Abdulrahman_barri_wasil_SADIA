# Wasil – AI assistant for Darb (training project)

Wasil is a digital assistant that handles inquiries from riders of Darb, a fictional transit authority, in Arabic and English. It checks trip status, explains fare and refund policies based on the policy documents, and files a complaint ticket in the training environment when the rider asks and the required information is available. If data is missing or the policy cannot be verified, it tells the rider what is needed before continuing or directs them to the appropriate support channel.

The project is an educational prototype built over four days as part of the course "Building AI Agent Systems," based on the SDAIA Academy AE-203 labs. It uses synthetic trip, policy, and complaint data, and ends with a software service that can be run and tested locally. No API key is needed: it runs on a scripted simulator.

## Team
<team name from project.json>

## Settings I chose
- Step limit: <step_limit from project.json>
- Abstention threshold: <abstain_threshold from project.json>

## Results
- Day 1: v1 passes both behaviour tests, v2 is rejected, 4 of 4 retry tests pass.
- Day 4: baseline 37 / 42, changed threshold 36 / 42.

## What I changed
- Set my team name and the Arabic assistant intro in Day 1.
- Used the step limit and abstention threshold listed above.

## Run
See [RUN_INSTRUCTIONS.md](RUN_INSTRUCTIONS.md). The executed notebook is `ABDULRAHMAN_BARRI_SADIA.ipynb`.
