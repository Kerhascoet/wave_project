# Coastal Wave Modelling: from linear theory to a real surf spot

**How does an offshore swell turn into a breaking wave on a real beach?**
In this personal project I implement linear wave theory in Python, then apply it to real wave-buoy measurements and a 1 m resolution seabed survey to model how swells transform and break at **La Torche** (Brittany, France).

<p align="center">
  <img src="figures/vague_torche.gif" alt="Animated water surface over the real seabed profile of La Torche" width="850">
</p>
<p align="center"><em>Water surface η(x, t) over a real cross-shore seabed profile at La Torche (Litto3D), forced by a swell measured by the CANDHIS buoy off Penmarc'h.</em></p>

---

## Highlights

- **Dispersion relation** solved numerically for any depth (Brent's method), giving wavelength, phase speed and group velocity
- **Shoaling and breaking**: height evolution through energy-flux conservation, breaking point from the Miche criterion
- **Real wave data**: 1,774 half-hourly sea states (CANDHIS buoy, Nov–Dec 2009), filtered to W/SW swells and converted back to deep water
- **Real seabed**: Litto3D 1 m digital terrain model, 3D topography of La Torche
- **Wave transformation along a real beach profile**: breaking point, breaker type (Iribarren number) and an animated water surface

## Project status

- [x] **Part 1**: Linear wave theory (dispersion, shoaling, breaking)
- [x] **Part 2a**: Buoy data processing (filtering, deep-water height, wave power)
- [x] **Part 2b**: Seabed topography of La Torche
- [x] **Part 2c**: Wave height, breaking and animation along one cross-shore profile
- [ ] **Part 2d**: Extend the model to all cross-shore profiles of the spot
- [ ] **Next ideas**: run the model on the whole buoy series, add refraction (wave direction) and tide

---

## Part 1: Linear wave theory

Notebook: [`notebooks/01_dispersion.ipynb`](notebooks/01_dispersion.ipynb)

| Quantity | Equation | Implementation |
|---|---|---|
| Dispersion relation | $\omega^2 = g\,k\,\tanh(kh)$ | implicit in $k$, solved with `scipy.optimize.brentq` |
| Wavelength, phase speed | $\lambda = 2\pi/k$, $\quad c = \omega/k$ | |
| Group velocity | $c_g = n\,c$, $\quad n = \tfrac{1}{2}\left(1 + \tfrac{2kh}{\sinh 2kh}\right)$ | $c_g \to c/2$ in deep water, $c_g \to c$ in shallow water |
| Energy and power | $E = \tfrac{1}{8}\rho g H^2$, $\quad P = E\,c_g$ | in W/m of wave crest |
| Shoaling | $K_s = \sqrt{c_{g0}/c_g}$, $\quad H = K_s H_0$ | conservation of energy flux |
| Breaking (Miche) | $H_b = 0.142\,\lambda\,\tanh(kh)$ | breaking depth found with `brentq` |

**Example:** a swell with $T = 10$ s and $H_0 = 2$ m breaks at a depth of about **2.9 m**, with a height of about **2.5 m** ($H_b/h_b \approx 0.86$).

<img src="figures/dashboard_projet1.png" alt="Part 1 dashboard: wavelength, speeds, deep-water approximation error and shoaling/breaking" width="1000">

---

## Part 2: Real data at La Torche

Notebook: [`notebooks/02_buoy_data.ipynb`](notebooks/02_buoy_data.ipynb)

### 2.1 Wave data: CANDHIS buoy off Penmarc'h

<img src="figures/screenshot_bouée_penmarc'h.png" alt="Buoy location in south Finistère" width="400">

- Source: CANDHIS station 02914, about 105 m depth, 9 Nov to 23 Dec 2009, one record every 30 min
- Parameters used: significant height $H_{1/3}$, its period $T_{1/3}$ and the peak direction $\theta_p$
- Cleaning: missing values (`999.999`) removed, only **W/SW swells** kept ($210° \le \theta_p \le 290°$), isolated records dropped (at least 3 consecutive records without a 1 h gap). This leaves **1,774 sea states**
- For each sea state: **deep-water height** $H_0 = H_{buoy} / K_s(h_{buoy})$, **wave power** and **breaking depth**

<img src="figures/H_T_P_bouée_penmarc'h.png" alt="Wave height, period and power at the Penmarc'h buoy, Nov–Dec 2009" width="1000">

### 2.2 Seabed: Litto3D, La Torche

- Source: Litto3D® Finistère 2014 (Shom / IGN), 1 m grid in 1 km × 1 km tiles, Lambert-93, elevations in IGN69
- In one tile, I keep only the **345 cross-shore rows that cross the shoreline** (rows that have both negative and positive elevations)

<img src="figures/Topographic_model_LaTorche.png" alt="3D topography of La Torche" width="800">

### 2.3 Wave transformation along a real beach profile

For one cross-shore profile and one measured sea state:

1. **Shoreline**: position where the seabed crosses 0 m, found by linear interpolation
2. **Shoaling**: $H(x) = H_0\,K_s\big(h(x)\big)$ over the last 500 m before the shoreline
3. **Breaking point**: the first point (coming from offshore) where $H(x)$ reaches the Miche limit. Inshore of it, the height stays capped by that limit
4. **Breaker type**: Iribarren number $\xi_b = \tan\beta / \sqrt{H_b/L_0}$, with $L_0 = gT^2/2\pi$ and $\tan\beta = h_b/x_b$ the mean slope between the breaking point and the shoreline. Classification: spilling ($\xi_b < 0.4$), plunging ($0.4 \le \xi_b < 2$), surging ($\xi_b \ge 2$)
5. **Water surface**: $\eta(x,t) = \tfrac{H(x)}{2}\cos\big(\varphi(x) - \omega t\big)$ with $\varphi(x) = \int k(x)\,dx$, animated over one period (GIF at the top)

The whole method is wrapped in a function (`analyse_etat_mer`) so it can run on many sea states.

<img src="figures/modelisation_reeldata_waveheight.png" alt="Wave height along the real seabed profile, with the breaking point" width="1000">

---

## Assumptions and limitations

This is a learning project built on **linear (Airy) theory**. The main simplifications:

- **Monochromatic wave**: each sea state is reduced to one regular wave ($H_{1/3}$, $T_{1/3}$), although a real sea is irregular
- **Normal incidence**: waves travel straight along the profile. Direction is only used to filter the data (no refraction or diffraction)
- **Local shoaling**: $K_s$ depends only on the local depth, which assumes a gently varying seabed. The bars and troughs of the real profile push this assumption
- **No dissipation before breaking**: no bottom friction, wind, currents or reflection
- **No tide**: depth is taken relative to the IGN69 datum (close to mean sea level)
- **Simplified surf zone**: after breaking, the height is only capped by the Miche limit
- Buoy data (2009) and seabed survey (2014) are not simultaneous

---

## Repository structure

```
wave_project/
├── notebooks/
│   ├── 01_dispersion.ipynb      # Part 1: linear wave theory
│   └── 02_buoy_data.ipynb       # Part 2: buoy data, seabed, modelling, animation
├── figures/                     # figures shown in this README
├── data/                        # NOT versioned (see "Data" below)
├── requirements.txt
└── README.md
```

## Getting started

### 1. Install

```bash
git clone https://github.com/Kerhascoet/wave_project
cd wave_project
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
```

### 2. Data (not included in the repository)

The raw data are too large for GitHub. Both datasets are open data:

| Dataset | Where to get it | Expected location |
|---|---|---|
| CANDHIS buoy 02914, 2009 archive | [candhis.cerema.fr](https://candhis.cerema.fr) | `data/Candhis_02914_2009_arch.csv` |
| Litto3D® Finistère 2014, package `0145_6775` | [diffusion.shom.fr](https://diffusion.shom.fr) | `data/0145_6775.7z` (extracted automatically by the notebook) |

### 3. Run

```bash
jupyter lab
```

Open `notebooks/01_dispersion.ipynb`, then `notebooks/02_buoy_data.ipynb`.

---

## References

- R. G. Dean & R. A. Dalrymple, *Water Wave Mechanics for Engineers and Scientists*, World Scientific, 1991
- MIT OpenCourseWare, *2.20 Marine Hydrodynamics*, Spring 2005, lectures 20–21
- A. Temperville, *Vagues et houles*, Encyclopédie de l'environnement
- Data: CANDHIS © Cerema (Licence Ouverte Etalab), Litto3D® © Shom / IGN

## About me

I am an embedded-systems engineering student at Polytech Lille, currently on an exchange semester at CUCEI (Guadalajara, Mexico). During my internship at the University of Seville, I developed an uncrewed surface vehicle (USV) for eDNA sampling in ports. I surf, and I started this project to learn coastal wave physics properly, with a view to an internship in coastal engineering and oceanography.

*The README is in English so it can be shared; code comments in the notebooks are mostly in French.*