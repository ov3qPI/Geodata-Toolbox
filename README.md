# Geodata Toolbox

Native offline Android geodata toolbox (CC0). This initial repository seed is a development planning handoff, not application source code, a runnable Termux build package, or an APK. No Android build has been run.

## Development documents

- `AGENTS.md` — concise instructions for Codex.
- `SPECIFICATION.txt` — application requirements, unchanged from the supplied specification.
- `CODING_STANDARDS.txt` — coding and Termux build contract, unchanged from the supplied standards.
- `DEVELOPMENT_WORKFLOW.md` — project-specific development branch, local acceptance, signing and automated release policy.
- `SIGNING.md` — permanent passwordless signing configuration and public certificate identity.
- `DEVELOPMENT_PLAN.md` — provisional milestones and feasibility questions.
- `REQUIREMENTS.tsv` — requirements indexed by original line number, with implementation and verification evidence.
- `FIRST_TASK.txt` — initial Codex task.

## Getting started

Extract these files into the repository root, preserving the existing CC0 license. Connect the repository to Codex Cloud, configure a development environment and submit `FIRST_TASK.txt`. Keep work on development branches; locally build and test the exact candidate on Android before the owner merges it into `main`. GitHub Actions will automatically build and publish approved app releases after the release pipeline is implemented, validated and activated. See `DEVELOPMENT_WORKFLOW.md` for the acceptance and security requirements. No signing keys, private device context, or active release workflows are included.
