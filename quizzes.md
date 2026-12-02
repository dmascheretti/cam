# Recap quizzes by chapter

A self-test to do after studying each chapter. **Easy** checks the basics (definitions, true/false, multiple choice), **medium** asks you to explain and compare, **hard** asks you to apply, calculate or connect chapters. Answer on paper or out loud first, then check. (On GitHub the answers are hidden until you click them.)

## L0.0 Introduction to CAM

**Easy — check the basics**

1. Who are the two historical figures used as the frame of the course, and what does each stand for?

   <details><summary>Answer</summary>

   Sakichi Toyoda = intelligent manufacturing (his loom stops when a thread breaks instead of mounting a faulty part). Walter Shewhart = embrace and measure variability, the root of statistical quality control.

   </details>

2. True or false: automation should aim at the maximum possible quality.

   <details><summary>Answer</summary>

   False. Aim at good quality: maximum quality means higher cost.

   </details>

3. Which industrial revolution is "this course", and what characterises it?

   <details><summary>Answer</summary>

   Industry 4.0 (about 2010): sensing and data. Industry 5.0 puts the human back in the system.

   </details>


**Medium — explain and compare**

1. Give the four reasons to automate from the chair example.

   <details><summary>Answer</summary>

   Productivity (lower cost per part); repeatability (process uncertainty shows up as quality problems); a faulty part sold to the market costs far more than a scrapped one (recalls, lost trust); flexibility to follow product changes (a phone takes about 1.5–2 years to market, a car about 5).

   </details>

2. An industrial 6-DOF robot positions to about 1 mm. Is that good enough?

   <details><summary>Answer</summary>

   It depends on what you make: fine for handling, disastrous for incremental sheet forming (Machina Labs), where you need closed-loop control of where the part and the actuators are. About 0.5 mm if well calibrated; a human hair is about 70 µm.

   </details>

3. Name the three process families and the three blocks of the course.

   <details><summary>Answer</summary>

   Melting/fusion (casting, welding), plastic deformation, chip removal. Blocks: process fundamentals → manufacturing automation → smart manufacturing.

   </details>


**Hard — apply and connect**

1. DMG Mori and Machina Labs answer the same problem in two different ways. Which problem, and what do they say about automation?

   <details><summary>Answer</summary>

   Making parts without long and costly set-ups. DMG Mori runs the process in the digital platform first (5-axis simulation, collision checks, even the measurement cycle). Machina Labs replaces a dedicated die (expensive and slow to make) with two robots that form the sheet incrementally: flexible instead of dedicated automation, paid for with a positioning accuracy that must be closed-loop controlled.

   </details>

2. Link Toyoda and Shewhart to an in-process monitoring system of the last part of the course.

   <details><summary>Answer</summary>

   Learning the natural variability of a sensor signal and alarming on unusual variation with a control chart is Shewhart; stopping the machine automatically when the alarm fires, so no faulty part moves on, is Toyoda's loom. Together they are the course's goal: intelligent, variability-aware manufacturing.

   </details>


## L1.1 Manufacturing and automation – introduction

**Easy — check the basics**

1. Mechanisation, robotisation and computerisation replace which human capabilities?

   <details><summary>Answer</summary>

   Power (muscle), manipulation, intelligence.

   </details>

2. List the levels of automation from top to bottom. Which way does data flow?

   <details><summary>Answer</summary>

   Enterprise → plant → cell/system → machine → device. The flow is bidirectional.

   </details>

3. NC machine tools, industrial robots and PLCs are examples of: (a) fixed, (b) programmable, (c) flexible automation?

   <details><summary>Answer</summary>

   (b) programmable.

   </details>


**Medium — explain and compare**

1. Model error vs disturbance: what is the difference? Give an example of each.

   <details><summary>Answer</summary>

   A model error is the uncertainty of the model itself and is affected by the control signal (a friction coefficient that varies from 0.09 to 0.145 with pressure, temperature and speed). A disturbance is everything beyond what the model should predict and is not affected by the control signal (springback after the main action, an unexpected obstacle or interruption).

   </details>

2. Why is Tesla's giga-casting fixed automation, and what is the risk?

   <details><summary>Answer</summary>

   One dedicated die makes one part. Changing the part needs a new die (engineering and manufacturing), and the swap stops production for days, while automotive downtime costs millions of euros a day. The die is also the design owner's intellectual property.

   </details>

3. What does supervisory control do, and why does it need process models?

   <details><summary>Answer</summary>

   It chooses the set-points from quality targets, constraints and models, e.g. not "keep the feed at 500 mm/min" but "which feed meets the quality target without excessive tool wear?". To answer it must predict how the process responds (e.g. cutting force = cutting pressure × chip area).

   </details>


**Hard — apply and connect**

1. You must drill 10 holes in an engine block. When do you choose a fixed multi-spindle head, when a CNC machine, and what must you check before assuming that fixed is faster?

   <details><summary>Answer</summary>

   It depends on the number of parts (many → fixed) and the number of variants (many → programmable). Compute the real cycle time first: drilling 10 holes at once generates large forces, and the dedicated tooling may cost more. Fixed is not automatically faster or cheaper.

   </details>

2. A robot mills wood quickly in the video but would be slow in metal. Explain it with the link between motion and process.

   <details><summary>Answer</summary>

   A straight line needs six coordinated motors instead of one or two linear axes, and the arm is compliant, so cutting forces deflect it. Going faster raises the forces and the power, hence the deflection: "a robot without load moves fast, a robot trying to cut cannot". Position → velocity → forces.

   </details>


## L1.2 Transformation by solidification – casting

**Easy — check the basics**

1. In sand casting, what are the cope, the drag and the cores?

   <details><summary>Answer</summary>

   Cope = top half of the mould, drag = bottom half, along the parting line; cores = inserts that form internal passages.

   </details>

2. Cold-chamber or hot-chamber die casting for aluminium alloys, and why?

   <details><summary>Answer</summary>

   Cold chamber: the melt is ladled into a separate shot sleeve for each shot (slower, less wear, more precise). Hot chamber (gooseneck immersed in the melt) is for Zn and Mg.

   </details>

3. True or false: in sand casting the metal is pushed into the mould by a piston.

   <details><summary>Answer</summary>

   False. Sand withstands any melt temperature but not force, so it is gravity casting: the speed comes only from the sprue height.

   </details>


**Medium — explain and compare**

