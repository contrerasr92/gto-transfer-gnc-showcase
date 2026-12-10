# Wheel sizing study: the servicer docked to the client

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

## Objective and result

Can four reaction wheels in the pyramid of the mission plan (section 3.4) control the servicer docked to the client, and how large must one wheel be? The study reports; it does not choose a wheel.

1. Holding, capturing at the detumble exit rate and turning the stack (S1 to S3, four wheels and three): 26 of the 28 grid points are usable; the configured wheel (70 N m s, 0.1 N m) is usable, its peak wheel momentum at 61 % of capacity and its largest torque asked at 80 % of the limit.
2. The smallest usable capacity at each torque limit: 50 N m s at 0.05 N m; 35 N m s at 0.1 N m; 35 N m s at 0.2 N m; 35 N m s at 0.4 N m.
3. Stopping the client's own rate on wheels alone (S5, L2): the configured wheel stops the stack from up to 0.1 deg/s; the largest grid wheel (300 N m s, 0.4 N m) from up to 0.2 deg/s.
4. Following the client's rate before docking (S4, L1): the configured wheel follows up to 0.5 deg/s.
5. What the wheels cannot do, the thrusters do: the six couples stop the stack from 1 deg/s about X in 83.9 s with 0.39 kg of propellant (S6).
6. With one wheel out, the configured wheel's captures (S1) stay below capacity (peak wheel momentum 60.8 % of H) because unloading starts at 60 % of H; the wheels alone would reach 107 % (+X+Y-Z) and 106 % (+X+Y+Z) in the worst sign cases with wheel 1 out (closed form, under "The configured wheel and the class wheels").
7. The independent checks: V1 3 of 3 met, V2 75 of 76 met, V3 20 of 20 met, V4 24 of 24 met, V5 15 of 15 met, V6 3 of 3 met. Missed: V2 S4 about (1,1,1) at 0.5 deg/s (three wheels, wheel 4 out), drift 9.94e-04 N m s against 0.0001 N m s.

## Mass properties of the servicer, the client and the stack

Stack frame: the servicer's geometry frame. Origin at the centre of the servicer's -Z face; +Z through the docking face to the client and on to the client's Earth deck; Y the array axis of both bodies. The client's axes are parallel to the servicer's. Assumed design values of their class, not those of one particular spacecraft.

Components (assumed design values of their class, not those of one particular spacecraft):

| Body | Component | Mass | Centre, stack frame [m] | Shape |
|---|---|---|---|---|
| servicer | bus structure and equipment | 1,160.0 kg | (0.00, 0.00, 1.45) | box 2.1 x 1.8 x 2.9 m |
| servicer | docking system and rendezvous sensors | 70.0 kg | (0.00, 0.00, 3.15) | box 1.2 x 1.2 x 0.5 m |
| servicer | solar wing +Y | 85.0 kg | (0.00, 7.30, 1.50) | box 2 x 10.4 x 0.03 m |
| servicer | solar wing -Y | 85.0 kg | (0.00, -7.30, 1.50) | box 2 x 10.4 x 0.03 m |
| servicer | oxidiser | 224.2 kg | (0.00, 0.00, 0.80) | sphere radius 0.57 m |
| servicer | fuel | 135.8 kg | (0.00, 0.00, 2.00) | sphere radius 0.57 m |
| client | body with its residual propellant | 1,730.0 kg | (0.00, 0.00, 6.20) | box 2.8 x 2.8 x 5.6 m |
| client | solar wing +Y | 100.0 kg | (0.00, 9.20, 6.20) | box 2.5 x 12.6 x 0.03 m |
| client | solar wing -Y | 100.0 kg | (0.00, -9.20, 6.20) | box 2.5 x 12.6 x 0.03 m |
| client | reflector +X | 35.0 kg | (3.00, 0.00, 7.00) | box 2.6 x 2.6 x 0.05 m |
| client | reflector -X | 35.0 kg | (-3.00, 0.00, 7.00) | box 2.6 x 2.6 x 0.05 m |

Mass properties about each body's centre of mass (assumed design values of their class, not those of one particular spacecraft). The flight software knows the built-up stack; the simulated stack has its centre of mass displaced and products of inertia added, which stand for how well a client's mass properties are known.

| Body | Mass | Centre of mass [m] | Ixx / Iyy / Izz [kg m^2] | Ixy / Ixz / Iyz [kg m^2] | Principal moments [kg m^2] |
|---|---|---|---|---|---|
| servicer | 1,760 kg | (0.000, 0.000, 1.482) | 12,111 / 1,689 / 11,451 | 0 / 0 / 0 | 12,111 / 11,451 / 1,689 |
| client | 2,000 kg | (0.000, 0.000, 6.228) | 25,308 / 6,468 / 22,648 | 0 / 0 / 0 | 25,308 / 22,648 / 6,468 |
| stack | 3,760 kg | (0.000, 0.000, 4.007) | 58,505 / 29,244 / 34,099 | 0 / 0 / 0 | 58,505 / 34,099 / 29,244 |
| simulated stack | 3,760 kg | (0.030, 0.030, 4.007) | 58,505 / 29,244 / 34,099 | 300 / 300 / 300 | 58,512 / 34,113 / 29,222 |

Each wing is taken flat in the X-Y plane. A wing turning about Y to follow the Sun changes the stack's Ixx and Izz by under 0.2 per cent, which the study ignores.

![The stack to scale](figures/stack.png)

The stack to scale, seen along X and along Y, with the centres of mass of the servicer, the client and the stack. The wings are drawn flat in the X-Y plane.

## Reaction wheel set and thrusters

The pyramid of the plan: spin axes 35.26 deg above the X-Y plane at azimuths 45, 135, 225 and 315 deg. A body torque is shared among four wheels by the pseudo-inverse of the axis matrix, and among three (one out of use) by the inverse of the remaining 3 x 3 matrix. The weakest-direction torque and momentum are one wheel's limits times the factor below (1 / the largest row norm of the share).

| Wheel set | tau_weak / T = h_weak / H | tau_weak at T = 0.1 N m | h_weak at H = 70 N m s |
|---|---|---|---|
| four | 1.3333 | 0.1333 N m | 93.3 N m s |
| three | 0.8165 | 0.0816 N m | 57.2 N m s |

The six thruster couples, derived from the baseline's thruster positions and directions; a couple is a pure torque, the same on the stack as on the servicer. One thruster's mass flow is 3.516 g/s.

| Couple | Torque [N m, body axes] |
|---|---|
| +X | (18.00, 0.00, 0.00) |
| -X | (-18.00, 0.00, 0.00) |
| +Y | (0.00, 21.00, 0.00) |
| -Y | (0.00, -21.00, 0.00) |
| +Z | (0.00, 0.00, 21.00) |
| -Z | (0.00, 0.00, -21.00) |

## Criteria and tolerances fixed before the study

Everything in this section was fixed before the first flight and not changed after.

**Simulation.** Rigid body carrying wheels, fourth-order Runge-Kutta, 1 s step on wheels and 0.1 s on thrusters; the control law sampled at the step; the true attitude and rate are the measurements. Wheel loop of the plan (6.5) with damping 0.8 and natural frequency 0.02 rad/s for the stack, 0.05 rad/s for the servicer alone, with the nominal tensor. A wheel gives at most T and no torque that would raise |h| past H. Unloading starts above 60 % of H and stops below 10 %; its torque -k h_b, k = 0.01 1/s, limited to 0.4 T per axis, is paid in thruster pulses at 10 Hz. The slew-done rule: within 0.1 deg of the goal, every rate below 0.005 deg/s, for 10 s.

**Scaling with the wheel.** a_max = 0.6 tau_weak / I_max and w_max = 0.5 h_weak / I_max, I_max the largest principal moment of the body turned, for the wheel set in use. Nothing else changes with the wheel; the wheels' own mass is not added.

