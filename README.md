# Servicing a satellite in geostationary orbit: guidance, navigation and control

A simulation, in six degrees of freedom with the attitude as a quaternion and its flight software in the loop, of a servicing mission. A servicer leaves a circular parking orbit 253 km up, flies the transfer to the geostationary ring, meets a client satellite that turns at 0.2 deg/s, docks to it, stops the stack's rotation, moves the stack 2.02 deg east along the ring and points it at the Earth; the nominal mission meets 20 of the 20 criteria it is judged on.
Of the 100 dispersed servicing missions of its Monte Carlo campaign, 92 meet every criterion and 8 miss at least one (B3 in 6, B4 in 2), so the campaign's criterion, B13, is missed; all 100 dock within the contact conditions and reach the slot.
The transfer has a campaign of its own, which judges criterion A9: 100 of 100 dispersed missions meet every criterion A1 to A7, so A9 is met.

[The mission in order](#the-mission-in-order): [1. parking orbit](#1-from-the-parking-orbit-to-the-transfer-orbit) · [2. transfer](#2-the-transfer-to-the-geostationary-ring) · [3. rendezvous](#3-the-rendezvous) · [4. station and docking](#4-the-station-and-the-docking) · [5. stopping the turn](#5-stopping-the-turn) · [6. slot](#6-the-move-to-the-slot) · [7. Earth pointing](#7-pointing-at-the-earth) · [The servicing mission](#the-servicing-mission): [the result in brief](#the-result-in-brief) · [sizing the wheels](#sizing-the-wheels-for-the-docked-stack) · [what is hard](#what-is-hard-about-it-and-what-is-done) · [how it is checked](#how-the-results-are-checked) · [the campaign](#the-campaign) · [read more](#read-more-about-the-servicing-mission) · [The transfer on its own](#the-transfer-on-its-own)

## The mission in order

One flight, the nominal mission, told in the order it happens; every number in this part is that flight's.

### 1. From the parking orbit to the transfer orbit

![From the parking orbit to the geostationary ring](animations/leo_to_geo.gif)

The servicer's path from the parking orbit to the geostationary ring, drawn from the telemetry a line a frame and seen from above the north pole, with the stage's burn in aqua, the servicer's own burns in orange and an inset on the Earth, round which the parking orbit and the stage's burn lie. It runs through this phase and the next, to the arrival on the ring.

The servicer starts attached to the launcher's upper stage, on a circular parking orbit 253 km up at an inclination of 28.5 deg. The stage makes one burn, at the parking orbit's descending node: 172.7 s and 2,451 m/s, which raise the apogee to the geostationary altitude and turn the plane through 1.5 deg to the transfer orbit's 27.0 deg. Separation is T0, from which every time is counted; the orbit there is the one aimed at to 4.8e-09 km of semi-major axis (B1: within 2 km).

This burn is the launcher's work, not the servicer's: the stage gives 110 kN, where the servicer's engine gives 450 N.

### 2. The transfer to the geostationary ring

**Why three burns at apogee.** The transfer orbit is made circular and its 27 deg of inclination taken out in one manoeuvre at apogee, where the spacecraft is slowest and a change of direction costs least: 1,800.3 m/s for both together. The 450 N engine needs 162 minutes to deliver that, too long to count as one push at one apogee, so the manoeuvre is cut into three burns along one direction at three consecutive apogees, of 40, 35 and 25 per cent. Along one direction the three cost what the single push costs. The largest is flown first, on the orbit where the spacecraft is slowest at apogee and a long burn covers the smallest arc; the smallest is flown last, where an execution error can no longer be corrected. A short burn at perigee, after the first apogee burn, trims the apogee's radius, which the launcher leaves 82.5 km low and which burns at apogee cannot move. Each burn is planned on board from the navigated orbit, so each takes out what the one before left.

The burns as flown. Ignition and duration are the truth's; the delta-V measured is the flight software's integration of its accelerometer; the propellant is the engine's and the attitude thrusters' over the burn.

| Burn | Kind | Ignition [h] | Duration | Delta-V planned [m/s] | Delta-V measured [m/s] | Engine's propellant [kg] | Thrusters' propellant [kg] |
|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.02 | 77.0 min | 728.20 | 728.21 | 662.2 | 4.45 |
| 2 | perigee trim | 22.06 | 8.9 s | 1.59 | 1.59 | 1.3 | 0.01 |
| 3 | apogee | 27.98 | 53.3 min | 627.80 | 627.80 | 458.8 | 3.13 |
| 4 | apogee | 45.34 | 32.2 min | 450.55 | 450.55 | 276.7 | 1.91 |

**How the spacecraft is held in the transfer.** It is three-axis stabilised from the first minute to the last, and never spun. The launcher releases it tumbling; its thrusters stop the tumble on the gyro alone, in 13 s, the star tracker locks, and from then on the reaction wheels hold it. Between burns it keeps its +Y face, a stowed solar wing, on the Sun, with its +Z axis as near the celestial north pole as that allows: one fixed attitude, which stands in for the power and thermal budgets the simulation does not model. Before each burn the wheels turn it about one axis until the engine's thrust line lies along the burn's direction, which is fixed in inertial space. In the burn the thrusters take over, because the engine's thrust does not pass through the centre of mass: its torque, up to 4.4 N m, is some ten times the 0.46 N m the four wheels give about a body axis. After the cut-off the wheels turn it back to the Sun.

**Why it is not spun.** A spinning spacecraft holds its thrust direction by its own angular momentum and averages the engine's offset torque away; transfer stages with solid motors were flown so. Three things speak against it here. The burns are long, 32 to 77 min, and each is steered: the flight software measures the velocity gained and cuts off on it, and holds the thrust axis within 0.027 deg of the direction planned, which a spinner cannot do within a burn. The servicer needs three-axis control for everything after the transfer, the rendezvous, the docking and the stack, so the wheels, the thrusters, the gyro and the star tracker are on board anyway; and that star tracker gives no output above 1.0 deg/s, so a spun transfer would need sensors of its own besides a spin-up and a spin-down. And what three-axis control costs in the burns is small: 9.5 kg through the thrusters, against 1,399 kg through the engine.

![Separation: the tumble stopped on thrusters](animations/separation.gif)

The first minutes after separation, drawn from the transfer flown on its own by the same bus under the same laws: the thrusters stop the tumble, and the spacecraft turns slowly about its Y axis until the star tracker locks.

![The first apogee burn](animations/burn.gif)

The first apogee burn of the transfer flown on its own, by the same bus under the same laws: the slew to the burn attitude, then the first minute after ignition, when the engine's misalignment torque first acts and the thrusters take the attitude back.

After the last apogee burn the orbit is 0.51 km from the geostationary radius, with an eccentricity of 2.9e-05 and an inclination of 0.0070 deg (A6: within 50 km, 0.005, 0.15 deg); the transfer has used 1,408.5 kg of propellant (A7: at most 1,440 kg). At T0 + 47 h, pointing at the Earth on its wheels, the servicer deploys its two solar wings.

### 3. The rendezvous

At T0 + 48 h the client is on the ring 302 km ahead of the servicer, turning at 0.2 deg/s. Three legs bring the servicer to hold points 20 km, 2 km and 200 m behind it. Each leg is a pair of impulses on the 10 N translation thrusters, a departure burn and an arrival burn, with a correction late in the leg, each planned on board from the navigated relative state; in a leg's burns the attitude couples hold the attitude.

What the servicer navigates on changes as it closes: the ground's uplinks of the two orbits first, then the lidar's range and bearing from 5 km, then, from 253 m, the pose sensor's position and attitude of the client. Each arrival at its hold point is within H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s (B2: H1: 1 km, 0.1 m/s; H2: 100 m, 0.02 m/s; H3: 5 m, 0.01 m/s).

![The servicer's path relative to the client](servicer/figures/rendezvous_path.png)

The servicer's true path relative to the client, in the client's orbit frame, with the hold points and the burns marked: the three legs, then the last two and the last one enlarged.

### 4. The station and the docking

At the 200 m hold the pose sensor measures the client's attitude and the flight software estimates its turn, over 90 min; the estimate's attitude stays within 0.110 deg of the truth and its rate within 0.0029 deg/s. The servicer then moves to its station, the point 30 m out on the client's docking axis, and goes round with the client on it, its +Z along the axis. Over a whole turn of the client counted on station the servicer's docking point stays within 0.053 m of its station, its axes within 0.089 deg of the client's, and its wheels within 22.4 % of capacity (B4: 0.10 m, 0.5 deg, 80 %).

Then the final approach along the axis. 784 s after it starts, the docking points meet 0.0060 m apart across the axis, closing at 0.0200 m/s, the axes 0.085 deg apart and turning 0.0029 deg/s relative to each other (B5: 0.05 m, 0.01 to 0.04 m/s, 1 deg, 0.05 deg/s), and the two are joined into one rigid body, the stack.

![The final approach and contact](animations/docking.gif)

The final approach as flown, drawn from the true states a telemetry line a frame: from the station 30 m out to contact 784 s later and the first half-minute of the stack, the camera fixed in inertial space at the client. The client turns with its true attitude, the servicer turns with it on its docking axis and closes along it, and each thruster that fired since the frame before shows as a plume.

### 5. Stopping the turn

![Stopping the stack's turn](animations/detumble.gif)

The capture in three acts, drawn from the telemetry: the client's turn as the servicer closes, in time-lapse; the capture line by line, from contact to the wheels' take-over; and the stack at rest, then turned to the Earth more slowly than the client turned. The fading trail of a wing tip, the dots fixed behind the scene and the readout of the rate show how fast it turns, and the panels give the rates, the couples' firing and the stack's angular momentum against one wheel's capacity.

At capture the stack turns as the client did, and the plan puts its angular momentum at 204 N m s (its section 3.8): more than the four wheels can take up about an arbitrary axis, 133 N m s, and twice one wheel's 100 N m s. So the attitude couples stop the turn, with an impulse of 188 N m s in this flight, and the wheels take over only once the rates are small. Every rate of the stack is below 0.05 deg/s 9.3 s after capture, on 0.076 kg of propellant (B6: within 600 s, 1 kg).

The last panel's curve is the momentum of the stack and its wheels together, which only the thrusters can change. It starts below the plan's figure because the servicer's wheels, which turned it with the client before contact, hold their share the other way; it passes close to zero where the two cancel; and what is left when the wheels take over is what they hold from then on.

When every rate has stayed below 0.05 deg/s for 30 s, 38.5 s after capture, the wheels take the stack over: a braking ramp of 195 s brings it to rest, and a slew of 119 deg turns it to the Earth, which it points at 0.87 h after capture.

### 6. The move to the slot

A lower orbit goes round faster than the ring turns. The first slot burn, against the velocity, lowers the stack's semi-major axis to 42,007.5 km, and the stack runs ahead of the ring, east, at 2.02 deg a day; one revolution of that drift orbit later, at the same place, the second burn, along the velocity, puts it back on the ring. Both burns are made on the stack's +Z pair of translation thrusters.

![The slot move](servicer/figures/slot_orbit.png)

The mean longitude, less the Earth's turn, stays put until the first burn, climbs at a steady rate over the revolution of the drift orbit and levels off at the second burn inside B9's band; beneath, the semi-major axis falls to the drift orbit's at the first burn and returns to the ring's at the second.

![The first slot burn](animations/slot_burn.gif)

The first slot burn as flown: the slew to the burn attitude on the wheels, the hold, the +Z pair's plumes and the couples' pulses holding the axis, the cut-off and the turn back to the Earth.

The two slot burns as flown. The duration and the delta-V planned are the on-board plan's; the delta-V measured is the accelerometer's along the burn's direction; the thrust axis error is the largest angle between the true +Z and that direction from 30 s after the ignition to the cut-off.

| Burn | Ignition [h] | Duration planned [s] | Delta-V planned [m/s] | Delta-V measured [m/s] | +Z pair's propellant [kg] | Couples' propellant [kg] | Thrust axis error [deg] |
|---|---|---|---|---|---|---|---|
| 1 | 83.85 | 1,083.1 | 5.734 | 5.734 | 7.62 | 0.423 | 0.050 |
| 2 | 107.65 | 1,084.3 | 5.753 | 5.753 | 7.62 | 0.424 | 0.050 |

The stack is settled within 0.0034 and 0.0029 deg of each burn's attitude over the 5 minutes before its ignition, and its thrust axis within 0.050 and 0.050 deg of the burn's direction (B8: 0.1 deg, 1 deg). 60 s after the second burn the stack has gained 2.0196 deg of mean longitude, on an orbit of semi-major axis 42,164.60 km and eccentricity 2.5e-04 (B9: 2.0 +/- 0.05 deg, 42,164.17 +/- 2 km, 0.001).

### 7. Pointing at the Earth

![The stack pointing at the Earth, with its torques](animations/earth_pointing.gif)

From Earth pointing after the first slot burn to the end of the mission, seen from above the north pole, the stack drawn a million times its size with its +Z axis on the Earth's centre. Beside it the pointing error, and two torques read from the telemetry's momenta, each a mean over the ten minutes between two frames: each wheel's, the change of its momentum, and the environment's, the change of the stack's total angular momentum, which the wheels cannot change, turned into body axes. The environment's torque, the gravity gradient and the Sun's radiation, is a fraction of a millinewton metre and swings with the stack's daily turn; the wheels take it up, their momenta wandering over the day, and the second slot burn's slews stand out against it.

The stack points at the Earth within 0.0027 deg per axis from two hours after capture to the slew to the first slot burn (B7: 0.1 deg) and within 0.0043 deg over the last hour (B10: 0.1 deg); its fullest wheel, from capture to the end, holds 30.7 % of its capacity (B7: 80 %).

## The servicing mission

The servicer is the transfer's spacecraft, the same bus, tanks, engine, thrusters, gyro and accelerometer, with its solar wings deployed after the transfer, four larger reaction wheels in a pyramid, a second star tracker head, twelve translation thrusters of 10 N and a docking system with its rendezvous sensors on its +Z face. The client is a communications satellite of two tonnes at the end of its life, turning freely under the environment's torques.

### The result in brief

The servicer's plan adds criteria B1 to B13 to the transfer's A1 to A8, all fixed before any code of the servicer ran; B13 is judged on the campaign, the others on the nominal mission. All 20 criteria judged on it, A1 to B12, are met.

**Under dispersion.** 92 of 100 dispersed missions meet every criterion A1 to A7 and B1 to B11; cases missing a criterion: B3 in 6, B4 in 2, so B13 is missed. The worst values: B3's pose part 110.2 % of its limit (case 99), B4's station error 0.1011 m against 0.1 m (case 16).

Each criterion as the mission's report judges it:

|  | Criterion | Measured | Limit | Verdict |
|---|---|---|---|---|
| A1 | detumble: every body rate below 0.05 deg/s | 13.0 s after the thrusters' enabling | within 600 s | met |
| A2 | attitude knowledge per axis, 5 min after lock; gyro bias after 30 min | 0.0024 deg; 0.0262 deg/h | 0.02 deg; 0.05 deg/h | met |
| A3 | cruise pointing error per axis, settled; body +Y to the Sun | 0.0027 deg; 0.0034 deg | 0.05 deg; 0.075 deg | met |
| A4 | burn attitude per axis from 5 min before each ignition; wheel momentum | 0.0044 deg; 7.6 % of capacity | 0.1 deg; 80 % | met |
| A5 | thrust axis to the axis commanded: first 30 s of a burn; then to cut-off | 0.235 deg; 0.027 deg | 2 deg; 0.5 deg | met |
| A6 | orbit 60 s after the last cut-off: semi-major axis, eccentricity, inclination | 42,163.66 km; 2.9e-05; 0.0070 deg | 42,164.17 +/- 50 km; 0.005; 0.15 deg | met |
| A7 | propellant used, engine and thrusters | 1,408.5 kg | 1,440 kg | met |
| A8 | numerical health: quaternion norm error, mission and tumble; momentum and energy over 1 h of tumble | 2.2e-16; 5.5e-13 and 2.1e-14 | 1e-9; 1e-8 | met |
| B1 | injection: orbit at T0 against the aim: semi-major axis, eccentricity, inclination, argument of perigee | -4.8e-09 km; -7.4e-14; 4.2e-13 deg; 6.2e-11 deg | 2 km; 1e-4; 0.005 deg; 0.02 deg | met |
| B2 | rendezvous: distance from the hold point and speed relative to it at the end of each arrival burn | H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s | H1: 1 km, 0.1 m/s; H2: 100 m, 0.02 m/s; H3: 5 m, 0.01 m/s | met |
| B3 | relative navigation. Lidar, from 5 min after it acquires to 10 min after the pose sensor's first sample: position error to the larger of 1 % of the range and 0.5 m; velocity error. Pose sensor, after that: docking point error to sqrt(0.02^2 + (0.001 d)^2) m; velocity error; client's attitude and rate errors | lidar: 6.6 % of the limit, 1.83 mm/s; pose: 72.9 % of the limit, 1.08 mm/s, 0.110 deg, 0.0029 deg/s | lidar: 100 %, 5 mm/s; pose: 100 %, 2 mm/s, 0.5 deg, 0.01 deg/s | met |
| B4 | the station, over the turn of the client that ends when the flight software has counted one turn: docking point from its station; misalignment; wheel momentum | 0.053 m; 0.089 deg; 22.4 % of capacity; smallest distance between the centres of mass before the final approach 34.68 m | 0.10 m; 0.5 deg; 80 % | met |
| B5 | approach and contact: centres of mass before the final approach; lateral offset in it; at contact lateral offset, closing speed, lateral speed, misalignment, relative rate | 34.68 m; 0.028 m, 9 % of the limit; at contact 0.0060 m, 0.0200 m/s, 5.5e-05 m/s, 0.085 deg, 0.0029 deg/s; captured | 30 m; sqrt(0.10^2 + (0.02 gap)^2) m; 0.05 m, 0.01 to 0.04 m/s, 0.01 m/s, 1.0 deg, 0.05 deg/s | met |
| B6 | the stack's detumble: every true rate below 0.05 deg/s, from within 600 s of capture to the wheels' take-over; the attitude thrusters' propellant to it | 9.3 s after capture; 0.076 kg; take-over 38.5 s after capture | 600 s; 1 kg | met |
| B7 | the stack's Earth pointing per axis from capture + 2 h to the first slot slew; wheel momentum from capture to the end | 0.0027 deg; 30.7 % of capacity | 0.1 deg; 80 % | met |
| B8 | the burn attitude from 5 min before each slot burn; the true +Z to the burn's direction from 30 s after its ignition to its cut-off | 0.0034 deg; 0.050 deg (2 burns) | 0.1 deg; 1.0 deg | met |
| B9 | 60 s after the second slot burn: mean longitude east of that at T0 + 82 h; semi-major axis; eccentricity | 2.0196 deg; 42,164.60 km; 2.5e-04 | 2.0 +/- 0.05 deg; 42,164.17 +/- 2 km; 0.001 | met |
| B10 | the stack's Earth pointing per axis over the last hour | 0.0043 deg | 0.1 deg | met |
| B11 | propellant from T0 + 48 h to the end | 26.07 kg | 45 kg | met |
| B12 | numerical health: the client's quaternion norm error; linear and angular momentum through the join | 4.4e-16; 8.0e-17 and 2.2e-16 | 1e-9; 1e-9 | met |

### Sizing the wheels for the docked stack

The transfer's wheels hold 70 N m s and give 0.1 N m each; the stack weighs 3,760 kg, with a largest moment of inertia of 58,505 kg m^2. The wheel sizing study flew the stack on a grid of wheel sizes and on four sizes sold for spacecraft of this mass, four wheels in a pyramid and any three of them with one out of use: the momentum the wheels take at capture from the rate the thrusters leave, the momentum and the torque of a 180 deg turn, the hold over three days, and following and stopping the client's own rate. 26 of its 28 grid points control the stack with four wheels and with three.

The servicer flies 100 N m s and 0.2 N m per wheel, a size of the study's list. With it the stack's 180 deg turn is done in 53 min against the transfer wheel's 76; the four wheels stop a stack turning at up to 0.2 deg/s on their own; and a capture with one wheel out takes the wheels alone to 76 % of capacity, where the transfer's wheel would reach 107 %.

In the nominal mission the fullest wheel from capture to the end, slews and slot burns included, holds 30.7 % of its capacity, and on station, carrying the servicer round with the client, 22.4 %. Over the campaign the stack's fullest wheel reaches 60.0 % (case 81) and the station's 43.7 % (case 21), against B7's and B4's 80 %. The study: [the wheel sizing study](wheel_study/report.md).

### What is hard about it, and what is done

| Difficulty | What the design does | What it gives |
|---|---|---|
| A client that turns, and docks only along its own docking axis | the pose sensor's attitude of the client feeds a filter of the client's attitude and rate; the station is the point 30 m out on the client's docking axis, turning with the client as estimated, and the servicer takes up the turn and flies round on it with its +Z along the axis | the client's attitude known within 0.110 deg and its rate within 0.0029 deg/s; the docking point within 0.053 m of its station over a whole turn |
| The +Z pair that holds the servicer on its circle turns it when its two thrusters differ in thrust | the wheel law has an integral term on station, with an integral time of 100 s, which takes out a torque steady in body axes | without it the plan (section 6.6) expects a steady misalignment of 0.17 deg per sigma of thrust difference at 0.2 deg/s and 0.39 deg at 0.3 deg/s, against B4's 0.5 deg; with it the misalignment on station is 0.089 deg in the nominal mission and at most 0.291 deg over the campaign (case 28) |
| A docking point 2.8 m from the client's centre of mass, which the flight software knows to 2 cm per axis | the relative filter navigates the docking point the pose sensor sees, and carries the client's centre of mass as consider parameters: it does not estimate them, but its covariance and its gain count them | B3's pose part at 72.9 % of its limit in the nominal mission; over the campaign its median is 83.0 % and its largest 110.2 %, above the limit in 6 cases |
| Contact within centimetres and millimetres per second, on 10 N thrusters | the position law's pulses go on a common period of 2 s for the three pairs, so that thrust falls in few cycles and the navigation's velocity is spoiled in few; the gap closes at 5 cm/s, then at 2 cm/s from 5 m | the lateral offset in the approach at most 9 % of its limit; at contact 0.0060 m across the axis and 0.0200 m/s closing |
| A stack of twice the servicer's mass on the same actuators | the flight software forms the stack on board at the latch, from its own mass table and the client's nominal build; the couples take out the stack's rate with a rate-only law, then the wheels bring it to rest on a braking ramp at the stack's slew acceleration before the turn to the Earth | the stack's rates below 0.05 deg/s 9.3 s after capture; the on-board centre of mass 0.037 m from the true; the ramp 195 s long |
| A burn through a centre of mass that is not on the thrust line | the couples hold the stack in the slot burns with proportional, rate and integral terms at 0.1 rad/s and an integral time of 20 s, the stack's tensor in the law | the thrust axis within 0.050 deg of the burn's direction, on 0.42 kg of the couples' propellant in the first burn |
| An on-board orbit that drifts between uplinks: each burn leaves what the accelerometer misses in it | the ground uplinks the orbit once the docking is over, before the stack's pointing is judged, and with each slot burn's command | the Earth-pointing reference 0.0080 deg from the true orbit's frame just before the uplink after the docking, 0.0006 deg just after it |

### How the results are checked

Each result below is computed a second time by code that shares nothing with the first, in Python or in Simulink, and every test runs on each change to the repository, as for the transfer. The limit is the test's, fixed before the code ran; a measured value is added where a results file of this folder holds one.

| Result | Second check | Agreement the test requires |
|---|---|---|
| The stage's burn into the transfer orbit | the leg flown again from the burn's controls with SciPy's DOP853 and the force model written again, the start and the thrust direction from rotations of its own | 1 m and 1 mm/s at separation; measured 7.0e-05 m and 1.0e-07 m/s |
| The client's rotation | Euler's equations written again and integrated by DOP853 over six hours; with its torques, a second model of the client from its placement to T0 + 72 h | 1e-6 rad and 1e-9 rad/s; with the torques 1e-4 rad and 1e-8 rad/s |
| Rendezvous burns | each impulse computed again from the navigated states the burn log records | 1e-6 m/s per component |
| Relative navigation and the client's rotation filter | both filters replayed from the mission's navigation log, with the pose update and the consider parameters of the client's centre of mass | states and standard deviations within 1e-9 of their size |
| The station and the final approach | their references formed again on every line from the line's estimates | 1e-9 of their size |
| The join | the two bodies joined again from the contact log | linear and angular momentum 1e-9 of their size; the stack's mass properties 1e-12 |
| The on-board stack and the braking ramp | the stack built again from the mass table and the client's nominal build; the ramp formed again from the take-over's state | 1e-9 of their size; the ramp's attitude within 1e-9 rad |
| Slot burn plans | each plan made again with its own J2 model, an eighth-order integrator and its own root finding | duration within 1e-5 of the plan's, direction within 1e-9 rad; measured 4.4e-10 and 7.7e-14 rad for the first burn |
| The longitude gained | the classical mean longitude from Kepler's equation against the verdict's from equinoctial elements | 1e-9 rad |
| The animations | the docking points as the docking animation draws them, each body turned by its own true attitude about its own centre of mass, against the gap and lateral offset the simulator writes | 1e-6 m on every line of the final approach |
| The stack's wheel loop | the loop built again in Simulink, flown through the slew to the first slot burn's attitude, 60 min from the C++'s state | 0.01 deg in attitude, 0.1 N m s per wheel; measured 0.0023 deg and 0.0250 N m s |
| The stack's burn loop | the loop built again in Simulink, flown through the first 300 s of the first slot burn | 0.005 deg between the two angles of +Z to the burn's direction; measured 0.0012 deg |

![The stack's control loops in Simulink against the C++](servicer/figures/stack_simulink_comparison.png)

The smallest margins over the three axes of the servicer's sampled loops (the plan asks for 6 dB and 30 deg, and a gain-reduction margin of 6 dB where an integral term makes a loop conditionally stable):

- Wheel loop with the wings deployed, full and empty tanks: gain margin 47.9 dB, phase margin 69.4 deg at 0.085 rad/s.
- The same loop on station, with its integral term: gain margin 47.9 dB, gain-reduction margin -18.1 dB, phase margin 67.8 deg at 0.082 rad/s.
- Wheel loop on the stack, at capture and at the end: gain margin 55.9 dB, phase margin 69.7 deg at 0.034 rad/s.
- Burn loop on the stack: gain margin 39.5 dB, gain-reduction margin -17.5 dB, phase margin 66.2 deg at 0.217 rad/s.

The models, the margins table and both comparisons: [the control loops](control_loops.md#the-servicers-loops).

### The campaign

100 servicing missions, each with its own draw of the servicer plan's dispersions (its section 8) on top of the transfer's: the client's orbit, motion and mass properties, the translation thrusters' thrusts, the relative sensors' errors. 92 of 100 dispersed missions meet every criterion A1 to A7 and B1 to B11; cases missing a criterion: B3 in 6, B4 in 2, so B13 is missed. With 8 of 100 cases missing a criterion, the rate of missions that miss one lies between 3.5 % and 15.2 % at 95 % confidence.

Every miss:

|  | Value that misses | Cases outside | Worst | Limit | Cases that miss it and meet every later criterion |
|---|---|---|---|---|---|
| B3 | pose sensor: docking point error, share of its limit | 6: 14, 61, 62, 79, 88, 99 | 110.2 % (case 99) | at most 100 % | 6 of 6 |
| B4 | docking point from its station | 2: 16, 52 | 0.101 m (case 16) | at most 0.1 m | 2 of 2 |

What the campaign's report says drives them:

- **B3's pose part.** From the pose sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. Of the drawn values the one that correlates most with the share of the limit, Ixz [kg m^2], does so at only -0.23.
- **B4's station error.** The docking point is judged from the truth, while the servicer flies its station on the client's attitude as the rotation filter estimates it, and an error in that attitude moves the station over the 32 m from the client's docking point to the servicer's centre of mass. The station error correlates with the largest error of the estimated client attitude at +0.37, and with the client's rate at +0.05.

What the campaign shows of the docking and the slot: B5, the docking within the contact conditions, is met in 100 of the 100 cases, and B9, the slot reached, in 100; the mean longitude gained lies between 1.9749 and 2.0196 deg.

|  | Quantity | Limit | Median | Worst | Worst case | Worst case's share of the limit | Cases outside |
|---|---|---|---|---|---|---|---|
| A1 | time to every body rate below 0.05 deg/s [s] | at most 600 s | 11.0 | 14.0 | 64 | 2.3 % | 0 |
| A2 | attitude knowledge error, largest component [deg] | below 0.02 deg | 0.00259 | 0.00339 | 93 | 17.0 % | 0 |
| A2 | gyro bias error, largest component [deg/h] | below 0.05 deg/h | 0.0263 | 0.0362 | 52 | 72.4 % | 0 |
| A3 | cruise pointing error, largest component [deg] | below 0.05 deg | 0.00271 | 0.00483 | 96 | 9.7 % | 0 |
| A3 | body +Y to the Sun in cruise [deg] | below 0.075 deg | 0.00317 | 0.00412 | 15 | 5.5 % | 0 |
| A4 | burn attitude error before ignition, largest component [deg] | below 0.1 deg | 0.00429 | 0.00526 | 12 | 5.3 % | 0 |
| A4 | largest wheel momentum [% of capacity] | at most 80 % of capacity | 8.31 | 10.0 | 78 | 12.5 % | 0 |
| A5 | thrust axis error, first 30 s of a burn [deg] | below 2 deg | 0.211 | 0.483 | 12 | 24.2 % | 0 |
| A5 | thrust axis error, 30 s to cut-off [deg] | below 0.5 deg | 0.0244 | 0.0588 | 3 | 11.8 % | 0 |
| A6 | semi-major axis from 42,164.17 km, absolute [km] | at most 50 km | 2.33 | 9.56 | 29 | 19.1 % | 0 |
| A6 | eccentricity | at most 0.005 | 1.08e-04 | 3.65e-04 | 28 | 7.3 % | 0 |
| A6 | inclination [deg] | at most 0.15 deg | 0.00607 | 0.0116 | 3 | 7.8 % | 0 |
| A7 | propellant used, engine and thrusters [kg] | at most 1,440 kg | 1,408.7 | 1,428.8 | 67 | 99.2 % | 0 |
| A8 | quaternion norm error, mission and tumble | below 1e-09 | 3.33e-16 | 2.44e-15 | 24 | 0.0 % | 0 |
| A8 | angular momentum change over 1 h of tumble, relative | below 1e-08 | 2.04e-13 | 3.82e-12 | 67 | 0.0 % | 0 |
| A8 | energy change over 1 h of tumble, relative | below 1e-08 | 1.47e-14 | 4.84e-14 | 58 | 0.0 % | 0 |
| B1 | semi-major axis at T0 less the aim's [km] | within 2 km | -1.38e-08 | -7.16e-08 | 66 | 0.0 % | 0 |
| B1 | eccentricity at T0 less the aim's | within 0.0001 | -1.90e-13 | -1.05e-12 | 66 | 0.0 % | 0 |
| B1 | inclination at T0 less the aim's [deg] | within 0.005 deg | 9.73e-13 | 7.02e-12 | 66 | 0.0 % | 0 |
| B1 | argument of perigee at T0 less the aim's [deg] | within 0.02 deg | 1.87e-10 | 9.47e-10 | 66 | 0.0 % | 0 |
| B2 | H1: distance from the hold point [m] | at most 1,000 m | 59.8 | 156.7 | 82 | 15.7 % | 0 |
| B2 | H1: speed relative to the hold point [mm/s] | at most 100 mm/s | 3.18 | 9.24 | 48 | 9.2 % | 0 |
| B2 | H2: distance from the hold point [m] | at most 100 m | 5.62 | 11.7 | 1 | 11.7 % | 0 |
| B2 | H2: speed relative to the hold point [mm/s] | at most 20 mm/s | 1.32 | 2.87 | 38 | 14.3 % | 0 |
| B2 | H3: distance from the hold point [m] | at most 5 m | 0.417 | 0.865 | 97 | 17.3 % | 0 |
| B2 | H3: speed relative to the hold point [mm/s] | at most 10 mm/s | 0.546 | 1.28 | 61 | 12.8 % | 0 |
| B3 | lidar: position error, share of its limit [%] | at most 100 % | 6.11 | 8.81 | 13 | 8.8 % | 0 |
| B3 | lidar: velocity error [mm/s] | at most 5 mm/s | 1.94 | 3.72 | 1 | 74.4 % | 0 |
| B3 | pose sensor: docking point error, share of its limit [%] | at most 100 % | 83.0 | 110.2 | 99 | 110.2 % | 6 |
| B3 | pose sensor: velocity error [mm/s] | at most 2 mm/s | 0.902 | 1.24 | 82 | 61.9 % | 0 |
| B3 | pose sensor: client's attitude error [deg] | at most 0.5 deg | 0.119 | 0.150 | 66 | 30.1 % | 0 |
| B3 | pose sensor: client's rate error [deg/s] | at most 0.01 deg/s | 0.00262 | 0.00482 | 66 | 48.2 % | 0 |
| B4 | docking point from its station [m] | at most 0.1 m | 0.0649 | 0.101 | 16 | 101.1 % | 2 |
| B4 | misalignment [deg] | at most 0.5 deg | 0.118 | 0.291 | 28 | 58.1 % | 0 |
| B4 | largest wheel momentum [% of capacity] | at most 80 % of capacity | 28.4 | 43.7 | 21 | 54.6 % | 0 |
| B5 | centres of mass before the final approach, smallest distance [m] | at least 30 m | 34.7 | 34.7 | 20 | 86.5 % | 0 |
| B5 | lateral offset in the final approach, share of its limit [%] | at most 100 % | 12.7 | 29.4 | 62 | 29.4 % | 0 |
| B5 | lateral offset at contact [m] | at most 0.05 m | 0.00593 | 0.0197 | 52 | 39.4 % | 0 |
| B5 | closing speed at contact [m/s] | 0.01 to 0.04 m/s | 0.0200 | 0.0197 | 88 | 50.8 % | 0 |
| B5 | lateral speed at contact [m/s] | at most 0.01 m/s | 1.54e-04 | 3.94e-04 | 75 | 3.9 % | 0 |
| B5 | misalignment at contact [deg] | at most 1 deg | 0.0513 | 0.108 | 88 | 10.8 % | 0 |
| B5 | relative rate at contact [deg/s] | at most 0.05 deg/s | 0.00170 | 0.00432 | 57 | 8.6 % | 0 |
| B6 | time from capture to every rate below 0.05 deg/s [s] | at most 600 s | 10.0 | 15.2 | 83 | 2.5 % | 0 |
| B6 | attitude thrusters' propellant to the take-over [kg] | at most 1 kg | 0.0828 | 0.119 | 49 | 11.9 % | 0 |
| B7 | Earth pointing error, largest component [deg] | at most 0.1 deg | 0.00219 | 0.00296 | 72 | 3.0 % | 0 |
| B7 | largest wheel momentum from capture [% of capacity] | at most 80 % of capacity | 37.0 | 60.0 | 81 | 75.0 % | 0 |
| B8 | slot burn 1: burn attitude error before ignition [deg] | at most 0.1 deg | 0.00293 | 0.00488 | 54 | 4.9 % | 0 |
| B8 | slot burn 1: thrust axis error [deg] | at most 1 deg | 0.0246 | 0.108 | 79 | 10.8 % | 0 |
| B8 | slot burn 2: burn attitude error before ignition [deg] | at most 0.1 deg | 0.00285 | 0.00389 | 73 | 3.9 % | 0 |
| B8 | slot burn 2: thrust axis error [deg] | at most 1 deg | 0.0241 | 0.109 | 79 | 10.9 % | 0 |
| B9 | mean longitude gained [deg] | 2.0 +/- 0.05 deg | 2.00 | 1.97 | 42 | 50.2 % | 0 |
| B9 | semi-major axis [km] | 42,164.17 +/- 2 km | 42,164.1 | 42,162.7 | 81 | 75.5 % | 0 |
| B9 | eccentricity | at most 0.001 | 2.00e-04 | 4.41e-04 | 82 | 44.1 % | 0 |
| B10 | Earth pointing error over the last hour, largest component [deg] | at most 0.1 deg | 0.00408 | 0.00725 | 96 | 7.3 % | 0 |
| B11 | propellant from T0 + 48 h [kg] | at most 45 kg | 24.9 | 28.6 | 75 | 63.6 % | 0 |
| B12 | linear momentum through the join, relative change | at most 1e-09 | 8.04e-17 | 2.24e-16 | 91 | 0.0 % | 0 |
| B12 | angular momentum through the join, relative change | at most 1e-09 | 3.14e-16 | 9.63e-16 | 4 | 0.0 % | 0 |
| B12 | client's quaternion norm error | below 1e-09 | 4.44e-16 | 4.44e-16 | 1 | 0.0 % | 0 |

![B3's pose part over the campaign](servicer_monte_carlo/figures/pose_error.png)

![The station error against the client's rate](servicer_monte_carlo/figures/station_error.png)

### Read more about the servicing mission

- [The servicing mission's report](servicer/report.md): the verdict, the events, every phase from the injection to the slot move, the figures and the run record.
- [The servicing campaign's report](servicer_monte_carlo/report.md): the distributions, every miss, what drives what, the dispersions as drawn.
- [The wheel sizing study](wheel_study/report.md): the bodies, the grid of wheel sizes, the cases and the second checks.
- [The servicing mission's plan](design/servicer_mission_plan.md): the servicer, the client, the guidance, navigation and control, and the acceptance criteria, fixed before the servicer's code ran.
- [The control loops](control_loops.md): the Simulink models, their margins and the comparisons with the C++.
- [Code excerpts](code_excerpts.md): short passages that show how the code is written.

## The transfer on its own

The transfer flown on its own, by the spacecraft the servicer is built on: wings stowed, the smaller wheels, no docking system, from its own scenario. The servicing mission above flies this transfer over its first two days with the servicer's mass and wheels, so its numbers for it differ a little from those below.

A simulation, in six degrees of freedom with the attitude as a quaternion, of a geostationary satellite's transfer from the launcher's orbit to geostationary orbit, with its flight software in the loop.
In the nominal mission the spacecraft ends 0.51 km from the geostationary radius at an inclination of 0.0070 deg, having used 1,408.4 kg of its 1,800 kg of propellant.
Every one of the 100 dispersed missions of the Monte Carlo campaign meets every acceptance criterion.

[The result in brief](#the-transfers-result-in-brief) · [The mission](#the-mission) · [How it is put together](#how-it-is-put-together) · [What is hard](#what-is-hard-about-the-transfer-and-what-is-done) · [How the results are checked](#how-the-results-of-the-transfer-are-checked) · [Monte Carlo](#the-monte-carlo-campaign) · [Simulink](#the-control-loops-in-simulink) · [Limits](#what-it-does-not-do) · [Read more](#read-more)

### The transfer's result in brief

The mission plan fixes nine acceptance criteria, A1 to A9, before any code ran: A1 to A8 are judged on the nominal mission, A9 on the Monte Carlo campaign. The nominal mission flies a typical delivery: an apogee 80 km low and an argument of perigee 0.2 deg off the launcher's target, a tip-off of (1.5, -2.0, 1.0) deg/s, and an engine whose line of action is 5 mm off and 0.2 deg tilted. All 8 criteria judged on it, A1 to A8, are met.

- **The tumble is stopped.** Every body rate is below 0.05 deg/s 13 s after the thrusters are enabled, on the gyro alone (A1: within 600 s).
- **The attitude is known.** Five minutes after the star tracker locks, the filter's attitude error is at most 0.0024 deg per axis, and its gyro bias error at most 0.0262 deg/h after 30 min (A2: 0.02 deg and 0.05 deg/h).
- **The pointing is held.** In cruise on the wheels the pointing error is at most 0.0055 deg per axis (A3: 0.05 deg). In the burns, on thrusters, the thrust axis stays within 0.243 deg of the commanded axis in the first 30 s and within 0.027 deg after (A5: 2 deg and 0.5 deg).
- **The orbit is reached.** Three apogee burns and one perigee trim, each planned on board. 60 s after the last cut-off the semi-major axis is 42,163.66 km against 42,164.17 km, the eccentricity 2.8e-05 and the inclination 0.0070 deg (A6: within 50 km, 0.005, 0.15 deg).
- **The propellant suffices.** 1,408.4 kg used, 9.4 kg of it by the attitude thrusters; 391.6 kg is left for the years on station (A7: at most 1,440 kg used).
- **The design holds under dispersion.** Over the 100 missions of the campaign the largest semi-major axis error is 10.4 km (A6: 50 km) and the largest propellant use 1,429.5 kg (A7: 1,440 kg).

### The mission

![The transfer, animated](animations/transfer.gif)

The whole mission seen from above the north pole, drawn from the telemetry: the orbit as flown, each burn in orange as it happens, and the perigee, the apogee and the inclination beneath.

The burns as flown. Ignition and duration are the truth's; the delta-V measured is the flight software's integration of its accelerometer; the propellant is the engine's and the thrusters' over the burn; the orbit is taken 60 s after the cut-off.

| Burn | Kind | Ignition [h] | Duration | Delta-V planned [m/s] | Delta-V measured [m/s] | Propellant [kg] | a after [km] | e after | i after [deg] |
|---|---|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.02 | 77.0 min | 728.20 | 728.21 | 666.6 | 27,752.1 | 0.5164 | 11.825 |
| 2 | perigee trim | 22.06 | 8.9 s | 1.59 | 1.59 | 1.3 | 27,807.0 | 0.5174 | 11.827 |
| 3 | apogee | 27.98 | 53.3 min | 627.80 | 627.80 | 461.9 | 33,829.8 | 0.2464 | 3.914 |
| 4 | apogee | 45.34 | 32.2 min | 450.55 | 450.55 | 278.6 | 42,163.7 | 2.8e-05 | 0.0070 |

The four burns use 1,408.38 kg of propellant and the thrusters 0.05 kg outside them, 1,408.43 kg in all.

A burn at a point of the orbit changes the orbit everywhere except at that point's radius, so three burns at the apogee cannot correct an apogee the launcher left too low or too high. The perigee trim, a burn of 8.9 s at the perigee between the first two apogee burns, moves that apogee: without it the on-board plan predicts a radius 82.5 km short of the geostationary radius at the centre of the next apogee burn, with it 0.085 m from it.

### How it is put together

![One cycle of the closed loop, and the three tools](figures/architecture.png)

Each 0.1 s cycle, the simulated world is carried forward under the actuator command of the cycle before; its sensors sample it, and the samples, with the ground's orbit uplinks and burn commands, cross to the flight software, which answers with the command for the next cycle.

| Boundary | How it is kept |
|---|---|
| The simulated world (environment, dynamics, actuators, sensors) knows the true state | it is the only code that reads the truth's errors: the engine's misalignment, the true mass properties, the sensors' biases |
| The flight software sees only the sensor samples, the ground's commands and its own parameters | its parameters are the nominal build, the nominal actuators and the sensors' specification, never what the truth adds to them |
| One interface carries the samples in and the actuator command out | the C++ build's test step reads every `#include` line of the flight software and the interface, and fails on one that reaches into the simulated world |

| Tool | What it does here |
|---|---|
| C++17 | the simulated world and the flight software, in separate folders, with no third-party code; one program flies a scenario and writes its telemetry |
| Python | the transfer design; a second, independent implementation of each core result; the verdict on every criterion from the telemetry; the figures, the reports, the campaign and the animations |
| Simulink | the two attitude control loops built a second time as block diagrams, by script; their stability margins; a slew and a burn flown again and compared with the C++ |

### What is hard about the transfer, and what is done

| Difficulty | What the design does | What it gives |
|---|---|---|
| A tumble of 2.7 deg/s carries 105 N m s; each wheel holds 70 N m s | the thrusters remove the tumble on the gyro alone, with a rate law and a 0.015 deg/s dead band, before the wheels take over | rates below 0.05 deg/s 13 s after the thrusters are enabled |
| One star tracker head, blind within 25 deg of the Earth's limb and 35 deg of the Sun | the filter propagates on the gyro alone through each outage, its covariance growing, and corrects again when the tracker returns | the tracker is out for 1.76 h in all; the estimate's error lies inside the filter's three-sigma band on 99.6 % of the samples |
| The engine's 5 mm offset and 0.2 deg tilt give up to 4.4 N m, twenty times the 0.23 N m the four wheels give about a body axis; 2.6 N m in the nominal mission, where the two partly cancel | the thrusters hold the attitude in a burn with proportional, rate and integral terms; the integral's torque at cut-off is the starting value at the next ignition | thrust axis error in the first 30 s: 0.243 deg in burn 1, 0.0046 and 0.0105 deg in the second and third apogee burns (burns 3 and 4) |
| Burns up to 77 min long, over 8 to 13 deg of orbit, designed as impulses | each burn is planned on board from the navigated orbit: Newton's method on its duration and two thrust angles in the on-board model, then steered along the velocity still to be gained and cut off on the measured delta-V | burn 1: 728.20 m/s planned, 728.21 m/s measured |
| An apogee the apogee burns cannot move: 100 km of apogee error stays as an eccentricity of 0.0024 | a trim at the perigee between the first two apogee burns, sized on board by the secant method | trim of 1.59 m/s; final eccentricity 2.8e-05 |
| One quaternion convention across C++, Python and Simulink | scalar first, Hamilton product, the attitude turning inertial components into body components: the convention of MATLAB's Aerospace Toolbox | MATLAB's functions match it to 1e-14 on 1,000 random quaternions (the check's limit); the Simulink slew stays within 0.0022 deg of the C++ |

### How the results of the transfer are checked

Each result is computed a second time by code that shares nothing with the first. Every test below runs on each change to the repository: the C++ tests with two compilers and again under the address and undefined-behaviour sanitizers, the Python tests on the oldest and a recent supported Python. A passing test means the agreement is within the limit stated, which was fixed before the code ran. A measured value is added where a results file of this folder holds one.

| Result | Second check | Agreement the test requires |
|---|---|---|
| Orbit propagation | the same force model written again in Python, integrated by SciPy's DOP853 | 1 m and 1e-3 m/s over one revolution, each force model in turn; 10 m over 48 h with every force |
| Six-degree-of-freedom truth | its equations written again in Python, integrated by DOP853 | a torque-free tumble for 1 h: 1e-6 rad and 1e-8 rad/s; every force, torque and actuator for 1,200 s: 0.1 m and 1e-5 rad |
| Rigid-body rotation | conservation of angular momentum and energy over 1 h of torque-free tumble (A8) | 1e-8 of each; measured 5.1e-13 and 1.3e-14 |
| Rigid-body rotation | the closed-form motion of an axisymmetric body | 1e-10 rad/s over 1 h |
| Attitude filter | a second filter in Python, with SciPy's matrix exponential, replaying the same sensor samples | 1e-9 rad in attitude, 1e-12 rad/s in bias, 1e-5 of each standard deviation |
| Attitude filter | its errors against its own covariance over 50 seeds | mean of e^T P^-1 e within 4.5 to 7.5; each component inside three sigma on at least 98 % of samples; measured in the nominal mission, 99.6 % inside three sigma |
| Burn plans | a second burn guidance in Python, with SciPy's integrator, event location and root finders | ignition and duration within 0.1 s, direction within 0.002 deg |
| Transfer design | the closed-form values of the mission plan's table | 0.05 m/s per burn |
| Time, elements, Sun and Moon | Vallado's worked examples | Kepler's equation 1e-10 deg (example 2-1), sidereal time 2e-7 deg (3-5), Sun 3e-6 AU (5-1), Moon 0.01 km (5-3) |
| Wheel control loop | the loop built again in Simulink, flown through a 150 deg slew from the C++'s state | 0.01 deg in attitude, 0.1 N m s per wheel; measured 0.0022 deg and 0.0070 N m s |
| Burn control loop | the loop built again in Simulink, flown through the first 120 s of burn 1 | 0.03 deg in thrust axis error; measured 0.0024 deg |
| The verdict on each criterion | recomputed in Python from the true columns of the telemetry, with its own quaternion arithmetic, Sun model and orbital elements | the final orbit's semi-major axis, eccentricity and inclination within 1 m, 1e-7 and 1e-5 deg of the simulator's own |

### The Monte Carlo campaign

100 missions, each with its own draw of the plan's dispersions: injection, tip-off and attitude at separation, engine thrust, specific impulse, tilt and line of action, each thruster's thrust, mass properties and every sensor's errors. 100 of 100 dispersed missions meet every criterion A1 to A7, so A9 is met. With no miss in 100 cases, the rate of missions that miss a criterion can still be up to 3.0 % at 95 % confidence.

|  | Quantity | Limit | Smallest | Median | 95th percentile | Largest | Cases outside |
|---|---|---|---|---|---|---|---|
| A1 | time to every body rate below 0.05 deg/s [s] | at most 600 s | 7.00 | 11.0 | 13.0 | 13.0 | 0 |
| A2 | attitude knowledge error, largest component [deg] | below 0.02 deg | 0.00226 | 0.00261 | 0.00299 | 0.00323 | 0 |
| A2 | gyro bias error, largest component [deg/h] | below 0.05 deg/h | 0.0228 | 0.0275 | 0.0393 | 0.0460 | 0 |
| A3 | cruise pointing error, largest component [deg] | below 0.05 deg | 0.00268 | 0.00497 | 0.00785 | 0.0117 | 0 |
| A3 | body +Y to the Sun in cruise [deg] | below 0.075 deg | 0.00313 | 0.00465 | 0.00744 | 0.0105 | 0 |
| A4 | burn attitude error before ignition, largest component [deg] | below 0.1 deg | 0.00338 | 0.00430 | 0.00499 | 0.00534 | 0 |
| A4 | largest wheel momentum [% of capacity] | at most 80 % of capacity | 9.52 | 11.3 | 12.5 | 13.7 | 0 |
| A5 | thrust axis error, first 30 s of a burn [deg] | below 2 deg | 0.0130 | 0.232 | 0.524 | 0.686 | 0 |
| A5 | thrust axis error, 30 s to cut-off [deg] | below 0.5 deg | 0.00629 | 0.0269 | 0.0609 | 0.0778 | 0 |
| A6 | semi-major axis from 42,164.17 km, absolute [km] | at most 50 km | 0.0454 | 2.06 | 6.44 | 10.4 | 0 |
| A6 | eccentricity | at most 0.005 | 2.19e-05 | 1.14e-04 | 2.42e-04 | 3.19e-04 | 0 |
| A6 | inclination [deg] | at most 0.15 deg | 0.00133 | 0.00587 | 0.00847 | 0.0103 | 0 |
| A7 | propellant used, engine and thrusters [kg] | at most 1,440 kg | 1,396.3 | 1,409.3 | 1,420.3 | 1,429.5 | 0 |

![The final orbits of the campaign](monte_carlo/figures/final_orbit.png)

### The control loops in Simulink

![The control loops in Simulink against the C++](mission/figures/simulink_comparison.png)

A 150 deg slew on the wheels and the first 120 s of burn 1 on thrusters, each flown by the Simulink model and by the C++: the two attitudes differ by at most 0.0022 deg in the slew, and the two thrust axis errors by at most 0.0024 deg in the burn.

The smallest margins over the three axes, with full and with empty tanks (the plan asks for 6 dB and 30 deg):

- Wheel loop: gain margin 35.8 dB, phase margin 68.1 deg at 0.342 rad/s.
- Burn loop: gain margin 28.4 dB, gain-reduction margin -20.2 dB (its integral term makes it conditionally stable), phase margin 63.8 deg at 0.779 rad/s.

The two models, the margins table and the comparison with the C++: [the control loops](control_loops.md).

### What it does not do

- **Gravity has zonal terms only, J2 to J4.** The tesseral terms act over weeks; station acquisition and station keeping, which they drive, are outside the mission.
- **The Earth turns by sidereal time only, and the Sun and Moon come from low-precision series** (about 0.01 and 0.3 deg). The burns are planned from the navigated orbit, which absorbs both; a propagation over months would need better models.
- **The propellant is rigid.** Slosh is a real driver of thruster activity in a burn; with it, the burn hold would use more thruster propellant and its gains would need a slosh margin.
- **The solar wings stay stowed.** There are no flexible modes, so nothing limits the loops' bandwidth from that side.
- **Thruster pulses are rectangular and the couples are ideal.** Real valves have rise and tail-off times, and a couple's two thrusts differ, which pushes the orbit.
- **One star tracker head.** A real spacecraft carries two or three so that one is always clear of the Sun and the Earth; here the filter runs on the gyro alone through each outage.
- **The orbit knowledge is a model of the ground's answer**, the true orbit plus an error, not an orbit determination from tracking.
- **No failure detection, no safe mode, no flight software timing, memory or redundancy management.**
- **The trim sets the apogee's radius once.** What the Sun and the Moon do to it over the following day stays in the final orbit as an eccentricity of the order of 1e-4.

### Read more

- [The nominal mission's report](mission/report.md): the verdict, the events, the burns, nine figures and the run record.
- [The Monte Carlo campaign's report](monte_carlo/report.md): the distributions, every miss, what drives what, the dispersions as drawn.
- [The control loops](control_loops.md): the two Simulink models, their margins and the comparison with the C++.
- [The mission plan](design/mission_plan.md): the design baseline and the acceptance criteria, fixed before any code ran.
- [Code excerpts](code_excerpts.md): short passages that show how the code is written.
- [Notice](NOTICE.md): what this folder is, its rights and its references.