1. Why must the sprue be tapered?

   <details><summary>Answer</summary>

   The metal accelerates as it falls (v = √(2gh)) and the flow rate Q = A·v is constant, so the section must shrink downwards. Otherwise the stream separates from the wall and aspirates air.

   </details>

2. What goes wrong if the mould fills too slowly, and if it fills too fast?

   <details><summary>Answer</summary>

   Too slowly: the metal freezes before filling (incomplete parts, isolated liquid regions). Too fast: turbulence, entrapped air and porosity, and damage to the mould.

   </details>

3. Why does the MPC for wheel casting control the maximum die temperature per cycle instead of the metal temperature?

   <details><summary>Answer</summary>

   You cannot put a sensor in the melt, so the die temperature is the proxy. Macro-shrinkage comes from liquid encapsulation: if the die temperatures near the critical region repeat the optimal cycle, the solidification path repeats. One value per cycle gives one target per cycle.

   </details>


**Hard — apply and calculate**

1. A sprue is 25 cm tall with a 2 cm² base, and the cavity is 1,200 cm³. Find the velocity at the base, the flow rate and the minimum filling time.

   <details><summary>Answer</summary>

   v = √(2·981·25) ≈ 221.5 cm/s; Q = 2·221.5 ≈ 443 cm³/s; T\_MF = 1,200/443 ≈ 2.7 s. It is a theoretical minimum: friction, bends and gate losses make the real time longer.

   </details>

2. A die-casting plunger of 30 cm² moves at 1.5 m/s through a 1.5 cm² gate into a 600 cm³ cavity. Find the gate velocity and the fill time, and say what you actually control on the machine.

   <details><summary>Answer</summary>

   v\_g = (30/1.5)·1.5 = 30 m/s; Q = 30·10⁻⁴·1.5 = 4.5·10⁻³ m³/s, so t = 600·10⁻⁶/4.5·10⁻³ ≈ 0.13 s. You control the plunger force and velocity, not the pressure; losses are real but hard to measure (C\_d < 1).

   </details>


## L1.3 Transformation by fusion welding

**Easy — check the basics**

1. Order these by power density: laser, oxyfuel, arc, electron beam, resistance.

   <details><summary>Answer</summary>

   Oxyfuel (\~10 W/mm²) < arc (\~50) < resistance (\~1,000) < laser (\~9,000) < electron beam (\~10,000).

   </details>

2. What is an autogenous weld?

   <details><summary>Answer</summary>

   A fusion weld made without filler metal (typical of laser and electron-beam welding).

   </details>

3. Which zone of a good weld is usually the weakest?

   <details><summary>Answer</summary>

   The heat-affected zone (HAZ): a good weld breaks near the HAZ, so a smaller seam (smaller HAZ) is usually safer.

   </details>


**Medium — explain and compare**

1. TIG vs MIG/MAG: electrode and shielding gas?

   <details><summary>Answer</summary>

   TIG: non-consumable tungsten electrode, inert gas (Ar, He). MIG/MAG: consumable wire that is also the filler; MIG uses inert gas, MAG an active mix with CO₂ that reacts with the pool.

   </details>

2. Conduction vs keyhole laser welding: threshold, mechanism, shape.

   <details><summary>Answer</summary>

   Below about 10⁶ W/cm², conduction: absorbed at the surface, then conducted; wide, shallow pool. Above it, keyhole: vaporisation opens a vapour cavity held open by vapour pressure; narrow, deep pool and near-100% absorption by multiple reflections, but an unstable keyhole traps porosity.

   </details>

3. Why is a smaller spot more effective than more power for raising power density?

   <details><summary>Answer</summary>

   PD ∝ P/d²: halving the spot quadruples the intensity, while doubling the power only doubles it. (Spot size is defined where the Gaussian peak falls to 13.5%.)

   </details>


**Hard — apply and calculate**

1. A 2 kW laser is focused to 0.4 mm, then to 1 mm. Which regime do you expect in each case?

   <details><summary>Answer</summary>

   0.4 mm: PD = 2,000/(π·0.2²) ≈ 15,900 W/mm² ≈ 1.6·10⁶ W/cm² → keyhole. 1 mm: 2,000/(π·0.5²) ≈ 2,550 W/mm² ≈ 2.5·10⁵ W/cm² → conduction.

   </details>

2. Same weld (width 0.6 mm, depth 2 mm, speed 3 m/min) in an Al alloy (E\_v = 2.60 J/mm³, absorptivity 0.3) and in steel (E\_v = 7.56 J/mm³, absorptivity 0.8). Minimum laser power for each?

   <details><summary>Answer</summary>

   Melted volume = 0.6·2·50 mm/s = 60 mm³/s. Al: 60·2.60/0.3 = 520 W. Steel: 60·7.56/0.8 ≈ 567 W. Al needs a third of the energy per volume, but its low absorptivity cancels most of the advantage. Real powers are higher because of conduction losses.

   </details>


## L1.4 Welding modelling and automation

**Easy — check the basics**

1. Name three ways to handle joint variability in robotic welding.

   <details><summary>Answer</summary>

   Touch sensing (the torch closes an electrical circuit when it touches the part), through-arc tracking (path correction from the welding current), vision seam tracking (laser line + camera).

   </details>

2. True or false: a photodiode gives an absolute measurement of the penetration depth.

   <details><summary>Answer</summary>

   False. It is indirect and needs teaching (an acceptance band built from reference welds). OCT measures the keyhole depth directly.

   </details>

3. What does a positioner control, unlike a spindle?

   <details><summary>Answer</summary>

   Position (it holds the part in the best orientation); a spindle turns indefinitely and you control its velocity.

   </details>


**Medium — explain and compare**

1. Distortion vs residual stress: same cause, different outcome. Explain, including the role of the fixture.

   <details><summary>Answer</summary>

   Both come from thermal stresses caused by non-uniform heating and cooling. A free part distorts; a clamped part keeps residual stress, which can be released later (unclamping, machining) and move the part. The fixture is a process choice.

   </details>

2. Apply the four design questions to a microphone on a laser weld.

   <details><summary>Answer</summary>

   (1) Measure the keyhole sound. (2) Separate it from noise with band-pass filtering, or learn its signature (FFT + model trained on many welds). (3) Timescale: a 10 mm weld at 30 mm/s lasts 0.33 s, and the sensor must be faster than the defect. (4) Act: if the signal says the depth drops, raise the power or lower the speed, from the heat balance.

   </details>