| Case | What is flown |
|---|---|
| S1 | capture at the detumble exit rate about every body axis at once, signs +++, ++-, +-+, +--: a braking ramp at a_max; ends 600 s after the slew-done rule |
| S2 | rest-to-rest turns of 180 deg about X, Y, Z and (1,1,1)/sqrt 3 on the plan's trapezoid at w_max and a_max; ends 600 s after the slew-done rule |
| S3 | 3 days of Earth pointing at geostationary height, solar radiation part by part and gravity gradient, unloading on |
| S4 | the servicer alone turned up to the client's rate r = 0.1, 0.2, 0.5 deg/s at a_max, held 600 s, braked; about X and (1,1,1) |
| S5 | as S1 from the client's rate r = 0.1, 0.2, 0.5 deg/s about X and (1,1,1); not completed if not done after 21600 s |
| S6 | thruster detumble of the stack from r = 0.2, 0.5, 1 deg/s about X and (1,1,1) until every rate is below the detumble rate for the hold |

A flight of S1, S2 or S4 whose slew-done rule has not held 21600 s after its profile ends is not completed; an S6 flight not done by 3600 s likewise. Sets: four wheels, and three with wheel 1 out of use, unloading on in both; S1 to S4 with both sets, S5 with four; for the configured wheel and the class wheels the three-wheel set with each wheel out in turn.

**Hard criteria** (usable: every flight of S1, S2 and S3, four wheels and three): H1, no wheel in use reaches its capacity; H2, the torque share never has to be scaled down. A flight that stops with an error or is not completed meets neither. **Levels** (four wheels, reported, not required): L1, the largest S4 rate at which both flights meet H1 and H2; L2, the largest S5 rate at which both complete and meet H1 and H2; L3, no unloading in S3; L4, every S2 turn done within 3600 s.

**Grid**: H = 35, 50, 70, 100, 150, 200, 300 N m s crossed with T = 0.05, 0.1, 0.2, 0.4 N m; the configured wheel is (70, 0.1). **Class wheels**: (45, 0.25), (68, 0.075), (68, 0.17), (100, 0.2), sizes listed for wheels sold for spacecraft of this mass, read from listings, not from the makers' own data sheets; no product is named.

**Tolerances of the independent checks**: V1 mass 1e-09 relative, centre of mass 1 mm, tensor 0.2 % of the largest principal moment; V2 0.0001 N m s; V3 time within 200 s after the trapezoid, peak wheel momentum 5 %; V4 0.5 % of the largest wheel; V5 2 % or 0.05 N m s; V6 5 % plus 1 s.

## Results

### Every point of the grid

| H [N m s] | T [N m] | Usable | Why not | Peak wheel momentum | Largest torque asked | L1 | L2 | L3 | L4 |
|---|---|---|---|---|---|---|---|---|---|
| 35 | 0.05 | no | S1 three H2 | 63 % | 109 % | 0.2 deg/s | 0.1 deg/s | met | missed |
| 50 | 0.05 | yes | - | 62 % | 78 % | 0.2 deg/s | 0.1 deg/s | met | missed |
| 70 | 0.05 | yes | - | 61 % | 92 % | 0.2 deg/s | 0.1 deg/s | met | missed |
| 100 | 0.05 | no | S1 three H2 | 60 % | 104 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 150 | 0.05 | yes | - | 50 % | 75 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 200 | 0.05 | yes | - | 38 % | 75 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 300 | 0.05 | yes | - | 25 % | 75 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 35 | 0.1 | yes | - | 63 % | 60 % | 0.2 deg/s | 0.1 deg/s | met | missed |
| 50 | 0.1 | yes | - | 62 % | 60 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 70 | 0.1 | yes | - | 61 % | 80 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 100 | 0.1 | yes | - | 61 % | 94 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 150 | 0.1 | yes | - | 50 % | 56 % | 0.5 deg/s | 0.1 deg/s | met | met |
| 200 | 0.1 | yes | - | 37 % | 56 % | 0.5 deg/s | 0.1 deg/s | met | met |
| 300 | 0.1 | yes | - | 28 % | 56 % | 0.5 deg/s | 0.1 deg/s | met | met |
| 35 | 0.2 | yes | - | 65 % | 48 % | 0.2 deg/s | 0.1 deg/s | met | missed |
| 50 | 0.2 | yes | - | 63 % | 59 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 70 | 0.2 | yes | - | 62 % | 76 % | 0.5 deg/s | 0.2 deg/s | met | missed |
| 100 | 0.2 | yes | - | 61 % | 86 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 150 | 0.2 | yes | - | 50 % | 47 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 200 | 0.2 | yes | - | 38 % | 47 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 300 | 0.2 | yes | - | 36 % | 47 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 35 | 0.4 | yes | - | 70 % | 48 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 50 | 0.4 | yes | - | 66 % | 63 % | 0.5 deg/s | 0.1 deg/s | met | missed |
| 70 | 0.4 | yes | - | 64 % | 80 % | 0.5 deg/s | 0.2 deg/s | met | missed |
| 100 | 0.4 | yes | - | 62 % | 85 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 150 | 0.4 | yes | - | 49 % | 43 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 200 | 0.4 | yes | - | 37 % | 44 % | 0.5 deg/s | 0.2 deg/s | met | met |
| 300 | 0.4 | yes | - | 36 % | 43 % | 0.5 deg/s | 0.2 deg/s | met | met |

Peak wheel momentum and largest torque asked are the largest over the flights of S1 to S3 with four wheels and with three, as fractions of H and T.

The points that are not usable: at 35 N m s and 0.05 N m, S1 +X+Y-Z with three wheels (wheel 1 out) misses H2: the share is scaled for 6 s, the largest torque asked is 108.6 % of T, and before unloading starts it is 75.3 %; at 100 N m s and 0.05 N m, S1 +X+Y-Z with three wheels (wheel 1 out) misses H2: the share is scaled for 3 s, the largest torque asked is 103.9 % of T, and before unloading starts it is 75.3 %. In every one of these flights the excess comes after unloading starts.

### The smallest capacity at each torque limit

Capacities in N m s; rates in deg/s; "none": no capacity of the grid.

| T [N m] | Usable | Usable and L1 >= 0.1 | Usable and L1 >= 0.2 | Usable and L1 >= 0.5 | Usable and L2 >= 0.1 | Usable and L2 >= 0.2 | Usable and L2 >= 0.5 | Usable and L3 | Usable and L4 |
|---|---|---|---|---|---|---|---|---|---|
| 0.05 | 50 | 50 | 50 | 150 | 50 | none | none | 50 | none |
| 0.1 | 35 | 35 | 35 | 50 | 35 | none | none | 35 | 150 |
| 0.2 | 35 | 35 | 35 | 50 | 35 | 70 | none | 35 | 100 |
| 0.4 | 35 | 35 | 35 | 35 | 35 | 70 | none | 35 | 100 |

![The grid](figures/grid.png)

The grid of wheel sizes. Top left: the usable points. Top right and bottom left: the largest client rate that the four wheels follow (L1) and stop (L2). Bottom right: L3 and L4. Class wheels are diamonds; the configured wheel is ringed.

![S5](figures/s5_fullest_wheel.png)

S5 at the configured torque limit: the peak wheel momentum against the client's rate, one line per capacity. A wheel at 1.0 has reached its capacity; an open marker is a flight that had not met the slew-done rule after its limit.

### The configured wheel and the class wheels

| Wheel | Usable | Peak wheel momentum, S1-S3 | Largest torque, S1-S3 | L1 | L2 | S3 unloadings (propellant) | Longest S2 turn to done | S5 unloadings (propellant) |
|---|---|---|---|---|---|---|---|---|
| configured 70 N m s, 0.1 N m | yes | 61 % | 80 % | 0.5 deg/s | 0.1 deg/s | 0 (0.000 kg) | 4,532 s | 8 (1.58 kg) |
| class 45 N m s, 0.25 N m | yes | 64 % | 57 % | 0.5 deg/s | 0.1 deg/s | 0 (0.000 kg) | 6,287 s | 10 (1.37 kg) |
| class 68 N m s, 0.075 N m | yes | 61 % | 83 % | 0.5 deg/s | 0.1 deg/s | 0 (0.000 kg) | 4,820 s | 8 (1.72 kg) |
| class 68 N m s, 0.17 N m | yes | 62 % | 74 % | 0.5 deg/s | 0.2 deg/s | 0 (0.000 kg) | 4,398 s | 10 (2.72 kg) |
| class 100 N m s, 0.2 N m | yes | 61 % | 86 % | 0.5 deg/s | 0.2 deg/s | 0 (0.000 kg) | 3,184 s | 4 (1.45 kg) |

