# Hey, I'm Nitu

I'm Nityanth Maramreddy, a CS and Cell Biology/Neuroscience student at Rutgers (class of 2028). I build agents and multi-agent reinforcement learning systems.

[Portfolio](https://nitu-mar.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/nityanth-maramreddy-7ba0a2208/) | [X](https://x.com/PalemDaDalem) | [Email](mailto:nityanth.maramreddy@gmail.com)

Right now I'm a software engineer intern at [Binder](https://binderinsurance.ai), working on email automation for insurance brokers. I also do research at the Rutgers Cyber-Physical Systems Lab, looking for signs of insulin resistance in physiological signals.

## Projects

### [Naigos](https://github.com/Back-Nit1/Naigos)

Aircraft learn to route through contested 3D airspace with radar and moving threats. They have no weapons and can only evade. Built in JAX with MAPPO-Lagrangian.

In simulation, across 192 held-out sorties, the trained policy was shot down 25 times against 134 for a direct route, and reached 67.2% of objectives against 24.0%.

![Four rollouts compared: untrained, trained, direct route, heuristic](https://raw.githubusercontent.com/Back-Nit1/Nitu-Personal-website/main/public/naigos/policy-comparison.webp)

### [Nomos](https://github.com/Back-Nit1/driving)

What if San Francisco had no traffic lights? Autonomous cars share one MAPPO policy and work out right-of-way on the real road network. We trained on 24 agents and evaluated on more than 6,000 without retraining. In simulation, collisions per vehicle fell about 10x and rule compliance rose from 89% to 95%.

A team of four. We placed top 4 and won Most Viral at the YC x HUD RL Environments Hackathon ([project page](https://www.aivalley.io/hackathons/hud-frontier-rsi-rl-environments-hackathon/projects/3b03a168-b363-460f-b062-c596177fce8a)).

![Simulated fleet driving over San Francisco street imagery](https://raw.githubusercontent.com/Back-Nit1/Nitu-Personal-website/main/public/nomos/fleet-3d.webp)

### [Metis](https://github.com/Back-Nit1/Metis)

A voice-first assistant. You say a thought out loud and it turns it into tasks, events and plans. Each derived fact points back to its source.

### [Asfalia](https://github.com/Back-Nit1/Asfalia)

A research platform for training attacker and defender RL policies in a synthetic hospital. Defenses are judged partly on whether clinical work keeps running.

## Other things I've built

- [Meridian](https://github.com/Back-Nit1/Merid) takes a GI referral through to a booked appointment. Models extract the details and rules make the call. 3rd place at Daytona HackSprint ([Devpost](https://devpost.com/software/meridian-dyzt52)).
- [BLACKSTART](https://github.com/Back-Nit1/Blackstar) simulates how long a hospital lasts when the grid goes down. Won Best AI for Defense and Best Use of an Internal Tool at JacHacks.
- [Sentinel](https://github.com/Back-Nit1/Sentinel) handles chargebacks in Stripe test mode and reads each system back to confirm its changes landed ([live](https://sentinel-orpin-psi.vercel.app)).
- [Crucible](https://github.com/Back-Nit1/crucible) is an RL environment for shopping agents that throws out cheating runs before they become training data. Payments use the PayPal sandbox ([live](https://crucible-2rcx.onrender.com)).
- [Cerno](https://github.com/Back-Nit1/Cerno) checks AI-written code against tests and other evidence instead of taking the agent's word for it. Still in development.
- [Covenant](https://covenant-pi.vercel.app/) is a crowdfunding escrow that releases money against public evidence.

## Experience

- Binder, software engineer intern (Sep 2026 to now)
- Rutgers Cyber-Physical Systems Lab, undergraduate researcher
- [Star](https://buildwithstar.com) (YC S22), product intern. Prototyped an AI game-design agent.
- Seqra, lead ML engineer. Antimicrobial peptide design with ESM-2 and ESMFold, used by 6 molecular biology labs.
- Neuropath Biosciences, full-stack engineer. Built the React Native client for a clinical diagnostic device used in 140 clinics.
- [Palura](https://palura.net), founder. Led 4 engineers and shipped 2 voice-driven literacy games to more than 20 schools.

## Tools I use

- Languages: Python, TypeScript, Java, C++, C#, Rust, SQL
- ML and agents: PyTorch, JAX, Hugging Face, multi-agent RL, RAG, MCP
- Web and infrastructure: FastAPI, Next.js, React Native, PostgreSQL, MongoDB, Docker, AWS, GCP, Modal

If you're working on robotics or physical AI, I'd like to hear about it: [nityanth.maramreddy@gmail.com](mailto:nityanth.maramreddy@gmail.com)