3. Camera vs photodiode vs OCT for monitoring a weld.

   <details><summary>Answer</summary>

   Space vs time: a camera gives rich spatial data but a lower frame rate and heavy processing; a photodiode is a one-pixel camera, very fast but indirect; OCT gives the keyhole depth directly and fast.

   </details>


**Hard — apply and calculate**

1. A defect forms within 5 ms. Option A: camera, 1 ms acquisition + 3 ms processing + 1 ms communication + 2 ms actuation. Option B: photodiode, 0.02 + 0.5 + 1 + 2 ms. Which can close the loop?

   <details><summary>Answer</summary>

   A: 7 ms > 5 ms, too slow. B: 3.52 ms < 5 ms, usable, provided it observes a controllable state with enough SNR and samples above twice the process frequency.

   </details>

2. With the Rosenthal point source, estimate the centre-line cooling rate at the melting point of steel (k = 52 W/m·K, T − T₀ = 1475 K) for Q = 1 kW and v = 1 m/s. What speed keeps the same rate at Q = 10 kW?

   <details><summary>Answer</summary>

   ∂T/∂t = 2πk(v/Q)(T − T₀)² = 2π·52·(1/1000)·1475² ≈ 7.1·10⁵ °C/s. The rate depends on v/Q, so 10× the power needs about 10× the speed (\~10 m/s); at 10 kW and 1 m/s it drops to \~7.1·10⁴ °C/s.

   </details>


## L1.5 Transformation by chip removal – turning and tool life

**Easy — check the basics**

1. A depth of cut of 2 mm reduces the diameter by how much?

   <details><summary>Answer</summary>

   4 mm (a\_p = (D₀ − D\_f)/2).

   </details>

2. Which wear is measured by VB, and where is crater wear?

   <details><summary>Answer</summary>

   VB = flank wear (average), which affects dimensional accuracy and surface finish; crater wear is on the rake face, where the chip slides.

   </details>

3. True or false: tool life ends when the tool breaks.

   <details><summary>Answer</summary>

   False. It ends when wear reaches the limit you choose (e.g. VB about 0.5 mm); after breakage the tool has already cut unreliable parts.

   </details>


**Medium — explain and compare**

1. Where does Ra ≈ f²/(32r) come from, and when does it hold?

   <details><summary>Answer</summary>

   Each revolution leaves the imprint of the nose radius with period f: R\_t = f²/(8r) and Ra ≈ R\_t/4. It holds only without vibration and without tool wear.

   </details>

2. Why not use a flat tool (r → ∞) to get Ra → 0?

   <details><summary>Answer</summary>

   The flat face would rub on surface it isn't cutting, so friction heats and oxidises the surface; very large radii also leave a large imprint at the end of the cut. There is no single optimum.

   </details>

3. Name the three heat zones in cutting and what coolant does.

   <details><summary>Answer</summary>

   Primary = shearing the material (useful); secondary = chip sliding on the rake face; tertiary = flank rubbing the new surface. Coolant lubricates (less friction) and carries heat away. About 98% of the energy becomes heat.

   </details>


**Hard — apply and calculate**

1. D₀ = 60 mm → D\_f = 56 mm, n = 800 rpm, f = 0.25 mm/rev, L = 150 mm, r = 1.2 mm, κ\_r = 90°, k\_cs = 2000 N/mm², x = 0.25. Find v, t\_m, Ra, F\_c and P.

   <details><summary>Answer</summary>

   a\_p = 2 mm; v = π·60·800/1000 ≈ 150.8 m/min; t\_m = 150/(0.25·800) = 0.75 min = 45 s; Ra = 0.25²/(32·1.2)·10³ ≈ 1.63 µm; h\_D = 0.25 mm, k\_c = 2000/0.25^0.25 ≈ 2828 N/mm², F\_c = 2828·0.25·2 ≈ 1414 N; P = 1414·150.8/60 ≈ 3.55 kW.

   </details>

2. Taylor tests give T = 8 min at 250 m/min and T = 30 min at 180 m/min. Find n, C and the life at 200 m/min.

   <details><summary>Answer</summary>

   n = ln(250/180)/ln(30/8) ≈ 0.249; C = 250·8^0.249 ≈ 419 m/min; T = (419/200)^(1/0.249) ≈ 19.6 min. Two tests are enough because log T vs log v is a straight line.

   </details>


## L1.6 Milling, drilling and process control in machining

**Easy — check the basics**

1. In up milling, does the chip start thin or thick?

   <details><summary>Answer</summary>

   Thin: it starts at zero thickness and grows, so the force increases and tends to lift the workpiece. In down milling the tooth enters at maximum thickness and the force drops to zero.

   </details>

2. How are f, f\_z and the feed velocity v\_f related?

   <details><summary>Answer</summary>

   f = Z·f\_z (mm/rev) and v\_f = f\_z·Z·n (mm/min).

   </details>

3. True or false: face milling with the cutter over the part is pure up milling.

   <details><summary>Answer</summary>

   False. It is both: up milling until the cutter axis, then down milling.

   </details>


**Medium — explain and compare**

1. Forced vibration vs chatter.

   <details><summary>Answer</summary>

   Forced vibration comes from an external periodic excitation and is easy to identify. Chatter is self-excited, from the interaction between the cut and the dynamic stiffness of machine, spindle, tool, part and fixture, which changes as material is removed. Remedies: stiffness, damping, parameters inside the stability lobes.

   </details>

2. Why do you sum torques, not forces, over the teeth, and when do you use the peak or the average method?

   <details><summary>Answer</summary>

   Each tooth's force points in a different direction, but all torques act about the spindle axis. z ≤ 1: size on the peak (maximum chip thickness); z > 2: average chip thickness × number of teeth in contact; 1 < z < 2: compute numerically.

   </details>

3. ACO vs GAC, with an example each.

   <details><summary>Answer</summary>

   ACO optimises a performance index during the cut by changing feed and speed (e.g. lower the feed where the axial depth grows to keep power roughly constant). GAC compensates geometric errors between parts or features (e.g. probe a shaft that grows conical with tool wear and correct the tool offset).

   </details>


**Hard — apply and calculate**