**A capture by the wheels alone** (closed form, as in the heavier-client table at f = 1): the wheels end holding the starting momentum I w0 carried to the final attitude of each flown S1 capture, h = share(A(q_f) I w0), with unloading left out. The largest wheel momentum over the four sign cases, as a fraction of H:

| Wheel | Four wheels | Wheel 1 out | Wheel 2 out | Wheel 3 out | Wheel 4 out |
|---|---|---|---|---|---|
| configured 70 N m s, 0.1 N m | 66.7 % | 106.7 % | 106.9 % | 106.7 % | 106.9 % |
| class 45 N m s, 0.25 N m | 103.8 % | 167.0 % | 163.8 % | 163.8 % | 167.0 % |
| class 68 N m s, 0.075 N m | 68.7 % | 106.1 % | 106.7 % | 106.1 % | 106.7 % |
| class 68 N m s, 0.17 N m | 68.7 % | 111.7 % | 109.4 % | 109.4 % | 111.7 % |
| class 100 N m s, 0.2 N m | 46.7 % | 75.7 % | 74.2 % | 74.2 % | 75.7 % |

With one wheel out and unloading left out, only the class 100 N m s, 0.2 N m wheel stays below capacity in every S1 capture; every other wheel passes it in at least one.

### One wheel out, wheel by wheel

Each row: the flights of S1, S2 and S3 with that wheel out of use from the start.

| Wheel | Out | H1 | H2 | Peak wheel momentum | Largest torque | Longest S2 turn to done |
|---|---|---|---|---|---|---|
| 70 N m s, 0.1 N m (configured) | 1 | met | met | 61 % | 80 % | 7,025 s |
| 70 N m s, 0.1 N m (configured) | 2 | met | met | 61 % | 80 % | 7,025 s |
| 70 N m s, 0.1 N m (configured) | 3 | met | met | 61 % | 81 % | 7,025 s |
| 70 N m s, 0.1 N m (configured) | 4 | met | met | 61 % | 82 % | 7,025 s |
| 45 N m s, 0.25 N m (class) | 1 | met | met | 63 % | 52 % | 10,165 s |
| 45 N m s, 0.25 N m (class) | 2 | met | met | 63 % | 54 % | 10,165 s |
| 45 N m s, 0.25 N m (class) | 3 | met | met | 63 % | 54 % | 10,165 s |
| 45 N m s, 0.25 N m (class) | 4 | met | met | 63 % | 53 % | 10,165 s |
| 68 N m s, 0.075 N m (class) | 1 | met | met | 61 % | 83 % | 7,387 s |
| 68 N m s, 0.075 N m (class) | 2 | met | met | 61 % | 83 % | 7,387 s |
| 68 N m s, 0.075 N m (class) | 3 | met | met | 61 % | 83 % | 7,387 s |
| 68 N m s, 0.075 N m (class) | 4 | met | met | 61 % | 83 % | 7,387 s |
| 68 N m s, 0.17 N m (class) | 1 | met | met | 61 % | 74 % | 6,965 s |
| 68 N m s, 0.17 N m (class) | 2 | met | met | 61 % | 75 % | 6,965 s |
| 68 N m s, 0.17 N m (class) | 3 | met | met | 61 % | 80 % | 6,965 s |
| 68 N m s, 0.17 N m (class) | 4 | met | met | 61 % | 80 % | 6,965 s |
| 100 N m s, 0.2 N m (class) | 1 | met | met | 61 % | 86 % | 4,929 s |
| 100 N m s, 0.2 N m (class) | 2 | met | met | 61 % | 86 % | 4,929 s |
| 100 N m s, 0.2 N m (class) | 3 | met | met | 61 % | 80 % | 4,929 s |
| 100 N m s, 0.2 N m (class) | 4 | met | met | 61 % | 81 % | 4,929 s |

**Following the client with one wheel out (S4).** The largest S4 rate at which both flights, about X and about (1,1,1), meet H1 and H2:

| Wheel | Out | Largest rate followed |
|---|---|---|
| 70 N m s, 0.1 N m (configured) | 1 | 0.2 deg/s |
| 70 N m s, 0.1 N m (configured) | 2 | 0.5 deg/s |
| 70 N m s, 0.1 N m (configured) | 3 | 0.5 deg/s |
| 70 N m s, 0.1 N m (configured) | 4 | 0.2 deg/s |
| 45 N m s, 0.25 N m (class) | 1 | 0.2 deg/s |
| 45 N m s, 0.25 N m (class) | 2 | 0.2 deg/s |
| 45 N m s, 0.25 N m (class) | 3 | 0.5 deg/s |
| 45 N m s, 0.25 N m (class) | 4 | 0.2 deg/s |
| 68 N m s, 0.075 N m (class) | 1 | 0.1 deg/s |
| 68 N m s, 0.075 N m (class) | 2 | 0.2 deg/s |
| 68 N m s, 0.075 N m (class) | 3 | 0.2 deg/s |
| 68 N m s, 0.075 N m (class) | 4 | 0.1 deg/s |
| 68 N m s, 0.17 N m (class) | 1 | 0.5 deg/s |
| 68 N m s, 0.17 N m (class) | 2 | 0.5 deg/s |
| 68 N m s, 0.17 N m (class) | 3 | 0.5 deg/s |
| 68 N m s, 0.17 N m (class) | 4 | 0.2 deg/s |
| 100 N m s, 0.2 N m (class) | 1 | 0.5 deg/s |
| 100 N m s, 0.2 N m (class) | 2 | 0.5 deg/s |
| 100 N m s, 0.2 N m (class) | 3 | 0.5 deg/s |
| 100 N m s, 0.2 N m (class) | 4 | 0.5 deg/s |

Each flight at the largest S4 rate flown, 0.5 deg/s:

