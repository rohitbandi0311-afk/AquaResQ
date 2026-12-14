<div align="center">

# 🌊 AquaResQ

<p align="center">
  <a href="https://aqua-res-q.vercel.app/3d-experience.html">
    <img src="aquaresq-3d-hero.svg" alt="AquaResQ animated isometric 3D shrimp farm with ponds, aerators and backup generator" width="100%">
  </a>
</p>

<p align="center"><b>▶ Click the animated farm preview to open the live interactive 3D experience.</b></p>

### Multi-Pond Aquaculture Emergency Intelligence & Resource Optimization

**When the power goes out, help farmers decide how to use limited backup power across their ponds.**

[![Open Live App](https://img.shields.io/badge/OPEN-LIVE%20APPLICATION-0F9D8A?style=for-the-badge&logo=vercel&logoColor=white)](https://aqua-res-q.vercel.app/)
[![Explore Interactive 3D Farm](https://img.shields.io/badge/EXPLORE-INTERACTIVE%203D%20FARM-E6A23C?style=for-the-badge)](https://aqua-res-q.vercel.app/3d-experience.html)
[![API Documentation](https://img.shields.io/badge/VIEW-API%20DOCUMENTATION-2563EB?style=for-the-badge)](https://aquaresq-backend.onrender.com/docs)

**iQOO Builders Cup · India Edition · Open Innovation**  
**Team:** Rohith's team · **Team code:** DGD47R · **Team leader:** Bandi Rohith

</div>

---

## ✨ Explore AquaResQ in 3D

The interactive 3D farm is the visual entry point to the AquaResQ concept. It lets evaluators explore a simulated shrimp farm and inspect how ponds, aerators and backup power relate to one another.

<p align="center">
  <a href="https://aqua-res-q.vercel.app/3d-experience.html">
    <img src="https://img.shields.io/badge/▶%20LAUNCH%203D%20FARM-Drag%20to%20orbit%20%7C%20Scroll%20to%20zoom-087F83?style=for-the-badge&labelColor=092229" alt="Launch the interactive 3D farm">
  </a>
</p>

**Inside the 3D experience:**
- **Orbit and zoom:** drag to rotate around the farm and scroll to zoom in or out.
- **Explore ponds:** select a pond to inspect its role in the emergency scenario.
- **Animated aerators:** rotating aerator blades bring the farm scene to life.
- **Backup generator:** inspect the simulated generator and its resource constraints.
- **Glowing power connections:** follow the visual links between the generator and ponds.
- **Live scene motion:** subtle water illumination and floating data particles animate the environment.

> **Tip for evaluators:** Open the 3D farm link above, drag to orbit, scroll to zoom, then select each pond and the backup generator. The 3D scene is an interactive explainer; the planning calculations are available in the main application.

---

## 🚨 The problem

Shrimp ponds depend on aerators to maintain dissolved oxygen (DO). Aerators need electricity. During a power outage, a farm may have several ponds but only a limited backup generator and limited fuel.

Farmers must decide which pond aerators can be powered first. Each pond can have different starting oxygen, depth and shrimp biomass. Looking at one pond at a time does not reveal the trade-offs across the whole farm.

## 💡 The AquaResQ approach

AquaResQ is a software-based planning and decision-support prototype for multi-pond emergency scenarios.

1. **Enter the scenario:** provide pond dimensions, depth, starting dissolved oxygen, shrimp biomass and aerator details.
2. **Set outage constraints:** specify outage duration, generator capacity and available fuel energy.
3. **Estimate oxygen trends:** run a documented dissolved-oxygen mass-balance model for each pond.
4. **Compare allocations:** evaluate feasible whole-pond aerator combinations against generator power and fuel limits.
5. **Review the trade-offs:** compare three strategies and inspect the reasons behind the suggested allocation.

<p align="center">
  <img src="workflow.png" alt="AquaResQ workflow from pond inputs to strategy comparison" width="92%">
</p>

## 🧭 Main application

| Experience | Link | What to explore |
|---|---|---|
| Main application | [Open AquaResQ](https://aqua-res-q.vercel.app/) | Enter pond and outage inputs; run simulations and compare strategies |
| Interactive 3D farm | [Launch 3D experience](https://aqua-res-q.vercel.app/3d-experience.html) | Orbit the farm, zoom, select ponds and inspect the generator |
| Backend service | [Open API service](https://aquaresq-backend.onrender.com/) | Check backend availability |
| API documentation | [Open FastAPI docs](https://aquaresq-backend.onrender.com/docs) | Inspect and try available API endpoints |
| Source code | [GitHub repository](https://github.com/rohitbandi0311-afk/AquaResQ) | Review implementation and project documentation |

**Deployment note:** The frontend and backend are deployed separately. The main application calls the backend for simulation and optimization requests. If the backend is waking from an idle state, wait briefly, then reload the main application.

## ⚙️ Core capabilities

- Multi-pond planning with editable pond profiles (three ponds in the current UI)
- Outage scenarios from 1 to 24 hours and a configurable oxygen alert threshold
- Dissolved-oxygen trajectories and a pond-risk review ranking with explanations
- Exhaustive generator allocation under kW and kWh constraints (2ⁿ whole-pond aerator subsets)
- Comparison of no-generator, highest-initial-risk-first and AquaResQ-optimized strategies
- Pareto comparisons, rejected-option counts and explainable trade-offs
- English and Telugu interface, large-text mode, voice guidance and CSV scenario report

## 🖥️ Application preview

> The following screenshots show the planning interface using simulated example data, not live pond readings.

| Farm overview | Pond management |
|---|---|
| <img src="overview.png" alt="AquaResQ farm overview"> | <img src="ponds.png" alt="AquaResQ pond management"> |

| Power and backup | Generator limits |
|---|---|
| <img src="power-and-backup.png" alt="Power and backup settings"> | <img src="generator-limits.png" alt="Generator limits"> |

| Strategy comparison | Generator plan |
|---|---|
| <img src="strategy-comparison.png" alt="Strategy comparison"> | <img src="generator-plan.png" alt="Final generator allocation plan"> |

## 📊 Example result — simulated critical scenario

**Scenario:** 3 ponds · 12-hour outage · 4 kW generator · 48 kWh fuel · 4.0 mg/L protection threshold. Aerator packages require 6 kW in total, so all ponds cannot be powered simultaneously.

| Metric | No generator | Highest initial risk first | **AquaResQ optimized** |
|---|---:|---:|---:|
| Ponds powered | None | P2, P1 | P1, P3 |
| Integrated oxygen deficit (mg/L·h; lower is better) | 89.28 | 36.24 | **23.60** |
| Pond-hours at or below threshold (h; lower is better) | 35.35 | **12.99** | 19.29 |
| Worst-pond minimum DO (mg/L; higher is better) | 0.00 | 0.00 | **1.33** |
| Ponds crossing the threshold | 3 of 3 | 3 of 3 | 3 of 3 |

**We report trade-offs honestly:** AquaResQ has the lowest integrated oxygen deficit in this example, while the risk-first strategy has fewer pond-hours at or below the threshold. The strategies are mutually non-dominated in this scenario. These are simulated outputs, not proof of real-farm performance.

## 🧪 Oxygen model

Each pond is represented as a well-mixed volume with constant rates during the outage:

$$
\frac{dC}{dt}=P+K(C_s-C)+S-Q_w-Q_s-Q_r
$$

| Symbol | Meaning |
|---|---|
| C, Cₛ | Dissolved oxygen and saturation DO (mg/L) |
| P | Photosynthetic input (mg/L/h) |
| K | Natural reaeration coefficient (1/h) |
| S | Mechanical aeration input when the pond's aerator package is powered (mg/L/h) |
| Qw, Qs | Water-column and sediment oxygen demand (mg/L/h) |
| Qr | Shrimp respiration estimated from biomass and pond volume (mg/L/h) |

The implementation applies the exact solution of this linear equation at each step. Default parameters are illustrative placeholders, not field-calibrated values.

Further reading: [Model assumptions](aquaresq_starter/aquaresq/MODEL_ASSUMPTIONS.md) · [Model limitations](aquaresq_starter/aquaresq/MODEL_LIMITATIONS.md) · [Scientific audit](aquaresq_starter/aquaresq/SCIENTIFIC_AUDIT.md)

<p align="center">
  <img src="oxygen-model-example.png" alt="Worked dissolved oxygen model example" width="88%">
</p>

## 🏗️ Architecture

<p align="center">
  <img src="architecture.png" alt="AquaResQ system architecture" width="94%">
</p>

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 6, JavaScript, CSS and Lucide icons; deployed on Vercel |
| Backend | Python, FastAPI, Pydantic v2 and Uvicorn; deployed on Render |
| Simulation | Pure Python oxygen mass-balance model |
| Optimization | Exhaustive whole-pond subset search and Pareto comparison |
| Tests | Python unittest / FastAPI TestClient and Node.js test runner |
| 3D experience | Three.js with OrbitControls |

### API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/`, `/health` | Service information and health check |
| GET | `/demo-scenarios` | List preset scenarios |
| POST | `/demo-scenarios/{id}/run` | Run a preset scenario |
| POST | `/simulate` | Calculate oxygen trajectories and risk ranking |
| POST | `/optimize` | Compare generator allocations and strategies |

[Open interactive API documentation](https://aquaresq-backend.onrender.com/docs) · [Backend API examples](aquaresq_starter/aquaresq/backend/README_API.md)

## 📱 Mobile relevance

AquaResQ is accessible through a smartphone browser. The interface is designed to make pond and outage inputs, scenario results and emergency planning easier to review on a smaller screen. English and Telugu interface options, large-text mode and voice guidance support accessibility.

The 3D experience also adapts its layout for smaller screens. On supported devices, users can explore the farm by touch and inspect pond and generator information.

## 🚀 Run locally

**Requirements:** Python 3.10+ and Node.js 18+.

```bash
git clone https://github.com/rohitbandi0311-afk/AquaResQ.git
cd AquaResQ/aquaresq_starter/aquaresq

# Backend — terminal 1
python -m pip install -r backend/requirements.txt
cd backend
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000

# Frontend — terminal 2
cd frontend
npm ci
npm run dev
```

Open <http://127.0.0.1:5173/>. The local API health check is <http://127.0.0.1:8000/health>. Deployment settings, including `CORS_ORIGINS` and `VITE_API_BASE_URL`, are documented in the [detailed project README](aquaresq_starter/aquaresq/README.md).

### Tests

```bash
cd aquaresq_starter/aquaresq/backend
python -m unittest discover -v

cd ../frontend
node --test src/simulationPayload.test.js
```

The repository's last recorded test run reported 48 backend tests and 3 frontend tests passing on 12 November 2026. Tests cover software behaviour in synthetic scenarios; they do not validate the model against real ponds.

## 📁 Project structure

```
AquaResQ/
├── 3d-experience.html       # Interactive Three.js farm experience
├── banner.png               # Repository banner
├── architecture.png         # System architecture
├── workflow.png             # Planning workflow
├── aquaresq_starter/
│   └── aquaresq/
│       ├── backend/         # FastAPI, oxygen model, optimizer and tests
│       ├── frontend/        # React + Vite application
│       └── *.md             # Model notes and setup documentation
└── README.md
```

## ⚠️ Scope and limitations

AquaResQ is currently a **software-only planning and decision-support prototype** that uses simulated and user-entered inputs.

- It does not read live dissolved-oxygen sensors.
- It does not remotely control generators or aerators.
- It does not provide validated mortality or survival predictions.
- Model parameters are illustrative and have not been field-calibrated.
- Outputs depend on user-entered values and documented assumptions.
- The optimizer is exponential in pond count and is intended for small scenarios.
- The prototype is not a substitute for qualified aquaculture expertise or field validation.

## 🛣️ Future roadmap

- [ ] Live dissolved-oxygen sensor integration
- [ ] Weather and environmental data
- [ ] Farm-specific calibration using measured pond data
- [ ] Uncertainty estimates for scenario outputs
- [ ] Mobile emergency alerts and outage history
- [ ] Partial-load and time-scheduled generator optimization
- [ ] Field evaluation with aquaculture experts and shrimp farmers

## 👥 Team and challenge

**Team:** Rohith's team  
**Team code:** DGD47R  
**Team leader:** Bandi Rohith  
**Challenge:** [iQOO Builders Cup — India Edition](https://iqoobuilderscup.reskilll.com/)  
**Track:** Open Innovation

## 📚 References

- MPEDA — [Better Management Practices](https://mpeda.gov.in/?page_id=728)
- Boyd, C. E. and Tucker, C. S. (1998). *Pond Aquaculture Water Quality Management*. Springer. [https://doi.org/10.1007/978-1-4615-5407-3](https://doi.org/10.1007/978-1-4615-5407-3)
- Image credits for illustrative dashboard photos: [IMAGE-CREDITS.md](aquaresq_starter/aquaresq/frontend/public/assets/IMAGE-CREDITS.md)

---

<div align="center">

### 🌊 Explore the farm. Understand the risk. Plan the response.

[**OPEN AQUARES Q LIVE**](https://aqua-res-q.vercel.app/) · [**INTERACTIVE 3D EXPERIENCE**](https://aqua-res-q.vercel.app/3d-experience.html) · [**API DOCS**](https://aquaresq-backend.onrender.com/docs)

*Built for the iQOO Builders Cup · Open Innovation*

</div>
