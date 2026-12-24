# Real-Time Purple Team Lab (Planned Project)

> Status: **Planned** — to be built stage by stage after completing CISEH
> and part of CPTE. This repo will hold the build log, evidence, and report.

## Idea
A live purple-team exercise in an isolated home lab: attack a vulnerable
target, watch the detection happen in real time, fix the weakness, and
re-test to prove the fix works.

## Planned setup
- **Attacker:** Kali Linux VM
- **Target:** Ubuntu VM running a deliberately vulnerable web app
- **Network:** isolated host-only/internal network (no internet exposure)
- **Detection:** Suricata IDS + a simple live dashboard
- **Loop:** attack → detect → fix → re-test → document

## Evidence plan
Screenshots and notes for every stage:
1. Lab setup
2. Attacks performed (lab target only)
3. Detection / dashboard alerts
4. Loopholes found
5. Fixes applied and re-test results

## Ethics
Everything runs on my own VMs. No real systems, networks, or people
are ever targeted.
