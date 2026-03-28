# Thermal Model Reference — 3U CubeSat, Canadian LEO Launch

Companion document for `satellite_orbit_sim.m`.
Line-by-line explanation in `satellite_orbit_sim_explained.m`.

---

## 1. Mission Assumptions (Canadian Launch)

| Assumption | Value | Rationale |
|-----------|-------|-----------|
| Launch site | Canada (~52°N) | CSLA (Canso, NS) or NRC rideshare corridor |
| Min. inclination | ≥ 52° | Site latitude constraint |
| Selected inclination | -65° (retrograde) | Polar/sub-polar coverage |
| Altitude | 400 km | Standard LEO; years before re-entry |
| RAAN | 0° | Worst-case eclipse (sun in orbit plane) |
| Initial temperature | -20 °C (253.15 K) | Cold soak from deployer / shadow |
| Polar albedo | 0.50 | Arctic snow/ice coverage |
| Polar Earth IR temp | 220 K | Reduced OLR at polar latitudes |
| Satellite mass | 4.0 kg | Typical 3U (CDS allows ~5 kg) |
| Surface | α=0.6, ε=0.85 | Anodized aluminum |
| Sun direction | Fixed +X | Valid over a few orbits |

---

## 2. Orbital Mechanics

$$v = \sqrt{\frac{GM_E}{r}}, \qquad T = 2\pi\sqrt{\frac{r^3}{GM_E}}$$

At $h = 400$ km: $T \approx 92.4$ min, $v \approx 7672$ m/s.

---

## 3. Inclined Orbit Geometry

$$\vec{r}_{\text{ECI}} = R_Z(\Omega)\,R_X(i)\begin{pmatrix} r\cos\nu \\ r\sin\nu \\ 0 \end{pmatrix}$$

Sub-satellite latitude: $\phi = \arcsin(\sin i\,\sin\nu)$. Ground track: $\pm 65°$.

Beta angle: $\beta = \arcsin(\hat{n}\cdot\hat{s}_\odot)$ where $\hat{n} = (-\sin i\sin\Omega,\;\sin i\cos\Omega,\;\cos i)^T$.

---

## 4. Eclipse Model

Cylindrical shadow (3D):

$$\text{eclipsed if } \vec{r}\cdot\hat{s} < 0 \;\text{ and }\; \|\vec{r}-(\vec{r}\cdot\hat{s})\hat{s}\| < R_E$$

Eclipse half-angle: $\cos\eta = \sqrt{1-(R_E/r)^2}\,/\,\cos\beta$.

---

## 5. 3U CubeSat Geometry

$10 \times 10 \times 34$ cm.

| Face | Area | Value |
|------|------|-------|
| $A_{\text{sun}}$ | $L_1 \times L_3$ | 0.034 m² |
| $A_{\text{earth}}$ | $L_2 \times L_3$ | 0.034 m² |
| $A_{\text{total}}$ | $2(L_1L_2 + L_1L_3 + L_2L_3)$ | 0.156 m² |
| $A_{\text{drag}}$ | $L_1 \times L_2$ | 0.01 m² |

---

## 6. Thermal Energy Balance

$$m C_p \frac{dT}{dt} = \dot{Q}_{\text{solar}} + \dot{Q}_{\text{albedo}} + \dot{Q}_{\text{Earth IR}} + \dot{Q}_{\text{internal}} - \dot{Q}_{\text{radiated}} - \dot{Q}_{\text{elec}}$$

Forward Euler: $T_{k+1} = T_k + P_{\text{net},k}\,\Delta t\,/\,(mC_p)$

### 6.1 Direct Solar

$$\dot{Q}_{\text{solar}} = \alpha\,A_{\text{sun}}\,S\,\cos\theta \qquad (\text{sunlit only})$$

### 6.2 Earth Albedo

$$\dot{Q}_{\text{albedo}} = \alpha\,A_{\text{earth}}\,S\,a(\phi)\,F$$

$$a(\phi) = a_{\text{eq}}(1-w) + a_{\text{pol}}\,w, \quad w = \min(|\phi|/60°,\,1)$$

### 6.3 Earth IR

$$\dot{Q}_{\text{Earth IR}} = \epsilon\,\sigma\,T_E(\phi)^4\,A_{\text{earth}}\,F$$

### 6.4 Internal Heat Dissipation

$$\dot{Q}_{\text{internal}} = Q_{\text{OBC}} + Q_{\text{radio}} + Q_{\text{ADCS}} + Q_{\text{payload}} + Q_{\text{EPS}} + Q_{\text{heater}}$$

| Subsystem | Power [W] | Notes |
|-----------|-----------|-------|
| OBC | 0.5 | On-board computer |
| Radio | 2.0 | UHF/S-band, duty-cycled average |
| ADCS | 0.8 | Reaction wheels + magnetorquer |
| Payload | 1.5 | Sensor / instrument |
| EPS | 0.3 | Power conditioning losses |
| Heater | 0.0 | Survival heater (toggle) |
| **Total** | **5.1** | |

This is always active — electronics generate waste heat regardless of sunlight. Each subsystem value is individually adjustable.

### 6.5 Radiative Cooling

$$\dot{Q}_{\text{rad}} = \epsilon\,\sigma\,T^4\,A_{\text{total}}$$

### 6.6 Solar Panel Electrical Power

$$\dot{Q}_{\text{elec}} = \eta\,A_{\text{panel}}\,S\,\cos\theta \qquad (\text{sunlit only})$$