| Wheel | Out | Axis | Completed | H1 | H2 | Peak wheel momentum | Largest torque asked | Unloadings (propellant) |
|---|---|---|---|---|---|---|---|---|
| 70 N m s, 0.1 N m (configured) | 1 | X | yes | met | met | 73.2 % | 90.9 % | 2 (0.053 kg) |
| 70 N m s, 0.1 N m (configured) | 1 | (1,1,1) | no | missed | missed | 100.1 % | 81497.3 % | 4 (0.914 kg) |
| 70 N m s, 0.1 N m (configured) | 2 | X | yes | met | met | 73.2 % | 90.9 % | 2 (0.053 kg) |
| 70 N m s, 0.1 N m (configured) | 2 | (1,1,1) | yes | met | met | 78.6 % | 83.4 % | 1 (0.105 kg) |
| 70 N m s, 0.1 N m (configured) | 3 | X | yes | met | met | 73.2 % | 90.9 % | 2 (0.053 kg) |
| 70 N m s, 0.1 N m (configured) | 3 | (1,1,1) | yes | met | met | 61.2 % | 92.2 % | 1 (0.101 kg) |
| 70 N m s, 0.1 N m (configured) | 4 | X | yes | met | met | 73.2 % | 90.9 % | 2 (0.053 kg) |
| 70 N m s, 0.1 N m (configured) | 4 | (1,1,1) | no | missed | missed | 100.1 % | 68855.1 % | 1 (0.914 kg) |
| 45 N m s, 0.25 N m (class) | 1 | X | yes | met | met | 86.7 % | 42.6 % | 2 (0.076 kg) |
| 45 N m s, 0.25 N m (class) | 1 | (1,1,1) | no | missed | missed | 100.6 % | 29995.5 % | 1 (2.081 kg) |
| 45 N m s, 0.25 N m (class) | 2 | X | yes | met | met | 86.7 % | 42.6 % | 2 (0.076 kg) |
| 45 N m s, 0.25 N m (class) | 2 | (1,1,1) | no | missed | missed | 100.5 % | 31691.7 % | 2 (2.007 kg) |
| 45 N m s, 0.25 N m (class) | 3 | X | yes | met | met | 86.7 % | 42.6 % | 2 (0.076 kg) |
| 45 N m s, 0.25 N m (class) | 3 | (1,1,1) | yes | met | met | 92.6 % | 55.8 % | 1 (0.159 kg) |
| 45 N m s, 0.25 N m (class) | 4 | X | yes | met | met | 86.7 % | 42.6 % | 2 (0.076 kg) |
| 45 N m s, 0.25 N m (class) | 4 | (1,1,1) | no | missed | missed | 100.6 % | 33402.0 % | 3 (2.047 kg) |
| 68 N m s, 0.075 N m (class) | 1 | X | yes | met | met | 73.9 % | 95.8 % | 2 (0.049 kg) |
| 68 N m s, 0.075 N m (class) | 1 | (1,1,1) | yes | met | missed | 94.4 % | 1365.6 % | 1 (0.133 kg) |
| 68 N m s, 0.075 N m (class) | 2 | X | yes | met | met | 73.9 % | 95.8 % | 2 (0.049 kg) |
| 68 N m s, 0.075 N m (class) | 2 | (1,1,1) | yes | met | missed | 78.4 % | 110.1 % | 1 (0.101 kg) |
| 68 N m s, 0.075 N m (class) | 3 | X | yes | met | met | 73.9 % | 95.8 % | 2 (0.049 kg) |
| 68 N m s, 0.075 N m (class) | 3 | (1,1,1) | yes | met | missed | 63.7 % | 110.5 % | 1 (0.100 kg) |
| 68 N m s, 0.075 N m (class) | 4 | X | yes | met | met | 73.9 % | 95.8 % | 2 (0.049 kg) |
| 68 N m s, 0.075 N m (class) | 4 | (1,1,1) | no | missed | missed | 100.1 % | 111527.6 % | 1 (0.799 kg) |
| 68 N m s, 0.17 N m (class) | 1 | X | yes | met | met | 74.0 % | 87.4 % | 2 (0.069 kg) |
| 68 N m s, 0.17 N m (class) | 1 | (1,1,1) | yes | met | met | 93.3 % | 94.3 % | 1 (0.148 kg) |
| 68 N m s, 0.17 N m (class) | 2 | X | yes | met | met | 74.0 % | 87.4 % | 2 (0.069 kg) |
| 68 N m s, 0.17 N m (class) | 2 | (1,1,1) | yes | met | met | 89.9 % | 79.3 % | 1 (0.119 kg) |
| 68 N m s, 0.17 N m (class) | 3 | X | yes | met | met | 74.0 % | 87.4 % | 2 (0.069 kg) |
| 68 N m s, 0.17 N m (class) | 3 | (1,1,1) | yes | met | met | 61.8 % | 70.4 % | 1 (0.111 kg) |
| 68 N m s, 0.17 N m (class) | 4 | X | yes | met | met | 74.0 % | 87.4 % | 2 (0.069 kg) |
| 68 N m s, 0.17 N m (class) | 4 | (1,1,1) | yes | missed | missed | 100.0 % | 149.6 % | 1 (0.148 kg) |
| 100 N m s, 0.2 N m (class) | 1 | X | yes | met | met | 66.0 % | 83.9 % | 2 (0.062 kg) |
| 100 N m s, 0.2 N m (class) | 1 | (1,1,1) | yes | met | met | 60.8 % | 84.7 % | 1 (0.128 kg) |
| 100 N m s, 0.2 N m (class) | 2 | X | yes | met | met | 66.0 % | 83.9 % | 2 (0.062 kg) |
| 100 N m s, 0.2 N m (class) | 2 | (1,1,1) | yes | met | met | 57.4 % | 27.2 % | 0 (0.000 kg) |
| 100 N m s, 0.2 N m (class) | 3 | X | yes | met | met | 66.0 % | 83.9 % | 2 (0.062 kg) |
| 100 N m s, 0.2 N m (class) | 3 | (1,1,1) | yes | met | met | 60.2 % | 89.3 % | 1 (0.087 kg) |
| 100 N m s, 0.2 N m (class) | 4 | X | yes | met | met | 66.0 % | 83.9 % | 2 (0.062 kg) |
| 100 N m s, 0.2 N m (class) | 4 | (1,1,1) | yes | met | met | 66.0 % | 84.7 % | 1 (0.118 kg) |

**What the wheels carry while the servicer follows** (closed form). The servicer alone turned up from rest with empty wheels holds zero system momentum, so at the rate r about e the wheels carry -I_servicer e r, shared by the allocation. The peak wheel momentum as a fraction of H:

| Wheel | Set | About X at 0.1 deg/s | About X at 0.2 deg/s | About X at 0.5 deg/s | About (1,1,1) at 0.1 deg/s | About (1,1,1) at 0.2 deg/s | About (1,1,1) at 0.5 deg/s |
|---|---|---|---|---|---|---|---|
| 70 N m s, 0.1 N m (configured) | four wheels | 13 % | 26 % | 65 % | 16 % | 31 % | 79 % |
| 70 N m s, 0.1 N m (configured) | wheel 1 out | 26 % | 52 % | 131 % | 29 % | 59 % | 147 % |
| 70 N m s, 0.1 N m (configured) | wheel 2 out | 26 % | 52 % | 131 % | 16 % | 33 % | 82 % |
| 70 N m s, 0.1 N m (configured) | wheel 3 out | 26 % | 52 % | 131 % | 17 % | 34 % | 86 % |
| 70 N m s, 0.1 N m (configured) | wheel 4 out | 26 % | 52 % | 131 % | 29 % | 59 % | 147 % |
| 45 N m s, 0.25 N m (class) | four wheels | 20 % | 41 % | 102 % | 24 % | 49 % | 122 % |
| 45 N m s, 0.25 N m (class) | wheel 1 out | 41 % | 81 % | 203 % | 46 % | 91 % | 228 % |
| 45 N m s, 0.25 N m (class) | wheel 2 out | 41 % | 81 % | 203 % | 25 % | 51 % | 127 % |
| 45 N m s, 0.25 N m (class) | wheel 3 out | 41 % | 81 % | 203 % | 27 % | 54 % | 134 % |
| 45 N m s, 0.25 N m (class) | wheel 4 out | 41 % | 81 % | 203 % | 46 % | 91 % | 228 % |
| 68 N m s, 0.075 N m (class) | four wheels | 13 % | 27 % | 67 % | 16 % | 32 % | 81 % |
| 68 N m s, 0.075 N m (class) | wheel 1 out | 27 % | 54 % | 135 % | 30 % | 60 % | 151 % |
| 68 N m s, 0.075 N m (class) | wheel 2 out | 27 % | 54 % | 135 % | 17 % | 34 % | 84 % |
| 68 N m s, 0.075 N m (class) | wheel 3 out | 27 % | 54 % | 135 % | 18 % | 35 % | 89 % |
| 68 N m s, 0.075 N m (class) | wheel 4 out | 27 % | 54 % | 135 % | 30 % | 60 % | 151 % |
| 68 N m s, 0.17 N m (class) | four wheels | 13 % | 27 % | 67 % | 16 % | 32 % | 81 % |
| 68 N m s, 0.17 N m (class) | wheel 1 out | 27 % | 54 % | 135 % | 30 % | 60 % | 151 % |
| 68 N m s, 0.17 N m (class) | wheel 2 out | 27 % | 54 % | 135 % | 17 % | 34 % | 84 % |
| 68 N m s, 0.17 N m (class) | wheel 3 out | 27 % | 54 % | 135 % | 18 % | 35 % | 89 % |
| 68 N m s, 0.17 N m (class) | wheel 4 out | 27 % | 54 % | 135 % | 30 % | 60 % | 151 % |
| 100 N m s, 0.2 N m (class) | four wheels | 9 % | 18 % | 46 % | 11 % | 22 % | 55 % |
| 100 N m s, 0.2 N m (class) | wheel 1 out | 18 % | 37 % | 92 % | 21 % | 41 % | 103 % |
| 100 N m s, 0.2 N m (class) | wheel 2 out | 18 % | 37 % | 92 % | 11 % | 23 % | 57 % |
| 100 N m s, 0.2 N m (class) | wheel 3 out | 18 % | 37 % | 92 % | 12 % | 24 % | 60 % |
| 100 N m s, 0.2 N m (class) | wheel 4 out | 18 % | 37 % | 92 % | 21 % | 41 % | 103 % |

Unloading starts (a wheel passes 60 % of H during the turn) in 57 of the 150 S4 flights of these wheels, in none at 0.1 deg/s. The sets in which it starts:

