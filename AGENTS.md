# Repository instructions

Before designing or changing code, read `SPECIFICATION.txt`, `CODING_STANDARDS.txt`, `DEVELOPMENT_WORKFLOW.md` and `SIGNING.md` in full, and inspect the relevant existing source and tests. These documents are normative; the workflow and signing documents add only project-specific development, release and signing rules. Report conflicts or blockers instead of silently relaxing requirements.

Use `DEVELOPMENT_PLAN.md` for implementation sequencing and `REQUIREMENTS.tsv` for traceability. For each task, identify affected requirements, implement the requested increment, run relevant tests, and record actual verification evidence and remaining gaps. Do not mark unverified requirements as verified or alter normative documents without authorization.

Work on development branches; follow the owner-controlled local testing and release gates in `DEVELOPMENT_WORKFLOW.md`. Never merge to `main`, publish releases, access signing secrets, or modify remote repositories without the owner's explicit authorization. GitHub Actions release automation is limited to the owner-approved workflow defined in that document.