1. Slab milling: D = 60 mm, Z = 4, n = 1000 rpm, f\_z = 0.1 mm, a\_e = 10 mm, a\_p = 10 mm, k\_cs = 1800 N/mm², x = 0.25. Find v\_f, MRR, the approach distance, the teeth in contact and the peak power.

   <details><summary>Answer</summary>

   v\_f = 0.1·4·1000 = 400 mm/min; MRR = 10·10·400 = 40,000 mm³/min; A = √(10·50) ≈ 22.4 mm. cosφ = 1 − 2·10/60 → φ ≈ 48.2° = 0.841 rad; z = 0.841/(2π/4) ≈ 0.54 ≤ 1, so use the peak: h\_max = 0.1·sin48.2° ≈ 0.0745 mm, k\_c = 1800/0.0745^0.25 ≈ 3445 N/mm², F ≈ 3445·0.0745·10 ≈ 2570 N, T = 2570·0.03 ≈ 77 Nm, ω = 104.7 rad/s, P\_max ≈ 8.1 kW.

   </details>

2. Drill Ø20 mm, f = 0.15 mm/rev, v\_c = 100 m/min, k\_c = 2200 N/mm² (given), machine 5 kW at 85%. Is it feasible?

   <details><summary>Answer</summary>

   Per lip A = (f/2)(D/2) = 0.75 mm², F = 1650 N acting at D/4 = 5 mm: T = 2·1650·0.005 = 16.5 Nm. n = 100,000/(π·20) ≈ 1592 rpm, ω ≈ 166.7 rad/s, P ≈ 2.75 kW < 4.25 kW available: feasible.

   </details>


## L1.7 Transformation by deformation: forming processes

**Easy — check the basics**

1. Blanking vs punching?

   <details><summary>Answer</summary>

   In blanking the cut-out piece (blank) is the part; in punching the cut-out (slug) is scrap and the hole is the feature. The force is the same.

   </details>

2. What does a strain-hardening exponent n > 0 in the data tell you about the process?

   <details><summary>Answer</summary>

   It is cold working (hot working has n → 0, no strain hardening).

   </details>

3. Which strength enters the force for shearing, and which for bending?

   <details><summary>Answer</summary>

   Shearing: the UTS (you must break the metal). Bending: the yield strength (you only need it to flow).

   </details>


**Medium — explain and compare**

1. Shearing and deep drawing look alike. Why does one cut and the other not?

   <details><summary>Answer</summary>

   Drawing has radii on punch and die (shearing has sharp edges that concentrate pressure), a larger clearance (\~1.1t vs a small one) and a blank holder that slows the flange so it flows without wrinkling.

   </details>

2. Where and why does a deep-drawn cup fail?

   <details><summary>Answer</summary>

   All the punch force reaches the flange through the walls, so the walls are in tension and tear near the bottom corner (most accumulated strain). The flange is in circumferential compression, so it wrinkles without a blank holder. Earing comes from anisotropy.

   </details>

3. Why use the average flow stress Kεⁿ/(1+n) instead of Kεⁿ?

   <details><summary>Answer</summary>

   When the strain grows through the deformation zone (e.g. rolling: zero at entry, full at exit), the force depends on the average resistance, not the final one.

   </details>


**Hard — apply and calculate**

1. Bend allowance for a 90° bend in 2 mm sheet with R = 6 mm, then with R = 3 mm.

   <details><summary>Answer</summary>

   R = 6 ≥ 2t → K\_ba = 0.5: A\_b = 2π(90/360)(6 + 1) ≈ 11.0 mm. R = 3 < 2t → K\_ba = 0.33: A\_b = (π/2)(3 + 0.66) ≈ 5.75 mm. The neutral axis moves inwards in the hard bend.

   </details>

2. Sheet 500 mm wide, 2 mm thick, UTS = 400 MPa, σ\_y = 250 MPa, die opening 16 mm. Compare the shearing and the bending force with the slide models.

   <details><summary>Answer</summary>

   F\_shear = 400·500·2 = 400 kN; F\_bending = 250·500·2²/16 ≈ 31 kN. Bending needs about a tenth of the force: it only needs yielding, over a bending lever.

   </details>


## L1.8 Sheet-metal forming control and automation

**Easy — check the basics**

1. True or false: a perfectly repeatable press stroke gives perfectly repeatable bend angles.

   <details><summary>Answer</summary>

   False. The sheet varies (thickness, yield, E, hardening, anisotropy) and so does friction, so the angle varies unless the product state is measured or inferred.

   </details>

2. Where is the neutral axis in bending, and what happens to material near it?

   <details><summary>Answer</summary>

   About 0.4t from the inner surface (closer for sharp bends). Near it the material stays elastic and pulls the part back after unloading: springback.

   </details>

3. Which actuator gives the highest force, which the finest motion?

   <details><summary>Answer</summary>

   Hydraulic/servo-hydraulic for force (and it can control position, velocity and force during the stroke); piezoelectric for tiny, very precise motion.

   </details>


**Medium — explain and compare**

1. Why measure both the loaded and the unloaded bend angle?

   <details><summary>Answer</summary>

   Their difference is the springback. Laser triangulation or image analysis measures the angle with the punch in contact and after release (as in the CAM Shop).

   </details>

2. Why measure the punch–die relative position under load and not the encoder position?

   <details><summary>Answer</summary>

   Under load the frame itself deflects (C-frame example), so the encoder can say the punch reached its position while the part reflects the deflection.

   </details>

3. Rank the springback control strategies.

   <details><summary>Answer</summary>

   Open-loop overbend from tables (fails when the material changes) → direct feedback part to part on the stroke → model-based (partial bend, measure loaded and unloaded angles, fit the material parameters, compute the final stroke) → adaptive updating of the parameters (slower than the noise, faster than the drift).

   </details>


**Hard — apply and calculate**

1. Steel sheet t = 1.5 mm, Y′ = 350 MPa, E′ = 224 GPa, bent over a punch radius r = 100 mm with a bend arc length of 50 mm (elastic–perfectly plastic). Find the radius after springback and the springback angle.

   <details><summary>Answer</summary>

   1/r − 1/r′ = 3Y′/(tE′) = 1050/336,000 = 0.003125 mm⁻¹, so 1/r′ = 0.01 − 0.003125 → r′ ≈ 145 mm. Δθ ≈ 50·0.003125 = 0.156 rad ≈ 9°.

   </details>

2. t = 2 mm, r = 200 mm, Y′ = 250 MPa, E′ = 224 GPa. Does the outer fibre yield, and how much of the thickness stays elastic? What residual stress remains at the outer surface?

   <details><summary>Answer</summary>

   Outer strain z/r = 1/200 = 0.005 > ε\_y = 250/224,000 ≈ 0.00112, so it yields. z\_e = ε\_y·r ≈ 0.223 mm, so 2·0.223 = 0.446 mm ≈ 22% of the thickness is elastic core (large springback). After unloading the outer surface is at −Y/2 (compression), although it was in tension under load.

   </details>


