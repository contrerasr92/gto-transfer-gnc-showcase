# Autonomous GEO Satellite Servicing

### Mission Architecture, Rendezvous & Proximity Operations, and Guidance, Navigation & Control

A mission architecture for servicing a tumbling satellite in geostationary orbit (GEO), and the six-degree-of-freedom simulation used to evaluate it, with the flight software in the loop: one continuous mission from the launcher's parking orbit through orbital transfer, rendezvous, proximity operations, docking, post-capture detumbling and GEO longitude relocation. Every result is evaluated against acceptance criteria fixed before the code was run.

![The final approach and contact](animations/docking.gif)

Final approach and docking as simulated, drawn from the truth states: the servicer holds a station synchronised with the rotation of a client tumbling at 0.2 deg/s, stays on the client's docking axis and closes along it to contact.

| 20 of 20 | 100 | 92 of 100 |
|:---:|:---:|:---:|
| acceptance criteria met by the nominal mission | dispersed missions in the Monte Carlo campaign | dispersed missions that meet every criterion |

[1. Executive overview](#1-executive-overview) · [2. Mission at a glance](#2-mission-at-a-glance) · [3. Why this architecture?](#3-why-this-architecture) · [4. Is the mission feasible?](#4-is-the-mission-feasible) · [5. How much confidence?](#5-how-much-confidence-should-we-have-in-the-conclusions) · [6. Engineering conclusions](#6-engineering-conclusions) · [7. Technical documentation](#7-technical-documentation)

## 1. Executive overview

**Mission objective.** A two-tonne communications satellite at the end of its life is tumbling uncontrolled in GEO at 0.2 deg/s. A servicing spacecraft (the servicer) is to dock with it, detumble the combined spacecraft stack, relocate the stack 2.0 deg east along the geostationary orbit and leave it Earth-pointing.

**Engineering problem.** One spacecraft, with one set of actuators and one flight software build, must satisfy three sets of requirements that drive its design in different directions. It performs its own orbit transfer from the launcher's injection orbit to GEO on a 450 N engine. It docks with a rotating client that offers a single docking axis, to contact conditions of centimetres and millimetres per second, using 10 N thrusters. It then controls a stack of about twice its own mass.

**Architecture.** The servicer is a three-axis-stabilised spacecraft based on the bus that flies the transfer: a 450 N main engine, twelve 10 N attitude thrusters in six couples, twelve 10 N translation thrusters in six pairs, four reaction wheels in a pyramid configuration sized for the stack, a gyro, an accelerometer, two star tracker heads, a lidar, a relative position and attitude sensor, and a docking system on its +Z face. The flight software runs at 10 Hz and receives only sensor samples and ground commands; the truth model (environment, dynamics, actuators and sensors) is separate code behind a single interface. Section 3 shows [the spacecraft system architecture](#spacecraft-system-architecture).

**Scope of the integrated simulation.** A single run from the parking orbit to 134 h after separation. The servicer, the client and the stack are rigid bodies with quaternion attitude kinematics, subject to Earth gravity with zonal harmonics, atmospheric drag, solar radiation pressure and lunisolar third-body gravity. The run covers the upper stage's injection burn, the orbit transfer, a rendezvous from 302 km, docking, post-capture detumbling, GEO longitude relocation and one revolution at the new longitude. The same mission is repeated 100 times with its uncertain parameters dispersed.

**Scope of autonomy.** The flight software closes every guidance, navigation and control (GNC) loop on board. It plans each burn from its navigated state, estimates the client's rotational state, initiates the final approach after holding station for one full rotation of the client, and transitions the stack from thruster control to reaction-wheel control and to Earth pointing without a ground command. The ground segment supplies orbit determination for both spacecraft and the commands for the transfer and relocation burns, on a predefined timeline. Failure detection, isolation and recovery, safe modes and collision avoidance are not modelled: "autonomous" here denotes closed-loop on-board GNC, not fault tolerance.

**Primary conclusions.**

- The nominal mission meets 20 of the 20 acceptance criteria evaluated on it, from injection to Earth pointing at the new longitude.
- Of the 100 dispersed missions of the Monte Carlo campaign, 92 meet every criterion and 8 miss at least one (criterion B3 in 6, and B4 in 2), so the campaign acceptance criterion, B13, is missed; all 100 dock within the contact conditions and complete the GEO longitude relocation.
- The exceedances are small and none terminates a mission: the worst are 110.2 % of the limit on the relative-navigation docking-point error (B3, case 99) and 0.1011 m against a 0.1 m limit on the relative station-keeping error (B4, case 16).
- The orbit transfer alone, flown by the bus on which the servicer is based, is documented on [its own page](transfer.md) with its own Monte Carlo campaign: 100 of 100 dispersed missions meet every criterion A1 to A7, so A9 is met.

**Principal limitations.** The conclusions apply to the modelled conditions only. The approach trajectory is not designed for passive safety and no failure case is simulated. Capture is modelled as an instantaneous rigid connection; the contact conditions are assumed, not derived from a docking mechanism. All bodies are rigid: propellant slosh, flexible solar arrays and thruster plume impingement are not modelled. The relative navigation sensors are modelled at measurement level. The client is initialised ahead of the servicer after the transfer; phasing of the transfer with the client's longitude is not simulated. Operational feasibility is therefore not established; sections [4](#4-is-the-mission-feasible) and [5](#5-how-much-confidence-should-we-have-in-the-conclusions) state what is and is not demonstrated.

## 2. Mission at a glance

![From the parking orbit to geostationary orbit](animations/leo_to_geo.gif)

The servicer's trajectory from the parking orbit to GEO and for one revolution in GEO, drawn from the telemetry and viewed from above the north pole: the upper stage's injection burn in aqua and the servicer's own burns in orange, each annotated with its delta-V, duration and propellant.

| Phase | Time after separation [h] | Activity | Nominal result | Modelling basis |
|---|---|---|---|---|
| Injection | before separation | a single upper-stage burn from a 253 km circular parking orbit into the transfer orbit | 2,451 m/s in 173 s; the orbit at separation matches the target injection orbit (B1) | the upper stage flies a pre-planned burn; its guidance and attitude control are not modelled |
| Orbital transfer | up to 46 | three apogee burns and a perigee trim burn on the 450 N engine, each planned on board | 0.51 km from the geostationary radius, inclination 0.0070 deg, using 1,408.5 kg of propellant (A6, A7) | closed loop with the flight software in the loop |
| Rendezvous | 48 to 76.5 | three two-impulse legs on the 10 N translation thrusters to hold points 20 km, 2 km and 200 m behind the client | position and velocity error at each hold point on arrival: H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s (B2) | closed loop; the client is initialised 300 km ahead along its orbit after the transfer; ground orbit uplinks are the true orbit plus a modelled error |
| Proximity operations | 76.5 to 79.4 | station-keeping at 200 m while the client's rotational state is estimated; then synchronised station-keeping 30 m out on the client's docking axis for one client rotation | docking point within 0.053 m of its station position, docking axes aligned within 0.089 deg (B4) | closed loop; the lidar and the relative position and attitude sensor are modelled at measurement level |
| Docking | 79.4 to 79.6 | final approach along the docking axis to contact | contact with a lateral offset of 0.0060 m, closing at 0.0200 m/s (B5) | closed loop to contact; capture is modelled as an instantaneous rigid connection |
| Post-capture stabilisation | 79.6 to 80.7 | 300 s of free drift, detumbling on the attitude thrusters, handover to the reaction wheels, a slew to Earth pointing | all body rates below 0.05 deg/s 309 s after capture; Earth pointing 1.08 h after capture (B6, B7) | closed loop on a rigid stack; the flight software uses the client's nominal mass properties |
| GEO longitude relocation | 82 to 108 | two burns of the stack on its +Z translation thruster pair, one revolution apart | 2.02 deg east, final semi-major axis 42,164.60 km (B8, B9) | closed loop; the ground commands each burn with an orbit uplink |
| Operations at the new longitude | 110 to 134 | one revolution Earth-pointing on the reaction wheels | pointing error within 0.0269 deg per axis over the final hour (B10) | closed loop; station keeping is not simulated |

| Quantity | Value |
|---|---|
| Servicer | 3,200 kg at separation, 1,400 kg dry; solar arrays spanning 25 m, deployed after the transfer |
| Client | 2,000 kg, solar arrays spanning 31 m, tumbling at 0.2 deg/s |
| Combined spacecraft stack | 3,760 kg, largest moment of inertia 58,505 kg m^2 |
| Propulsion | 450 N main engine; twelve 10 N attitude thrusters and twelve 10 N translation thrusters |
| Reaction wheels | four in a pyramid configuration, each with 100 N m s momentum capacity and 0.2 N m torque |
| Navigation | gyro, accelerometer and two star tracker heads; ground orbit uplinks; lidar within 5 km; relative position and attitude sensor within 250 m |
| Delta-V | upper stage 2,451 m/s; transfer 1,800.3 m/s; rendezvous legs 8.6 m/s; relocation, two burns of 5.7 m/s |
| Flight software | 10 Hz, in the loop with the truth model through a single interface |

Each phase, with its design rationale and animation, is described in [the concept of operations](concept_of_operations.md).

## 3. Why this architecture?

**Objectives and constraints.** The architecture responds to the mission defined in [the servicing mission plan](design/servicer_mission_plan.md): a tumbling client with a single docking axis, to be left Earth-pointing at a different longitude; a servicer that reaches GEO on its own propulsion from the launcher's transfer orbit; and contact conditions fixed in advance (criterion B5). The mission-level concept, a single servicer that performs its own transfer, docks rigidly and relocates the stack, is a premise of the study: no alternative concept was traded against it. The design decisions below that level were each derived from a stated driver and, in the case of the reaction wheels, selected by a trade study.

### Spacecraft system architecture

![Mission system architecture: segments, servicer subsystems, client and flight configurations](figures/system_architecture.svg)

The mission system as defined in the two plans: the ground and launch segments, the servicer's subsystems, the client, the interfaces between them and the servicer's four flight configurations. A single servicer performs both the orbit transfer and the servicing; there is no separate transfer vehicle. Solid outlines mark elements modelled in the simulation, dashed outlines mark elements represented by their output or by an instantaneous event, and dotted outlines mark subsystems that are not modelled and have been neither designed nor verified.

### Simulation and flight software architecture

![One cycle of the closed loop, and the three tools](figures/architecture.png)

In each 0.1 s cycle the truth model is propagated under the actuator command issued in the previous cycle. Its sensor models are then sampled, and the samples, together with the ground orbit uplinks and burn commands, pass to the flight software, which returns the actuator command for the next cycle.

| Interface boundary | How it is enforced |
|---|---|
| The truth model (environment, dynamics, actuators, sensors) holds the true state | it is the only code with access to the simulated parameter errors: engine misalignment, true mass properties, sensor biases |
| The flight software receives only sensor samples, ground commands and its own parameters | its parameters are the nominal mass properties, the nominal actuator characteristics and the sensor specifications, never the errors applied in the truth model |
| A single interface carries sensor samples in and the actuator command out | a test step of the C++ build reads every `#include` line of the flight software and the interface, and fails if any refers to truth-model code |

| Tool | Role |
|---|---|
| C++17 | the truth model and the flight software, in separate source folders with no third-party code; one executable runs a scenario and writes its telemetry |
| Python | transfer design; an independent implementation of each core result; evaluation of every acceptance criterion from the telemetry; figures, reports, the Monte Carlo campaign and animations |
| Simulink | the two attitude control loops rebuilt as block diagrams by script; their stability margins; a slew and a burn re-simulated and compared with the C++ |

### Design drivers and how they are met

Each row is a design decision justified in the two plans, with the criterion it serves, the simulated evidence and the residual limitation. Only the reaction wheels were sized by a trade study of alternatives, summarised after the table; the other decisions were derived from the quantities in the driver column, without a formal comparison of alternatives.

| Design driver | Requirement | Selected solution and its rationale | Evidence | Residual limitation |
|---|---|---|---|---|
| The 1,800.3 m/s transfer requires 162 minutes of burn time on a 450 N engine, too long to approximate as a single impulsive burn at apogee | A6, final orbit; A7, at most 1,440 kg of transfer propellant | three burns along one direction at three consecutive apogees, the largest first, on the orbit where apogee velocity is lowest and a long burn spans the smallest arc; a short perigee burn trims the apogee radius; each burn is planned on board from the navigated orbit | 0.51 km from the geostationary radius, eccentricity 2.9e-05, inclination 0.0070 deg; 1,408.5 kg used | transfer propellant is the tightest budget: 1,428.8 kg of the 1,440 kg allocation in the worst dispersed mission |
| The main engine's thrust line is offset from the centre of mass, producing a disturbance torque of up to 4.4 N m, about ten times the 0.46 N m available from the four wheels about a body axis | A5, thrust axis within 2 deg during the first 30 s of a burn and 0.5 deg thereafter | attitude is controlled by thrusters during a burn and by the reaction wheels otherwise; the wheels slew the spacecraft to the burn attitude beforehand and back to Sun pointing afterwards | thrust axis within 0.235 deg during the first 30 s and 0.027 deg thereafter | propellant is modelled as rigid; slosh, a significant driver of thruster activity during burns, is not modelled |
| Relative state knowledge is required from hundreds of kilometres down to centimetres | B3, relative navigation error | three measurement sources feed a single relative navigation filter in sequence: ground orbit uplinks for both spacecraft, lidar range and bearing within 5 km, and a relative position and attitude sensor within 250 m | lidar phase: at most 8.8 % of the position limit over the dispersed missions; relative position and attitude sensor phase: 72.9 % in the nominal mission | both sensors are modelled at measurement level, independent of viewing geometry and illumination |
| A rotating client with a single docking axis | B4, synchronised station-keeping | client attitude measurements from the relative position and attitude sensor feed a filter that estimates the client's attitude and rate; the station point lies 30 m out on the client's docking axis and rotates with the estimated client attitude; the servicer matches that rotation and holds the station with its +Z axis along the docking axis | client attitude estimated within 0.110 deg and rate within 0.0029 deg/s; docking point within 0.053 m of its station position over a full client rotation | the station point follows the estimated client attitude through the 32 m lever arm from the client's docking point to the servicer's centre of mass; the B4 station-keeping error limit is exceeded in 2 of the 100 dispersed missions |
| The +Z thruster pair that supplies the centripetal force on station produces a disturbance torque when its two thrusters differ in thrust | B4, misalignment of at most 0.5 deg | the reaction-wheel control law includes an integral term on station, with an integral time of 100 s, which rejects a disturbance torque that is constant in body axes; without it the plan (section 6.6) predicts a steady-state misalignment of 0.17 deg per sigma of thrust mismatch at 0.2 deg/s and 0.39 deg at 0.3 deg/s | misalignment on station of 0.089 deg in the nominal mission and at most 0.291 deg over the dispersed missions (case 28) | with the integral term the loop is conditionally stable; its gain-reduction margin is listed with [the stability margins](gnc.md#the-loops-in-simulink) |
| The docking point lies 2.8 m from the client's centre of mass, whose position is known on board to 2 cm per axis | B3, docking-point error on the relative position and attitude sensor | the relative navigation filter estimates the docking point observed by that sensor and treats the client's centre-of-mass position as consider parameters: they are not estimated, but their uncertainty is included in the covariance and the gain | 72.9 % of the limit in the nominal mission; over the dispersed missions a median of 83.0 % and a maximum of 110.2 % | limit exceeded in 6 dispersed missions: the limit is close to the filtered sensor noise level |
| Contact conditions of centimetres and millimetres per second, achieved with 10 N thrusters | B5, approach and contact conditions | the position control law fires the three thruster pairs on a common 2 s pulse period, which confines thrust, and the velocity error it induces in the navigation solution, to few control cycles; the closing rate is 5 cm/s, reduced to 2 cm/s from a gap of 5 m | lateral offset during the approach at most 9 % of its limit; at contact a lateral offset of 0.0060 m and 0.0200 m/s closing rate; B5 met in 100 of the 100 dispersed missions | plume impingement is not modelled, although the braking thrusters fire toward the client; docking mechanism contact dynamics are not modelled |
| At capture the stack carries 204 N m s of angular momentum; the four-wheel assembly guarantees a momentum capacity of 133 N m s in any direction | B6, all body rates below 0.05 deg/s within 10 minutes of capture using at most 1 kg of propellant | the stack drifts uncontrolled for 300 s, representing the time a docking mechanism needs to rigidise the connection; the attitude thrusters then null the rates with a rate-damping law, and control is handed over to the reaction wheels on a braking ramp once all rates have remained below 0.05 deg/s for 30 s | all rates below 0.05 deg/s 309 s after capture, 9.3 s after thruster control starts, using 0.078 kg; ramp duration 238 s | capture is modelled as an instantaneous rigid connection; the flight software computes the stack's mass properties from the client's nominal values, giving a centre of mass 0.037 m from the true one, and does not estimate the true properties |
| The stack's centre of mass does not lie on the thrust line of the relocation burns | B8, thrust axis within 1.0 deg of the commanded direction | the attitude thrusters control the stack during the relocation burns with proportional, rate and integral terms at 0.1 rad/s and an integral time of 20 s, using the stack's inertia tensor | thrust axis within 0.050 deg of the commanded direction, using 0.42 kg of attitude-thruster propellant in the first burn | thruster pulses are rectangular and the attitude thruster couples are ideal |
| The on-board orbit estimate drifts between uplinks: each burn adds the accelerometer's measurement error to it | B7 and B10, Earth pointing within 0.1 deg per axis | the ground uplinks an orbit update after docking, before the stack's pointing is evaluated, and with each relocation burn command | Earth-pointing reference frame 0.0080 deg from the true orbital frame immediately before the post-docking uplink and 0.0006 deg immediately after | over the revolution at the new longitude, without a further uplink, the reference frame diverges from the true orbital frame by 0.0235 deg |

### Trade study: sizing the reaction wheels for the stack

The transfer bus carries wheels of 70 N m s momentum capacity and 0.1 N m torque each; the stack has a mass of 3,760 kg and a largest moment of inertia of 58,505 kg m^2. The wheel sizing study simulated the stack over a grid of wheel sizes and four sizes commercially available for spacecraft of this mass, with four wheels in a pyramid and with any three after the loss of one wheel. Its cases cover the momentum absorbed at capture from the residual rate left by the thrusters, the momentum and torque of a 180 deg slew, attitude hold over three days, and tracking and nulling the client's rotation rate. 26 of its 28 grid points control the stack with both four and three wheels.

The selected wheel provides 100 N m s and 0.2 N m, one of the commercially available sizes in the study. With it the stack completes a 180 deg slew in 53 min, against 76 min for the transfer wheel; the four wheels alone null a stack rate of up to 0.2 deg/s; and a capture with one wheel failed, absorbed by the wheels alone, loads them to 76 % of capacity, where the transfer wheel would reach 107 %.

In the nominal mission the maximum reaction-wheel momentum from capture to the end of the run, including slews and relocation burns, is 34.2 % of capacity, and during synchronised station-keeping 22.4 %. Over the dispersed missions the maximum wheel momentum reaches 60.1 % on the stack (case 68) and 43.7 % on station (case 21), against the 80 % limit of B7 and B4. Full results: [the wheel sizing study](wheel_study/report.md).

### Redundancy and stability margins

- **Reaction wheels.** Four in a pyramid configuration, sized so that any three control the stack: the trade study simulates every case with four wheels and with three.
- **Star tracker.** Two optical heads, the second oriented so that the Earth stays out of its field of view while the servicer is Earth-pointing or client-pointing; at least one head is tracking for 99.9 % of the mission.
- **Control loops.** The plans require a gain margin of at least 6 dB and a phase margin of at least 30 deg for each loop, and a gain-reduction margin of 6 dB where an integral term makes the loop conditionally stable. For the stack, the reaction-wheel loop has 55.9 dB and 69.7 deg, and the thruster loop used in burns has 39.5 dB and 66.2 deg with a gain-reduction margin of 17.5 dB; the margins of every loop are listed in [guidance, navigation and control](gnc.md#the-loops-in-simulink).
- **Not covered.** The wheel sizing study includes three-wheel cases, but no failure is injected during a mission simulation, and no thruster, engine or sensor failure case is simulated.

## 4. Is the mission feasible?

The answer depends on the level of feasibility considered. Four levels are distinguished below; the evidence extends to the third.

| Level | What the evidence shows | Status |
|---|---|---|
| Numerical feasibility | the equations of motion are integrated consistently: a quaternion norm error of 2.2e-16 against a limit of 1e-9, and linear and angular momentum conserved through capture to relative errors of 8.0e-17 and 2.2e-16 (A8, B12); each core result agrees with an independent implementation within a tolerance fixed in advance | demonstrated |
| Feasibility of the nominal simulated mission | 20 of 20 acceptance criteria met in a single continuous run | demonstrated for the modelled conditions |
| Robustness under the modelled dispersions | 92 of 100 dispersed missions meet every criterion; B5 (docking within the contact conditions) is met in 100 and B9 (relocation) in 100 | partially demonstrated: the campaign acceptance criterion, B13, is missed |
| Operational mission feasibility | not assessed: approach safety, failure response, the docking mechanism, plume impingement, flexible modes, slosh, and power, thermal and illumination constraints are outside the model | not established |

### Requirements compliance

The acceptance criteria are those of the two plans: A1 to A8 for the transfer and B1 to B13 for the remainder of the mission. B13 is evaluated on the dispersed missions, all others on the nominal mission.

|  | Requirement | Nominal mission | Dispersed missions that meet it |
|---|---|---|---|
| A1 | Detumbling after separation | met | 100 of 100 |
| A2 | Attitude knowledge and gyro bias | met | 100 of 100 |
| A3 | Cruise pointing | met | 100 of 100 |
| A4 | Burn attitude and wheel momentum in the transfer | met | 100 of 100 |
| A5 | Thrust axis during main-engine burns | met | 100 of 100 |
| A6 | Orbit at the end of the transfer | met | 100 of 100 |
| A7 | Transfer propellant | met | 100 of 100 |
| A8 | Numerical integrity | met | 100 of 100 |
| B1 | Injection orbit | met | 100 of 100 |
| B2 | Arrival at each rendezvous hold point | met | 100 of 100 |
| B3 | Relative navigation error | met | 94 of 100 |
| B4 | Synchronised station-keeping | met | 98 of 100 |
| B5 | Approach and contact conditions | met | 100 of 100 |
| B6 | Post-capture detumbling | met | 100 of 100 |
| B7 | Earth pointing and wheel momentum of the stack | met | 100 of 100 |
| B8 | Attitude and thrust axis of the stack in the relocation burns | met | 100 of 100 |
| B9 | GEO longitude relocation | met | 100 of 100 |
| B10 | Earth pointing at the new longitude | met | 100 of 100 |
| B11 | Propellant after the transfer | met | 100 of 100 |
| B12 | Numerical integrity through capture | met | 100 of 100 |
| B13 | Every criterion A1 to A7 and B1 to B11 in every dispersed mission | evaluated on the dispersed missions | missed: 92 of 100 meet them all |

<details>
<summary>Measured value and limit for each criterion in the nominal mission</summary>

|  | Criterion | Measured | Limit | Compliance |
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

The 8 quantities closest to their limits over the 100 dispersed missions, with the worst case of each expressed as a percentage of its limit. Every other evaluated quantity stays within 63.7 % of its limit; [the Monte Carlo report](servicer_monte_carlo/report.md) lists them all.

|  | Quantity | Limit | Median | Worst value | Worst case | Worst value, % of limit | Cases outside the limit |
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
| Transfer propellant, main engine and thrusters (A7) | 1,408.5 kg | 1,440 kg allocation | 1,428.8 kg (case 67) |
| Propellant from client initialisation to the end of the run (B11) | 26.07 kg, of which 8.42 kg on the translation thrusters in the rendezvous legs and 16.09 kg for the relocation | 45 kg allocation | 28.67 kg (case 75) |
| Post-capture detumbling propellant (B6) | 0.078 kg | 1 kg | 0.126 kg (case 26) |
| Maximum reaction-wheel momentum, transfer (A4) | 7.6 % of capacity | 80 % | 10.0 % (case 78) |
| Maximum reaction-wheel momentum, synchronised station-keeping (B4) | 22.4 % | 80 % | 43.7 % (case 21) |
| Maximum reaction-wheel momentum, stack from capture to the end of the run (B7) | 34.2 % | 80 % | 60.1 % (case 68) |

The limits of A7 and B11 are propellant allocations, not the propellant load. The servicer carries 1,800 kg of propellant at separation; the nominal transfer uses 1,408.5 kg of the 1,440 kg transfer allocation and leaves 391.5 kg on board, of which the operations after the transfer use 26.07 kg. The worst dispersed transfer uses 99.2 % of the transfer allocation; that percentage refers to the allocation, not to the propellant load.

Timing in the nominal mission: contact 79.6 h after separation; all stack body rates below 0.05 deg/s 309 s after capture, against a limit of 600 s; Earth pointing 1.08 h after capture, against a limit of 2 h; relocation complete 108 h after separation.

### Assumed initial conditions of the rendezvous

The transfer is not targeted at a predefined client orbit. The simulation flies the transfer to geostationary orbit against the transfer's own criteria and, 48 h after separation, initialises the client on its own orbit 300 km ahead of the servicer's arrival position; the two spacecraft are propagated together from that point. The days or weeks of drift with which a real mission phases its transfer to the client's longitude are not simulated. The first rendezvous leg removes the residual errors of the orbit transfer (criterion A6) and the offsets due to the client's eccentricity and inclination. The result demonstrated is therefore rendezvous and docking from an assumed initial relative geometry, not an end-to-end transfer independently targeted at a client orbit fixed in advance.

### Capabilities not evaluated

- Passive safety of the approach trajectory, collision avoidance manoeuvres, failure detection and safe modes.
- Docking mechanism capture, retraction and latching, and the loads that determine the contact conditions.
- Thruster plume impingement on either spacecraft, flexible solar arrays and propellant slosh.
- Image and point-cloud processing in the relative navigation sensors, and illumination conditions.
- Power and thermal budgets, and solar array Sun tracking.
- Phasing of the transfer with the client's longitude, ascent to the parking orbit, and station keeping at the new longitude.
- Flight software timing, memory and redundancy management.

## 5. How much confidence should we have in the conclusions?

The evidence falls into five categories, each of which supports a different claim.

| Assessment | Available evidence | What it supports | What it does not establish |
|---|---|---|---|
| Software verification | unit tests, each checking a convention, a published reference value or a conservation law; on every change, a continuous-integration run that builds with two compilers with warnings treated as errors, repeats the tests under address and undefined-behaviour sanitizers, runs the Python tests on two Python versions, and simulates and evaluates a nominal mission; a build step that fails if the flight software includes any truth-model code | the implemented software behaves as designed under the tested conditions, and the flight software has no access to truth states | that the design itself is correct |
| Numerical verification | each core result recomputed by an independent implementation that shares no code with the first, in Python or Simulink, to a tolerance fixed in advance; analytical solutions where they exist (the rocket equation, Kepler's equation, the Clohessy-Wiltshire solution); conservation of momentum and energy; filter errors compared with their own covariances | the numerical implementation agrees with the applicable analytical or independent numerical references, for the mathematical formulations and the conditions tested | that the formulations represent the hardware: agreement between independent implementations of one formulation cannot reveal an error in the formulation |
| Physical model validation | none against flight data, hardware test data or an externally validated simulator; the astrodynamics routines reproduce published worked examples | the physical constants and the standard orbital mechanics | that the actuator, sensor, contact and disturbance models adequately represent the physical system |
| Statistical robustness | 100 dispersed missions from a single seed, with a confidence interval on the proportion of missions that miss a criterion | performance over the specified uncertainty distributions and the sampled conditions | mission reliability: the distributions are assumed design values and no failure mode is sampled |
| Operational qualification | none | no claim | suitability for the intended operational environment |

### Verification methodology

Every acceptance criterion and test tolerance is fixed before the code it evaluates is run. A criterion that is missed is reported as missed, and no limit is changed after a result is known. A result is accepted only after independent verification by a check that shares no code with it. The Simulink models are run locally, not in continuous integration, which uses their committed results.

<details>
<summary>Independent verification of the servicing mission, with the agreement each test requires</summary>

The agreement stated is the test tolerance; a measured value is given where a results file of this repository records one. The verification of the transfer alone is on [its page](transfer.md#verification-methodology).

| Result | Independent check | Required agreement |
|---|---|---|
| Upper-stage injection burn | the powered arc propagated again from the burn's control parameters with SciPy's DOP853 integrator and an independently coded force model, with the initial state and the thrust direction from independently coded rotations | 1 m and 1 mm/s at separation; measured 7.0e-05 m and 1.0e-07 m/s |
| Client rotational dynamics | Euler's equations coded independently and integrated with DOP853 over six hours; with external torques, an independent model of the client from its initialisation to T0 + 72 h | 1e-6 rad and 1e-9 rad/s; with external torques 1e-4 rad and 1e-8 rad/s |
| Rendezvous burns | each impulse recomputed from the navigated states recorded in the burn log | 1e-6 m/s per component |
| Relative navigation filter and client rotation filter | both filters replayed from the mission's navigation log, including the relative position and attitude sensor update and the consider parameters for the client's centre of mass | states and standard deviations within 1e-9 relative |
| Station-keeping and final approach references | the reference trajectories recomputed at every telemetry record from the recorded estimates | 1e-9 relative |
| Rigid-body capture | the two bodies combined again from the contact log | linear and angular momentum within 1e-9 relative; stack mass properties within 1e-12 |
| On-board stack mass properties and the wheel handover ramp | the stack's properties recomputed from the mass table and the client's nominal properties; the ramp recomputed from the state at handover | 1e-9 relative; ramp attitude within 1e-9 rad |
| Relocation burn plans | each plan recomputed with an independent J2 model, an eighth-order integrator and independent root finding | duration within 1e-5 relative, direction within 1e-9 rad; measured 4.4e-10 and 7.6e-14 rad for the first burn |
| Longitude change | the classical mean longitude from Kepler's equation compared with the value from equinoctial elements used to evaluate the criterion | 1e-9 rad |
| Animations | the docking-point positions as drawn in the docking animation, each body rotated by its true attitude about its own centre of mass, compared with the gap and lateral offset written by the simulator | 1e-6 m at every record of the final approach |
| Stack reaction-wheel loop | the loop rebuilt in Simulink and run through the slew to the first relocation burn attitude, 60 min from the C++ state | 0.01 deg in attitude, 0.1 N m s per wheel; measured 0.0023 deg and 0.0249 N m s |
| Stack thruster loop in burns | the loop rebuilt in Simulink and run through the first 300 s of the first relocation burn | 0.005 deg difference in the angle between +Z and the commanded burn direction; measured 0.0012 deg |

</details>

Control loops, stability margins and comparison figures: [guidance, navigation and control](gnc.md#the-loops-in-simulink).

### Monte Carlo robustness assessment

- **Runs.** 100 complete servicing missions from a single seed, each with an independent draw of the dispersions.
- **Sampled uncertainties.** Transfer: injection error relative to the target injection orbit, separation conditions, main engine and thruster errors, servicer mass properties and sensor errors. Servicing: the client's orbit; its rotational state, with a rate of 0.1 to 0.3 deg/s about its X axis and that axis in any inertial direction; its mass properties relative to the on-board values; translation thruster thrust levels; and the errors of the relative orbit uplinks, the lidar and the relative position and attitude sensor.
- **Campaign acceptance criterion.** B13: criteria A1 to A7 and B1 to B11 all met in every dispersed mission.
- **Observed performance.** 92 of 100 dispersed missions meet every criterion A1 to A7 and B1 to B11; cases missing a criterion: B3 in 6, B4 in 2, so B13 is missed. With 8 of 100 missions missing a criterion, the underlying proportion of missions that miss one lies between 3.5 % and 15.2 % at 95 % confidence.
- **Interpretation.** These are observed success rates of this model under these dispersions, not an established mission reliability. The dispersions are assumed design values, not hardware data; no failure mode is sampled; and 100 samples carry no information on events rarer than the sample can resolve. That every dispersed mission docks is an observation over 100 samples, not a guarantee, and it is compliance with simulated contact conditions, not validation of a capture mechanism.

Missed criteria:

|  | Quantity outside its limit | Cases | Worst value | Limit | Cases that miss it and meet every later criterion |
|---|---|---|---|---|---|
| B3 | position and attitude sensor: docking point error, share of its limit | 6: 14, 61, 62, 79, 88, 99 | 110.2 % (case 99) | at most 100 % | 6 of 6 |
| B4 | docking point from its station | 2: 16, 52 | 0.101 m (case 16) | at most 0.1 m | 2 of 2 |

Contributing factors identified in the Monte Carlo report:

- **B3, relative position and attitude sensor phase.** From that sensor's first sample, the docking-point error is the relative navigation filter's average of the sensor noise; an exceedance is a large excursion of that average and is predicted neither by the client's true mass properties nor by the time spent near the client. Among the sampled parameters, the one most strongly correlated with the percentage of the limit, Ixz [kg m^2], has a correlation of only -0.23.
- **B4, relative station-keeping error.** The docking-point position is evaluated from truth states, while the servicer holds its station relative to the client attitude estimated by the rotation filter; an error in that estimate displaces the station point through the 32 m lever arm from the client's docking point to the servicer's centre of mass. The station-keeping error has a correlation of +0.37 with the largest client attitude estimation error and of +0.05 with the client's rotation rate.

Over the dispersed missions the mean longitude change achieved by the relocation lies between 1.9749 and 2.0196 deg.

![B3 docking-point error on the relative position and attitude sensor over the dispersed missions](servicer_monte_carlo/figures/pose_error.png)

![Relative station-keeping error against the client's rotation rate](servicer_monte_carlo/figures/station_error.png)

### Model fidelity and scope limitations

- **The gravity model has zonal harmonics only, J2 to J4.** Tesseral harmonics act over weeks; station keeping, which they drive, is outside the mission scope.
- **Earth orientation uses sidereal time only, and the Sun and Moon positions come from low-precision series** (about 0.01 and 0.3 deg). Burns are planned from the navigated orbit, which absorbs both effects; propagation over months would need higher-fidelity models.
- **All bodies are rigid, including the propellant.** Slosh is a significant driver of thruster activity during burns, and solar arrays spanning 25 and 31 m have bending modes; the control bandwidths are reduced for the deployed configuration and for the stack to stay below those modes, which is a design assumption, not a result.
- **The launcher's upper stage flies a pre-planned burn** on the simulation's own force model. A real stage uses closed-loop guidance; its errors are represented by a dispersion of the target injection orbit. Phasing of the transfer with the client's longitude is not simulated.
- **Thruster pulses are rectangular, attitude thruster couples are ideal, and plume impingement is not modelled.** Real valves have rise and decay times; unequal thrust within a couple produces a net force that perturbs the orbit; and the translation thrusters that brake the approach fire toward the client.
- **Capture is modelled as an instantaneous rigid connection.** A real docking mechanism captures, retracts and latches over minutes, and its load limits determine the allowable contact conditions; here those conditions are assumed, and the five minutes of free drift after capture represent the duration of the mechanism's sequence. Meeting the simulated contact conditions is not a validation of a physical capture mechanism.
- **The lidar and the relative position and attitude sensor are modelled at measurement level**, and the latter is assumed to operate at any viewing geometry and illumination. Orbit uplinks are modelled as the true orbit plus an error, not as the product of an orbit determination from tracking data.
- **The accelerometer bias is constant within a run**, so the averaging that the flight software performs in coast leaves only instrument noise; a real bias drifts with temperature.
- **The flight software uses the client's nominal mass properties** and does not estimate the true properties after docking.
- **Solar array deployment is modelled as a single step, and the arrays do not track the Sun.**
- **The approach trajectory is not designed for passive safety, and no failure case is simulated**: no failure detection, no safe mode, and no flight software timing, memory or redundancy management.

## 6. Engineering conclusions

**Why this architecture?** Each element is sized by a stated design driver. The transfer is split over three apogee burns because the total burn duration is too long for a single apogee pass. Thrusters control attitude wherever the disturbance exceeds reaction-wheel capability: during main-engine burns, and at capture, where the stack's angular momentum exceeds the guaranteed capacity of the wheel assembly. The reaction wheels were selected by a trade study as the smallest candidate size that slews the stack through 180 deg within an hour, nulls the client's rotation rate under wheel control and retains margin with one wheel failed. The servicer docks from a station synchronised with the client's rotation because the client offers a single docking axis. The rationale is strongest in this traceability from a quantified driver to a design decision to an acceptance criterion; it is weakest at mission level, where the concept was taken as given and not traded.

**Is the mission feasible?** Under the modelled conditions the nominal mission is feasible: it meets 20 of 20 acceptance criteria. Under the modelled dispersions it is largely robust: 92 of 100 dispersed missions meet every criterion, and all dock and complete the relocation, but the campaign acceptance criterion, B13, which requires every mission to meet every criterion, is missed. Within the model, three quantities limit the margin: the docking-point error limit of the relative navigation, which is close to the filtered sensor noise; the relative station-keeping error, which follows the client attitude estimate through a 32 m lever arm; and the transfer propellant, which reaches 99.2 % of the 1,440 kg transfer allocation in the worst dispersed mission. The docking results show compliance with simulated contact conditions, not validation of a capture mechanism, and the rendezvous starts from an assumed relative geometry, not from an independently targeted end-to-end transfer. Operational feasibility is not established: approach safety, failure response and the docking mechanism are outside the model.

**How much confidence should we have in the conclusions?** High confidence in the numerical correctness of the verified components, conditional on the mathematical formulations, the modelled assumptions and the tested conditions: each core result is reproduced by an independent implementation to a tolerance fixed in advance, and the flight software is isolated from truth states by construction. That agreement does not establish the correctness of the physical models themselves. Moderate confidence that the conclusions hold across the modelled uncertainties: 100 samples bound the proportion of missions that miss a criterion to between 3.5 % and 15.2 % at 95 % confidence, which is an observed rate under assumed dispersions, not a mission reliability, and carries no information on rare events. Low confidence that the model represents a real mission: the actuator, sensor and contact models are not validated against hardware or flight data, and flexible modes, slosh, plume impingement, contact dynamics and failures are not modelled. Neither physical validation nor operational qualification is claimed.

## 7. Technical documentation

| Discipline | Document | What it holds |
|---|---|---|
| Mission architecture and concept of operations | [Concept of operations](concept_of_operations.md) | the mission phase by phase, with the design rationale and animation for each phase |
| | [The servicing mission plan](design/servicer_mission_plan.md) | mission definition, servicer and client, GNC design and acceptance criteria, fixed before the servicer code was run |
| Orbital mission design | [The orbital transfer on its own](transfer.md) | the transfer flown by the bus alone: compliance, burns, verification and Monte Carlo campaign |
| | [The transfer plan](design/mission_plan.md) and [its mission report](mission/report.md) | the design baseline and criteria A1 to A9; the transfer as flown |
| Spacecraft architecture and hardware sizing | [Spacecraft system architecture](#spacecraft-system-architecture) | segments, subsystems, interfaces and flight configurations, with what is modelled |
| | [The wheel sizing study](wheel_study/report.md) | mass properties, the grid of wheel sizes, the cases and their independent verification |
| Guidance, navigation and control | [Guidance, navigation and control](gnc.md) | the three control loops, their stability margins and the equations |
| | [The control loops in Simulink](control_loops.md) | the Simulink models block by block and their comparisons with the C++ |
| Simulation and flight software architecture | [Simulation and flight software architecture](#simulation-and-flight-software-architecture) and [code excerpts](code_excerpts.md) | the interface between the truth model and the flight software; representative source excerpts |
| Requirements, verification and validation | [The servicing mission report](servicer/report.md) | compliance with each criterion, the event timeline, each phase as flown, figures, the independent verification of each result and the run record |
| Monte Carlo and robustness assessment | [The servicing mission's Monte Carlo report](servicer_monte_carlo/report.md) | results by criterion, missed criteria, numerical repeatability and the dispersions as sampled |
| | [The transfer's Monte Carlo report](monte_carlo/report.md) | results by criterion, parameter sensitivity and the dispersions as sampled, for the transfer alone |
| Model fidelity, assumptions and residual risks | [Model fidelity and scope limitations](#model-fidelity-and-scope-limitations) | what the simulation omits and why it matters; each report closes with its own model fidelity and scope limitations |
| Rights and references | [Notice](NOTICE.md) | contents of this repository, licence terms and references |