| Wheel | About X at 0.2 deg/s | About X at 0.5 deg/s | About (1,1,1) at 0.2 deg/s | About (1,1,1) at 0.5 deg/s |
|---|---|---|---|---|
| 70 N m s, 0.1 N m (configured) | none | four wheels; wheel 1, 2, 3, 4 out | none | four wheels; wheel 1, 2, 3, 4 out |
| 45 N m s, 0.25 N m (class) | wheel 1, 2, 3, 4 out | four wheels; wheel 1, 2, 3, 4 out | wheel 1, 4 out | four wheels; wheel 1, 2, 3, 4 out |
| 68 N m s, 0.075 N m (class) | none | four wheels; wheel 1, 2, 3, 4 out | wheel 1, 4 out | four wheels; wheel 1, 2, 3, 4 out |
| 68 N m s, 0.17 N m (class) | none | four wheels; wheel 1, 2, 3, 4 out | wheel 1, 4 out | four wheels; wheel 1, 2, 3, 4 out |
| 100 N m s, 0.2 N m (class) | none | wheel 1, 2, 3, 4 out | none | wheel 1, 3, 4 out |

They end with a thrusters' angular impulse of 3.96 to 113.93 N m s. The 6 three-wheel flights not completed are all among them.

### The configured wheel, flight by flight (four wheels)

| Case | Flight | Completed | H1 | H2 | Peak wheel momentum | Largest torque asked | Share scaled | Wheel at capacity | Slew done | Largest error | Unloadings |
|---|---|---|---|---|---|---|---|---|---|---|---|
| S1 | +X+Y+Z | yes | met | met | 61.3 % at 1,036 s | 69.3 % | 0 s | 0 s | 1,974 s | 0.281 deg | 1, 899 s, 0.033 kg |
| S1 | +X+Y-Z | yes | met | met | 61.3 % at 1,056 s | 69.4 % | 0 s | 0 s | 1,982 s | 0.281 deg | 1, 874 s, 0.032 kg |
| S1 | +X-Y+Z | yes | met | met | 61.3 % at 1,056 s | 69.5 % | 0 s | 0 s | 1,972 s | 0.281 deg | 1, 870 s, 0.032 kg |
| S1 | +X-Y-Z | yes | met | met | 61.3 % at 1,056 s | 69.5 % | 0 s | 0 s | 1,974 s | 0.281 deg | 1, 878 s, 0.032 kg |
| S2 | about X | yes | met | met | 29.2 % at 584 s | 35.1 % | 0 s | 0 s | 4,532 s | 0.003 deg | 0, 0 s, 0.000 kg |
| S2 | about Y | yes | met | met | 14.7 % at 584 s | 17.7 % | 0 s | 0 s | 4,532 s | 0.002 deg | 0, 0 s, 0.000 kg |
| S2 | about Z | yes | met | met | 17.1 % at 584 s | 20.6 % | 0 s | 0 s | 4,532 s | 0.003 deg | 0, 0 s, 0.000 kg |
| S2 | about (1,1,1) | yes | met | met | 35.3 % at 584 s | 42.4 % | 0 s | 0 s | 4,532 s | 0.003 deg | 0, 0 s, 0.000 kg |
| S3 | three days | yes | met | met | 14.9 % at 213,702 s | 0.5 % | 0 s | 0 s | - | 0.002 deg | 0, 0 s, 0.000 kg |
| S4 | about X at 0.1 deg/s | yes | met | met | 13.1 % at 265 s | 36.8 % | 0 s | 0 s | 1,139 s | 0.003 deg | 0, 0 s, 0.000 kg |
| S4 | about X at 0.2 deg/s | yes | met | met | 26.2 % at 529 s | 36.2 % | 0 s | 0 s | 1,667 s | 0.002 deg | 0, 0 s, 0.000 kg |
| S4 | about X at 0.5 deg/s | yes | met | met | 62.8 % at 1,322 s | 60.3 % | 0 s | 0 s | 3,253 s | 0.080 deg | 1, 1,220 s, 0.019 kg |
| S4 | about (1,1,1) at 0.1 deg/s | yes | met | met | 15.8 % at 265 s | 44.3 % | 0 s | 0 s | 1,139 s | 0.003 deg | 0, 0 s, 0.000 kg |
| S4 | about (1,1,1) at 0.2 deg/s | yes | met | met | 31.5 % at 529 s | 43.6 % | 0 s | 0 s | 1,667 s | 0.002 deg | 0, 0 s, 0.000 kg |
| S4 | about (1,1,1) at 0.5 deg/s | yes | met | met | 60.7 % at 1,029 s | 80.2 % | 0 s | 0 s | 3,253 s | 0.561 deg | 1, 2,112 s, 0.081 kg |
| S5 | about X at 0.1 deg/s | yes | met | met | 62.4 % at 1,277 s | 35.5 % | 0 s | 0 s | 1,287 s | 0.103 deg | 1, 686 s, 0.012 kg |
| S5 | about X at 0.2 deg/s | yes | met | met | 92.3 % at 2,553 s | 38.2 % | 0 s | 0 s | 2,563 s | 0.106 deg | 1, 1,990 s, 0.033 kg |
| S5 | about X at 0.5 deg/s | no | missed | missed | 100.1 % at 17,031 s | 22028.4 % | 18,613 s | 8,987 s | - | 179.985 deg | 3, 19,141 s, 0.513 kg |
| S5 | about (1,1,1) at 0.1 deg/s | yes | met | met | 61.3 % at 1,036 s | 60.1 % | 0 s | 0 s | 2,143 s | 0.278 deg | 1, 1,066 s, 0.039 kg |
| S5 | about (1,1,1) at 0.2 deg/s | yes | met | missed | 66.3 % at 808 s | 107.5 % | 41 s | 0 s | 3,171 s | 0.276 deg | 1, 2,516 s, 0.099 kg |
| S5 | about (1,1,1) at 0.5 deg/s | no | missed | missed | 100.1 % at 10,634 s | 22136.8 % | 21,600 s | 13,558 s | - | 151.974 deg | 1, 21,180 s, 0.880 kg |

![S3](figures/s3_three_days.png)

S3 for the configured wheel: the four wheel momenta and the system's inertial angular momentum over three days of Earth pointing.

![S2](figures/s2_turn.png)

One S2 half turn for the configured wheel, about Z: the angle turned against the profile, the body rates and the wheel momenta.

## Thruster control of the stack

### S6: the stack detumbled on thrusters

| Flight | Completed | Time | On-time +X/-X/+Y/-Y/+Z/-Z [s] | Propellant | Rates left [deg/s] |
|---|---|---|---|---|---|
| about X at 0.2 deg/s | yes | 38.6 s | 0.00 / 10.49 / 0.00 / 0.00 / 0.00 / 0.00 | 0.074 kg | (0.0150, 0.0019, 0.0016) |
| about X at 0.5 deg/s | yes | 55.6 s | 0.00 / 27.53 / 0.00 / 0.00 / 0.00 / 0.00 | 0.194 kg | (0.0146, 0.0052, 0.0041) |
| about X at 1 deg/s | yes | 83.9 s | 0.00 / 55.88 / 0.00 / 0.00 / 0.00 / 0.00 | 0.393 kg | (0.0149, 0.0126, 0.0080) |
| about (1,1,1) at 0.2 deg/s | yes | 33.8 s | 0.00 / 5.77 / 0.00 / 2.49 / 0.00 / 2.92 | 0.079 kg | (0.0148, 0.0148, 0.0146) |
| about (1,1,1) at 0.5 deg/s | yes | 43.7 s | 0.00 / 15.68 / 0.00 / 6.70 / 0.00 / 8.02 | 0.214 kg | (0.0148, 0.0141, 0.0147) |
| about (1,1,1) at 1 deg/s | yes | 60.2 s | 0.00 / 32.10 / 0.00 / 13.08 / 0.00 / 17.07 | 0.438 kg | (0.0150, 0.0146, 0.0141) |

### Four closed forms

- **The engine's line.** The 450 N engine thrusts along the servicer's centre line. A couple holds its torque while the stack's centre of mass lies within 4.0 cm of the line along Y (the X couples, 18 N m) and 4.7 cm along X (the Y couples, 21 N m): d = T_couple / F. At the assumed offset of (0.03, 0.03) m the engine's torque is 13.5 N m about X and 13.5 N m about Y.
- **One thruster pushing sideways.** A 10 N thruster pushing sideways at the servicer's thruster plane, z = 1.45 m, acts 2.56 m below the stack's centre of mass and makes 25.6 N m, against couples of 18 to 21 N m: T = f (z_cm - z_t).
- **The docking contact.** Closing at 0.03 m/s along a line 0.05 m off the centres of mass, the two bodies carry L = mu v b = 1.40 N m s (reduced mass mu = 936 kg), which becomes the stack's at contact.
- **The smallest unloading pulse.** One couple firing for the minimum on-time, 20 ms, gives the angular impulse J = T_couple t_min; the simulated stack's rate steps by I^-1 J about that axis, and the wheel law's rate term answers with the body torque 2 zeta wn J (zeta = 0.8, wn = 0.02 rad/s), shown also as a fraction of each torque limit of the grid:

