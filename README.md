# Reverse Engineer Anything — A Practical Guide

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Focus](https://img.shields.io/badge/focus-ethical%20analysis-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> A practical, ethical guide to understanding how software works.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

Reverse engineering is structured curiosity: observing a system from the outside, forming hypotheses about its insides, and testing them until the model in your head matches the behavior on screen. This handbook teaches that craft for learning, interoperability, debugging, and security research — within legal and ethical boundaries.

## Table of Contents

- [First Principles](#first-principles)
- [Legal and Ethical Boundaries](#legal-and-ethical-boundaries)
- [The Workflow](#the-workflow)
- [App Behavior Analysis](#app-behavior-analysis)
- [API Observation](#api-observation)
- [Binary Basics](#binary-basics)
- [File-Format Analysis](#file-format-analysis)
- [Network Traffic Basics](#network-traffic-basics)
- [Tool Categories](#tool-categories)
- [Report Template](#report-template)
- [Practice Projects](#practice-projects)
- [Contributing](#contributing)
- [License](#license)

## First Principles

1. **Observe before you intervene.** Behavior first, internals later.
2. **Change one variable at a time.** Otherwise you learn nothing.
3. **Write hypotheses down.** Memory edits itself; notes do not.
4. **Prefer black-box methods.** They are safer and usually enough.
5. **Stop at the boundary.** Curiosity never overrides permission.

| Mindset | Question it asks |
|---|---|
| Scientist | What would I expect to see if my model is right? |
| Detective | What evidence would separate two explanations? |
| Engineer | What is the smallest test that decides it? |
| Ethicist | Am I allowed to run this test at all? |

## Legal and Ethical Boundaries

Rules vary by country and contract. This is orientation, not legal advice.

- [ ] Analyze software you own or have written permission to test
- [ ] Respect terms of service and license restrictions
- [ ] Never access other people's accounts, data, or devices
- [ ] Do not bypass paywalls, licensing, or access controls
- [ ] Do not redistribute proprietary code or assets you uncover
- [ ] Report security flaws responsibly to the vendor first
- [ ] Keep personal data out of your notes and reports

### Green, Yellow, Red

| Zone | Examples |
|---|---|
| Green | Your own apps, open-source code, CTF challenges, documented APIs |
| Yellow | Interoperability research, your employer's systems with approval |
| Red | Cracking licenses, scraping against terms, probing systems you do not own |

When in doubt, ask permission in writing or choose a different target.

## The Workflow

| Step | Action | Output |
|---|---|---|
| 1. Define | State the exact question | One-sentence goal |
| 2. Scope | Confirm permission and limits | Written boundaries |
| 3. Observe | Use the product normally, take notes | Behavior log |
| 4. Hypothesize | Model how it might work | Diagram or list |
| 5. Test | Probe one variable at a time | Evidence for/against |
| 6. Refine | Update the model | Revised diagram |
| 7. Report | Write findings clearly | Report (template below) |

## App Behavior Analysis

Start with the surface every user sees.

- Map every screen, menu, and setting
- Note defaults: what is pre-selected and why that matters
- Try empty, huge, and malformed inputs in your own data
- Watch what happens offline, on slow networks, and on restart
- Record error messages verbatim; they leak architecture clues
- Check what files the app creates in folders you control

| Observation | Possible meaning |
|---|---|
| Instant results offline | Local cache or embedded data |
| Spinner on every action | Server round-trip per action |
| Settings survive reinstall | Cloud-synced preferences |
| Identical errors everywhere | Shared validation layer |

## API Observation

For APIs you are authorized to use, the network panel of your browser is a textbook.

- [ ] List endpoints your own session calls
- [ ] Note methods: reads vs writes
- [ ] Read request and response shapes, not other users' data
- [ ] Observe pagination, sorting, and filtering parameters
- [ ] Note status codes and error formats
- [ ] Respect rate limits; never hammer an endpoint

| Pattern | What it suggests |
|---|---|
| Cursor pagination | Large, changing datasets |
| Versioned paths | Public or long-lived API |
| Signed URLs | Expiring, permissioned downloads |
| Webhooks | Event-driven integrations |

Never use credentials, tokens, or endpoints you were not given. Observing your own traffic is learning; using someone else's access is not.

## Binary Basics

When source is unavailable and analysis is permitted, binaries still tell a story.

Core vocabulary:

| Term | Meaning |
|---|---|
| Executable format | Container describing code and data sections |
| Symbol | A named function or variable, if not stripped |
| String | Readable text embedded in the file |
| Import | A library function the program calls |
| Disassembly | Machine code translated to assembly |
| Decompilation | Assembly lifted toward readable pseudocode |

Beginner sequence:

1. Identify the file type and architecture.
2. Extract readable strings and categorize them.
3. List imported libraries to guess capabilities.
4. Find the entry point and follow the main flow.
5. Rename functions as you understand them.
6. Validate guesses by running the program in a sandbox.

Practice only on binaries you wrote, open-source builds, or challenge files made for analysis.

## File-Format Analysis

Unknown files are puzzles with structure.

- [ ] Check the magic bytes at the start of the file
- [ ] Compare two files that differ by one known change
- [ ] Look for length fields before variable data
- [ ] Spot repeated patterns: headers, footers, records
- [ ] Try decompression on suspicious high-entropy regions
- [ ] Write a tiny parser and test it against many samples

| Clue | Likely structure |
|---|---|
| Fixed-size chunks | Records or frames |
| Length prefix + data | Strings or nested blocks |
| Checksum at end | Integrity verification |
| Text keys with values | Config or metadata format |

## Network Traffic Basics

Understand your own traffic; never intercept anyone else's.

| Concept | Why it matters |
|---|---|
| DNS | Which services the app depends on |
| TLS | Content is encrypted; metadata still teaches |
| HTTP methods | Reads vs mutations |
| Status codes | Success, auth, and failure paths |
| Caching headers | What is stored and for how long |
| WebSockets | Real-time features and presence |

Healthy habits: test on your own network, keep captures private, delete captures when done, and never publish tokens or personal data.

## Tool Categories

Choose categories, then pick a well-known tool in each.

| Category | Purpose |
|---|---|
| Hex editor | Inspect raw bytes |
| Strings extractor | Surface embedded text |
| Disassembler | Read machine code structure |
| Debugger | Watch execution step by step |
| Proxy (own traffic) | Inspect your API calls |
| Packet capture | Understand protocols on your network |
| Sandbox / VM | Run untrusted samples safely |
| Note-taking | Hypotheses, evidence, timelines |

A small toolkit used deeply beats a large one used shallowly.

## Report Template

Copy this structure for every investigation.

```markdown
# Investigation: <question>
Date:
Target and version:
Permission basis:

## Summary
One paragraph: what you learned.

## Method
Steps taken, in order.

## Evidence
Observations, screenshots, logs (no secrets).

## Model
How you believe the system works, with a diagram.

## Open Questions
What remains unknown and how you would test it.

## Risks and Ethics
Boundaries respected, data handled, disclosure steps.
```

## Practice Projects

| Project | Skill trained |
|---|---|
| Document an undocumented setting in an app you own | Behavior analysis |
| Map the API calls of your own web app | API observation |
| Parse a file format you designed, then a simple real one | Format analysis |
| Compile a tiny program and find its strings and imports | Binary basics |
| Capture your own device's traffic on your network | Network basics |
| Write a full report on any project above | Communication |

### 4-Week Starter Plan

| Week | Focus |
|---|---|
| 1 | Behavior analysis and note-taking |
| 2 | API observation on your own projects |
| 3 | File formats and hex editing |
| 4 | Binary basics in a sandbox plus a report |

## Contributing

Improvements are welcome: clearer explanations, safer practice projects, better checklists. Contributions must stay ethical and legal — no instructions for bypassing protections, accessing others' data, or violating terms of service. Write everything in your own words.

## License

Released under the MIT License. Learn from it, teach from it, and share it with attribution.
