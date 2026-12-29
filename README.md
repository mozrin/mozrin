![Engineering with intent — James Hunter, AI-first engineering and software architecture](./profile-banner.svg)

# James Hunter
**AI-first software engineer & architect** · **40+ years of engineering experience**

I build reliable software, solve difficult technical problems and help teams get real value from AI. My experience spans enterprise architecture at IBM, commercial software development, independent consulting and executive operations. I’m comfortable moving from a business problem to the architecture and down into the implementation.

Globally mobile and available for remote work in any time zone, including focused consulting, short implementation projects, hands-on development and longer-term engineering leadership.

**[Download my résumé (PDF)](./James-Hunter-Resume.pdf)** · [Email](mailto:mozrin@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mozrin/) · [X](https://x.com/mozrin)

[Public work](#selected-engineering-work) · [Engineering method](#my-approach-to-ai-native-engineering) · [Technology map](#technology-map) · [Work with me](#work-with-me)

---

## Selected engineering work

### 01 / [API Contract Inspector](https://github.com/mozrin/api-contract-inspector)
**Released · v0.1.2 (Twiki)** · `PHP` `Laravel` `OpenAPI 3.1` `Contract verification`

Compare two API contracts, identify affected clients, and reproduce a breaking request. The locally verified demonstration generates the same client test for an optional-property change: **HTTP 201 on the baseline, 400 on the candidate** with a type error at `/priority`. The annotation-only false-positive correction is separately demonstrated. These are disposable synthetic HTTP fixtures; real API CI adoption is the next milestone.

**Inspect or reproduce:** [72-second walkthrough](https://github.com/mozrin/api-contract-inspector/blob/0.1.2/assets/reviewer-walkthrough.gif) · [Reproduce the proof](https://github.com/mozrin/api-contract-inspector/blob/0.1.2/docs/Reviewer-walkthrough.md) · [Quickstart wiki](https://github.com/mozrin/api-contract-inspector/wiki/Quickstart) · [Regression PR #10](https://github.com/mozrin/api-contract-inspector/pull/10) · [Release 0.1.2](https://github.com/mozrin/api-contract-inspector/releases/tag/0.1.2)

### 02 / [GeoLookup](https://github.com/mozrin/geolookup)
**Released · v0.9.0 (Leif)** · `PHP` `Laravel` `SQLite / FTS5` `Geospatial lookup`

Local administrative location lookup without requiring a hosted geocoding service: type-ahead name and postal searches, variable-depth country hierarchies, and coordinate-to-boundary lookup with polygon containment (including holes and antimeridian handling). The PHP package retains the Composer identity `moztopia/geolookup`; an optional HTTP API exposes an OpenAPI contract. National data packs and an automated installer are not yet shipped.

**Inspect or build:** [Source and release](https://github.com/mozrin/geolookup/tree/0.9.0) · [Documentation wiki](https://github.com/mozrin/geolookup/wiki) · [Project website](https://geolookup.mozrin.com)

### 03 / [Blackclaw](https://github.com/mozrin/blackclaw)
**In progress** · `OpenAPI` `SDK generation` `Contract verification`

Read-only SDKs for public Daybreak game data, derived from one shared API contract. The engineering evidence is the design, the generation and verification process, and the explicit coverage boundaries.

**Inspect the evidence:** [API contract](https://github.com/mozrin/blackclaw/blob/develop/openapi/census.yaml) · [Generation and verification](https://github.com/mozrin/blackclaw/blob/fcc4d30973274d920d2b46b15133228756de1636/openapi/README.md) · [Coverage and limitations](https://github.com/mozrin/blackclaw/blob/develop/openapi/COVERAGE.md)

### 04 / [TESS Candidate Finder](https://github.com/mozrin/tess-candidate-finder)
**Released · v1.0.1** · `Python` `Scientific computing` `Reproducible validation`

Screens real TESS light curves for periodic transit-like signals. **10/10 published periods recovered** in the documented confirmed-planet validation set. Candidate signals require independent follow-up; they are not confirmed discoveries.

**Reproduce the work:** [Workflow and validation](https://github.com/mozrin/tess-candidate-finder/blob/main/README.md) · [Make targets](https://github.com/mozrin/tess-candidate-finder/blob/main/Makefile) · [Limitations](https://github.com/mozrin/tess-candidate-finder/blob/main/docs/en/limitations.md)

### 05 / [Universal Timestamp](https://github.com/mozrin/universal_timestamp)
**MIT-licensed** · `C` `Systems programming` `Portable libraries`

A cross-platform UTC timestamp library with nanosecond precision and **zero runtime dependencies**. The interface, implementation and tests are available to inspect.

**Inspect or build:** [API and build guide](https://github.com/mozrin/universal_timestamp/blob/main/README.md) · [Specification](https://github.com/mozrin/universal_timestamp/blob/main/wiki-to-copy/specification.md) · [Tests](https://github.com/mozrin/universal_timestamp/tree/main/test)

---

## My approach to AI-native engineering

I use AI coding agents as engineering collaborators. My responsibility is to define the architecture, establish acceptance criteria and review the evidence before accepting the result.

| Phase | What I expect |
| --- | --- |
| **Design** | A clear problem, explicit architecture and acceptance criteria. |
| **Build** | Focused changes against defined contracts, with decisions recorded alongside code. |
| **Verify** | Reproducible checks, reviewed results and honest coverage boundaries. |

Blackclaw illustrates this approach publicly: [contract](https://github.com/mozrin/blackclaw/blob/develop/openapi/census.yaml) → [generators and fixture verification](https://github.com/mozrin/blackclaw/blob/fcc4d30973274d920d2b46b15133228756de1636/openapi/README.md) → [documented coverage](https://github.com/mozrin/blackclaw/blob/develop/openapi/COVERAGE.md). I care about making the work repeatable, not generating code for its own sake.

## Technology map

I choose tools to fit the problem. Here is how my engineering toolkit breaks down by responsibility.

| Domain | Core technologies |
| --- | --- |
| **Application architecture** | `PHP` `Laravel 11–13` `Flutter` `Dart` `JavaScript` `TypeScript` `React` |
| **Systems & data** | `C` `Python` `SQL` `MySQL` `MariaDB` `PostgreSQL` `Redis` |
| **Interfaces & integration** | `REST` `OpenAPI` `API-first design` |
| **AI & delivery** | `AI agent workflows` `Automated tests` `Code review` `Git` `GitHub` |
| **Infrastructure** | `Linux` `Docker` `Cloudflare` |

### Where I can help

- Architecture and modernization of business systems; troubleshooting difficult application, data and infrastructure problems.
- Hands-on development of web, mobile and cross-platform software.
- AI-native engineering workflows, technical leadership and stakeholder collaboration.
- Consulting and coaching, from the first conversation through implementation and handoff.

## Work with me

I enjoy solving real problems. If you need someone who brings experienced engineering judgment and still gets hands-on, I’m happy to talk.

**[Email me about an opportunity](mailto:mozrin@gmail.com)** · [Download my résumé](./James-Hunter-Resume.pdf)
