# CLAUDE.md

Instructions for Claude working in this repo. The section below is the current
direction. Where older instructions or docs in this repo conflict with it, this
section wins. That includes README.md, docs/BRIEF.md, docs/L2-REDESIGN.md, the fluted
redesign specs (palpera-fluted-redesign.md and related), and docs/HANDOFF.md on the
`fluted-wip` branch. Those describe the shelved consumer pod and fluted-glass site
and are kept for reference only.

The full plan of record is [docs/INDUSTRIAL-PLAN.md](docs/INDUSTRIAL-PLAN.md):
decisions, sensors, requirements, constraints, risks, next steps and the bench kit.

## Palpera: current direction (decided 28 Nov 2026)

- Palpera is now an industrial fatigue-safety product sold to employers, not a consumer
  wellness product. First market: opencast mining in India (haul truck and heavy-machine
  operators). Later: chemical, pharma, heavy industry, logistics.
- The consumer clip-on pod is shelved. Do not continue pod, pod case, pod colour,
  (PRODUCT)RED or fluted-glass consumer site work unless I ask.
- First product: Palpera's own safety-rated glasses with sensors in the front of the
  frame, in front of each eye (not side-on in the temples). One main board for both eyes
  (to be confirmed on the bench). Prescription lenses possible.
- Sensing: camera-free IR eyelid sensing, one per eye. No outward camera. v1 sensors:
  IR eyelid sensors, IMU, wear detection, ambient light, temperature and humidity.
- Features: fatigue alerts; worker-down alarm (fall detected, ~30 s countdown, cancel
  button on the frame, then alarm); heat-stress warnings to worker and supervisor;
  "not wearing" shown on the dashboard with no alarm.
- System: glasses alert within about a second (on-device, real time) -> in-cab unit
  (Bluetooth, loud alarm, relays data) -> supervisor dashboard. No iPhone-only design,
  no batched phone sync; operators need no phone.
- Wording: "fatigue aid", never "prevents accidents".
- Website: the live site is the old consumer version. Whether and when to rework it for
  industrial buyers is undecided. Don't redesign it until I say so.
- Hardware status: nothing built yet. Next step is the bench kit on XIAO nRF52840 boards.
- Before writing code or docs, confirm requirements with me; ask rather than guess.

## Repo notes

- The repo root is the live GitHub Pages site (plain HTML/CSS/JS, no build step).
  README.md describes its files. Leave the site, `preview/` and the pod/fluted tooling
  as they are unless asked.
