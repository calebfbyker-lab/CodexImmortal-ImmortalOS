# ImmortalOS V42: Genetic Digital Twin Framework

![status](https://img.shields.io/badge/status-prototype-orange) ![scope](https://img.shields.io/badge/scope-simulation%20only-blue) ![version](https://img.shields.io/badge/version-0.1.0-lightgrey)

ImmortalOS V42 is a governed framework for building **digital twins of genome-editing workflows** (CRISPR-style editing) as simulation-only services. A digital twin lets teams explore "what-if" questions on abstract, synthetic data before any laboratory work is considered. This framework adds the controls that enterprise and government buyers ask for: input restrictions, bounded outputs, and tamper-evident audit records.

## Contents
1. [The business problem](#the-business-problem)
2. [What the framework provides](#what-the-framework-provides)
3. [How a run works](#how-a-run-works)
4. [Agentic architecture (planned)](#agentic-architecture-planned)
5. [Where this could be useful](#where-this-could-be-useful-hypotheses)
6. [Current limitations](#current-limitations)
7. [Safety boundary](#safety-boundary)
8. [Quick start](#quick-start)
9. [API and data model](#api-and-data-model)
10. [Repository layout](#repository-layout)
11. [Roadmap](#roadmap)
12. [Glossary](#glossary)

## The business problem
- Genome-editing R&D is expensive, slow, and heavily regulated. Teams want to screen ideas computationally first.
- AI tools in this area raise dual-use and compliance concerns. Buyers need evidence that a tool cannot be steered into producing operational protocols.
- Auditors and program offices need records showing what was run, under which policy, and that nothing was altered afterward.

## What the framework provides
| Capability | Implementation today |
|---|---|
| Digital twin of edit outcomes | Scenario simulator over abstract loci and proxy edit classes (knockout, insertion, substitution, base conversion, prime edit, regulatory modulation) |
| Policy enforcement | PolicyGuard blocks guide-RNA, PAM, primer, donor-template, vector, delivery and wet-lab terms, and long nucleotide-like strings |
| Disposition triage | Each run returns `REJECT`, `REVIEW`, or `SIMULATION_CANDIDATE` |
| Audit integrity | Each result carries a SHA-256 seal over the scenario, probabilities, scores and disposition |
| Restricted scope | Organism class is limited to `synthetic`, `nonhuman_model` or `benchmark_only`; every result is flagged simulation-only and human-use blocked |

## How a run works
```text
Scenario (abstract locus + proxy edit class)
   -> PolicyGuard input check (reject sequence-like or operational terms)
   -> Simulator (outcome probabilities and scores)
   -> Disposition (REJECT / REVIEW / SIMULATION_CANDIDATE)
   -> SHA-256 seal -> Result
```

Disposition rules in the current code: `SIMULATION_CANDIDATE` if intended-edit probability is at least 0.72 and off-target-like probability is at most 0.08; `REVIEW` if intended-edit probability is at least 0.5; otherwise `REJECT`.

**Illustrative sample (rounded; derived from the built-in demo scenario `SIM_EDIT_DEMO_001`):** intended edit about 0.63, off-target-like event about 0.08, uncertainty about 0.27, disposition `REVIEW`. Run `npm run simulate` for exact output.

## Agentic architecture (planned)
The target design wraps the twin in governed agents. **These roles are not implemented in this repository yet.**

| Planned agent role | Responsibility |
|---|---|
| Scenario Planner | Proposes abstract scenarios within approved parameter ranges |
| Simulator Runner | Executes scenarios through the twin |
| Policy Reviewer | Checks inputs and outputs against policy before and after each run |
| Auditor | Records each decision and seals results |
| Human Approver | Required for any change to policy, parameter ranges, or promotion of results |

Design principle: agents propose and analyze; people approve any change in authority or scope.

## Where this could be useful (hypotheses)
These applications still need validation with customers. They are not current deployments, and no agency fit or endorsement is claimed.

**Enterprise**
- Biotech and pharma teams that want an auditable modeling layer with documented input restrictions.
- Compliance and biosecurity groups that want a policy gateway in front of AI tools.
- Software vendors that need a reference design for governed scientific AI services.

**Government and defense contracting**
- Evaluation programs that require auditable, access-controlled, simulation-only environments.
- Biosecurity risk-assessment work where tool limits must be demonstrable.
- Prime contractors that need documented AI controls reviewers can inspect.

**What a buyer would still need**
- Scientific validation of any model by domain experts.
- Independent security review and a formal threat model.
- Control mapping (for example to NIST AI RMF or NIST SP 800-53) by a qualified assessor.
- Signed audit records in place of hash-only seals.

## Current limitations
- The simulator is a transparent heuristic with fixed coefficients. It is not a trained or validated biological model. Its numbers must not be used to predict real outcomes.
- The audit seal is a hash, not a digital signature.
- PolicyGuard is a keyword and pattern filter, a first line of defense and not a complete safeguard. Its case-insensitive patterns can also block benign text.
- No benchmarks, scientific validation, security review, users, or pilots exist.
- No government endorsement or certification is claimed.
- Legacy scripts in the repository root (`crispr.ts`, `design-crispr.ts`) are outside the supported scope, are not wired to the simulator, and are scheduled for removal. Do not use them.

## Safety boundary
The supported framework (`src/`) operates on abstract metrics and proxy classes only. It does not generate or accept DNA/RNA sequences, guide designs, PAM searches, primers, donor templates, delivery parameters, or wet-lab protocols. It makes no health recommendations and no individual genomic predictions. Outputs are not suitable for clinical, research-design, or operational use.

## Quick start
```bash
npm install
npm run simulate   # sample simulation
npm run dev        # API on http://localhost:3000
npm run build      # type-check
curl http://localhost:3000/health
```

## API and data model
| Method | Path | Description |
|---|---|---|
| GET | `/health` | Service health |
| POST | `/v1/genome-sim/scenarios/run` | Run a scenario from abstract locus metrics |

Scenario fields: `id`, `editClass`, `editorFamily` (proxy values only), `targetWindow` (start and end offsets), and a `locus` with `id`, `organismClass`, `genomeBuildAlias`, `regionClass`, `chromatinAccessibility`, `sequenceComplexity`, `conservationScore`, and `repairContext`.

Result fields: `scenarioId`, `probabilities`, `scores`, `disposition`, `policy`, `seal`.

## Repository layout
| File | Role |
|---|---|
| `src/index.ts` | Types and sample run |
| `src/simulator.ts` | Scenario simulation and sealing |
| `src/policy.ts` | PolicyGuard |
| `src/server.ts` | HTTP interface |
| `Dockerfile (1)`, `docker-compose (1).yml`, `env.example` | Container and configuration files (duplicate-style names; to be cleaned up) |

## Roadmap
1. Tests for PolicyGuard and the simulator, including adversarial negative cases.
2. Remove legacy root-level scripts and clean up file names.
3. Replace hash-only seals with signed audit records.
4. Implement the governed agent roles above, with human approval gates.
5. Replace heuristic coefficients with a documented, validated model reviewed by domain scientists, and publish a model card.
6. Independent security review, then control mapping with a qualified assessor.

## Glossary
- **Digital twin:** a software model of a real process used to test scenarios safely.
- **Proxy class:** an abstract stand-in for an edit type, with no biological sequence detail.
- **Disposition:** the triage outcome of a run.
- **Seal:** a SHA-256 hash that makes later changes to a result detectable.
- **Dual-use:** knowledge or tools that could be used for both beneficial and harmful purposes.

## License
To be added.

## Contact
CodexImmortal: https://codeximmortal.com
