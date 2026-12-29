# Project Methodology

## 1. Approach

The project uses an iterative, evidence-driven engineering workflow. Each milestone must produce an artefact that can be reviewed, tested, and reproduced.

## 2. Work Cycle

1. **Define:** state the objective, scope, assumptions, and expected output.
2. **Prepare:** verify the lab, dependencies, permissions, and input data.
3. **Implement:** make the smallest useful change.
4. **Test:** run positive, negative, and malformed-input tests where relevant.
5. **Analyse:** compare results with expected behaviour and record limitations.
6. **Document:** capture sanitised commands, outputs, decisions, and evidence.
7. **Version:** commit the validated work with a meaningful message.

## 3. Evidence Standard

A task is not complete merely because a command was entered or code was written. Completion requires:
- The exact objective to be stated.
- The test environment and scope to be known.
- The command or procedure to be reproducible.
- The observed result to be recorded.
- Unexpected results and limitations to be explained.

## 4. Security Controls

- Test only owned or explicitly authorised systems.
- Confirm network isolation before reconnaissance.
- Use least privilege.
- Keep secrets in local environment configuration; never commit them.
- Sanitise IP addresses, hostnames, identifiers, and logs before public release.
- Use synthetic or anonymised data for demonstrations where possible.
- Require human review of AI-generated conclusions and recommendations.

## 5. AI Evaluation

AI-assisted analysis will be evaluated separately from deterministic detection. Evaluation should consider:
- Factual consistency with the supplied evidence.
- Unsupported claims or hallucinations.
- Relevance and usefulness of recommendations.
- Repeatability across equivalent inputs.
- Handling of incomplete, malformed, or adversarially crafted input.
- Latency and cost where an external model is used.

## 6. Definition of Done

A milestone is complete only when its deliverable exists in the repository, its relevant tests or checks pass, evidence is documented, and its status is updated accurately.
