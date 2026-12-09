# Autonomous GEO Satellite Servicing

### Mission Architecture, Rendezvous & Proximity Operations, and Guidance, Navigation & Control

A mission architecture for servicing a tumbling satellite in geostationary orbit (GEO), and the simulation that tests it: six degrees of freedom, the flight software in the loop, and one continuous mission from the launcher's parking orbit through orbital transfer, rendezvous, proximity operations, docking, post-capture detumbling and GEO longitude relocation. Every result is judged against acceptance criteria fixed before the code ran.

![The final approach and contact](animations/docking.gif)

The final approach and docking as simulated, drawn from the true states: the servicer goes round with a client tumbling at 0.2 deg/s, holds the client's docking axis and closes along it to contact.

| 20 of 20 | 100 | 92 of 100 |
|:---:|:---:|:---:|
| acceptance criteria met by the nominal mission | dispersed missions in the Monte Carlo robustness assessment | dispersed missions that meet every criterion |

[1. Executive overview](#1-executive-overview) · [2. Mission at a glance](#2-mission-at-a-glance) · [3. Why this architecture?](#3-why-this-architecture) · [4. Is the mission feasible?](#4-is-the-mission-feasible) · [5. How much confidence?](#5-how-much-confidence-should-we-have-in-the-conclusions) · [6. Engineering conclusions](#6-engineering-conclusions) · [7. Technical documentation](#7-technical-documentation)

## 1. Executive overview

**Mission objective.** A communications satellite of two tonnes at the end of its life is tumbling in GEO at 0.2 deg/s, out of control. A servicing spacecraft (the servicer) is to dock to it, stop the rotation of the combined spacecraft stack, relocate the stack 2.0 deg east along the geostationary orbit and leave it pointing at the Earth.

**Engineering problem.** One spacecraft, with one set of actuators and one flight software, has three jobs that pull its design in different directions. It flies its own transfer from the launcher's orbit to GEO on a 450 N engine. It meets a client that turns and can be docked to only along its own docking axis, with contact conditions of centimetres and millimetres per second on 10 N thrusters. It then controls a stack of twice its own mass.

**Architecture.** The servicer is a three-axis-stabilised spacecraft built on the bus that flies the transfer: a 450 N main engine, twelve 10 N attitude thrusters in six couples, twelve 10 N translation thrusters in six pairs, four reaction wheels in a pyramid sized for the stack, a gyro, an accelerometer, two star tracker heads, a lidar, a relative position and attitude sensor, and a docking system on its +Z face. Its flight software runs at 10 Hz and sees only sensor samples and ground commands; the simulated world, which holds the truth, is separate code behind one interface.

**Scope of the integrated simulation.** One flight from the parking orbit to 134 h after separation, with the attitude as a quaternion and the servicer, the client and the stack as rigid bodies under gravity, drag, radiation pressure and the Sun's and the Moon's pull: the stage's injection burn, the transfer, a rendezvous from 302 km, the docking, the stack's detumbling, its relocation and one revolution at the new longitude. The same mission is flown 100 more times with its uncertain quantities dispersed.

**What autonomous means here.** The flight software closes every guidance, navigation and control loop on board. It plans each burn from its navigated state, estimates the client's rotation, starts the final approach once it has held its station for a full turn of the client, and takes the stack from thrusters to wheels and to Earth pointing without a ground command. The ground supplies orbit determinations of both spacecraft and the commands for the transfer and relocation burns, to a timeline fixed beforehand. No failure detection, isolation and recovery, no safe mode and no collision avoidance is modelled, so the word claims closed-loop operation, not fault tolerance.

**Primary conclusions.**

- The nominal mission meets 20 of the 20 acceptance criteria judged on it, from the injection to Earth pointing at the new longitude.
- Of the 100 dispersed missions of the Monte Carlo robustness assessment, 92 meet every criterion and 8 miss at least one (criterion B3 in 6, and B4 in 2), so the assessment's own criterion, B13, is missed; all 100 dock within the contact conditions and complete the GEO longitude relocation.
- The misses are small and none ends a mission: the worst are 110.2 % of the limit on the relative navigation's docking point error (B3, case 99) and 0.1011 m against 0.1 m on the station error (B4, case 16).
- The transfer flown on its own, by the bus the servicer is built on, has [its own page](transfer.md) and its own Monte Carlo assessment: 100 of 100 dispersed missions meet every criterion A1 to A7, so A9 is met.

**Principal limitations.** The conclusions hold for the modelled conditions only. The approach is not designed to be passively safe and no failure is simulated. The docking is an instantaneous rigid join, its contact conditions assumed and not derived from a mechanism. Every body is rigid: no propellant slosh, no flexible wings, no thruster plume. The relative sensors are models of their outputs. The client is placed ahead of the servicer once the transfer is over; the phasing of the transfer with the client's longitude is not flown. Operational feasibility is therefore not established: sections [4](#4-is-the-mission-feasible) and [5](#5-how-much-confidence-should-we-have-in-the-conclusions) say what is and what is not.

## 2. Mission at a glance

![From the parking orbit to geostationary orbit](animations/leo_to_geo.gif)

The servicer's path from the parking orbit to GEO and once round it, drawn from the telemetry and seen from above the north pole: the launcher stage's burn in aqua, the servicer's own burns in orange, with each burn's delta-V, duration and propellant beside it.

| Phase | Hours after separation | What is flown | Result of the nominal mission | Modelling |
|---|---|---|---|---|
| Injection | before separation | one burn of the launcher's stage from a circular parking orbit 253 km up into the transfer orbit | 2,451 m/s in 173 s; the orbit at separation is the launcher's aim (B1) | the stage flies a burn planned beforehand; its own guidance and attitude control are not modelled |
| Orbital transfer | up to 46 | three apogee burns and a perigee trim on the 450 N engine, each planned on board | 0.51 km from the geostationary radius, inclination 0.0070 deg, on 1,408.5 kg of propellant (A6, A7) | closed loop, the flight software in the loop |
| Rendezvous | 48 to 76.5 | three two-impulse legs on the 10 N translation thrusters to hold points 20 km, 2 km and 200 m behind the client | distance and speed from each hold point on arrival: H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s (B2) | closed loop; the client is placed 300 km ahead along its orbit once the transfer is over; the ground's orbit uplinks are the truth plus an error |
| Proximity operations | 76.5 to 79.4 | a hold at 200 m while the client's rotation is estimated; then a synchronised station 30 m out on the client's docking axis for one turn of the client | the docking point within 0.053 m of its station, the axes within 0.089 deg (B4) | closed loop; the lidar and the relative position and attitude sensor are models of their outputs |
| Docking | 79.4 to 79.6 | the final approach along the docking axis to contact | contact 0.0060 m off the axis, closing at 0.0200 m/s (B5) | closed loop to contact; the join itself is instantaneous and rigid |
| Post-capture stabilisation | 79.6 to 80.7 | 300 s of free coast, detumbling on the attitude thrusters, take-over by the wheels, a slew to the Earth | every rate below 0.05 deg/s 309 s after capture; Earth pointing 1.08 h after capture (B6, B7) | closed loop on a rigid stack; the flight software uses the client's nominal mass properties |
| GEO longitude relocation | 82 to 108 | two burns of the stack on its +Z translation pair, one revolution apart | 2.02 deg east, on an orbit of semi-major axis 42,164.60 km (B8, B9) | closed loop; the ground commands each burn with an orbit uplink |
| Operations at the new longitude | 110 to 134 | one revolution pointing at the Earth on the wheels | within 0.0269 deg per axis over the last hour (B10) | closed loop; no station keeping |

| Quantity | Value |
|---|---|
| Servicer | 3,200 kg at separation, 1,400 kg dry; solar wings 25 m from tip to tip, deployed after the transfer |
| Client | 2,000 kg, solar wings spanning 31 m, tumbling at 0.2 deg/s |
| Combined spacecraft stack | 3,760 kg, largest moment of inertia 58,505 kg m^2 |
| Propulsion | a 450 N main engine; twelve attitude thrusters and twelve translation thrusters of 10 N |
| Reaction wheels | four in a pyramid, 100 N m s and 0.2 N m each |
| Navigation | gyro, accelerometer and two star tracker heads; orbit uplinks from the ground; a lidar within 5 km; a relative position and attitude sensor within 250 m |
| Delta-V | the stage 2,451 m/s; the transfer 1,800.3 m/s; the rendezvous legs' impulses 8.6 m/s; the relocation two burns of 5.7 m/s |
| Flight software | 10 Hz, in the loop with the simulated world through one interface |

Each phase with its reasoning and its animation: [the concept of operations](concept_of_operations.md).

## 3. Why this architecture?

**Objectives and constraints.** The architecture answers the mission of [the servicing mission's plan](design/servicer_mission_plan.md): a client that tumbles, offers one docking axis and is to be left pointing at the Earth at another longitude; a servicer that reaches GEO on its own propulsion from a launcher's transfer orbit; and contact conditions fixed beforehand (criterion B5). The mission-level concept, one servicer that flies its own transfer, docks rigidly and relocates the stack, is the premise of the work: no other concept was traded against it. What was reasoned, and in one case traded, is each design decision beneath it.

### System architecture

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
| Python | the transfer design; a second, independent implementation of each core result; the verdict on every criterion from the telemetry; the figures, the reports, the Monte Carlo assessment and the animations |
| Simulink | the two attitude control loops built a second time as block diagrams, by script; their stability margins; a slew and a burn flown again and compared with the C++ |

### Design drivers and how they are met

Each row is a decision the two plans reason out, with the criterion it serves, what the simulation shows of it and what it leaves open. Only the wheels were sized by a trade study of alternatives, which follows the table; the other decisions were reasoned from the numbers in the driver's column, without a formal comparison of alternatives.

| Design driver | Requirement | Selected solution and its rationale | Evidence | Residual limitation |
|---|---|---|---|---|
| The transfer's 1,800.3 m/s takes a 450 N engine 162 minutes, too long to count as one push at one apogee | A6, the orbit reached; A7, at most 1,440 kg of propellant | three burns along one direction at three consecutive apogees, the largest first, on the orbit where the spacecraft is slowest at apogee and a long burn covers the smallest arc; a short burn at perigee trims the apogee's radius; each burn planned on board from the navigated orbit | 0.51 km from the geostationary radius, eccentricity 2.9e-05, inclination 0.0070 deg; 1,408.5 kg used | propellant is the tightest budget: 1,428.8 kg in the worst dispersed mission |
| The main engine's thrust does not pass through the centre of mass: a torque of up to 4.4 N m, some ten times the 0.46 N m the four wheels give about a body axis | A5, the thrust axis within 2 deg in a burn's first 30 s and 0.5 deg from then on | the thrusters hold the attitude in a burn and the wheels everywhere else; the wheels turn the spacecraft to the burn attitude beforehand and back to the Sun afterwards | the thrust axis within 0.235 deg in the first 30 s and 0.027 deg from then on | the propellant is rigid; slosh, a real driver of thruster activity in a burn, is not modelled |
| The relative state is needed from hundreds of kilometres down to centimetres | B3, the relative navigation error | three sources in turn feed one relative filter: the ground's orbit uplinks of both spacecraft, a lidar's range and bearing within 5 km, and within 250 m a sensor that measures the client's relative position and attitude | on the lidar at most 8.8 % of the position limit over the dispersed missions; on the relative position and attitude sensor 72.9 % in the nominal mission | both sensors are models of their outputs, from any side and in any light |
| A client that turns, and docks only along its own docking axis | B4, the synchronised station | the client's attitude, measured by the relative position and attitude sensor, feeds a filter of the client's attitude and rate; the station is the point 30 m out on the client's docking axis, turning with the client as estimated, and the servicer takes up the turn and flies round on it with its +Z along the axis | the client's attitude known within 0.110 deg and its rate within 0.0029 deg/s; the docking point within 0.053 m of its station over a whole turn | the station follows the client's attitude as estimated, over the 32 m from the client's docking point to the servicer's centre of mass: B4's station error is missed in 2 of the 100 dispersed missions |
| The +Z pair that holds the servicer on its circle turns it when its two thrusters differ in thrust | B4, a misalignment of at most 0.5 deg | the wheel law has an integral term on station, with an integral time of 100 s, which takes out a torque steady in body axes; without it the plan (section 6.6) expects a steady misalignment of 0.17 deg per sigma of thrust difference at 0.2 deg/s and 0.39 deg at 0.3 deg/s | a misalignment on station of 0.089 deg in the nominal mission and at most 0.291 deg over the dispersed missions (case 28) | the loop is conditionally stable with the integral term; its gain-reduction margin is among [the margins](gnc.md#the-loops-in-simulink) |
| A docking point 2.8 m from the client's centre of mass, which the flight software knows to 2 cm per axis | B3, the docking point error on the relative position and attitude sensor | the relative filter navigates the docking point that sensor sees, and carries the client's centre of mass as consider parameters: it does not estimate them, but its covariance and its gain count them | 72.9 % of the limit in the nominal mission; over the dispersed missions a median of 83.0 % and a largest of 110.2 % | above the limit in 6 dispersed missions: the limit is close to what the filter makes of the sensor's noise |
| Contact within centimetres and millimetres per second, on 10 N thrusters | B5, the approach and the contact conditions | the position law's pulses go on a common period of 2 s for the three pairs, so that thrust falls in few cycles and the navigation's velocity is spoiled in few; the gap closes at 5 cm/s, then at 2 cm/s from 5 m | the lateral offset in the approach at most 9 % of its limit; at contact 0.0060 m across the axis and 0.0200 m/s closing; B5 met in 100 of the 100 dispersed missions | no plume, though the thrusters that brake the approach fire toward the client; the mechanism's contact dynamics are not modelled |
| At capture the stack's turn carries 204 N m s of angular momentum; the four wheels are sure of 133 N m s whichever way it points | B6, every rate below 0.05 deg/s within 10 minutes of capture on at most 1 kg | the stack is left to turn freely for 300 s, the time a mechanism takes to make the joint rigid; the attitude thrusters then take out the rate with a rate-only law, and the wheels take over on a braking ramp once every rate has stayed below 0.05 deg/s for 30 s | every rate below 0.05 deg/s 309 s after capture, 9.3 s after the thrusters start, on 0.078 kg; the ramp 238 s long | the join is instantaneous and rigid; the flight software forms the stack from the client's nominal build, its centre of mass 0.037 m from the true one, and does not estimate the true one |
| A burn of the stack through a centre of mass that is not on the thrust line | B8, the thrust axis within 1.0 deg of the commanded direction | the attitude thrusters hold the stack in the relocation burns with proportional, rate and integral terms at 0.1 rad/s and an integral time of 20 s, the stack's inertia tensor in the law | the thrust axis within 0.050 deg of the burn's direction, on 0.42 kg of the attitude thrusters' propellant in the first burn | the thrusters' pulses are rectangular and the couples ideal |
| An on-board orbit that drifts between uplinks: each burn leaves what the accelerometer misses in it | B7 and B10, Earth pointing within 0.1 deg per axis | the ground uplinks the orbit once the docking is over, before the stack's pointing is judged, and with each relocation burn's command | the Earth-pointing reference 0.0080 deg from the true orbit's frame just before the uplink after the docking, 0.0006 deg just after it | over the revolution at the new longitude, without an uplink, the reference parts from the true frame by 0.0235 deg |

### Trade study: sizing the reaction wheels for the stack

The transfer's wheels hold 70 N m s and give 0.1 N m each; the stack weighs 3,760 kg, with a largest moment of inertia of 58,505 kg m^2. The wheel sizing study flew the stack on a grid of wheel sizes and on four sizes sold for spacecraft of this mass, four wheels in a pyramid and any three of them with one out of use: the momentum the wheels take at capture from the rate the thrusters leave, the momentum and the torque of a 180 deg turn, the hold over three days, and following and stopping the client's own rate. 26 of its 28 grid points control the stack with four wheels and with three.

The servicer flies 100 N m s and 0.2 N m per wheel, a size of the study's list. With it the stack's 180 deg turn is done in 53 min against the transfer wheel's 76; the four wheels stop a stack turning at up to 0.2 deg/s on their own; and a capture with one wheel out takes the wheels alone to 76 % of capacity, where the transfer's wheel would reach 107 %.

In the nominal mission the fullest wheel from capture to the end, slews and relocation burns included, holds 34.2 % of its capacity, and on station, carrying the servicer round with the client, 22.4 %. Over the dispersed missions the stack's fullest wheel reaches 60.1 % (case 68) and the station's 43.7 % (case 21), against B7's and B4's 80 %. The study: [the wheel sizing study](wheel_study/report.md).

### Redundancy and stability margins

- **Wheels.** Four in a pyramid, sized so that any three control the stack: the trade study above flies every case with four wheels and with three.
- **Star tracker.** Two heads, the second placed so that the Earth stays out of its view while the servicer points at the Earth or at the client; one head or the other tracks for 99.9 % of the mission.
- **Control loops.** The plans ask each loop for a gain margin of at least 6 dB and a phase margin of at least 30 deg, and for a gain-reduction margin of 6 dB as well where an integral term makes the loop conditionally stable. On the stack the wheel loop has 55.9 dB and 69.7 deg, and the burn loop 39.5 dB and 66.2 deg, and its gain can fall by 17.5 dB before it loses stability; every loop's margins are in [guidance, navigation and control](gnc.md#the-loops-in-simulink).
- **Not covered.** The wheel study flies the stack on three wheels as well as on four, but no failure is injected in a mission, and no thruster, engine or sensor failure is flown.

## 4. Is the mission feasible?

The answer depends on which feasibility is meant. Four levels are kept apart here; the evidence reaches the third.

| Level | What the evidence shows | Status |
|---|---|---|
| Numerical feasibility | the equations are integrated consistently: a quaternion norm error of 2.2e-16 against 1e-9, and linear and angular momentum through the join kept to 8.0e-17 and 2.2e-16 of their size (A8, B12); each core result agrees with a second implementation within a tolerance fixed beforehand | shown |
| Feasibility of the nominal simulated mission | 20 of 20 acceptance criteria met in one continuous flight | shown, for the modelled conditions |
| Robustness under the modelled dispersions | 92 of 100 dispersed missions meet every criterion; B5, the docking within the contact conditions, is met in 100 and B9, the relocation, in 100 | shown in part: the assessment's own criterion, B13, is missed |
| Operational mission feasibility | not assessed: the safety of the approach, the response to failures, the docking mechanism, the plume, flexible modes, slosh, power, thermal and lighting constraints are outside the model | not established |

### Requirements compliance

The criteria are those of the two plans, A1 to A8 for the transfer and B1 to B13 for the rest of the mission, with their identifiers. B13 is judged on the dispersed missions, the others on the nominal mission.

|  | Requirement | Nominal mission | Dispersed missions that meet it |
|---|---|---|---|
| A1 | Detumbling after separation | met | 100 of 100 |
| A2 | Attitude knowledge and gyro bias | met | 100 of 100 |
| A3 | Cruise pointing | met | 100 of 100 |
| A4 | Burn attitude and wheel momentum in the transfer | met | 100 of 100 |
| A5 | Thrust axis in the main engine's burns | met | 100 of 100 |
| A6 | Orbit at the end of the transfer | met | 100 of 100 |
| A7 | Propellant of the transfer | met | 100 of 100 |
| A8 | Numerical health | met | 100 of 100 |
| B1 | Injection orbit | met | 100 of 100 |
| B2 | Arrival at each rendezvous hold point | met | 100 of 100 |
| B3 | Relative navigation error | met | 94 of 100 |
| B4 | Synchronised station | met | 98 of 100 |
| B5 | Approach and contact conditions | met | 100 of 100 |
| B6 | Post-capture detumbling | met | 100 of 100 |
| B7 | Earth pointing and wheel momentum of the stack | met | 100 of 100 |
| B8 | Attitude and thrust axis of the stack in the relocation burns | met | 100 of 100 |
| B9 | GEO longitude relocation | met | 100 of 100 |
| B10 | Earth pointing at the new longitude | met | 100 of 100 |
| B11 | Propellant after the transfer | met | 100 of 100 |
| B12 | Numerical health through the join | met | 100 of 100 |
| B13 | Every criterion A1 to A7 and B1 to B11 in every dispersed mission | judged on the dispersed missions | missed: 92 of 100 meet them all |

<details>
<summary>The measured value and the limit of each criterion in the nominal mission</summary>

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
| B3 | relative navigation. Lidar, from 5 min after it acquires to 10 min after the relative position and attitude sensor's first sample: position error to the larger of 1 % of the range and 0.5 m; velocity error. That sensor, after that: docking point error to sqrt(0.02^2 + (0.001 d)^2) m; velocity error; client's attitude and rate errors | lidar: 6.6 % of the limit, 1.83 mm/s; position and attitude sensor: 72.9 % of the limit, 1.08 mm/s, 0.110 deg, 0.0029 deg/s | lidar: 100 %, 5 mm/s; position and attitude sensor: 100 %, 2 mm/s, 0.5 deg, 0.01 deg/s | met |
| B4 | the station, over the turn of the client that ends when the flight software has counted one turn: docking point from its station; misalignment; wheel momentum | 0.053 m; 0.089 deg; 22.4 % of capacity; smallest distance between the centres of mass before the final approach 34.68 m | 0.10 m; 0.5 deg; 80 % | met |
| B5 | approach and contact: centres of mass before the final approach; lateral offset in it; at contact lateral offset, closing speed, lateral speed, misalignment, relative rate | 34.68 m; 0.028 m, 9 % of the limit; at contact 0.0060 m, 0.0200 m/s, 5.5e-05 m/s, 0.085 deg, 0.0029 deg/s; captured | 30 m; sqrt(0.10^2 + (0.02 gap)^2) m; 0.05 m, 0.01 to 0.04 m/s, 0.01 m/s, 1.0 deg, 0.05 deg/s | met |
| B6 | the stack's detumble: every true rate below 0.05 deg/s, from within 600 s of capture to the wheels' take-over; the attitude thrusters' propellant to it | 309.3 s after capture; 0.078 kg; take-over 338.4 s after capture | 600 s; 1 kg | met |
| B7 | the stack's Earth pointing per axis from capture + 2 h to the first slot slew; wheel momentum from capture to the end | 0.0027 deg; 34.2 % of capacity | 0.1 deg; 80 % | met |
| B8 | the burn attitude from 5 min before each slot burn; the true +Z to the burn's direction from 30 s after its ignition to its cut-off | 0.0034 deg; 0.050 deg (2 burns) | 0.1 deg; 1.0 deg | met |
| B9 | 60 s after the second slot burn: mean longitude east of that at T0 + 82 h; semi-major axis; eccentricity | 2.0196 deg; 42,164.60 km; 2.5e-04 | 2.0 +/- 0.05 deg; 42,164.17 +/- 2 km; 0.001 | met |
| B10 | the stack's Earth pointing per axis over the last hour | 0.0269 deg | 0.1 deg | met |
| B11 | propellant from T0 + 48 h to the end | 26.07 kg | 45 kg | met |
| B12 | numerical health: the client's quaternion norm error; linear and angular momentum through the join | 4.4e-16; 8.0e-17 and 2.2e-16 | 1e-9; 1e-9 | met |

</details>

### Performance margins

The 8 values that come closest to their limits over the 100 dispersed missions, the worst case of each as a share of its limit. Every other value judged stays within 63.7 % of its limit; [the Monte Carlo report](servicer_monte_carlo/report.md) lists them all.

|  | Quantity | Limit | Median | Worst | Worst case | Worst case's share of the limit | Cases outside |
|---|---|---|---|---|---|---|---|
| B3 | position and attitude sensor: docking point error, share of its limit [%] | at most 100 % | 83.0 | 110.2 | 99 | 110.2 % | 6 |
| B4 | docking point from its station [m] | at most 0.1 m | 0.0649 | 0.101 | 16 | 101.1 % | 2 |
| A7 | propellant used, engine and thrusters [kg] | at most 1,440 kg | 1,408.7 | 1,428.8 | 67 | 99.2 % | 0 |
| B5 | centres of mass before the final approach, smallest distance [m] | at least 30 m | 34.7 | 34.7 | 20 | 86.5 % | 0 |
| B9 | semi-major axis [km] | 42,164.17 +/- 2 km | 42,164.1 | 42,162.7 | 81 | 75.6 % | 0 |
| B7 | largest wheel momentum from capture [% of capacity] | at most 80 % of capacity | 37.6 | 60.1 | 68 | 75.1 % | 0 |
| B3 | lidar: velocity error [mm/s] | at most 5 mm/s | 1.94 | 3.72 | 1 | 74.4 % | 0 |
| A2 | gyro bias error, largest component [deg/h] | below 0.05 deg/h | 0.0263 | 0.0362 | 52 | 72.4 % | 0 |

### Budgets and timing

| Budget | Nominal mission | Limit | Worst dispersed mission |
|---|---|---|---|
| Propellant of the transfer, engine and thrusters (A7) | 1,408.5 kg | 1,440 kg | 1,428.8 kg (case 67) |
| Propellant from the client's placement to the end (B11) | 26.07 kg, of which the rendezvous legs' translation thrusters use 8.42 kg and the relocation 16.09 kg | 45 kg | 28.67 kg (case 75) |
| Propellant of the post-capture detumbling (B6) | 0.078 kg | 1 kg | 0.126 kg (case 26) |
| Fullest wheel in the transfer (A4) | 7.6 % of capacity | 80 % | 10.0 % (case 78) |
| Fullest wheel on station, turning with the client (B4) | 22.4 % | 80 % | 43.7 % (case 21) |
| Fullest wheel of the stack, from capture to the end (B7) | 34.2 % | 80 % | 60.1 % (case 68) |

Timing in the nominal mission: contact 79.6 h after separation; every rate of the stack below 0.05 deg/s 309 s after capture, against 600 s; Earth pointing 1.08 h after capture, against 2 h; the relocation complete 108 h after separation.

### The rendezvous starts from an assumed geometry

The transfer is not targeted at a client orbit defined beforehand. The simulation flies the transfer to the geostationary orbit by the transfer's own criteria and, 48 h after separation, places the client on its own orbit 300 km ahead of where the servicer has arrived; from then on the two are integrated together. The days or weeks of drift by which a real mission phases its transfer with the client's longitude are not simulated. The first leg of the rendezvous takes out what the transfer leaves (criterion A6) and the offsets that come from the client's own eccentricity and inclination. What is shown is therefore a rendezvous and docking from an assumed starting geometry, not an end-to-end transfer to a client orbit fixed in advance.

### Capabilities not evaluated

- Passive safety of the approach, collision avoidance manoeuvres, failure detection and safe mode.
- The docking mechanism's capture, pull-in and latching, and the loads that set the contact conditions.
- Thruster plume on either spacecraft, flexible solar wings and propellant slosh.
- How a camera or a lidar turns an image into a measurement, and lighting.
- Power and thermal budgets, and the solar wings' tracking of the Sun.
- The phasing of the transfer with the client's longitude, the ascent to the parking orbit, and station keeping at the new longitude.
- The flight software's timing, memory and redundancy management.

## 5. How much confidence should we have in the conclusions?

The evidence is of different kinds, and each supports a different claim.

| Kind of evidence | What exists | What it supports | What it does not |
|---|---|---|---|
| Software verification | unit tests that each pin a convention, a published value or a conservation law; on every change, a hosted run that builds with two compilers with warnings as errors, runs the tests again under address and undefined-behaviour sanitizers, runs the Python tests on two Python versions, and flies and judges a nominal mission; a build step that fails if the flight software includes anything of the simulated world | the code does what its design says, and the flight software cannot read the truth | that the design is right |
| Numerical verification | each core result computed a second time by code that shares nothing with the first, in Python or in Simulink, to a tolerance fixed beforehand; closed forms where they exist (the rocket equation, Kepler's equation, the Clohessy-Wiltshire solution); conservation of momentum and energy; the filters' errors against their own covariances | the equations are solved correctly | that the equations describe the hardware |
| Physical model validation | the astrodynamics routines against published worked examples, and nothing more: no comparison with flight data, with hardware test data or with an externally validated simulator | the constants and the orbital mechanics | the fidelity of the actuator, sensor, contact and disturbance models; agreement between two implementations of one model does not validate the model |
| Statistical robustness | 100 dispersed missions from one seed, with a confidence interval on the rate of missions that miss a criterion | sensitivity to the dispersions that are modelled | a reliability figure |
| Operational qualification | none | nothing | readiness for flight in any sense |

### Verification methodology

Every acceptance criterion and every test tolerance is fixed before the code it judges runs. A criterion that a run misses is reported as missed, and no limit is moved after a result is seen. A result counts only after a second check that shares no code with it. The Simulink models are run on the developer's machine, not in the hosted run, which works from their committed results.

<details>
<summary>The second checks of the servicing mission, with the agreement each test requires</summary>

The limit is the test's; a measured value is added where a results file of this folder holds one. The transfer's own checks are on [its page](transfer.md#verification-methodology).

| Result | Second check | Agreement the test requires |
|---|---|---|
| The stage's burn into the transfer orbit | the leg flown again from the burn's controls with SciPy's DOP853 and the force model written again, the start and the thrust direction from rotations of its own | 1 m and 1 mm/s at separation; measured 7.0e-05 m and 1.0e-07 m/s |
| The client's rotation | Euler's equations written again and integrated by DOP853 over six hours; with its torques, a second model of the client from its placement to T0 + 72 h | 1e-6 rad and 1e-9 rad/s; with the torques 1e-4 rad and 1e-8 rad/s |
| Rendezvous burns | each impulse computed again from the navigated states the burn log records | 1e-6 m/s per component |
| Relative navigation and the client's rotation filter | both filters replayed from the mission's navigation log, with the relative position and attitude sensor's update and the consider parameters of the client's centre of mass | states and standard deviations within 1e-9 of their size |
| The station and the final approach | their references formed again on every line from the line's estimates | 1e-9 of their size |
| The join | the two bodies joined again from the contact log | linear and angular momentum 1e-9 of their size; the stack's mass properties 1e-12 |
| The on-board stack and the braking ramp | the stack built again from the mass table and the client's nominal build; the ramp formed again from the take-over's state | 1e-9 of their size; the ramp's attitude within 1e-9 rad |
| Relocation burn plans | each plan made again with its own J2 model, an eighth-order integrator and its own root finding | duration within 1e-5 of the plan's, direction within 1e-9 rad; measured 4.4e-10 and 7.6e-14 rad for the first burn |
| The longitude gained | the classical mean longitude from Kepler's equation against the verdict's from equinoctial elements | 1e-9 rad |
| The animations | the docking points as the docking animation draws them, each body turned by its own true attitude about its own centre of mass, against the gap and lateral offset the simulator writes | 1e-6 m on every line of the final approach |
| The stack's wheel loop | the loop built again in Simulink, flown through the slew to the first relocation burn's attitude, 60 min from the C++'s state | 0.01 deg in attitude, 0.1 N m s per wheel; measured 0.0023 deg and 0.0249 N m s |
| The stack's burn loop | the loop built again in Simulink, flown through the first 300 s of the first relocation burn | 0.005 deg between the two angles of +Z to the burn's direction; measured 0.0012 deg |

</details>

The loops, their margins and the comparisons' figures: [guidance, navigation and control](gnc.md#the-loops-in-simulink).

### Monte Carlo robustness assessment

- **Simulations.** 100 complete servicing missions from one seed, each with its own draw of the dispersions.
- **Sampled uncertainties.** Those of the transfer: the injection, as the error of the launcher's aim, the separation, the main engine, the thrusters, the servicer's mass properties and its sensors. Those of the servicing: the client's orbit; its motion, with a rate about its X axis of 0.1 to 0.3 deg/s and that axis in any direction; its mass properties against what the flight software knows; the translation thrusters' thrusts; and the errors of the relative orbit uplinks, the lidar and the relative position and attitude sensor.
- **Acceptance criterion.** B13: every criterion A1 to A7 and B1 to B11 met in every dispersed mission.
- **Observed performance.** 92 of 100 dispersed missions meet every criterion A1 to A7 and B1 to B11; cases missing a criterion: B3 in 6, B4 in 2, so B13 is missed. With 8 of 100 missions missing a criterion, the rate of missions that miss one lies between 3.5 % and 15.2 % at 95 % confidence.
- **What the figures are not.** They are observed rates of this model under these dispersions, not a demonstrated reliability. The dispersions are assumed design values, not hardware data; no failure is among them; and 100 samples say nothing of events rarer than they can show. That every dispersed mission docks is an observation over 100 samples, not a guarantee.

Every miss:

|  | Value that misses | Cases outside | Worst | Limit | Cases that miss it and meet every later criterion |
|---|---|---|---|---|---|
| B3 | position and attitude sensor: docking point error, share of its limit | 6: 14, 61, 62, 79, 88, 99 | 110.2 % (case 99) | at most 100 % | 6 of 6 |
| B4 | docking point from its station | 2: 16, 52 | 0.101 m (case 16) | at most 0.1 m | 2 of 2 |

What the Monte Carlo report finds drives them:

- **B3's part on the relative position and attitude sensor.** From that sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. Of the drawn values the one that correlates most with the share of the limit, Ixz [kg m^2], does so at only -0.23.
- **B4's station error.** The docking point is judged from the truth, while the servicer flies its station on the client's attitude as the rotation filter estimates it, and an error in that attitude moves the station over the 32 m from the client's docking point to the servicer's centre of mass. The station error correlates with the largest error of the estimated client attitude at +0.37, and with the client's rate at +0.05.

Over the dispersed missions the mean longitude gained by the relocation lies between 1.9749 and 2.0196 deg.

![B3's part on the relative position and attitude sensor over the dispersed missions](servicer_monte_carlo/figures/pose_error.png)

![The station error against the client's rate](servicer_monte_carlo/figures/station_error.png)

### Model fidelity and scope limitations

- **Gravity has zonal terms only, J2 to J4.** The tesseral terms act over weeks; station keeping, which they drive, is outside the mission.
- **The Earth turns by sidereal time only, and the Sun and Moon come from low-precision series** (about 0.01 and 0.3 deg). The burns are planned from the navigated orbit, which absorbs both; a propagation over months would need better models.
- **Every body is rigid, and the propellant with it.** Slosh is a real driver of thruster activity in a burn, and wings 25 and 31 m across have bending modes; the loops are slowed on the deployed wings and on the stack to stay below those modes, which is an assumption of the design, not a result.
- **The launcher's stage flies a burn planned beforehand** on the simulation's own force model. A real stage steers in closed loop; its errors are represented by the error of its aim. The phasing of the transfer with the client's longitude is not flown.
- **Thruster pulses are rectangular, the couples are ideal, and there is no plume.** Real valves have rise and tail-off times, a couple's two thrusts differ, which pushes the orbit, and the translation thrusters that brake the approach fire toward the client.
- **The join is instantaneous and rigid.** A real mechanism captures, pulls in and latches over minutes, and its loads set the contact conditions; here the conditions are assumed, and the five minutes for which the stack is left to turn freely stand for the time the mechanism takes.
- **The lidar and the relative position and attitude sensor are models of their outputs**, and that sensor works from any side and in any light. The orbit uplinks are models of the ground's answer, the true orbit plus an error, not an orbit determination from tracking.
- **The accelerometer's bias is constant in a flight**, so the average the flight software takes in coast leaves only the instrument's noise; a real bias wanders with temperature.
- **The flight software knows the client's nominal mass properties** and does not estimate the true ones after docking.
- **The wings deploy in one step and do not turn to follow the Sun.**
- **The approach is not designed to be passively safe, and no failure is simulated**: no failure detection, no safe mode, no flight software timing, memory or redundancy management.

## 6. Engineering conclusions

**Why this architecture?** Each element is sized by a stated driver. The transfer is split over three apogees because the engine's burn is too long for one. Thrusters hold the attitude wherever a torque exceeds what the wheels give: in the main engine's burns and at capture, where the stack carries more angular momentum than the wheels are sure of. The wheels were chosen by a trade study: the smallest size of its list that turns the stack within an hour, stops the client's rate in the wheel loop and leaves room with one wheel out of use. The servicer docks from a station that turns with the client because the client offers one axis. The strongest part of the rationale is this chain from a number to a decision to a criterion; its weakest is at mission level, where the concept itself was taken as given and not traded.

**Is the mission feasible?** Under the modelled conditions, yes for the nominal mission, which meets 20 of 20 criteria, and largely under dispersion: 92 of 100 dispersed missions meet every criterion, all dock and all complete the relocation, and the criterion that asks for every one of them, B13, is missed. Three things constrain it within the model: the relative navigation's docking point limit, which lies close to the sensor's averaged noise; the station error, which follows the client's estimated attitude over a long arm; and the transfer's propellant, which reaches 99.2 % of its budget in the worst dispersed mission. Operational feasibility is not established: the safety of the approach, the response to failures and the docking mechanism are outside the model.

**How much confidence should we have in the conclusions?** High that the model is solved correctly: each core result is computed twice by independent code to tolerances fixed beforehand, and the flight software is kept from the truth by construction. Moderate that the conclusions survive the modelled uncertainties: 100 samples bound the rate of missions that miss a criterion to between 3.5 % and 15.2 % at 95 % confidence, and say nothing of rare events. Low that the model stands for a real mission: its actuator, sensor and contact models are not validated against hardware or flight data, and it leaves out flexible modes, slosh, plume, contact dynamics and failures.

## 7. Technical documentation

| Discipline | Document | What it holds |
|---|---|---|
| Mission architecture and concept of operations | [Concept of operations](concept_of_operations.md) | the mission phase by phase, with the reasoning of each phase and its animation |
| | [The servicing mission's plan](design/servicer_mission_plan.md) | the mission, the servicer, the client, the guidance, navigation and control and the acceptance criteria, fixed before the servicer's code ran |
| Orbital mission design | [The orbital transfer on its own](transfer.md) | the transfer flown by the bus alone: its verdict, its burns, its checks and its Monte Carlo assessment |
| | [The transfer's plan](design/mission_plan.md) and [its mission report](mission/report.md) | the design baseline and criteria A1 to A9; the transfer as flown |
| Spacecraft architecture and hardware sizing | [The wheel sizing study](wheel_study/report.md) | the bodies, the grid of wheel sizes, the cases and the second checks |
| Guidance, navigation and control | [Guidance, navigation and control](gnc.md) | the three control loops, their stability margins and the equations |
| | [The control loops in Simulink](control_loops.md) | the Simulink models block by block and their comparisons with the C++ |
| Simulation and flight software architecture | [System architecture](#system-architecture) and [code excerpts](code_excerpts.md) | the boundary between the simulated world and the flight software; short passages that show how the code is written |
| Requirements, verification and validation | [The servicing mission's report](servicer/report.md) | the verdict on each criterion, the events, every phase as flown, the figures, what checks each result and the run record |
| Monte Carlo and robustness assessment | [The servicing mission's Monte Carlo report](servicer_monte_carlo/report.md) | the distributions, every miss, what drives what, the dispersions as drawn |
| | [The transfer's Monte Carlo report](monte_carlo/report.md) | the same for the transfer alone |
| Model fidelity, assumptions and residual risks | [Model fidelity and scope limitations](#model-fidelity-and-scope-limitations) | what the simulation leaves out and why it matters; each report closes with what it does not show |
| Rights and references | [Notice](NOTICE.md) | what this folder is, its rights and its references |
