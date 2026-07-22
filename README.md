# Hi, I'm Megh 👋

Computer Security student at York University (BSc, 2024–2029) building **security tooling for drones and autonomous systems** — GPS integrity, RF threat detection, and protocol auditing. Mostly Python, mostly Linux, always tested against something real.

I care more about whether a result survives a hard test than whether it looks good in a README. On my main project, it didn't, and that's the part I'd want you to read first.

---

## 🛰️ [GPS Spoofing Detection from Flight Telemetry](https://github.com/Megh089/gps-spoof-detection)

Detects GPS spoofing on UAVs using nothing but the telemetry the autopilot already logs. **No SDR, no extra hardware.**

- **3/3 spoofing attacks detected, 0 false alarms** across 6 flights, 4 airframes, and 2 firmware generations — including a live HackRF attack that drifts the aircraft by under a metre.
- **The part I'd rather you read:** my first attempt was a supervised Random Forest that scored **68%** on a single train/test split. Good enough to ship. Instead I ran leave-one-flight-out cross-validation and accuracy collapsed to **17%** — the model had memorised one airframe's thresholds and couldn't transfer. So I discarded it.
- **The rebuild was simpler than the thing it replaced:** don't compare an aircraft to a library of other aircraft — watch each flight deviate from *its own* baseline. That version works, runs online with an adaptive baseline, and needs no per-flight tuning.
- The 17% is documented in the repo, next to the result that worked.

> **Why it matters:** the interesting skill here isn't the model. It's running the evaluation that could embarrass you, and then acting on it.

`Python` · `scikit-learn` · `PX4 ULOG` · `pymavlink`

---

## 📡 [RTL-SDR Drone RF Threat Detection](https://github.com/Megh089/rtl-drone-rf)

Passive RF monitoring that detects and classifies drone controller signals using a software-defined radio.

- Classifies signals across **3 communication protocols** (SiK, Crossfire, ExpressLRS) by extracting frequency-domain features from raw IQ samples.
- Fully passive — receive and analyse only, no transmission. Deliberately built on the defensive side of the line ([Radiocommunication Act](https://laws-lois.justice.gc.ca/eng/acts/r-2/), Canada).
- Validated on synthetic 433/915 MHz signals, and the README says so plainly rather than implying real captures.

> **Why it matters:** knowing where your own validation stops being evidence.

`Python` · `RTL-SDR` · `GNU Radio` · `scikit-learn`

---

## 🔍 [Drone Security Audit Framework](https://github.com/Megh089/drone-audit-framework)

Command-line security auditing for MAVLink-based drones running ArduPilot and PX4.

- Packet fuzzing, firmware reconnaissance, CVE correlation, encryption validation, and geofence integrity checks.
- Tested against live attack simulations in ArduPilot and PX4 SITL — not just against my own assumptions.
- Auto-generates structured JSON and PDF reports, replacing a manual write-up pass.

`Python` · `Scapy` · `PyMAVLink` · `Wireshark` · `SITL`

---

## 🌱 [Drone Agricultural Disease Inspector](https://github.com/Megh089/drone-ag-inspector)

YOLOv8 model detecting and classifying **26 plant diseases** from drone video, exported to ONNX for edge deployment with CSV logging.

`Python` · `YOLOv8` · `OpenCV` · `ONNX`

---

## 💼 Experience

**Freelance Web Designer** · Self-employed, remote · *Jan 2024 – Feb 2026*
Building and maintaining client websites end to end — HTML, modern CSS, JavaScript, responsive layouts — with input validation and secure form handling aligned to OWASP Top 10. Three years of running scope, deadlines, and clients with no management layer.

**Front Desk Assistant** · First Choice Medical Center · *Sep 2022 – Feb 2023*
Scheduling and records in a regulated healthcare setting, under privacy and records-handling protocols.

---

## 🛠️ Tech Stack

**Languages:** Python · Bash · C · JavaScript · SQL
**Security:** Wireshark · Scapy · Binwalk · packet fuzzing · CVE research · OWASP Top 10 · vulnerability assessment
**RF & Robotics:** RTL-SDR · GNU Radio · ArduPilot SITL · PX4 SITL · IQ sample processing · MAVLink
**ML & Data:** scikit-learn · YOLOv8 · OpenCV · ONNX · matplotlib
**Platforms:** Linux (Mint) · Windows · Git

**In progress:** CompTIA Security+ (SY0-701) · Amateur Radio Operator Certificate (Basic) — ISED Canada

---

## 🎯 What I'm looking for

Internships and junior roles in:

- **Security engineering** — appsec, detection, or vulnerability research
- **Embedded, RF, or UAV systems** — anywhere signal integrity actually matters
- **Data-heavy tooling** where someone has to care whether the numbers are honest

If you're building something where the failure modes are interesting, I'd like to hear about it.

📫 **meghjos06@gmail.com** · [LinkedIn](https://www.linkedin.com/in/megh-joshi-b2331b3a7) · Brampton, ON
