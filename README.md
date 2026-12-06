# Factory Guardian

**A digital twin for OT and ICS security testing.** Factory Guardian rebuilds a factory as a digital twin and runs a red-vs-blue (purple) test on it: one AI team attacks the twin, the other defends it. Nothing touches the real control network, and a person approves every change.

> Built for the Sunway × Kiro Cybersecurity Hackathon 2026 by Team Honeypot. Theme: *Signal in the Noise*.

---

## The problem

- Plants that run OT and ICS systems (PLCs, SCADA, controllers) won't let anyone scan or penetration-test their live network. One wrong packet can stop a production line.
- So their weak spots stay hidden until a real attacker finds them.
- Security teams are flooded with alerts and can't safely test a fix before it goes live.

## Our approach

1. **Rebuild the plant as a digital twin** from documents the plant already has: network drawings, asset lists, firewall rules, PLC and SCADA settings.
2. **Red team attacks the twin** using real techniques from MITRE ATT&CK for ICS and MITRE ATLAS.
3. **Blue team defends.** It catches the attacks, finds the smallest set of fixes that closes every way in, and checks that normal work still runs.
4. **A human approves** every fix before anything changes on the real plant.

## How it works

```
 Plant documents ──▶ Digital twin ◀──attacks── Red team
                         │
              alarms, ways in found
                         ▼
                     Blue team ──smallest safe fix──▶ Fix report ──▶ Human approval
                         ▲                                                │
                         └────────── learns from missed attacks ◀─────────┘
```

The demo plant is a **precast concrete and steel factory** with 12 zones, 13 systems, 17 network links and 5 normal jobs that must keep working.

---

## Features

### Live twin
- Animated floor plan of the whole factory: concrete mixed, cast, cured, checked and trucked out.
- **2D map and 3D view** of the same live state (3D uses three.js).
- Click any zone, machine or AI agent to see what it does and its risks.

### Run test (about 1 minute)
One button runs the whole purple test. It **pauses whenever an alarm needs a human**, and continues only when you click **Approve** or **False alarm**. The timer stops while it waits.

| Step | What happens |
|---|---|
| 1. Line running | Normal production. A **Honey-Sample** (a panel we know is faulty) goes through every 6th item |
| 2. 2am attack | The attacker uses a supplier's laptop and the vendor VPN, then lowers QC strictness from 0.80 to 0.35 |
| 3. You approve | Two clues agree (unsigned change + a Honey-Sample passed), so the system asks a human |
| 4. Find ways in | Red team tries every route to the plant's three "treasures": **17 ways in** |
| 5. Find the fix | Blue team tests **1,023** fix combinations and picks the smallest safe set: **3 fixes** |
| 6. Test the fix | Red attacks again: **0 ways in**, all **5 of 5** normal jobs still run |
| 7. More attacks | Faked QC record, doctored photo, poisoned AI training: each caught by its guard |
| 8. Practice rounds | Guards learn from misses: new attacks caught **29% → 75%**, false alarms kept **under 7%** |
| 9. Fix report | Every fix with its reason and online sources |

### Red team and blue team panel
Two progress bars on the right show what each team has done, live, on one screen with no scrolling.

### Fix report
- **Fix these now:** the smallest set of fixes, each with *why*, how many ways in it closes, and links to its sources (MITRE ATT&CK for ICS, MITRE ATLAS, IEC 62443-3-3, NIST SP 800-82).
- **Also worth doing:** extra layers of protection.
- **Thrown out:** fixes that would stop the plant, such as "unplug SCADA".
- **Approve all fixes** in one click, or **approve one fix at a time**.

### Before & after
1. **Results:** ways in 17 → 0, normal jobs 5 of 5, fixes needed, plus a graph of every practice round.
2. **Red team and blue team:** what each did, marked done or not run.
3. **Findings:** every weak spot, ranked by risk, with where it is, its MITRE technique and its fix.
4. **Details:** attacks tested, fixes approved, what the guards learned, and what was tested.

