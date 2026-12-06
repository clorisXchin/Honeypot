# Honeypot

# Project name

A self-improving defense loop for a customer-facing line. One AI agent attacks a simulated copy of the line, another uses what got through to strengthen the guardians, a honeypot collects real-world attacks, and a person approves every change before it goes live.

## How it works

```
 Red agent ──attacks──▶ Simulated line ◀── Guardians
     ▲                        │
     │                  missed attacks
     │                        ▼
 Honeypot ──real attacks──▶ Blue agent ──proposed fix──▶ Human approval ──▶ Live guardians
```

Each round:

1. The red agent attacks the simulated line.
2. Any attack the guardians miss is saved as a regression test and a training example.
3. The blue agent proposes a fix based on those misses and on what the honeypot has caught.
4. A reviewer approves or rejects the fix.
5. Approved fixes go to the live guardians, and scores are measured on the held-out set.

## Features

### 1. Red agent: automated attacker

- Attacks only the simulated line, never production, round after round.
- Every attack the guardians miss becomes a new test case and a new training example.
- Improvement is measured on a held-out set of attacks the red agent never practised on, so a better score means the guardians generalise and haven't just memorised the red agent's attacks.

### 2. Blue agent: automated defender

- Reads the attacks the guardians missed and proposes changes to them (rules, prompts, classifier training data).
- Checks every proposal against the full regression suite, so fixing one attack can't silently break detection of an earlier one.
- Submits proposals for review and never deploys them itself.

### 3. Honeypot: real-world attack capture

- A decoy endpoint that looks like the real line and attracts real attackers.
- Records their techniques without exposing real customers or data.
- Captured attacks feed the test suite and the blue agent, so defenses cover real threats as well as the red agent's attacks.

### 4. Human approval: final gate

- No change reaches the live guardians until a person approves it.
- Reviewers see the proposed change, the attacks it addresses and its regression and held-out results.
- Every decision is logged with who made it and why.

## Measuring progress

| Metric | What it tells you |
|---|---|
| Held-out detection rate | How well the guardians catch attacks the red agent never practised on (the main score) |
| Regression pass rate | Whether past fixes still hold |
| False-positive rate | How often normal users are blocked by mistake |
| Honeypot catch rate | How many real-world attacks the current guardians would have stopped |

## Getting started

```bash
# TODO: install steps
# TODO: start the simulated line
# TODO: run red/blue rounds
# TODO: open the approval queue
```

## Safety

- The red agent is limited to the simulated line.
- The honeypot holds no real customer data.
- Nothing is deployed automatically.

## License

TODO