## L1.9 Cost estimation in manufacturing

**Easy — check the basics**

1. What must hold between cost, price and value for a viable product?

   <details><summary>Answer</summary>

   Cost < price < value.

   </details>

2. Fixed vs variable cost per unit as N grows?

   <details><summary>Answer</summary>

   Fixed cost per unit F/N falls (infinite at N = 0); variable cost per unit v stays constant, so C\_unit tends to v.

   </details>

3. Why is the purchased material m/(1 − f) and not m?

   <details><summary>Answer</summary>

   Part of the material becomes scrap (sprues, chips, trims): with scrap fraction f you must buy more than the part's mass.

   </details>


**Medium — explain and compare**

1. Read the unit-cost model term by term: how can you reduce the cost?

   <details><summary>Answer</summary>

   C\_unit = mC\_m/(1 − f) + C\_t/N + (C\_c/(L·t\_wo) + C\_oh)/Ṅ. Reduce scrap f, produce more parts N, load the machine more (L), produce faster (Ṅ). Convert t\_wo to hours.

   </details>

2. Why is a higher-technology process not automatically cheaper?

   <details><summary>Answer</summary>

   It usually has higher tooling and capital costs, which only pay off above a crossover quantity. At small N tooling and capital dominate; at large N the time-related costs (overhead) dominate.

   </details>

3. Why is v\_min (minimum cost) lower than v\_max (maximum production rate)?

   <details><summary>Answer</summary>

   The cost optimum also pays for the cutting edges (C\_e), so it favours longer tool life, i.e. a lower speed. Use v\_max when the machine is the bottleneck, and check that it is compatible with power, force, rigidity and finish.

   </details>


**Hard — apply and calculate**

1. Process A: C\_t = €2,000, C\_c = €50,000, Ṅ = 10 parts/h. Process B: C\_t = €40,000, C\_c = €400,000, Ṅ = 100 parts/h. Both: C\_oh = €40/h, L = 0.5, t\_wo = 5 years, same material. Find the crossover quantity.

   <details><summary>Answer</summary>

   Hours = 24·365·5·0.5 = 21,900 h. A: 2,000/N + (50,000/21,900 + 40)/10 ≈ 2,000/N + 4.23. B: 40,000/N + (400,000/21,900 + 40)/100 ≈ 40,000/N + 0.58. Equal when 38,000/N = 3.65 → N ≈ 10,400 parts; below it A is cheaper, above it B.

   </details>

2. Taylor n = 0.25, C = 300 m/min, tool change T\_t = 2 min, edge cost C\_e = €2, machine + overhead rate C\_r = €1.5/min. Find T and v for maximum production rate and for minimum cost.

   <details><summary>Answer</summary>

   T\_max = (1/n − 1)·T\_t = 3·2 = 6 min, v\_max = 300/6^0.25 ≈ 192 m/min. T\_min = (1/n − 1)(T\_t + C\_e/C\_r) = 3·(2 + 1.33) = 10 min, v\_min = 300/10^0.25 ≈ 169 m/min. As expected, v\_min < v\_max.

   </details>

3. Price €30, part 0.5 kg at €8/kg with f = 0.2, C\_c = €200,000, L = 0.5, t\_wo = 5 years, Ṅ = 20 parts/h, C\_oh = €60/h, C\_t = €50,000. Break-even quantity?

   <details><summary>Answer</summary>

   Material 0.5·8/0.8 = €5; capital 200,000/(21,900·20) ≈ €0.46; overhead 60/20 = €3. N\_BE = 50,000/(30 − 5 − 0.46 − 3) ≈ 2,320 parts.

   </details>


## L2.1 CNC machine tools

**Easy — check the basics**

1. Which axis is Z on any CNC machine, and which way is positive?

   <details><summary>Answer</summary>

   The spindle axis; positive with the tool moving away from the workpiece.

   </details>

2. What do M03, M05, M06 and M30 do?

   <details><summary>Answer</summary>

   Spindle clockwise, spindle stop, automatic tool change, end of program.

   </details>

3. Accuracy, repeatability, resolution: define each.

   <details><summary>Answer</summary>

   Accuracy = average positioning error (bias); repeatability = spread of repeated positionings; resolution = smallest axis displacement. A machine can be very repeatable but wrong.

   </details>


**Medium — explain and compare**

1. Why must you never disengage from the material with G00?

   <details><summary>Answer</summary>

   In G00 each axis runs at its own rapid rate with no computed path, so the motion may not be a straight line, with a risk of jerks and collisions. First move away with G01, then rapid with G00.

   </details>

2. With G96 (constant cutting speed), why must you set a maximum spindle speed?

   <details><summary>Answer</summary>

   n = v/(πD) goes to infinity as D → 0, e.g. when facing towards the centre. You cap the rpm and accept a lower v near the axis.

   </details>

3. Concentric vs zigzag pocketing?

   <details><summary>Answer</summary>

   Concentric (offset) paths keep the tool engagement constant, so force and power stay steady; zigzag gives force jumps at the corners, where the engagement suddenly rises, with a risk of breaking the tool.

   </details>


**Hard — apply and calculate**