### Your factory (preview)
A form to link a GitHub repository describing your plant and your own Claude API key. In this version it is a **skeleton only**: nothing is read, uploaded or sent, and the key is cleared from the page.

### Honey-Samples
Known-faulty products slipped into the quality check. If one ever passes, the check has been tampered with. That is proof, not a guess.

---

## Getting started

The whole app is **one HTML file** (`index.html`). There is nothing to install or build.

### Requirements
- A modern browser (Chrome, Edge, Firefox or Safari).
- Internet access for the fonts and the **3D view** (three.js loads from a CDN). Without internet, the 2D map still works.

### Option 1: open the file
1. Download or clone this repository.
2. Double-click `index.html`. It opens in your browser.

### Option 2: run a local server (recommended for demos)
Needs [Node.js](https://nodejs.org) (LTS).

```bash
# from the folder that contains index.html
npx serve .
```

Then open the address it prints (usually http://localhost:3000).

### Option 3: deploy to Vercel
- **No setup:** go to https://vercel.com/drop and drag the folder that contains `index.html` onto the page.
- **With the CLI:**

```bash
npm i -g vercel
vercel deploy --prod
```

### Running the demo
1. Open the site. The **Live twin** tab is shown.
2. Click **Run test**.
3. When a **Needs your approval** card appears, click **Approve** (or **False alarm**).
4. When the test ends, the **fix report** opens. Approve all fixes, or one at a time.
5. Open **Before & after** to see the results and findings.
6. Click **Reset** to run it again.

Keyboard: **Esc** zooms back out to the whole factory.

---

## Project structure

```
index.html     the whole app: layout, styles, simulation, 2D map, 3D view, portals
README.md      this file
```

Inside `index.html`:

| Part | What it holds |
|---|---|
| `Z` | Factory zones and their machines |
| `N`, `E` | Network systems and the links between them (each link has its weakness and MITRE technique) |
| `FLOWS` | Normal jobs that must keep working |
| `FIX` | Candidate fixes, what they block, their cost and IEC 62443 requirement |
| `findPaths()` | Red team: every route from outside to a treasure |
| `blueSearch()` | Blue team: tries every combination of fixes, keeps the smallest that closes all routes without breaking normal work |
| `computeLearning()` | Practice rounds: guards learn new warning signs while false alarms stay under the 7% limit |
| `writeReport()` | Fix report with reasons and sources |
| 3D module | three.js scene that draws the same live state as the 2D map |

A generated plant would use the same data shape (zones, assets, connections, normal jobs, candidate fixes), so it would get the 3D view, red and blue teams and fix report without extra work.

---

## Measuring progress

| Metric | What it tells you | Demo result |
|---|---|---|
| Ways in for an attacker | Routes from outside to the treasures | 17 → 0 |
| Normal jobs still working | Whether the fixes keep the plant running | 5 of 5 |
| New attacks caught | Detection of attacks the guards never practised on (the main score) | 29% → 75% |
| False alarms | How often normal events raise an alarm (never zero in a real plant) | under 7% |

## Standards used

- **MITRE ATT&CK for ICS**: attack techniques (for example T0822, T0859, T0836, T0832, T0847)
- **MITRE ATLAS**: attacks on AI (AML.T0043, AML.T0020)
- **ISA/IEC 62443-3-3**: security requirements for each fix
- **NIST SP 800-82 Rev. 3**: guide to OT security
- **Malaysia Cyber Security Act 2024**: risk assessment and audit duties for critical infrastructure

## Safety and limits

- Everything is **simulated**. Only the digital twin is attacked, never a real plant.
- Nothing changes without a **human approval**.
- Panel counts, lot numbers and money figures are **examples**.
- The **Your factory** generator is a preview and is not connected yet.

## Team

Team Honeypot, Sunway University.

## License

To be decided by the team.