| Axis | J [N m s] | Rate step [deg/s] | 2 zeta wn J [N m] | Of T = 0.05 N m | Of T = 0.1 N m | Of T = 0.2 N m | Of T = 0.4 N m |
|---|---|---|---|---|---|---|---|
| X | 0.360 | 3.53e-04 | 0.0115 | 23 % | 12 % | 6 % | 3 % |
| Y | 0.420 | 8.23e-04 | 0.0134 | 27 % | 13 % | 7 % | 3 % |
| Z | 0.420 | 7.06e-04 | 0.0134 | 27 % | 13 % | 7 % | 3 % |

## Sensitivity to the client's mass

Read with every measure linear in the client's inertia, the configured wheel's hard criteria would first fail at the factor 1 / measure, the measure the largest over its flights of S1 to S3 with four wheels and with three: H1 at 1.63 (peak wheel momentum 61.3 % of H), H2 at 1.25 (largest torque asked 80.0 % of T). That reading is an upper view at best, for two reasons the flights show. Unloading starts at 60 % of H and holds the peak wheel momentum near there, so the flown peak wheel momentum understates what the wheels alone would take; and the profiles scale with I_max, as the next paragraph says.

Scale the client's share of the stack's tensor (its own tensor and its parallel-axis term about the stack's centre of mass) by a factor f, the centre of mass held. In a capture from a fixed rate (S1) the momentum the wheels take, I(f) w0, is linear in f, and with it the peak wheel momentum: the configured wheel's H1 would first fail at the factor below (the wheels alone; unloading, which starts at 60 % of H, is left out). The other measures do not grow with the client's inertia under the scaling rules: a_max and w_max fall as 1 / I_max, so the torque the profile asks (I a_max) and the momentum of a turn (I w_max) stay the same, and S3's torques come from the environment. H2 therefore has no such factor from the profiles; its margin is the largest torque asked, 80 % of the limit for the configured wheel.

| S1 flight | Set | Peak wheel momentum at f = 1 (closed form) | Factor f at which H1 fails |
|---|---|---|---|
| +X+Y+Z | four | 67 % | 1.83 |
| +X+Y-Z | four | 65 % | 1.86 |
| +X-Y+Z | four | 65 % | 1.86 |
| +X-Y-Z | four | 65 % | 1.86 |
| +X+Y+Z | three | 106 % | 0.90 |
| +X+Y-Z | three | 107 % | 0.90 |
| +X-Y+Z | three | 75 % | 1.53 |
| +X-Y-Z | three | 86 % | 1.25 |

With one wheel out and the wheels alone (unloading left out), the configured wheel bears a client whose share of the tensor is up to 0.90 times the assumed one before a wheel reaches its capacity in a capture; with four wheels, up to 1.83 times.

## Independent verification

Each check shares no code with the flights (gto_tools/wheel_study_checks.py).

**V1, mass properties**: the build-up by the parallel axis theorem against the same solids filled with points.

| Body | Mass: build-up / points | Centre of mass difference | Largest tensor difference | Verdict |
|---|---|---|---|---|
| servicer | 1,760.000 / 1,760.000 kg | 0.139 mm | 0.005 % of the largest principal moment | met |
| client | 2,000.000 / 2,000.000 kg | 0.000 mm | 0.003 % of the largest principal moment | met |
| stack | 3,760.000 / 3,760.000 kg | 0.084 mm | 0.002 % of the largest principal moment | met |

3 of 3 met.

**V2, angular momentum**: the configured wheel's flights of S1, S2, S4 and S5. The system's inertial angular momentum at the start, and its change by the end less the thrusters' angular impulse (unloading).

| Flight | Set | Wheel out | |H_i| at the start | Drift | Tolerance | Verdict |
|---|---|---|---|---|---|---|
| S1 +X+Y+Z | four | 0 | 65.235 N m s | 5.01e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y-Z | four | 0 | 64.129 N m s | 5.63e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y+Z | four | 0 | 64.163 N m s | 5.73e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y-Z | four | 0 | 63.955 N m s | 4.93e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y+Z | three | 1 | 65.235 N m s | 4.50e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y-Z | three | 1 | 64.129 N m s | 4.95e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y+Z | three | 1 | 64.163 N m s | 5.73e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y-Z | three | 1 | 63.955 N m s | 5.41e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y+Z | three | 2 | 65.235 N m s | 5.28e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y-Z | three | 2 | 64.129 N m s | 5.85e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y+Z | three | 2 | 64.163 N m s | 4.66e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y-Z | three | 2 | 63.955 N m s | 4.63e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y+Z | three | 3 | 65.235 N m s | 5.57e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y-Z | three | 3 | 64.129 N m s | 4.94e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y+Z | three | 3 | 64.163 N m s | 5.61e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y-Z | three | 3 | 63.955 N m s | 4.64e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y+Z | three | 4 | 65.235 N m s | 4.50e-11 N m s | 0.0001 N m s | met |
| S1 +X+Y-Z | three | 4 | 64.129 N m s | 5.58e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y+Z | three | 4 | 64.163 N m s | 4.66e-11 N m s | 0.0001 N m s | met |
| S1 +X-Y-Z | three | 4 | 63.955 N m s | 5.55e-11 N m s | 0.0001 N m s | met |
| S2 about X | four | 0 | 0.000 N m s | 8.99e-14 N m s | 0.0001 N m s | met |
| S2 about Y | four | 0 | 0.000 N m s | 3.26e-14 N m s | 0.0001 N m s | met |
| S2 about Z | four | 0 | 0.000 N m s | 5.37e-14 N m s | 0.0001 N m s | met |
| S2 about (1,1,1) | four | 0 | 0.000 N m s | 5.59e-14 N m s | 0.0001 N m s | met |
| S2 about X | three | 1 | 0.000 N m s | 1.92e-13 N m s | 0.0001 N m s | met |
| S2 about Y | three | 1 | 0.000 N m s | 2.98e-14 N m s | 0.0001 N m s | met |
| S2 about Z | three | 1 | 0.000 N m s | 1.11e-13 N m s | 0.0001 N m s | met |
| S2 about (1,1,1) | three | 1 | 0.000 N m s | 1.29e-13 N m s | 0.0001 N m s | met |
| S2 about X | three | 2 | 0.000 N m s | 9.74e-14 N m s | 0.0001 N m s | met |
| S2 about Y | three | 2 | 0.000 N m s | 4.77e-14 N m s | 0.0001 N m s | met |
| S2 about Z | three | 2 | 0.000 N m s | 7.80e-14 N m s | 0.0001 N m s | met |
| S2 about (1,1,1) | three | 2 | 0.000 N m s | 1.25e-13 N m s | 0.0001 N m s | met |
| S2 about X | three | 3 | 0.000 N m s | 2.50e-13 N m s | 0.0001 N m s | met |
| S2 about Y | three | 3 | 0.000 N m s | 2.81e-14 N m s | 0.0001 N m s | met |
| S2 about Z | three | 3 | 0.000 N m s | 5.49e-14 N m s | 0.0001 N m s | met |
| S2 about (1,1,1) | three | 3 | 0.000 N m s | 6.55e-14 N m s | 0.0001 N m s | met |
| S2 about X | three | 4 | 0.000 N m s | 1.55e-13 N m s | 0.0001 N m s | met |
| S2 about Y | three | 4 | 0.000 N m s | 2.87e-14 N m s | 0.0001 N m s | met |
| S2 about Z | three | 4 | 0.000 N m s | 9.19e-14 N m s | 0.0001 N m s | met |
| S2 about (1,1,1) | three | 4 | 0.000 N m s | 5.94e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.1 deg/s | four | 0 | 0.000 N m s | 2.29e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.2 deg/s | four | 0 | 0.000 N m s | 5.39e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.5 deg/s | four | 0 | 0.000 N m s | 1.15e-10 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.1 deg/s | four | 0 | 0.000 N m s | 3.72e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.2 deg/s | four | 0 | 0.000 N m s | 2.49e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.5 deg/s | four | 0 | 0.000 N m s | 1.15e-08 N m s | 0.0001 N m s | met |
| S4 about X at 0.1 deg/s | three | 1 | 0.000 N m s | 1.25e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.2 deg/s | three | 1 | 0.000 N m s | 1.19e-13 N m s | 0.0001 N m s | met |
| S4 about X at 0.5 deg/s | three | 1 | 0.000 N m s | 2.47e-10 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.1 deg/s | three | 1 | 0.000 N m s | 2.66e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.2 deg/s | three | 1 | 0.000 N m s | 1.26e-13 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.5 deg/s | three | 1 | 0.000 N m s | 9.71e-06 N m s | 0.0001 N m s | met |
| S4 about X at 0.1 deg/s | three | 2 | 0.000 N m s | 1.12e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.2 deg/s | three | 2 | 0.000 N m s | 1.21e-13 N m s | 0.0001 N m s | met |
| S4 about X at 0.5 deg/s | three | 2 | 0.000 N m s | 2.47e-10 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.1 deg/s | three | 2 | 0.000 N m s | 2.96e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.2 deg/s | three | 2 | 0.000 N m s | 1.31e-13 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.5 deg/s | three | 2 | 0.000 N m s | 1.57e-08 N m s | 0.0001 N m s | met |
| S4 about X at 0.1 deg/s | three | 3 | 0.000 N m s | 3.41e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.2 deg/s | three | 3 | 0.000 N m s | 1.25e-13 N m s | 0.0001 N m s | met |
| S4 about X at 0.5 deg/s | three | 3 | 0.000 N m s | 2.47e-10 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.1 deg/s | three | 3 | 0.000 N m s | 6.14e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.2 deg/s | three | 3 | 0.000 N m s | 4.93e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.5 deg/s | three | 3 | 0.000 N m s | 2.26e-08 N m s | 0.0001 N m s | met |
| S4 about X at 0.1 deg/s | three | 4 | 0.000 N m s | 1.04e-14 N m s | 0.0001 N m s | met |
| S4 about X at 0.2 deg/s | three | 4 | 0.000 N m s | 1.20e-13 N m s | 0.0001 N m s | met |
| S4 about X at 0.5 deg/s | three | 4 | 0.000 N m s | 2.47e-10 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.1 deg/s | three | 4 | 0.000 N m s | 3.95e-14 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.2 deg/s | three | 4 | 0.000 N m s | 1.08e-13 N m s | 0.0001 N m s | met |
| S4 about (1,1,1) at 0.5 deg/s | three | 4 | 0.000 N m s | 9.94e-04 N m s | 0.0001 N m s | missed |
| S5 about X at 0.1 deg/s | four | 0 | 102.114 N m s | 4.55e-12 N m s | 0.0001 N m s | met |
| S5 about X at 0.2 deg/s | four | 0 | 204.227 N m s | 1.84e-11 N m s | 0.0001 N m s | met |
| S5 about X at 0.5 deg/s | four | 0 | 510.568 N m s | 1.91e-09 N m s | 0.0001 N m s | met |
| S5 about (1,1,1) at 0.1 deg/s | four | 0 | 75.327 N m s | 6.40e-11 N m s | 0.0001 N m s | met |
| S5 about (1,1,1) at 0.2 deg/s | four | 0 | 150.653 N m s | 2.19e-10 N m s | 0.0001 N m s | met |
| S5 about (1,1,1) at 0.5 deg/s | four | 0 | 376.633 N m s | 2.96e-09 N m s | 0.0001 N m s | met |

75 of 76 met.

The miss, S4 about (1,1,1) at 0.5 deg/s with wheel 4 out: the flight is not completed, the share is scaled for 23,803 s and a wheel is at capacity for 18,017 s; it belongs to neither the hard criteria nor a level.

**V3, the turns**: the configured wheel's S2 flights against the trapezoid's length and the wheels' momentum at w_max.

| Flight | Set | Wheel out | Trapezoid | Slew done | Peak wheel momentum: closed form / flown | Verdict |
|---|---|---|---|---|---|---|
| S2 about X | four | 0 | 4,521.9 s | 4,532 s | 29.16 % / 29.20 % | met |
| S2 about Y | four | 0 | 4,521.9 s | 4,532 s | 14.73 % / 14.74 % | met |
| S2 about Z | four | 0 | 4,521.9 s | 4,532 s | 17.12 % / 17.14 % | met |
| S2 about (1,1,1) | four | 0 | 4,521.9 s | 4,532 s | 35.22 % / 35.26 % | met |
| S2 about X | three | 1 | 7,015.0 s | 7,025 s | 35.54 % / 35.58 % | met |
| S2 about Y | three | 1 | 7,015.0 s | 7,025 s | 17.85 % / 17.87 % | met |
| S2 about Z | three | 1 | 7,015.0 s | 7,025 s | 20.79 % / 20.81 % | met |
| S2 about (1,1,1) | three | 1 | 7,015.0 s | 7,025 s | 32.73 % / 32.77 % | met |
| S2 about X | three | 2 | 7,015.0 s | 7,025 s | 35.17 % / 35.22 % | met |
| S2 about Y | three | 2 | 7,015.0 s | 7,025 s | 17.85 % / 17.87 % | met |
| S2 about Z | three | 2 | 7,015.0 s | 7,025 s | 20.79 % / 20.81 % | met |
| S2 about (1,1,1) | three | 2 | 7,015.0 s | 7,025 s | 22.52 % / 22.54 % | met |
| S2 about X | three | 3 | 7,015.0 s | 7,025 s | 35.54 % / 35.58 % | met |
| S2 about Y | three | 3 | 7,015.0 s | 7,025 s | 17.85 % / 17.87 % | met |
| S2 about Z | three | 3 | 7,015.0 s | 7,025 s | 20.43 % / 20.45 % | met |
| S2 about (1,1,1) | three | 3 | 7,015.0 s | 7,025 s | 31.03 % / 31.07 % | met |
| S2 about X | three | 4 | 7,015.0 s | 7,025 s | 35.54 % / 35.58 % | met |
| S2 about Y | three | 4 | 7,015.0 s | 7,025 s | 17.49 % / 17.51 % | met |
| S2 about Z | three | 4 | 7,015.0 s | 7,025 s | 20.79 % / 20.81 % | met |
| S2 about (1,1,1) | three | 4 | 7,015.0 s | 7,025 s | 32.73 % / 32.77 % | met |

20 of 20 met.

**V4, the wheels at rest after a capture**: the configured wheel's completed S1 and S5 flights. The prediction carries the starting momentum, with the thrusters' angular impulse added, to the final attitude and shares it.

| Flight | Set | Wheel out | Predicted [N m s] | Flown [N m s] | Worst difference | Verdict |
|---|---|---|---|---|---|---|
| S1 +X+Y+Z | four | 0 | (7.11, -0.69, -0.75, 7.05) | (7.11, -0.69, -0.75, 7.05) | 0.001 % of 7.11 N m s | met |
| S1 +X+Y-Z | four | 0 | (6.73, -4.13, -6.88, 3.98) | (6.73, -4.13, -6.88, 3.98) | 0.001 % of 6.88 N m s | met |
| S1 +X-Y+Z | four | 0 | (4.41, -7.14, -4.52, 7.03) | (4.41, -7.14, -4.52, 7.03) | 0.001 % of 7.14 N m s | met |
| S1 +X-Y-Z | four | 0 | (0.56, -7.06, -6.95, 0.67) | (0.56, -7.06, -6.95, 0.67) | 0.001 % of 7.06 N m s | met |
| S1 +X+Y+Z | three | 1 | (0.00, 7.01, -1.12, 7.33) | (0.00, 7.01, -1.12, 7.33) | 0.001 % of 7.33 N m s | met |
| S1 +X+Y-Z | three | 1 | (0.00, 4.39, -7.19, 1.65) | (0.00, 4.39, -7.19, 1.65) | 0.001 % of 7.19 N m s | met |
| S1 +X-Y+Z | three | 1 | (0.00, -6.98, 3.54, 3.69) | (0.00, -6.98, 3.54, 3.69) | 0.001 % of 6.98 N m s | met |
| S1 +X-Y-Z | three | 1 | (0.00, -6.94, -0.55, -6.17) | (0.00, -6.94, -0.55, -6.17) | 0.001 % of 6.94 N m s | met |
| S1 +X+Y+Z | three | 2 | (6.99, 0.00, 6.22, 0.64) | (6.99, 0.00, 6.22, 0.64) | 0.001 % of 6.99 N m s | met |
| S1 +X+Y-Z | three | 2 | (6.81, 0.00, -2.67, -3.99) | (6.81, 0.00, -2.67, -3.99) | 0.001 % of 6.81 N m s | met |
| S1 +X-Y+Z | three | 2 | (-3.79, 0.00, -1.71, 7.05) | (-3.79, 0.00, -1.71, 7.05) | 0.001 % of 7.05 N m s | met |
| S1 +X-Y-Z | three | 2 | (-7.00, 0.00, -7.18, 1.07) | (-7.00, 0.00, -7.18, 1.07) | 0.001 % of 7.18 N m s | met |
| S1 +X+Y+Z | three | 3 | (0.75, 6.27, 0.00, 6.88) | (0.75, 6.27, 0.00, 6.88) | 0.001 % of 6.88 N m s | met |
| S1 +X+Y-Z | three | 3 | (7.19, -2.80, 0.00, -5.54) | (7.19, -2.80, 0.00, -5.54) | 0.001 % of 7.19 N m s | met |
| S1 +X-Y+Z | three | 3 | (-3.17, -3.45, 0.00, 6.86) | (-3.17, -3.45, 0.00, 6.86) | 0.000 % of 6.86 N m s | met |
| S1 +X-Y-Z | three | 3 | (0.18, -7.18, 0.00, -6.10) | (0.18, -7.18, 0.00, -6.10) | 0.001 % of 7.18 N m s | met |
| S1 +X+Y+Z | three | 4 | (7.33, -0.33, 6.21, 0.00) | (7.33, -0.33, 6.21, 0.00) | 0.001 % of 7.33 N m s | met |
| S1 +X+Y-Z | three | 4 | (2.83, 4.34, -7.00, 0.00) | (2.83, 4.34, -7.00, 0.00) | 0.001 % of 7.00 N m s | met |
| S1 +X-Y+Z | three | 4 | (3.26, -7.05, 5.33, 0.00) | (3.26, -7.05, 5.33, 0.00) | 0.001 % of 7.05 N m s | met |
| S1 +X-Y-Z | three | 4 | (-6.58, -0.76, -7.10, 0.00) | (-6.58, -0.76, -7.10, 0.00) | 0.001 % of 7.10 N m s | met |
| S5 about X at 0.1 deg/s | four | 0 | (32.37, -32.37, -32.23, 32.51) | (32.39, -32.41, -32.22, 32.58) | 0.231 % of 32.51 N m s | met |
| S5 about X at 0.2 deg/s | four | 0 | (53.95, -54.01, -53.99, 53.97) | (54.00, -54.07, -54.04, 54.02) | 0.105 % of 54.01 N m s | met |
| S5 about (1,1,1) at 0.1 deg/s | four | 0 | (6.83, 2.94, 3.08, 6.97) | (6.83, 2.94, 3.08, 6.97) | 0.001 % of 6.97 N m s | met |
| S5 about (1,1,1) at 0.2 deg/s | four | 0 | (7.10, 6.77, -3.17, -2.83) | (7.10, 6.77, -3.17, -2.83) | 0.000 % of 7.10 N m s | met |

Not checked (not completed, the wheels not at rest): S5 about X at 0.5 deg/s, S5 about (1,1,1) at 0.5 deg/s.

24 of 24 met.

**V5, three days of environment**: the configured wheel's S3 flights; the day's growth of the system's inertial angular momentum against a quadrature of the environment torque along the ideal Earth-pointing attitude.

| Set | Wheel out | Day | Flown [N m s] | Quadrature [N m s] | Difference | Allowed | Verdict |
|---|---|---|---|---|---|---|---|
| four | 0 | 1 | (0.003, -1.978, -0.420) | (0.003, -1.978, -0.420) | 0.0000 N m s | 0.0500 N m s | met |
| four | 0 | 2 | (0.004, -1.978, -0.422) | (0.004, -1.978, -0.422) | 0.0000 N m s | 0.0500 N m s | met |
| four | 0 | 3 | (0.004, -1.978, -0.423) | (0.004, -1.978, -0.423) | 0.0000 N m s | 0.0500 N m s | met |
| three | 1 | 1 | (0.003, -1.978, -0.420) | (0.003, -1.978, -0.420) | 0.0000 N m s | 0.0500 N m s | met |
| three | 1 | 2 | (0.004, -1.978, -0.422) | (0.004, -1.978, -0.422) | 0.0000 N m s | 0.0500 N m s | met |
| three | 1 | 3 | (0.004, -1.978, -0.423) | (0.004, -1.978, -0.423) | 0.0000 N m s | 0.0500 N m s | met |
| three | 2 | 1 | (0.003, -1.978, -0.420) | (0.003, -1.978, -0.420) | 0.0000 N m s | 0.0500 N m s | met |
| three | 2 | 2 | (0.004, -1.978, -0.422) | (0.004, -1.978, -0.422) | 0.0000 N m s | 0.0500 N m s | met |
| three | 2 | 3 | (0.004, -1.978, -0.423) | (0.004, -1.978, -0.423) | 0.0000 N m s | 0.0500 N m s | met |
| three | 3 | 1 | (0.003, -1.978, -0.420) | (0.003, -1.978, -0.420) | 0.0000 N m s | 0.0500 N m s | met |
| three | 3 | 2 | (0.004, -1.978, -0.422) | (0.004, -1.978, -0.422) | 0.0000 N m s | 0.0500 N m s | met |
| three | 3 | 3 | (0.004, -1.978, -0.423) | (0.004, -1.978, -0.423) | 0.0000 N m s | 0.0500 N m s | met |
| three | 4 | 1 | (0.003, -1.978, -0.420) | (0.003, -1.978, -0.420) | 0.0000 N m s | 0.0500 N m s | met |
| three | 4 | 2 | (0.004, -1.978, -0.422) | (0.004, -1.978, -0.422) | 0.0000 N m s | 0.0500 N m s | met |
| three | 4 | 3 | (0.004, -1.978, -0.423) | (0.004, -1.978, -0.423) | 0.0000 N m s | 0.0500 N m s | met |

15 of 15 met.

**V6, the thruster detumble about X**: the couple firing without a break.

| Rate | Time: closed form / flown | Propellant: closed form / flown | Verdict |
|---|---|---|---|
| 0.2 deg/s | 11.35 / 10.49 s | 0.0798 / 0.0738 kg | met |
| 0.5 deg/s | 28.36 / 27.53 s | 0.1995 / 0.1936 kg | met |
| 1 deg/s | 56.73 / 55.88 s | 0.3989 / 0.3930 kg | met |

3 of 3 met.

## Model fidelity and scope limitations

- Rigid bodies: no flexible wings, no propellant slosh, no give in the docking system. The loops are kept far below the first bending frequency of large wings, but that is an assumption, not a result.
- The true attitude and rate are the measurements; sensor noise and the attitude filter are left to the flight build.
- No thruster plume on the client; no mutual shadowing of the bodies in the solar radiation pressure; the wings do not turn to follow the Sun.
- No wheel friction and no zero-crossing effects; the wheels' own mass is not added to the bodies.
- The Sun is fixed in inertial space for the three days (its motion of a degree a day is ignored).
- Unloading pulses are paid at 10 Hz, but their impulse is applied as a constant torque over the 1 s step of the wheel flights.
- The client's mass properties are assumed values of its class; the simulated stack's centre of mass offset and products of inertia stand for how well they are known.
- S4 is flown with unloading on, as fixed; following a client with unloading held off is not flown.

## Run record

| Item | Value |
|---|---|
| Command | `python3 python/run_wheel_study.py` |
| Flights | 1,428 |
| Python and packages | Python 3.10.9, numpy 1.25.2, scipy 1.15.3, matplotlib 3.8.2 |
| Machine | Apple M1, 8 GB |
| Run time | 281 s for the whole study |
