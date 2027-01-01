# Predator–Prey Ecosystem Simulation

Interactive single-page web app that simulates the Lotka–Volterra predator–prey model (rabbits vs. wolves). It solves the system numerically with **Euler** and **Runge–Kutta 4**, analyzes equilibrium and stability, and visualizes everything live in the browser.

**Course:** Modeling & Simulation · 4th-year AI Engineering · Group 1 – AI · 2026/2027

## Screenshots

![Welcome screen](screenshots/splash.png)

**Welcome screen** — live phase portrait: rabbits and wolves cycle around the equilibrium (25, 10).

![Setup page](screenshots/setup.png)

**Setup** — pick a preset scenario or edit α, β, δ, γ, K, initial values and Δt, choose Euler / RK4 / Compare, and preview the orbit as you type.

![Laboratory — 2D ecosystem](screenshots/laboratory-ecosystem.png)

**Laboratory** — a 2D ecosystem arena whose rabbit and wolf agents follow the ODE solution, with playback controls and live charts.

![Laboratory — charts and analysis](screenshots/laboratory-charts.png)

**Results** — population curves R(t) and W(t), phase portrait, Euler-vs-RK4 error, equilibrium/stability analysis, and a step-by-step calculation log.

## Run

No installation or build step. Open `index.html` in a browser, or serve it locally:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Project files

- `index.html` — the whole application (HTML + CSS + JavaScript + Canvas)
- `docs/` — report (PDF), presentation (PPTX) and full documentation
- `screenshots/` — images shown above

**Team:** Mourad Mostafa Saber · Moumen Mesbah · Zidani Abd El Hamid
**Supervisor:** Prof. Riadh Hocine
