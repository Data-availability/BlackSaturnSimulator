# BlackSaturn-Simulator

**An interactive numerical simulator for five-dimensional black saturns and KK magnetic barriers**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![arXiv](https://img.shields.io/badge/arXiv-XXXX.XXXXX-b31b1b.svg)](#)

---

## Overview

This repository contains the simulation code accompanying the paper:

> **Horizon Screening and Extremal Equilibrium in Five-Dimensional Black Saturns**  
> Ahmed A. Elmotamed, *et al.*  
> (submitted to JHEP)

The simulator solves the coupled Einstein–Maxwell–dilaton equations for a five-dimensional black saturn with a Kaluza–Klein magnetic field, and produces the effective-potential profiles, dilaton/magnetic-field radial profiles, and the secondary iron K\(\alpha\) line features discussed in the paper.

The code is intended for **illustrative and reproducibility purposes**. No observational data are used.

---

## Physical model

The background metric (in the equatorial plane \(\theta=\pi/2\)) is

$$
\begin{aligned}
ds^2_{(5)} ={}& -\frac{H(x,y)}{H(y,x)}\left(dt+\omega\right)^2
+ \frac{F(x,y)}{H(x,y)}\,d\phi_1^2
+ \frac{2J(x,y)}{H(x,y)}\,d\phi_1 d\phi_2 \\
&+ \frac{F(y,x)}{H(y,x)}\,d\phi_2^2
+ \frac{H(x,y)}{(x-y)^2 k^2}\left(\frac{dx^2}{G(x)}-\frac{dy^2}{G(y)}\right),
\end{aligned}
$$

with the dilaton and Maxwell sectors

$$
\Box\varphi = \frac{\sqrt{6}}{4}\,e^{\sqrt{6}\varphi}F_{ab}F^{ab},
\qquad
\nabla^b\!\left(e^{\sqrt{6}\varphi}F_{ab}\right)=0.
$$

The effective potential for a null geodesic in the equatorial plane is computed as

$$
V_{\mathrm{eff}}(r) = \frac{1}{H_x}\!\left[ -H_y + \dots \right] + H_x P\,,
$$

and the two-barrier structure (photon sphere + KK magnetic barrier) is analysed in `simulate.py`.

---

## Features

- **Effective potential**: single (Kerr) vs. double (KK saturn) barrier, with horizon and photon-sphere markers.
- **Dilaton & magnetic-field profiles**: \(\dil(r)/\dil_0\) and \(B(r)/B(r_r)\) in the inter-horizon region \(\Gsub=[r_s,r_r]\).
- **Parameter scan**: \(q\), \(\qmag\), \(a/M\), \(\Rpsi/(r_r-r_s)\).
- **Secondary iron K\(\alpha\) peak**: two-stage redshift estimate.
- **Export**: CSV / PDF / PNG figures ready for publication.


```bash
git clone https://github.com/Data-availability/BlackSaturn-Simulator.git
cd BlackSaturn-Simulator
pip install -r requirements.txt
python simulate.py --config configs/default.yaml

@article{Elmotamed:2025bs,
  author  = {Elmotamed, Ahmed },
  title   = {Black Saturn in Five Dimensions: Pinning Resolution of the Double-Extremal Equilibrium Obstruction},
  journal = {Scientific Reports},
  year    = {2026},
  note    = {arXiv:2026.XXXXX}
}
