# XYZ Deliverable — DroneCraft / AeroOptima

- **Project Title:** DroneCraft / AeroOptima — Multirotor Dynamics, Diagnostics & NSGA-II Optimizer
- **Category:** Autonomous Systems
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/DroneCraft
  - Live Netlify URL: None (Dockerized FastAPI + Next.js full-stack app)
- **Verified Tech Stack:** Python, FastAPI, SQLAlchemy, Pydantic, SciPy (`brentq`), NumPy, Next.js, React, Three.js, TypeScript, Tailwind CSS, Docker, pytest
- **Hard Verified Metrics:**
  - Backend `pytest` suite: `14 passed in 6.00s` (`d:\Drone optimization`)
  - Frontend `next build`: `0` errors (`/` `28.2 kB`, First Load JS `115 kB`)
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built a multirotor powertrain & BEMT aerodynamics solver with NSGA-II optimization, passing 14/14 backend physics and diagnostics tests.
  - **Option B (Software/Systems Focus):** Engineered a full-stack FastAPI + Next.js/Three.js UAV configurator with deterministic safety checks, achieving clean `next build` and 14/14 tests.
- **Portfolio Card Summary (sohamsans.in):**
  Integrated multirotor UAV configurator pairing Blade Element Momentum Theory (BEMT) aerodynamics, DC motor/battery IR sag modeling, and deterministic safety diagnostics with an NSGA-II multi-objective genetic optimizer. Generates Pareto-optimal Endurance, Value, and Agility builds with an interactive 3D clearance viewer.
  - Badges: `BEMT + NSGA-II` · `FastAPI + Next.js` · `Three.js 3D`
- **NDA / Accuracy Flags:**
  - All aerodynamic, motor, and battery endurance metrics are physics-based simulations (no flight-test telemetry logs in repo).

## Simulation Results

![NSGA-II Drone Optimization Pareto Frontier](docs/plots/drone_pareto_frontier.png)

