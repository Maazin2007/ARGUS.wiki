# ARGUS — Autonomous Crew Medical Console

**NASA Space Apps Challenge 2026 · Team SpaceRangers · Apache 2.0**

> ARGUS is a hackathon software prototype evaluated on simulated data. It is not a medical device, does not diagnose illness, gives no medication or dosing advice, and has not been clinically validated.

## Quick links

| Resource | Link |
|---|---|
| Live web console | [argus-delta-gules.vercel.app](https://argus-delta-gules.vercel.app/) |
| Final pitch deck, PDF | [View in browser](https://github.com/Maazin2007/ARGUS/blob/presentation/presentations/ARGUS%20%E2%80%94%20Space%20Apps%202026%20Pitch.pdf) |
| Final pitch deck, editable PowerPoint | [Download `.pptx`](https://github.com/Maazin2007/ARGUS/raw/presentation/presentations/ARGUS%20%E2%80%94%20Space%20Apps%202026%20Pitch.pptx) |
| Source repository | [Maazin2007/ARGUS](https://github.com/Maazin2007/ARGUS) |
| Evaluation protocol | [EVALUATION.md](https://github.com/Maazin2007/ARGUS/blob/main/plan/EVALUATION.md) |
| Evaluation results | [Scenario summary](https://github.com/Maazin2007/ARGUS/blob/main/results/summary.md) · [Fever trace](https://github.com/Maazin2007/ARGUS/blob/main/results/fever.md) · [Sensitivity grid](https://github.com/Maazin2007/ARGUS/blob/main/results/sensitivity.md) |

## The mission problem

> **On the way to Mars, the doctor is minutes away in each direction. ARGUS is for that gap.**

Crewmembers may need to understand a reading and begin a response before Earth can reply. A one-way crewed-Mars communication delay varies with trajectory and can reach roughly 22 minutes. [NASA Technical Report 20220013418](https://ntrs.nasa.gov/citations/20220013418)

ARGUS is a browser-based prototype for that workflow. It accepts a health reading, applies visible configured rules, explains the result, provides source-labelled guidance, records emergency steps, and prepares a structured handover for the Crew Medical Officer or ground team.

The prototype also explores a second problem: Earth reference ranges may not describe some changes observed during long-duration spaceflight. It therefore distinguishes a fixed critical threshold from a reference range that can be adjusted for selected mission contexts. This demonstrates an engineering approach; it does not establish a clinically validated Mars-health protocol.

## Solution overview

### Shared crew console

ARGUS models one console used by five fictional crew roles: Commander, Pilot, two Mission Specialists, and Crew Medical Officer.

- Each person selects their crew profile before using the console.
- Profiles have separate browser-local readings and check-ins.
- The crew overview ordinarily shows a status word and last-reading day rather than numerical readings.
- Emergency mode can show a patient's rescue vitals. Opening a full record is logged in the interface.

This is an interface-level privacy pattern for the demo. It is not authentication, encryption, a tamper-resistant audit trail, or a complete medical-record access-control system.

### Six indicators and structured data

| Indicator | Current context in the prototype | Unit |
|---|---|---|
| Heart rate | Resting | bpm |
| Body temperature | Resting | °C |
| Blood pressure | Resting, evaluated as systolic and diastolic values | mmHg |
| Blood glucose | Fasting or after a meal | mg/dL |
| Sleep duration | Overnight | h |
| Mood | Self-rating | 1–5 |

Each check-in also includes an overall self-rating. It is separate from the mood indicator and can prompt a review if how someone feels conflicts with available readings.

A reading is a structured record containing its indicator, value or blood-pressure pair, unit, timestamp, context, mission day, environment, simulation flag, and provenance. ARGUS does not train a medical model or analyse unstructured clinical notes.

### Check-in and device import

Users enter readings one step at a time, with measurement help, or import supported CSV or JSON files. Imported rows use a defined schema with fields including `timestamp`, `indicator`, `context`, `value`, `systolic`, and `diastolic`.

The importer applies the same numeric checks as typed entry and checks supported indicators and contexts, explicit time zones, mission dates, duplicate identifiers, and a 500-row demo cap. Mood is entered through check-in because it is a self-rating.

File import is not live sensor integration. A real connection would require device protocols, calibration, clock and unit handling, connection-loss behaviour, and hardware testing.

### Explainable statuses

Every status is displayed as a word, symbol, colour, and plain-language reason.

| Status | Meaning in ARGUS |
|---|---|
| **Within range** | No configured check fired for the assessed reading. This does not establish that the person is healthy. |
| **Needs review** | A configured reference-range or sustained-baseline check fired. This does not diagnose a condition. |
| **Critical** | A configured fixed critical limit fired. |
| **Unknown** | The available supported data or rules do not support a current assessment, such as when a reading is missing, stale, or has an unsupported context. |

## Rule engine

`getStatus` in `src/lib/status.ts` applies rules in this order:

1. Is there a matching configured rule and is the reading current enough to assess?
2. Does it cross a configured fixed critical limit?
3. Does the rule have a reference range?
4. Is it outside the adjusted reference range?
5. Is it the third consecutive reading outside an enabled personal baseline?
6. Otherwise, return Within range.

Blood-pressure components are evaluated independently; the more severe result is returned.

### Environment and mission-day adjustment

For selected rules, ARGUS uses the transparent demo calculation:

`adjusted boundary = Earth boundary + shift × min(mission day / ramp days, 1)`

Only the boundary in the direction of the shift moves. Configured critical limits do not move.

The temperature adjustment is informed by Stahn et al. (2017), and the blood-pressure adjustment by Norsk et al. (2015). The linear ramp, Mars-transit application, and several values are labelled demo parameters because those publications do not validate a universal Mars range or every measurement method.

### Personal baseline

For indicators with baseline support, ARGUS derives a personal band using the median and median absolute deviation (MAD). This reduces the influence of an isolated extreme value compared with a simple average.

The current demo settings require at least five accepted prior readings, consider at most ten recent readings in a fourteen-day window, and flag three consecutive departures from the band. These are engineering demo parameters, not clinically validated operating rules. Sleep duration and mood currently have neither a spaceflight adjustment nor a personal baseline.

## Guidance, handover, and emergency mode

### Indicator guidance

Each indicator page includes a trend chart and a five-part reference card:

1. How to measure
2. Why it matters
3. What spaceflight may change
4. What the user can do
5. When to escalate

Every medical number or instruction is intended to have an opened source or an explicit `demo parameter` / `Demo copy` label. Source labels provide traceability; they do not establish clinical appropriateness by themselves.

### Seven-day handover

The handover page assembles available readings, non-green statuses, explanations, and recent self-ratings over seven mission days. It can prepare printable output or a JSON packet for copying or export.

ARGUS prepares information for a handover. It does not implement spacecraft communications, a ground receiver, delivery acknowledgement, or proof that a report was sent.

### Emergency workflow

Emergency mode uses a short, source-labelled question-and-instruction tree for a crewmember who is unwell or has collapsed. It records answers and timing as an action log. The tree identifies publication-backed content as `Published` and team-written material as `Demo copy`.

The microgravity CPR branch references Hinkelbein et al. (2020). The app deliberately does not add a CPR rate, depth, or medication instruction from memory. It also states that the guideline covers weightlessness and that CPR has not been performed on a person during spaceflight.

Recording **DONE** means the listed action was recorded as completed. It does not mean the emergency is resolved. An **UNABLE** answer means that the action was not completed and must remain visible in the handover log.

Emergency content is not a complete medical protocol. Durable emergency-session recovery after browser refresh and robust failure isolation require further work.

## Architecture and data flow

ARGUS uses Next.js, React, and TypeScript. It has no deployed application API server or database. Demo records are stored in browser local storage; Vercel hosts the web application.

```mermaid
flowchart LR
  INPUT[Manual check-in or CSV/JSON import] --> VALIDATE[Entry and import validation]
  VALIDATE --> ENGINE[getStatus, baseline and rules]
  ENGINE --> UI[Dashboard, check-in and indicator screens]
  ENGINE --> HANDOVER[Seven-day handover packet]
  CREW[Crew board] --> EMERGENCY[Emergency decision tree and action log]
  INPUT --> STORAGE[Browser local storage]
  STORAGE --> ENGINE
```

| Layer | Responsibility |
|---|---|
| `src/app/` and `src/components/` | Routes, screens, charts, body map and controls |
| `src/lib/` | Validation, status rules, baselines, storage, imports, handover and emergency logic |
| `src/data/` | Source-labelled rules, guidance, crew configuration, environments, emergency content, and seeded data |
| `scripts/` and `results/` | Deterministic data generation and simulated-evaluation outputs |
| `tests/` | Logic, data, emergency-routing and evaluation-regression checks |

Browser-local storage avoids sending health records to a project database, but it can be unavailable, cleared, corrupted, or accessed by a person using the same browser profile. It should not be described as encrypted or as a complete privacy solution.

## Routes

| Screen | Route | Purpose |
|---|---|---|
| Dashboard | `/` | Crew overview, six indicators, trends, body map and environment selection |
| Check-in and import | `/check-in` | Step-by-step entry, measurement help, and CSV/JSON import |
| Indicator detail | `/indicator/[id]` | Trend chart, ranges, baseline, and source-labelled guidance |
| Handover report | `/handover` | Seven-day summary and JSON handover packet |
| Emergency | `/emergency` | Patient/responder selection, rescue vitals, action log, and emergency-message preparation |
| Alert test | `/alerts` | Simulated scenario results generated through the production status engine |

## Simulated evaluation

ARGUS evaluates three rule configurations through the same `getStatus` function used by the dashboard:

| Method | Environment | Earlier reading history |
|---|---|---|
| Earth range only | Earth | None |
| Adjusted range | Scenario environment | None |
| Adjusted range and baseline | Scenario environment | Earlier scenario readings |

Five simulated scenarios run with one frozen seed and 100 deterministic seeds each: slow-onset fever, one odd reading, sudden spike, creeping sleep debt, and falling mood. A pre-registered sensitivity grid adds 20 settings with 100 seeds per setting, for 2,000 additional runs.

### Slow-onset fever example

The frozen fever scenario assumes thirty ordinary Mars-transit days followed by a gradual temperature rise.

| Method | False amber alerts before onset | First amber after onset | First critical after onset |
|---|---:|---:|---:|
| Earth range only | 30 | Day 0 | Day 7 |
| Adjusted range | 0 | Day 5 | Day 7 |
| Adjusted range plus baseline | 0 | Day 3 | Day 7 |

Across 100 fever seeds, mean first amber was 5.3 days for adjusted range and 3.84 days for adjusted range plus baseline. The Earth-only method was already amber in the scenario's ordinary period, so its earlier alert does not distinguish fever onset.

The results show reproducible software behaviour under team-selected assumptions. They do **not** establish clinical sensitivity, specificity, patient outcomes, or real-world false-alert rates. The adjusted methods leave early simulated fever readings green, and the sensitivity results identify very slow fever patterns as a weak case.

The fever scenario and its expectations were committed before its evaluator. The sensitivity grid was also committed before its runner. The other four scenario expectations were committed with their results, so they are reported transparently but are not presented as pre-registered evidence.

## Research and provenance

| Source | Use in ARGUS |
|---|---|
| [NASA Human Research Program risks](https://www.nasa.gov/hrp/risks/) | Background for spaceflight effects in guidance cards |
| [Stahn et al. 2017](https://doi.org/10.1038/s41598-017-15560-w) | Temperature-shift research informing the prototype adjustment |
| [Norsk et al. 2015](https://doi.org/10.1113/jphysiol.2014.284869) | Ambulatory blood-pressure research informing the prototype adjustment |
| [Hinkelbein et al. 2020](https://doi.org/10.1186/s13049-020-00793-y) | Microgravity CPR methods and electrical-isolation guidance |
| American Heart Association, NIDDK, CDC, and other sources | Selected indicator ranges and guidance, recorded in the source register |

The full [source register](https://github.com/Maazin2007/ARGUS/blob/main/plan/SOURCES.md) identifies each configured source and every explicit demo parameter.

## Safety boundaries and current limitations

ARGUS does not diagnose, prescribe medication, or replace trained judgement. Green means no configured rule fired for the assessed reading; it does not mean every health risk is absent.

- All demonstration profiles, histories, and evaluation scenarios are simulated.
- The tests check specified software behaviour, data structure, labels, and routing. They do not clinically validate thresholds or guidance.
- Source presence is checked automatically, but human review is required to decide whether a source supports a particular use.
- Input validation handles supported typed and imported values. Broader runtime handling of malformed or corrupted stored data needs further hardening.
- Local storage has no durable backup, recovery, or full access-control model.
- The system prepares messages and handovers but does not transmit them.
- The emergency tree is intentionally limited and contains clearly labelled `Demo copy` content.

## Next steps

1. Have clinicians and flight-medicine specialists review thresholds, contexts, and guidance.
2. Define a pre-registered evaluation using suitable research or analogue data, with clearly scoped questions.
3. Extend evaluation of slow changes and add a pre-registered “first warning” metric that treats an amber or red result as a warning.
4. Test the workflow with representative users under simulated time pressure and communication delay.
5. Harden invalid-data handling, storage recovery, emergency-session persistence, and offline deployment behaviour.
6. Validate any future hardware integration, identity/access model, and communications interface on the target operational environment.

## Run locally

```bash
git clone https://github.com/Maazin2007/ARGUS.git
cd ARGUS
npm install
npm run dev
```

| Command | Purpose |
|---|---|
| `npm run dev` | Run the local development server |
| `npm test` | Run the test suite |
| `npm run lint` | Check style and common errors |
| `npm run build` | Build the production application |
| `npm run generate` | Regenerate seeded demo data |
| `npm run evaluate` | Regenerate simulated-evaluation results |

Before changing rules or data, run `npm run lint`, `npm test`, and `npm run build`. Generated result files should be regenerated by scripts rather than edited manually.

## Team and disclosure

**Team SpaceRangers:** Shail, Ihsan, Arnav, Angad, Maazin, and James.

The project’s [coding standards](https://github.com/Maazin2007/ARGUS/blob/main/plan/CODING_STANDARDS.md), [AI-use log](https://github.com/Maazin2007/ARGUS/blob/main/plan/AI_USE.md), and [pitch materials](https://github.com/Maazin2007/ARGUS/tree/presentation/presentations) provide further detail.
