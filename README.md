# Prosthetic leg MPC simulator — updated

Files (keep all four in one folder): `app.py`, `prosthesis_mpc.py`, `prosthetic_leg_simulator.html`, `requirements.txt`.

## 1. Install

Python 3.9 or newer.

```bash
python -m venv venv
venv\Scripts\activate            # Windows
source venv/bin/activate         # macOS / Linux
pip install -r requirements.txt
```

The 3D view loads Three.js from cdnjs, so the browser needs internet access.

## 2. Run the dashboard

```bash
streamlit run app.py
```

Pick settings in the sidebar and press **▶ Run simulation**. Four controllers run (about 30–40 s with both MPCs).
New sidebar section **Terrain & obstacles**: stones/cracks on/off, obstacles per 10 m, placement
(*in the foot path* = perturbation course, *random* = anywhere on the road). Stairs always use the staircase.

Tabs: 🧍 3D Simulator · 🎬 Quick animation · 📈 Plots (now with a terrain + ankle-path view) · 📊 Metrics ·
**🆚 MPC estimator study** (new) · 📐 Model.

## 3. Run from the command line (saves PNG + CSV)

```bash
python prosthesis_mpc.py                                   # legacy level gait, identical to the original output
python prosthesis_mpc.py --activity stairsup
python prosthesis_mpc.py --activity stairsdown
python prosthesis_mpc.py --activity walking --obstacles
python prosthesis_mpc.py --activity running --obstacles --obstacle-density 6 --placement random
python prosthesis_mpc.py --help
```

Output folder `outputs/`: `tracking.png`, `comparison.png`, `cyclogram.png`, `terrain.png`, `metrics.csv`,
`mpc_with_estimator.png`, `mpc_without_estimator.png`, `mpc_estimator_comparison.png`, `mpc_estimator_metrics.csv`
(`--animate` adds `animation.gif`).

## 4. Verify

1. **Nothing broke:** `python prosthesis_mpc.py` must print, for MPC, RMSE hip 0.503 / knee 2.248 and for
   MPC (no estimator) 1.068 / 4.524 — the same numbers as the original code (obstacles are off in this mode).
2. **Stairs:** `--activity stairsup` → open `outputs/terrain.png`: the hip rises, the ankle lands on every
   second tread and clears every step edge. In the app, 📈 Plots → terrain view and the 3D tab show a staircase.
3. **Obstacles:** `--activity walking --obstacles` prints the number of stones/cracks; in `metrics.csv`
   *Peak contact force* and *Obstacle/riser contact [%]* rise compared with a run without `--obstacles`.
4. **Estimator study:** the 🆚 tab (or `mpc_estimator_metrics.csv`) lists both MPCs, the difference and the
   change in %. Values change with the seed — always quote the run you made.

## What changed

* **Stairs (bug fix):** previously Stairs Up/Down were level walking with other sine parameters (flat floor,
  fixed hip). Now: 17 cm / 28 cm staircase with treads and risers as contact surfaces, hip path that climbs
  one step per half cycle, and the moving-hip Lagrangian model
  `M(q)q̈ + C(q,q̇)q̇ + N(q) + B(q)·p̈_h = u + Jᵀ F_c`, `B = m1·Jc1ᵀ + m2·Jc2ᵀ`, used by the plant and by all
  model-based controllers. Stance angles come from inverse kinematics (foot fixed on its tread); the swing is a
  synthetic template tuned for ≥ 7 cm clearance (not measured gait data). Healthy-foot footholds are exact at
  delay ratio 0.5.
* **Road obstacles:** stones (2–4.5 cm) and cracks (1.2–2.5 cm deep), contact force along the surface normal,
  ground speed chosen so the stance foot does not slide over the road. Separate random stream, so noise and
  roughness are identical with obstacles on/off.
* **MPC with vs without estimator:** logged estimate d̂ and true lumped disturbance; separate figures per
  variant and comparison figures (error vs time, per-cycle RMSE, distribution, bias, metric bars, % change).
* **Other fixes:** browser preview torque limits were 100/70 Nm (running saturated ~65 % of the time,
  ~32° error) → now 150/120 Nm like the app (~4°); Streamlit `use_container_width` replaced by a
  version-safe helper; matplotlib `boxplot(labels=)` deprecation handled.