| Parameter | Value |
|-----------|-------|
| $\eta$ | 0.29 (GaAs triple-junction) |
| $A_{\text{panel}}$ | 0.034 m² (body-mounted, sun face) |

This power is converted to electricity and **removed from the thermal budget** — it does not heat the satellite. When sunlit with normal incidence: $P_{\text{elec,max}} \approx 0.29 \times 1361 \times 0.034 \approx 13.4$ W.

### 6.7 View Factor

$$F = \left(\frac{R_E}{R_E+h}\right)^2 \approx 0.882$$

---

## 7. Orbital Lifetime Estimate

Uses an exponential atmosphere model to estimate drag-induced orbit decay.

### Atmospheric density

$$\rho(h) = \rho_0\,\exp\!\left(-\frac{h - h_0}{H}\right)$$

At the reference altitude $h_0 = 400$ km: $\rho_0 = 2.803 \times 10^{-12}$ kg/m³, scale height $H = 58.515$ km.

### Ballistic coefficient

$$BC = \frac{m}{C_D\,A_{\text{drag}}}$$

where $C_D = 2.2$ (typical for LEO), $A_{\text{drag}} = L_1 \times L_2 = 0.01$ m².

With $m = 4.0$ kg: $BC \approx 182$ kg/m².

### Semi-major axis decay rate

$$\frac{da}{dt} \approx -\frac{2\pi\,r\,\rho\,v^2}{BC}$$

### Approximate lifetime

$$\tau_{\text{life}} \approx \frac{h}{|da/dt|}$$

At 400 km this yields ~5–10 years depending on solar activity (which modulates upper-atmosphere density).

---

## 8. Monte Carlo Parameter Sweep

When `RUN_MONTECARLO = true`, the simulation runs `MC_RUNS` times (default 200) with randomized parameters:

| Parameter | Nominal | Tolerance |
|-----------|---------|-----------|
| $\alpha$ | 0.6 | ±10% |
| $\epsilon$ | 0.85 | ±10% |
| $m$ | 4.0 kg | ±5% |
| $C_p$ | 900 J/(kg·K) | ±8% |

Each run uses the same orbit and eclipse geometry but different material/mass properties drawn from uniform distributions. The output is three histograms:

- **Final temperature** after all orbits
- **Minimum temperature** encountered
- **Maximum temperature** encountered

These provide confidence intervals for thermal design margins.

---

## 9. Per-Face Temperature Estimates

A simplified 1st-order model assigns temperature offsets to each CubeSat face based on its thermal environment:

| Face | Offset from $T_{\text{avg}}$ | Physical basis |
|------|------------------------------|----------------|
| +X (Sun) | +15 °C | Direct solar absorption |
| -X (Anti-sun) | -20 °C | Views deep space only |
| +Z (Zenith) | -10 °C | Mostly space-facing |
| -Z (Nadir) | +5 °C | Earth IR and albedo input |
| ±Y (Sides) | 0 °C | Mixed illumination |

This is a **placeholder for a future multi-node model** (improvement #2). The offsets are approximate and can be refined once conduction paths between faces are modelled.

---

## 10. Speed Multiplier

`SPEED_MULT` controls animation speed without affecting physics:

- Physics: always $\Delta t = 4$ s resolution
- Animation: renders every `SPEED_MULT`-th step
- `SPEED_MULT = 1` → smoothest; `= 20` → fast preview

---

## 11. Numerical Method

Forward Euler, $\Delta t = 4$ s. Thermal time constant $\tau \approx mC_p/(4\epsilon\sigma T^3 A_{\text{total}}) \approx 2700$ s. Stability: $\Delta t/\tau \approx 0.0015$.

---

## 12. Parameter Summary

| Parameter | Symbol | Value | Units |
|-----------|--------|-------|-------|
| Earth radius | $R_E$ | $6.371 \times 10^6$ | m |
| Earth mass | $M_E$ | $5.972 \times 10^{24}$ | kg |
| Grav. constant | $G$ | $6.674 \times 10^{-11}$ | m³ kg⁻¹ s⁻² |
| Stefan-Boltzmann | $\sigma$ | $5.670 \times 10^{-8}$ | W m⁻² K⁻⁴ |
| Altitude | $h$ | 400 | km |
| Inclination | $i$ | -65 | deg |
| RAAN | $\Omega$ | 0 | deg |
| Solar irradiance | $S$ | 1361 | W/m² |
| Equatorial albedo | $a_{\text{eq}}$ | 0.30 | — |
| Polar albedo | $a_{\text{pol}}$ | 0.50 | — |
| Earth temp (eq) | $T_{E,\text{eq}}$ | 255 | K |
| Earth temp (pol) | $T_{E,\text{pol}}$ | 220 | K |
| 3U dimensions | — | 10 × 10 × 34 | cm |
| Mass | $m$ | 4.0 | kg |
| Specific heat | $C_p$ | 900 | J/(kg·K) |
| Absorptivity | $\alpha$ | 0.6 | — |
| Emissivity | $\epsilon$ | 0.85 | — |
| Initial temp | $T_0$ | 253.15 | K |
| Timestep | $\Delta t$ | 4 | s |
| Solar panel eff. | $\eta$ | 0.29 | — |
| Internal heat | $Q_{\text{int}}$ | 5.1 | W |
| Drag coeff. | $C_D$ | 2.2 | — |
| Ballistic coeff. | $BC$ | ~182 | kg/m² |