1. Write the turning blocks: rapid to a safety point at Ø20, 2 mm from the face; turn Ø20 for 15 mm at 0.2 mm/rev; taper to Ø40 at Z−25; retract safely. What must be active before?

   <details><summary>Answer</summary>

   N10 G00 X20 Z2 / N20 G01 Z-15 F0.2 / N30 G01 X40 Z-25 / N40 G01 X42 (move off the part) / N50 G00 X70 Z10. Before: feed in mm/rev (G95), spindle speed S and direction M03 (the spindle won't start without both), absolute coordinates G90 with X on the diameter.

   </details>

2. A spindle has constant torque up to its base speed of 1540 rpm and a rated power of 11 kW. What is its maximum torque, and is a cut needing 7 kW at 800 rpm feasible?

   <details><summary>Answer</summary>

   T\_max = P/ω\_base = 11,000/(2π·1540/60) ≈ 68 Nm. At 800 rpm (ω ≈ 83.8 rad/s) the spindle can give at most 68·83.8 ≈ 5.7 kW: not feasible, it is torque-limited (the cut needs ≈ 84 Nm). Raise the speed, or reduce the depth or the feed.

   </details>


## L2.2 Robotic manipulators for manufacturing

**Easy — check the basics**

1. Joint types of a Cartesian robot, a SCARA and an articulated arm?

   <details><summary>Answer</summary>

   Cartesian PPP, SCARA RRP, articulated RRR + a wrist (6 DOF). P = prismatic, R = revolute.

   </details>

2. Which move keeps the TCP on a straight line, MoveL or MoveJ?

   <details><summary>Answer</summary>

   MoveL (it can stop at a singularity). MoveJ interpolates the joints, so the TCP path is not straight; it is used for fast repositioning.

   </details>

3. Typical stiffness of a CNC machine vs a robot?

   <details><summary>Answer</summary>

   CNC > 50 N/µm; robot < 1 N/µm (with low natural frequencies).

   </details>


**Medium — explain and compare**

1. Why refer all targets to a work-object frame?

   <details><summary>Answer</summary>

   If the part moves, you re-teach only the work object instead of every point. The base frame is useless for the process; the TCP and the work object are what matter.

   </details>

2. Why can inverse kinematics have several, infinite or no solutions, and why do you specify the configuration (confdata)?

   <details><summary>Answer</summary>

   Several arm configurations reach the same TCP pose; redundancy gives infinite ones; joint limits or reach give none. The configuration matters for collisions, stability under process forces, speed and avoiding singularities, so you choose it with process knowledge.

   </details>

3. Compare the programming methods.

   <details><summary>Answer</summary>

   Online teach pendant: easiest, short set-up, less accurate. Offline coding: needs programming skill, no visual feedback, allows complex programs. Offline simulation: needs software skill, safe and cheap testing. Lead-through (cobots): move the arm by hand and store points.

   </details>


**Hard — apply and calculate**

1. A milling force of 200 N acts on a robot (stiffness 1 N/µm) and on a CNC machine (50 N/µm). Compare the deflections. What force keeps the robot within 50 µm?

   <details><summary>Answer</summary>

   Robot: 200 µm; CNC: 4 µm. To stay within 50 µm the robot can take only 50 N, hence soft materials (wood, foam, polymers), low-force paths or error compensation for robot machining.

   </details>

2. Deep drawing needs a €500k press and a €50k die; robotic incremental forming needs a €205k cell but costs about €200 more per part in time. Ignoring other costs, below which quantity is the robot cheaper?

   <details><summary>Answer</summary>

   550,000/N = 205,000/N + 200 → N = 345,000/200 ≈ 1,700 parts. For one-offs and small batches the robot wins (5 deep-drawn parts would cost €110k each); the difficulty moves to programming and process knowledge.

   </details>


## L3.1 Smart manufacturing – introduction

**Easy — check the basics**

1. What are the two questions of statistical process monitoring, and which tool answers each?

   <details><summary>Answer</summary>

   Is the process stable (in statistical control)? → control charts. Is it capable of meeting the specifications? → capability analysis.

   </details>

2. Give a continuous and a discrete quality characteristic.

   <details><summary>Answer</summary>

   Continuous: turned diameter, wall thickness, hardness, flatness. Discrete: number of scratches, number of nonconforming parts in a sample.

   </details>

3. Phase I vs Phase II?

   <details><summary>Answer</summary>

   Phase I (design) estimates the control limits from in-control samples; Phase II (use) checks new samples against them, and a point outside signals a possible assignable cause.

   </details>


**Medium — explain and compare**

1. The natural tolerance is narrow enough but off-centre. What does it mean and what do you do?

   <details><summary>Answer</summary>

   The process is precise but not accurate (a bias, e.g. wrong machine settings): re-centre it.

   </details>

2. "Detect as early as possible": why does that depend on the volume?

   <details><summary>Answer</summary>

   If you make millions, stopping after one bad part is early; if you make one part or one batch, finding the fault at the end is already too late, so "early" means during the process.

   </details>

3. Product monitoring vs process (signal) monitoring?

   <details><summary>Answer</summary>

   Product: quality characteristics measured after production, hours or days of latency. Process: sensor signals during production, seconds of latency, and data that become complex, big, fast and multi-stream.

   </details>


**Hard — apply and connect**

1. A pin must be 20 ± 0.05 mm. Natural tolerances: A 20.00 ± 0.01, B 20.00 ± 0.08, C 20.04 ± 0.02, D 20.00 ± 0.03. Classify each.

   <details><summary>Answer</summary>

   A too precise (works but over-invested); B too imprecise (makes nonconforming parts); C narrow but off-centre: it reaches 20.06 > 20.05, so re-centre it; D adequate (inside with margin, centred). All of this holds only if the process is stable.

   </details>

2. A titanium bracket is milled for 20 h and inspected only at the end; a fault appears at hour 5. What is lost, and what would you do instead?

   <details><summary>Answer</summary>

   The whole block and 20 h of machine time. Models set the process but don't see disturbances; intermittent measurements still stop the machine. Monitor in-process signals (vibration, spindle power, force), learn their in-control behaviour, and alarm during the cut. This is the shift from product to process monitoring.

   </details>


## L3.2 Smart manufacturing – sensing and data mining

**Easy — check the basics**

1. In-situ vs ex-situ?

   <details><summary>Answer</summary>

   In-situ = the sensor is inside the machine where the process happens; ex-situ = outside it (metrology room, test facility).

   </details>

2. Frequency range of acoustic emission in machining, and the sampling it needs?

   <details><summary>Answer</summary>

   About 100–500 kHz (AE in general \~100 kHz–1 MHz); sample at ≥ 1 MHz. Affordable because it is a 1-D signal.

   </details>

3. Where do you detect a broken tool: edge, factory or cloud?

   <details><summary>Answer</summary>

   At the edge (ms–s): time-critical events must be handled next to the machine. Slow drifts (wear over hours, machine accuracy over months) can go to the factory or the cloud.

   </details>


**Medium — explain and compare**

1. Direct vs indirect measurement, with an example of each. Why does the indirect one need data?

   <details><summary>Answer</summary>

   Direct: the quality characteristic itself (laser scanner → geometry, touch probe → dimensions). Indirect: a process quantity as a proxy (cutting force → tool wear, AE → breakage). The link is a process model, and you need data to know "how high is high" without false alarms.

   </details>

2. Continuous vs burst acoustic emission?

   <details><summary>Answer</summary>

   Continuous = stationary, from chip formation, friction and wear; burst = short and high-amplitude, from chipping, cracking or tool breakage.

   </details>

3. Why does welding need in-process monitoring more than machining or forming?

   <details><summary>Answer</summary>

   A weld hides its defects inside (pores, lack of penetration), welds are safety-critical, and they are mostly made by robots whose positioning the sensors must also correct. A machined or formed part can be measured afterwards.

   </details>


**Hard — apply and calculate**

1. A 3-tooth mill runs at 12,000 rpm, then a 4-tooth mill at 24,000 rpm. Find the tooth-passing frequencies. Can a dynamometer with \~1 kHz bandwidth follow them?

   <details><summary>Answer</summary>

   12,000/60·3 = 600 Hz (sample above 1.2 kHz; within the bandwidth, though harmonics may not be). 24,000/60·4 = 1,600 Hz: above the bandwidth, so the dynamometer can't resolve single teeth. Check the sensor against the phenomenon.

   </details>

2. A triaxial accelerometer is sampled at 25 kHz per axis with 2-byte samples during an 8 h shift. How much data, and what does it imply?

   <details><summary>Answer</summary>

   25,000·3·2·8·3600 ≈ 4.3 GB per shift from one sensor. Extract features at the edge (windows → RMS, peaks, band energy), store and send only those, and train the models on historical data in the cloud.

   </details>


## L3.3 Statistical process monitoring part 1 – SPC fundamentals

**Easy — check the basics**

1. With K = 3, what are α and ARL₀?

   <details><summary>Answer</summary>

   α = 0.0027 (0.27%, 0.00135 per tail) and ARL₀ = 1/α ≈ 370 samples between false alarms.

   </details>

2. Type I vs Type II error?

   <details><summary>Answer</summary>

   Type I (α) = false alarm: the process is in control but a point falls outside. Type II (β) = missed detection: the process is out of control but the point falls inside. Power = 1 − β.

   </details>

3. Which limits come from the customer, control limits or specification limits?

   <details><summary>Answer</summary>

   Specification limits (fixed by design, applied to single parts). Control limits come from process data, apply to sample statistics (X̄, R, S) and only say whether the process is stable.

   </details>


**Medium — explain and compare**

1. Common vs special (assignable) causes: what do you do about each?

   <details><summary>Answer</summary>

   Common causes = natural variability from many small sources; reducing it means improving the process itself (management, investment). A special cause is a momentary fault (wrong setting, worn tool): find it, remove it and act on the parts.

   </details>

2. Why design the R chart before the X̄ chart?

   <details><summary>Answer</summary>

   The X̄ limits use the dispersion (σ̂ = R̄/d₂, limits x̄̄ ± A₂R̄), so the dispersion must be in control first. A sample removed for a cause is removed from both charts.

   </details>

3. X̄–R, X̄–S or I–MR: when do you use each?

   <details><summary>Answer</summary>

   X̄–R for small, constant subgroups (n ≤ 6); X̄–S for larger or variable n (more precise, uses every point); I–MR when only one value per sample is possible (one big part a day, continuous processes, KPIs, sensor features).

   </details>


**Hard — apply and calculate**

1. Phase 1: 20 subgroups of n = 5 give x̄̄ = 50.02 mm and R̄ = 0.10 mm (A₂ = 0.577, D₃ = 0, D₄ = 2.114, d₂ = 2.326). Find the limits of both charts and σ̂.

   <details><summary>Answer</summary>

   X̄: 50.02 ± 0.577·0.10 → \[49.962, 50.078\] mm. R: UCL = 2.114·0.10 = 0.211 mm, LCL = 0, CL = 0.10. σ̂ = 0.10/2.326 ≈ 0.043 mm.

   </details>

2. The mean shifts by 1.5σ. Compare n = 4 and n = 1 (K = 3, one sample per hour): β, ARL₁ and the average time to signal.

   <details><summary>Answer</summary>

   β = Φ(3 − 1.5√n) − Φ(−3 − 1.5√n). n = 4: Φ(0) − Φ(−6) ≈ 0.50, ARL₁ = 2, ATS ≈ 2 h. n = 1: Φ(1.5) − Φ(−4.5) ≈ 0.933, ARL₁ ≈ 15, ATS ≈ 15 h. A larger n detects the same shift much sooner.

   </details>


## L3.4 Statistical process monitoring part 2 – in-process monitoring

**Easy — check the basics**

1. Name four time-domain features of a signal window.

   <details><summary>Answer</summary>

   Any of: mean, standard deviation, skewness, kurtosis, peak, peak-to-peak, RMS, crest factor.

   </details>

2. True or false: the RMS of a window is normally distributed by construction.

   <details><summary>Answer</summary>

   False. RMS squares every value, so it is non-negative and usually skewed: non-normal by construction (like energy, spectral power and peaks).

   </details>

3. Gapping vs batching?

   <details><summary>Answer</summary>

   Gapping keeps only every g-th observation so the autocorrelation vanishes; batching groups consecutive observations into windows long enough to absorb the dependence and charts their summary features.

   </details>


**Medium — explain and compare**

1. Window length and overlap: what does each trade off?

   <details><summary>Answer</summary>

   A longer window gives more stable statistics and spectra but poorer time resolution. More overlap gives faster updates but redundant, autocorrelated features. A windowed spectrum shows when a frequency changes; the FFT of the whole signal doesn't.

   </details>

2. How do you check normality and independence qualitatively?

   <details><summary>Answer</summary>

   Normality: a normal probability plot (ordered data vs expected cumulative probability; normal data lie on a line), or a histogram with two peaks or strong skew. Independence: the sample autocorrelation function; bars outside the dashed band mean significant autocorrelation.

   </details>

3. KDE bandwidth: what happens if it is too large or too small?

   <details><summary>Answer</summary>

   Too large: underfitting, the estimate is over-smoothed and hides features of the distribution. Too small: overfitting, it follows the sample's quirks. Compare it with the empirical CDF.

   </details>


**Hard — apply and calculate**

1. A force signal at 50 kHz is cut into 0.1 s windows with 50% overlap. How many samples per window, and how many feature values per second and per hour? Compare with the raw data. What does the overlap do to the features?

   <details><summary>Answer</summary>

   50,000·0.1 = 5,000 samples per window; the shift is 0.05 s, so 20 values per second and 72,000 per hour, against 180 million raw points per hour. The overlap makes consecutive features share data, so they are autocorrelated: check the ACF, or use gapping, batching or a model-based chart.

   </details>

2. In a normal probability plot of 20 values, which cumulative probability and which standard-normal quantile go with the smallest and the largest value? For a one-sided KDE chart with α = 0.0027, which percentile is the UCL?

   <details><summary>Answer</summary>

   pᵢ = (i − 0.5)/n: 0.025 and 0.975, i.e. z ≈ −1.96 and +1.96. One-sided UCL = the 99.73rd percentile of the KDE, with LCL = 0 if the statistic can't be negative (two-sided: the 0.135th and the 99.865th).

   </details>


## L3.5 Smart manufacturing – PCA and multivariate process monitoring

**Easy — check the basics**

1. With p independent charts each at α, what is the familywise false-alarm probability?

   <details><summary>Answer</summary>

   α′ = 1 − (1 − α)^p. Bonferroni (any dependence): α′ ≤ Σαᵢ, so use αᵢ = α\_fam/p.

   </details>

2. Why does the χ² (or T²) chart have only an upper limit?

   <details><summary>Answer</summary>

   The statistic n(x̄ − μ)′Σ⁻¹(x̄ − μ) is a squared distance, so it can't be negative: LCL = 0. The χ² degrees of freedom equal the number of variables p.

   </details>

3. Scores vs loadings in PCA?

   <details><summary>Answer</summary>

   Scores = the projections of the data on the principal components (the new variables); loadings = the eigenvector coefficients, i.e. the weights of the original variables in each component.

   </details>


**Medium — explain and compare**

1. Explain regions A, B and C (two separate charts vs one χ² chart).

   <details><summary>Answer</summary>

   Separate charts give a rectangle, the joint region is an ellipse. A: inside the rectangle, outside the ellipse = an out-of-control pair the separate charts miss (Type II). B: inside the ellipse, outside the rectangle on one variable = a false alarm (Type I). C: outside on both, inside the ellipse = a double false alarm.

   </details>

2. Why add an SSE chart to the T² chart on the retained PCs?

   <details><summary>Answer</summary>

   T² only sees variation along the retained components; a new kind of anomaly can appear in the discarded directions. The squared reconstruction error catches it. Alarm if either chart is out.

   </details>

3. When do you run PCA on the correlation matrix instead of the covariance matrix?

   <details><summary>Answer</summary>

   When the variables have different units or very different variances: standardise them (= correlation matrix). The two give different results and can't be converted into each other.

   </details>


**Hard — apply and calculate**

1. Five independent charts each run at α = 0.01. Familywise α′ and ARL₀? With Bonferroni, what α per chart gives α\_fam = 0.05?

   <details><summary>Answer</summary>

   α′ = 1 − 0.99⁵ ≈ 0.049, so ARL₀ ≈ 20 instead of 100. Bonferroni: αᵢ = 0.05/5 = 0.01, which widens every chart's limits and raises β.

   </details>

2. PCA on the correlation matrix of 5 standardised features gives eigenvalues 2.6, 1.3, 0.6, 0.3, 0.2. Find the explained and cumulative variance; how many PCs for a 90% threshold?

   <details><summary>Answer</summary>

   The total is 5 (= p, as it must be for standardised data). Explained: 52%, 26%, 12%, 6%, 4%; cumulative: 52%, 78%, 90%, 96%, 100%. Keep 3 PCs, then chart T² on the 3 scores + SSE.

   </details>

3. Two standardised, independent variables (μ = 0, σ = 1, n = 1). A sample gives (1.8, 1.8). With α′ = 0.05, compare the χ² chart with two separate charts matched to the same α′.

   <details><summary>Answer</summary>

   χ² = 1.8² + 1.8² = 6.48 > χ²₀.₀₅(2) = 5.99: out of control. Separate charts at α = 1 − √0.95 each use z ≈ 2.24, and 1.8 < 2.24 on both: in control. It is a region-A point: the separate charts miss it.

   </details>


## L3.6 Smart manufacturing – AI-driven monitoring and automation

**Easy — check the basics**

1. What are the support vectors of an SVM?

   <details><summary>Answer</summary>

   The points closest to the separating hyperplane, on the edge of the margin: only they define the solution.

   </details>

2. How many classes does Phase I of SPC have, and which SVM variant fits it?

   <details><summary>Answer</summary>

   One, the in-control data: the one-class SVM (support vector data description, SVDD).

   </details>

3. In federated learning, what leaves each factory?

   <details><summary>Answer</summary>

   Only the model's parameter updates, not the raw data; a server aggregates them and sends the global model back.

   </details>


**Medium — explain and compare**

1. What is the kernel trick?

   <details><summary>Answer</summary>

   Replace inner products with a kernel K (e.g. RBF exp(−γ‖x − y‖²)): the boundary becomes non-linear in the original space while the algorithm stays the linear one, working implicitly in a high-dimensional feature space.

   </details>

2. How does a one-class SVM work as a control chart, and what goes wrong with a bad kernel parameter?

   <details><summary>Answer</summary>

   It finds the minimum-volume region holding a chosen share of the Phase I data (the role of 1 − α). The statistic is each new point's kernel distance from the centre, the limit h is the boundary's distance. Overfitting (boundary hugging every point) gives false alarms; underfitting (a blob over empty space) misses shifts.

   </details>

3. Machine learning vs deep learning?

   <details><summary>Answer</summary>

   In ML you design the features from domain knowledge (RMS, band energy…) and the algorithm classifies or predicts from them; in DL the network learns the features itself from raw data such as images.

   </details>


**Hard — apply and connect**

1. A trained SVM has f(x) = −11 + 3x₁ + 4x₂, with the closest points at |f| = 1. Find the margin width and classify (2, 1) and (3, 2).

   <details><summary>Answer</summary>

   ‖β‖ = √(3² + 4²) = 5, so the margin is 2/5 = 0.4 wide. f(2, 1) = −11 + 6 + 4 = −1: class −1, exactly on the margin edge, so it is a support vector. f(3, 2) = −11 + 9 + 8 = 6: class +1.

   </details>

2. Choose the monitoring method: (a) 3 features in two clusters (two operating modes); (b) 40 roughly normal, correlated features; (c) raw camera images of each part.

   <details><summary>Answer</summary>

   (a) the T² ellipse would cover empty space, so a one-class SVM (or a p-dimensional KDE region). (b) PCA → T² on the retained scores + SSE. (c) deep learning that learns the features (or extracted features + PCA + T² if you need a light model on the machine).

   </details>
