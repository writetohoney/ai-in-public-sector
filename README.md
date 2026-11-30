# AI in the Public Sector

### Understanding, Governing, and Deploying Artificial Intelligence in Government

**Honey Dacanay** · Professor of Practice, McMaster University School of Public Policy

---

Open course materials for a graduate seminar on artificial intelligence *in and for the public sector*. The course is designed for current and future public servants, policy leaders, and analysts who need to understand how AI systems actually work and how to govern and deploy them responsibly inside real government institutions. It blends technical fluency (no coding required), public-administration grounding, and hands-on work with AI tools.
 
> **Adapted with attribution.** The architecture and pedagogy of this course are modelled on [*Applied AI Systems and Governance* (PPG2012H)](https://github.com/jaxson/ai-policy-course) by Jaxson Khan, University of Toronto, Munk School of Global Affairs & Public Policy. It also draws on [Teaching Public Service in the Digital Age](https://www.teachingpublicservice.digital) for the digital-era government backbone: its competency framework, unit structure, and reading spine. See [`LICENSE.md`](https://github.com/writetohoney/ai-in-public-sector/blob/main/LICENSE).

## What's in this repo
 
- **[`syllabus.md`](./syllabus.md)** — the full course syllabus: schedule, readings, assignments, and policies
- **[`instructions/`](./instructions)** — the AI research custom instructions students paste into any AI tool to keep their use rigorous (verify sources, no fabrication)
- **[`ai-policy-agents/`](./ai-policy-agents)** — applied AI tools: instructor examples and student prototype agents (the final-project Track B)
- **[`assignments/`](./assignments)** — the briefing-note and final-project briefs
- **[`resources/`](./resources)** — the tensions ledger, the adaptive capacity diagnostic, a catalogue of governance models, and a consolidated reading list
- **[`formats/`](./formats)** — condensed and audience-adapted versions of the course (e.g. the political-staffer intensive)
## The course website

This repo also builds the course website with GitHub Pages (Jekyll). It is meant to live at `courses.honeydacanay.ca/ai-in-public-sector/`, alongside the other courses in the catalogue. To publish it: Settings → Pages → deploy from the `main` branch, root folder.

- `_layouts/default.html` and `assets/css/site.css` hold the page layout and the honeydacanay.ca stylesheet.
- `_data/sessions.yml` drives the home-page course map; `_data/readings.yml` and `_data/books.yml` drive the [reading list page](./readings.html). If you change a reading in the syllabus, change it there too.
- `_includes/diagrams/` holds one diagram per session, shown in the syllabus; `_includes/icons/` holds the session icons.

## Topics covered
 
- How modern AI works — machine learning and LLMs, explained without code
- What AI is for in government, and the limits of data
- The machinery of government: where AI gets made, bought, and funded
- Building, procuring, and modernizing public-sector AI — including Alberta's Velocity White Papers
- Data, automated decisions, and algorithmic harm
- Design, administrative burden, and the human in the loop
- Responsible AI: bias, equity, auditing, and assurance
- AI safety, frontier risk, and red-teaming for government
- Governing AI: domestic frameworks and comparative approaches (Taiwan, Alberta, EU, US, OECD)
- Overcoming barriers and leading AI change in government
## The throughline: holding the tensions
 
Every week pairs a capability with the governance tension it stresses — efficiency vs. equity, speed vs. accountability, the value of data vs. its capacity to harm, automation vs. the citizen's right to a human and contestable decision, sovereignty vs. openness. The course steers between two failure modes: the *hype* that adopts AI faster than it can be governed, and the *reflexive fear* that refuses to engage. Students keep a running [tensions ledger](./resources/tensions-ledger-template.md) — three lines a week on what is gained, what is risked, and who bears the cost.
 
## The takeaway: an adaptive capacity diagnostic
 
Most of what anyone learns about AI specifically will date. Running through the course is a working instrument that will not: students choose a real institution in Session 1 and assess it across seven dimensions of adaptive capacity — sensing, self-legibility, absorptive capacity, structural flexibility, acting under uncertainty, feedback and correction, and legitimacy. AI is the stress test, not the subject. By the end, students hold a complete assessment of a real institution and a sequenced set of interventions. See [`resources/adaptive-capacity-diagnostic.md`](./resources/adaptive-capacity-diagnostic.md).
 
## Formats
 
The full course is a graduate seminar, but the material is designed to be repackaged for other audiences and time constraints. See [`formats/`](./formats):
 
- **[Political-staffer intensive](./formats/political-staffers-intensive.md)** — a 3-half-day (or 2–3 full-day) version for ministerial, legislative, and campaign staff, reframed around advising an elected principal, using AI safely in fast-turnaround work, and managing the politics of government AI.
- **[Executive session](./formats/executive-session.md)** — a 90-minute guided self-assessment for senior leaders, who assess their own institution across the seven dimensions in the room and leave with the questions they could not answer.
> ⚠️ **Localize the jurisdiction-specific guidance before delivering.** Guidance on confidentiality, records and access-to-information, approved AI tools, and the national AI guides cited here is general and varies by jurisdiction and office. Adapt it to your own government's actual AI-use and records policy — this matters most in the staffer intensive's guardrails material, where a wrong assumption can get a principal burned.
 
## Instructor
 
Honey Dacanay, Professor of Practice — honey.dacanay@mcmaster.ca
 
McMaster University, School of Public Policy and Founding Contributor and Research Lead, [Teaching Public Service in the Digital Age](https://www.teachingpublicservice.digital)
 
## How these materials were made
 
These materials were developed with AI assistance (Anthropic's Claude), used for synthesis, drafting, and structuring across the source materials credited above. The course architecture, choice of themes and cases, pedagogical decisions, and final judgments are the author's.

This disclosure is deliberate. The course asks students to disclose and verify their own AI use (see the generative AI policy in [`syllabus.md`](./syllabus.md)); it would be incoherent not to model the same practice here.
 
## License
 
The original materials in this repository are licensed **CC BY 4.0** — share and adapt freely, including for your own teaching, with attribution. Cited readings and cases remain the property of their authors and publishers. See [`LICENSE`](./LICENSE).
