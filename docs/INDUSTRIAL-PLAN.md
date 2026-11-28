# Palpera: move to industrial fatigue safety (India)

Agreed with TJ on 28 November 2026. This doc replaces the consumer wellness direction as the plan of record. Where it conflicts with an older Palpera doc, this one wins. Nothing here has been tested and no hardware has been built yet.

Status labels: **Decided** (settled with TJ), **Assumed** (a working guess, to be confirmed), **Open** (no answer yet).

## 1. Why the change

- The consumer wellness version has been tried by a better-equipped company and failed. JINS MEME (blink and eye-movement glasses, about ¥19,800 with lenses, sold through JINS's own stores) ended consumer sales in March 2024 and now sells only to businesses.
- Blink data has no clear use for a consumer, so people stop wearing the device after a few weeks. In jobs where fatigue causes costly or deadly incidents, an employer pays to prevent it.
- The direct incumbent, Optalert (Australia), has sold IR blink-sensing drowsiness glasses to mining and trucking for over 15 years. That proves both the sensing method and that companies will pay. Palpera's opening is price and fit for India, not new technology.

## 2. Decisions

| # | Decision | Status |
|---|---|---|
| 1 | Palpera is an industrial fatigue-safety product, sold to employers, not a consumer wellness product. | Decided |
| 2 | First country: India. Other countries come later. | Decided |
| 3 | First market: mining, i.e. haul truck and heavy-machine operators. | Decided |
| 4 | Next markets after mining: chemical plants, pharma, heavy industry (steel, cement, power), and logistics fleets. | Decided |
| 5 | The consumer clip-on pod is shelved. No more pod, pod case or consumer website design work for now. | Decided |
| 6 | First product: Palpera's own safety-rated frames with the sensors built in. Prescription lenses possible. | Decided |
| 7 | Alert chain: instant alert on the glasses (vibration or beep), an alarm in the cab, and a supervisor dashboard in the control room. | Decided |
| 8 | Sensing stays camera-free IR, one sensor per eye. An inward camera is a fallback only if IR fails on the bench. No outward camera. | Decided |
| 9 | v1 sensor set: IR eyelid sensors, motion sensor (IMU), wear detection, ambient light sensor, temperature and humidity sensor. See section 4. | Decided |
| 10 | Three things to sell: fatigue alerts, worker-down alarms, heat-stress warnings. | Decided |
| 11 | Worker-down alarm uses a countdown with a cancel button on the frame (section 4). | Decided |
| 12 | Heat warnings go to both the worker and the supervisor. "Not wearing" shows on the dashboard without an alarm. | Decided |
| 13 | Eyelid sensors sit in the front of the frame, in front of the eye (low on the rim or on the nose-pad arms, aimed up at the eyelid), not side-on in the temples. The passive-front platform rule is dropped for the safety product. | Decided |
| 14 | One main board drives both eyes, with a flex cable through each hinge to the battery side. | Assumed; confirm on the bench |

## 3. Earlier decisions this overrides

| Earlier decision | Now |
|---|---|
| Wellness product only; clinical version years later | Safety product. Accuracy has to be measured and proven. Wording is still "fatigue aid", never "prevents accidents" (see section 8). |
| Nudges via iPhone, may lag about a minute | Alert on the glasses within about a second of detection. Exact limit Open; set from bench data. |
| Data sent to the phone in batches | Detection runs on the glasses in real time. Data goes to the in-cab unit and dashboard. |
| iPhone only | The operator needs no phone. The in-cab unit is the link. Android/iOS apps for supervisors are Open. |
| Data stays on the phone | Data goes to the employer's dashboard, with worker consent and DPDP Act compliance. |
| Clip-on pod leads; frames come later | Own safety frames lead. Pod shelved. |
| Passive front with no electronics, so many fashion fronts share one pair of temples | One safety-frame design. The front carries the eyelid sensors and wiring. |
| Sensors side-on in the temple or end piece | Sensors in front of the eye. |
| Each side independent, with its own radio and battery | One main board for both eyes (assumed). |
| Slim and fashionable first ("not chunky") | Rugged, sealed and comfortable under a hard hat first; weight still matters, compared against safety glasses |
| Blinks only, no other sensing | Blinks plus head motion, wear, light, and temperature and humidity. |
| Pod colours, (PRODUCT)RED, fluted-glass consumer site | On hold. Buyers judge on proof, price per worker and support. |
| Target user: screen workers and students | Target user: mine equipment operators. The buyer is the mine's safety and operations management. |

What survives from the podless frame platform doc: camera-free IR, one sensor per eye; an nRF52840-class chip on a pre-certified Bluetooth module; the first custom board designed by TJ; spring-pin charging in a case; no open port; bench testing before any board design. The sensor position tests survive but now compare front positions (section 9).

## 4. Sensors and features (v1)

### Sensor set

| Sensor | What it measures | What it's for | Status |
|---|---|---|---|
| IR emitter and detector, one per eye, in the front of the frame | Eyelid closure duration, closure speed, blink rate, partial blinks | Fatigue detection | Decided |
| Motion sensor (IMU) | Head nod, head drop, falls, hard impacts | Second fatigue signal to cut false alarms; worker-down alarm | Decided |
| Wear detection (IR proximity or touch, at nose pad or temple) | Whether the glasses are on the face | "Not wearing" status; stops a removed pair looking like an alert worker; lets the glasses sleep when off | Decided; sensor type Open |
| Ambient light sensor | Sunlight and glare level | Lets firmware correct for sunlight swamping the IR signal in opencast mines | Decided |
| Temperature and humidity sensor | Air temperature and humidity around the worker | Heat-stress warnings | Decided |

### Features

**Fatigue alert.** Eyelid signals combined with head motion. Alert on the glasses, alarm in the cab, event on the dashboard. Decided.

**Worker-down alarm.** Decided:
1. The motion sensor detects a fall or hard impact.
2. The glasses beep and vibrate for a countdown (about 30 seconds; exact time Open).
3. The worker presses a button on the frame to cancel.
4. If not cancelled, the in-cab alarm sounds and the supervisor dashboard raises an alert.

This needs a physical button on the frame that works with gloves and can't be pressed by accident. Button position and design: Open.

**Heat-stress warning.** Decided: a gentle alert on the glasses telling the worker to rest and drink water, plus a flag on the dashboard. The heat index thresholds come from Indian occupational heat guidance and mine practice. Open; do not guess them.

**Not-wearing status.** Decided: shown live on the dashboard and in shift reports. No alarm to the supervisor, so the product feels protective, not policing.

### Bench-test later, then decide

| Sensor | Gives | Catch |
|---|---|---|
| Heart rate (PPG) at nose pad or temple | Heart rate and heart-rate variability, for fatigue and heat strain | Vibration in a cab spoils the signal; needs firm skin contact; more power |
| Eye electrodes (EOG) on nose pads | Eye and blink movement, unaffected by sunlight | Needs steady skin contact; sweat and dust affect it. Backup if sunlight beats IR |
| Barometer | Better fall detection | Small gain; add only if fall detection needs it |

### Left out

| Sensor | Why |
|---|---|
| Outward camera | No fatigue value; dashcams already exist; workers see it as surveillance; banned in many pharma and chemical areas; power |
| Gas sensors | Mines already issue certified gas detectors; calibration and liability. Link to existing detectors later if wanted |
| Microphone, even noise level only | Workers will assume it records them |
| Brain signals (EEG) | Needs scalp electrodes; doesn't suit glasses |
| GPS | The in-cab unit or the mine's fleet system already knows vehicle location |

## 5. Product requirements

### Glasses

| Requirement | Status |
|---|---|
| Meets Indian safety eyewear rules, plus the international standard each export market needs (for example ANSI Z87.1 or EN 166). Exact standards to confirm. | Open |
| Side shields or wraparound shape if the standard or mines require it. That affects where the front sensors can sit and what they can see. | Open |
| Takes prescription lenses (needs safety-rated prescription lenses). Sensors sit on the eye side of the lens so the lens is not in their path. | Decided; supplier Open |
| Carries the v1 sensor set in section 4. | Decided |
| Eyelid sensors in the front of the frame, in front of each eye. Exact positions set by the bench tests. | Decided; positions Open |
| Flex cable through each hinge, rated for many thousands of folds. | Assumed; test |
| On-glasses alert: vibration and beep, loud enough over machine noise. | Decided; parts Open |
| Cancel button on the frame for the worker-down countdown, usable with gloves. | Decided; design Open |
| Dust and water: mines are dusty and wet. Target at least IP65; exact rating Open. The temperature and humidity sensor needs an opening to the air, which has to be sealed against dust and water. | Open |
| Battery: lasts a full shift with margin, with all v1 sensors running. Shift lengths to be confirmed with mines. | Open |
| Survives drops, vibration, heat and cleaning with harsh wipes. | Open; set test levels after mine visits |
| Works with hard hats, ear defenders and dust masks. | Open |

### In-cab unit

| Requirement | Status |
|---|---|
| Receives the glasses' data over Bluetooth, sounds a loud alarm and shows status. | Decided |
| Sounds the alarm for fatigue and for an uncancelled worker-down event. | Decided |
| Sends events to the dashboard over mine Wi-Fi, cellular or the mine's existing fleet system. | Open; depends on what mines have |
| Runs off vehicle power. | Assumed |
| Stores events when there's no network and sends them later. | Assumed |

### Dashboard

| Requirement | Status |
|---|---|
| Live view per vehicle and shift: fatigue alerts, worker-down alerts, heat flags, not-wearing status. | Decided |
| Shift reports and trends for safety officers. | Assumed |
| Who sees what, and how long data is kept: set with mines and workers' representatives. | Open |
| Links to existing fleet management systems (for example those already running at Coal India sites). | Open |

### Non-mining sites (later)

Chemical, pharma and plant workers often have no cab. The in-cab unit is replaced by a wearable or a site-wide receiver. Worker-down and heat alerts matter more there, since workers are often on foot and alone. To be designed once mining is working.

## 6. Constraints to check early

| Constraint | Why it matters | Status |
|---|---|---|
| Hazardous areas. Underground coal mines (methane) and chemical plants (flammable vapours) need certified flameproof or intrinsically safe electronics. That's slow and expensive. | Could rule out underground mines and chemical zones for the first product | Open. Assumed first product targets opencast mines and non-hazardous areas only; confirm with DGMS rules |
| DGMS (Directorate General of Mines Safety) rules on equipment used in mines | Decides what approval the glasses and in-cab unit need | Open |
| Radio approval: WPC in India, plus each export country later | Pre-certified Bluetooth module makes this easier | Open |
| Worker data: DPDP Act consent, union or worker objection to monitoring | Workers who see it as spying won't wear it | Open |
| Product liability if an operator crashes, falls or suffers heat illness while wearing Palpera | Contracts, wording and insurance need a lawyer before the first paid pilot. The worker-down and heat features widen what Palpera could be blamed for missing. | Open |
| Pharma cleanrooms: gowning, sealed goggles, cleaning rules | Glasses may need a cleanroom-safe version | Open; later |

## 7. Competition

| Competitor | What it is | Palpera's angle |
|---|---|---|
| Optalert (Australia) | IR blink-sensing glasses + in-vehicle unit, used in mining and trucking | Price and support suited to India; local service; worker-down and heat-stress in the same glasses |
| SmartCap | Fatigue-sensing cap or headband (brain signals), used in mining | Glasses are already worn; no extra headgear |
| In-cab driver-monitoring cameras (e.g. Caterpillar's, Seeing Machines) | Dashboard camera watching the operator's face | Works outside the cab, follows the head, unaffected by camera angle or sunglasses, adds worker-down and heat. Must prove this matters to buyers. |
| Separate man-down devices and heat monitors | Standalone wearables for lone workers and heat stress | One device instead of several |

Current pricing and Indian presence of each competitor: to research before the first mine meetings.

## 8. Risks

| Risk | Severity |
|---|---|
| Front IR positions don't give a clean, repeatable signal across different faces and safety-frame shapes (side shields, wraparound lenses) | High; bench tests decide |
| Sunlight swamps the IR signal outdoors in opencast mines | High; test outdoors early, with the ambient light sensor |
| Missed alerts (false negatives) on a safety product carry legal and moral weight | High; needs a validation study before sale |
| Too many false alarms, so operators ignore or remove the glasses | High |
| Flex cables through the hinges crack after months of folding, or let dust and water in | Medium; fold-cycle and sealing tests |
| Fall detection triggers on machine jolts, rough haul roads or dropped glasses | Medium; countdown and cancel button reduce the damage; tune on site |
| Heat readings near the face don't reflect the worker's actual heat strain (sun on the frame, engine heat in the cab) | Medium; validate against a proper heat-stress meter |
| Mines prefer in-cab cameras they can fit once per vehicle | High; ask in interviews |
| Hazardous-area certification takes years | High if underground or chemical zones are required early |
| Long, slow buying at large public-sector miners | Medium; expect pilots before orders |
| Worker resistance to monitoring | Medium |
| First-time board design, two or three respins expected | Medium |
| Sensors, button, flex cables and sealing add size and weight to the frame | Medium; check against comfort under a hard hat |

## 9. Next steps

1. **Order the bench kit** (listed below). Nothing else can be tested until this happens.
2. **Sensor position tests** on real safety glasses (wraparound, side-shield and over-spec shapes). Positions to compare: low on the rim below each eye, on the nose-pad arms, and top of the rim, each at several angles. Test on several people with different faces, with and without prescription lenses. Compare the breakout sensor (VCNL4040) with the DIY LED + photodiode circuit. Set the pass mark after the first recordings.
3. **Outdoor sunlight test** of the IR signal, logging the ambient light sensor alongside.
4. **Power measurement** of the full sensor set, to size the battery for a shift.
5. **Talk to 5–10 mines** (safety officers and operations managers, opencast first). Ask:
   - How do fatigue incidents happen now, and what do they cost?
   - What do you use today (Optalert, cameras, nothing)? What do you dislike about it?
   - Do you use man-down devices or heat-stress monitoring today? What happens when a worker falls or suffers heat illness?
   - Shift lengths, PPE operators must wear, conditions (dust, heat, water).
   - What network and fleet systems exist on site?
   - Who decides on and pays for safety equipment, and what budget per operator per month makes sense?
   - What DGMS or internal approvals would this need?
6. **Check DGMS and hazardous-area rules** to confirm opencast-only is allowed for the first product.
7. **Find the heat-stress guidance** Indian mines and factories follow, to set heat thresholds.
8. **Research competitor pricing** and whether they sell in India.

### Bench kit (prototype only; the real v1 uses the custom board)

| Group | Parts |
|---|---|
| Boards | Seeed XIAO nRF52840 ×3 (glasses rig, in-cab stand-in, spare) |
| Eyelid sensing | VCNL4040 breakout ×3; TCA9548A I²C multiplexer ×1; 940 nm IR LEDs ×10; IR photodiodes (e.g. BPW34) ×10; low-voltage op-amp (e.g. MCP6002) ×4; resistor and capacitor kit |
| Other sensors | LSM6DSO IMU breakout ×2; SHT40 or SHT31 (or BME280) temperature and humidity breakout ×2; VEML7700 ambient light breakout ×2; TTP223 touch module ×3 |
| Alerts and input | 3 V coin vibration motors ×4; DRV2605L haptic driver ×1 (or N-MOSFET + diode per motor); 3 V active buzzer ×3; loud 5 V buzzer or small piezo siren ×2 (in-cab stand-in); assorted tactile buttons ×10 including a sealed IP67 one; LEDs and resistors |
| Power | 3.7 V LiPo cells, about 150–400 mAh ×3; USB-C cables ×3; USB power meter ×1 |
| Frames | Clear safety glasses, wraparound, side-shield and over-spec, ×2 each; PLA filament or a 3D-printing service for mounts |
| Tools | Temperature-controlled soldering iron (Pinecil or similar); solder, flux, wick, helping hands; multimeter; breadboards, jumper wires, pin headers; 30 AWG silicone wire, heat-shrink, Kapton tape, hot glue. Optional: logic analyser |

Prices and stock not checked; check at Robu, Robocraze or Amazon.in.

## 10. Still open for TJ

1. The latency limit for an alert (after bench data).
2. Battery and IP targets (after mine visits and power measurement).
3. Exact sensor positions on the front (after bench tests).
4. Worker-down countdown length and button design.
5. Heat-stress thresholds (after step 7).
6. Wear-detection sensor type (after bench tests).
7. Whether the website is reworked for industrial buyers, and when.
8. A lawyer for liability and data terms before any paid pilot.
