# agentic-framework-research

Research companion to
[agentic-framework-skills](https://github.com/agentic-framework-skills): the papers behind the
executable engines, published as open-source LaTeX with arXiv + Zenodo distribution.
[Jean Machuca](https://github.com/jeanmachuca) · ORCID
[0009-0004-9924-2911](https://orcid.org/0009-0004-9924-2911)

## Papers

| Repository | Paper | Code representation | Status |
|---|---|---|---|
| **[drl-ai-orchestration](https://github.com/agentic-framework-research/drl-ai-orchestration)** | *Orchestrator Engine OSM V6: A Deterministic, Self-Healing State Machine Architecture for Enterprise LLM Intent Routing* — deterministic graph routing, additive sentiment scaling, stateless horizon persistence, and zero-trust asynchronous healing for LLM agents. | [OSMv6 Orchestrator Engine](https://github.com/agentic-framework-skills/OSMv6) (agentic-framework-skills org) | arXiv preprint: pending submission · Zenodo DOI: [10.5281/zenodo.21961758](https://doi.org/10.5281/zenodo.21961758) · PDF built by CI on every push/PR |

Every paper repository carries:

- arXiv-ready LaTeX source (`paper/main.tex`, `paper/references.bib`)
- `CITATION.cff` metadata for GitHub's "Cite this repository" widget
- Dual licensing: **MIT** for source code / LaTeX / figures / CI, **CC-BY-4.0** for paper text
- CI that builds the PDF and the arXiv submission tarball, and a SemVer-tag release workflow that
  archives each release to Zenodo for a citable DOI

## Citing the research

Prefer the **Zenodo DOI** of an archived release; a preprint is also on **arXiv**. Each paper
repository's `CITATION.cff` is the authoritative citation record.

## Sibling organization

[agentic-framework-skills](https://github.com/agentic-framework-skills) hosts the executable
counterparts — agent-agnostic skills loadable via `npx skills`. Papers here explain and formalize
what those engines do; skills there are what you run.

## License

Paper text is CC-BY-4.0; everything else follows each repository's `LICENSE` (MIT). See each
repository for details.

## Sponsor

This research is open and free. If it helps your work, consider sponsoring the author:
https://github.com/sponsors/jeanmachuca
