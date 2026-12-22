# Stress Bench

An interactive web application for 2D stress analysis and strain rosette reduction (EMT 5203 Experimental Stress Analysis).

**Live app:** https://YOUR-USERNAME.github.io/stress-bench/

## Features
- Principal stresses and directions, maximum shear, and stresses on any plane
- Mohr's circle you can drag to turn the plane, linked to a rotating stress element
- Rectangular (0/45/90) and delta (0/60/120) rosettes, with gauge layout, strain circle and principal stresses
- "Show the working": each result with your numbers substituted
- Live validation against hand-worked values
- Shareable links that reopen the same inputs
- Plain HTML, CSS and JavaScript. No libraries, no build step, no data collected

## Run
Open `index.html` in a browser. Tests (Node): `node tests/test.js`

## Sign conventions
- Tension positive. τxy positive when it acts in +y on the +x face.
- Angles positive counter-clockwise from +x, to the outward normal of the face.
- Mohr's circle plots shear **positive downward**, so the circle turns the same way as the element, by twice the angle.
- γxy is engineering shear strain (the strain circle plots γ/2).
- Gauge a lies along +x.

## Assumptions
Homogeneous, isotropic, linear elastic material; plane stress (σz = 0); small strains. No transverse sensitivity or temperature corrections.

## Equations

### Stress transformation
    σθ = (σx+σy)/2 + (σx−σy)/2·cos2θ + τxy·sin2θ
    τθ = −(σx−σy)/2·sin2θ + τxy·cos2θ
    C = (σx+σy)/2,  R = √[((σx−σy)/2)² + τxy²]
    σ1 = C+R,  σ2 = C−R,  τmax = R
    θp1 = ½·atan2(2τxy, σx−σy),  θs = θp1 − 45°
    Absolute max shear (σ3 = 0) = max(|σ1−σ2|, |σ1|, |σ2|)/2
    von Mises = √(σ1² − σ1σ2 + σ2²)

### Rosettes
A gauge at angle α reads `ε(α) = εx cos²α + εy sin²α + γxy sinα cosα`. Writing this for the three gauges and solving gives:

    Rectangular:  εx = εa,  εy = εc,  γxy = 2εb − εa − εc
    Delta:        εx = εa,  εy = (2εb + 2εc − εa)/3,  γxy = 2(εb − εc)/√3

Principal strains use the stress formulas with τ replaced by γ/2. Then

    σ1 = E(ε1 + ν ε2)/(1−ν²),  σ2 = E(ε2 + ν ε1)/(1−ν²),  τxy = E γxy / [2(1+ν)]
    ε3 = −ν(εx + εy)/(1−ν)

With E in GPa and strain in µε, multiply by 10⁻³ to get MPa.

## Validation
Stresses in MPa, strains in µε, angles in degrees. The Validation tab compares these values with the app's output (tolerance ±0.002).

### S1: σx=80, σy=20, τxy=40, θ=30°
    C = 50, half-difference = 30, R = √(30²+40²) = 50
    σ1 = 100, σ2 = 0, τmax = 50
    θp1 = ½·atan(40/30) = 26.565°
    σθ = 50 + 30(0.5) + 40(0.866025) = 99.641
    τθ = −30(0.866025) + 40(0.5) = −5.981

### S2: σx=−40, σy=100, τxy=−24, θ=−20°
    C = 30, half-difference = −70, R = √(70²+24²) = 74
    σ1 = 104, σ2 = −44, τmax = 74
    2θp1 is in the third quadrant: −180° + atan(48/140) = −161.075°, θp1 = −80.538°
    cos(−40°) = 0.766044, sin(−40°) = −0.642788
    σθ = 30 + (−70)(0.766044) + (−24)(−0.642788) = −8.196
    τθ = 70(−0.642788) + (−24)(0.766044) = −63.380

### R1 (rectangular): εa=500, εb=600, εc=−100, E=200 GPa, ν=0.3
    εx = 500, εy = −100, γxy = 1200 − 500 + 100 = 800
    C = 200, R = √(300²+400²) = 500, ε1 = 700, ε2 = −300
    θp1 = ½·atan(800/600) = 26.565°
    E/(1−ν²) = 200/0.91 = 219.7802 GPa
    σ1 = 219.7802(700 − 90)×10⁻³ = 134.066
    σ2 = 219.7802(−300 + 210)×10⁻³ = −19.780

### D1 (delta): εa=600, εb=300, εc=−300, E=70 GPa, ν=0.33
    εx = 600, εy = (600 − 600 − 600)/3 = −200, γxy = 2(600)/√3 = 692.820
    C = 200, R = √(400²+346.410²) = 529.150
    ε1 = 729.150, ε2 = −329.150
    θp1 = ½·atan(692.820/800) = 20.447°
    E/(1−ν²) = 70/0.8911 = 78.5546 GPa
    σ1 = 78.5546(729.150 − 108.620)×10⁻³ = 48.746
    σ2 = 78.5546(−329.150 + 240.620)×10⁻³ = −6.955

## AI assistance
Developed with AI assistance, as permitted by the assignment.

## Deploy on GitHub Pages
1. Create a public repository named `stress-bench`.
2. Upload the contents of this folder, so `index.html` is at the top level.
3. Settings → Pages → Source: *Deploy from a branch* → `main`, `/ (root)` → Save.
4. Replace `YOUR-USERNAME` in the live link above.
