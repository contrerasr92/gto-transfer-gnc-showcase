# Mission report: servicer_mission

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

The `servicer_mission` scenario (`config/servicer_mission.txt`) starts 50 min before separation in a parking orbit, attached to the launcher's stage, whose burn aims at a perigee altitude of 250 km, an apogee altitude of 35,850 km, an inclination of 27 deg, a right ascension of the ascending node of 345 deg and an argument of perigee of 179.8 deg, with a tip-off of (1.5, -2, 1) deg/s, and flies 134 h from separation in six degrees of freedom; the sensors draw from seed 20270301. All 20 criteria judged here, A1 to A8 and B1 to B12, are met. The transfer's final orbit, 45.89 h after separation, has a semi-major axis of 42,163.66 km (0.51 km below the geostationary radius), an eccentricity of 2.9e-05 and an inclination of 0.0070 deg. The client is docked at 79:37:45; 60 s after the second of two burns of the translation pair the stack is 2.020 deg east of its place at T0 + 82.0 h, its semi-major axis 42,164.60 km and its eccentricity 2.5e-04, and it points at the Earth to the end, one revolution at its new slot from 110:00:00 to 134:00:00; from T0 + 48 h the mission uses 26.07 kg of propellant.

It is the servicer of `docs/servicer_mission_plan.md` flown through its transfer, the transfer of `docs/mission_plan.md`; as the servicer plan's section 7 asks, the transfer is judged by the transfer plan's criteria A1 to A8 (its section 7), and the injection by the servicer plan's criterion B1.

## Verdict

Each criterion of the transfer plan's section 7, judged in Python from the true columns of the telemetry (A8's angular momentum and energy from a one-hour torque-free tumble flown by the same simulator).

B1, of the servicer plan's section 7, is judged in Python from the attached leg's state at T0 against the orbit the launcher aims at.

B4 is judged in Python from the truth over the turn of the client that ends on the first line on which the flight software has counted one turn on station; it is not met when that line never comes. The smallest distance between the centres of mass from the transfer's start, the first part of B5, is reported with it.

B5 is judged in Python in three parts: from the transfer's start to the final approach's, the true centres of mass never nearer than 30 m; on every line of the final approach before the join, the true lateral offset within the root sum square of 0.10 m and 2 % of the true gap; at contact, the five capture conditions of the contact log. B12 is judged on the join, both momenta computed again in Python from the contact log's two bodies and the stack after it, and on the client's quaternion norm error over the run.

B6 and B7 are judged in Python from the truth from capture on: B6 on the stack's true rates from capture to the wheels' take-over and the attitude thrusters' propellant from the lines' on-times; B7 on the error of the true attitude to the Earth-pointing frame formed from the stack's true position and velocity, from capture + 2 h to the end (to the first slot burn's slew when the stack flies the slot move), and on the wheels from capture to the end.

B8 to B11 are judged in Python from the truth and the slot log: B8 on each slot burn's true attitude against the plan's burn attitude over the 300 s before its ignition and on the true +Z against the plan's thrust direction from 30 s after it to the cut-off, the ignition and cut-off those of the +Z translation pair's on-times; B9 on the true osculating orbit 60 s after the second burn's cut-off, its mean longitude from equinoctial elements less the Greenwich mean sidereal angle against that at T0 + 82.0 h; B10 on the error of the true attitude to the Earth-pointing frame of the true orbit over the last hour, the last of the day at the slot; B11 on the true propellant from T0 + 48 h to the end, 134:00:00.

B2 is judged in Python at the last cycle of each arrival burn, from the true orbits the rendezvous burn log records there, against the hold point formed again from the true client's orbit. B3 is judged in two parts from the telemetry's true and estimated states: the lidar's, on every line on which the lidar has had a sample for 300 s, up to 10 min after the first line with a sample of the relative position and attitude sensor; that sensor's, on every line after that with a sample of it, on the client's docking point in the servicer's docking frame, the relative velocity and the client's attitude and rate.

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

A9, the Monte Carlo campaign of 100 dispersed missions, is not judged by one run.

## The mission as flown

Times from separation, negative before it, from the start of the attached leg; the stage's ignition and cut-off are those of the burn's plan. Mode changes are read from the telemetry's lines: to the second in the first two hours and around the burns, to 10 s elsewhere; ignitions and cut-offs come from the burn log, to the cycle.

| Time (h:mm:ss) | Hours | Event |
|---|---|---|
| -0:50:00 | -0.833 | Start in the parking orbit at 253.47 km, attached to the launcher's stage |
| -0:06:33 | -0.109 | The stage's ignition |
| -0:03:40 | -0.061 | The stage's cut-off |
| 0:00:00 | 0.000 | Separation from the launcher, tumbling |
| 0:00:00 | 0.000 | Orbit uplink |
| 0:01:00 | 0.017 | Thrusters enabled: detumble |
| 0:01:13 | 0.020 | Every body rate below 0.05 deg/s (A1) |
| 0:01:43 | 0.029 | Rates held below the limit for 30 s: attitude acquisition |
| 0:07:36 | 0.127 | Star tracker locks |
| 0:08:23 | 0.140 | Slew to the cruise attitude starts |
| 0:20:41 | 0.345 | Cruise reached |
| 13:00:00 | 13.000 | Orbit uplink; command for burn 1, an apogee burn: leave an orbit of semi-major axis 27,752.95 km and inclination 11.82 deg |
| 14:21:20 | 14.356 | Slew to the burn attitude starts |
| 14:30:20 | 14.506 | At the burn attitude: holding it |
| 15:01:12 | 15.020 | Burn 1 (apogee burn): ignition |
| 16:18:10 | 16.303 | Burn 1: cut-off |
| 16:18:11 | 16.303 | Slew to the cruise attitude starts |
| 16:27:20 | 16.456 | Cruise reached |
| 20:00:00 | 20.000 | Orbit uplink; command for burn 2, the perigee trim: radius 42,164.17 km at the next apogee burn |
| 21:23:30 | 21.392 | Slew to the burn attitude starts |
| 21:31:50 | 21.531 | At the burn attitude: holding it |
| 22:03:27 | 22.057 | Burn 2 (the perigee trim): ignition |
| 22:03:36 | 22.060 | Burn 2: cut-off |
| 22:03:36 | 22.060 | Slew to the cruise attitude starts |
| 22:12:00 | 22.200 | Cruise reached |
| 26:00:00 | 26.000 | Orbit uplink; command for burn 3, an apogee burn: leave an orbit of semi-major axis 33,829.85 km and inclination 3.91 deg |
| 27:19:10 | 27.319 | Slew to the burn attitude starts |
| 27:28:10 | 27.469 | At the burn attitude: holding it |
| 27:59:05 | 27.985 | Burn 3 (apogee burn): ignition |
| 28:52:24 | 28.873 | Burn 3: cut-off |
| 28:52:24 | 28.873 | Slew to the cruise attitude starts |
| 29:01:30 | 29.025 | Cruise reached |
| 43:15:00 | 43.250 | Orbit uplink; command for burn 4, an apogee burn: leave an orbit of semi-major axis 42,164.17 km and inclination 0 deg |
| 44:40:20 | 44.672 | Slew to the burn attitude starts |
| 44:49:20 | 44.822 | At the burn attitude: holding it |
| 45:20:18 | 45.338 | Burn 4 (apogee burn): ignition |
| 45:52:27 | 45.874 | Burn 4: cut-off |
| 45:52:28 | 45.874 | Slew to the cruise attitude starts |
| 46:01:30 | 46.025 | Cruise reached |
| 46:30:00 | 46.500 | Attitude command: Earth pointing |
| 46:30:00 | 46.500 | Slew to Earth pointing starts |
| 46:42:00 | 46.700 | Earth pointing reached |
| 47:00:00 | 47.000 | The solar wings are deployed |
| 48:00:00 | 48.000 | The client is placed 300 km ahead of the servicer along its own orbit, and carried with it from then on; the transfer ends |
| 48:00:00 | 48.000 | Relative orbit uplink (the client's orbit and the servicer's relative to it) |
| 48:20:00 | 48.333 | Leg R1 departure (rendezvous burn 1) planned |
| 48:28:18 | 48.472 | Leg R1 departure (rendezvous burn 1): first pulse |
| 48:31:42 | 48.528 | Leg R1 departure (rendezvous burn 1): ends |
| 63:42:25 | 63.707 | Relative orbit uplink (the client's orbit and the servicer's relative to it) |
| 64:02:25 | 64.040 | Leg R1 correction (rendezvous burn 2) planned |
| 64:12:22 | 64.206 | Leg R1 correction (rendezvous burn 2): first pulse |
| 64:12:29 | 64.208 | Leg R1 correction (rendezvous burn 2): ends |
| 65:57:03 | 65.951 | Relative orbit uplink (the client's orbit and the servicer's relative to it) |
| 66:17:03 | 66.284 | Leg R1 arrival (rendezvous burn 3) planned |
| 66:25:13 | 66.420 | Leg R1 arrival (rendezvous burn 3): first pulse |
| 66:28:53 | 66.481 | Leg R1 arrival (rendezvous burn 3): ends |
| 66:30:00 | 66.500 | Relative orbit uplink (the client's orbit and the servicer's relative to it); attitude command: target pointing |
| 66:30:00 | 66.500 | Slew to target pointing starts |
| 66:44:10 | 66.736 | Target pointing reached |
| 66:50:00 | 66.833 | Leg R2 departure (rendezvous burn 4) planned |
| 66:59:24 | 66.990 | Leg R2 departure (rendezvous burn 4): first pulse |
| 67:00:36 | 67.010 | Leg R2 departure (rendezvous burn 4): ends |
| 71:44:08 | 71.736 | Relative orbit uplink (the client's orbit and the servicer's relative to it) |
| 71:56:33 | 71.942 | The lidar's first sample, at a range of 5,001 m |
| 72:04:08 | 72.069 | Leg R2 correction (rendezvous burn 5) planned |
| 72:14:05 | 72.235 | Leg R2 correction (rendezvous burn 5): first pulse |
| 72:14:12 | 72.237 | Leg R2 correction (rendezvous burn 5): ends |
| 72:29:01 | 72.484 | Relative orbit uplink (the client's orbit and the servicer's relative to it) |
| 72:49:01 | 72.817 | Leg R2 arrival (rendezvous burn 6) planned |
| 72:58:27 | 72.974 | Leg R2 arrival (rendezvous burn 6): first pulse |
| 72:59:36 | 72.993 | Leg R2 arrival (rendezvous burn 6): ends |
| 73:20:00 | 73.333 | Leg R3 departure (rendezvous burn 7) planned |
| 73:29:54 | 73.498 | Leg R3 departure (rendezvous burn 7): first pulse |
| 73:30:06 | 73.502 | Leg R3 departure (rendezvous burn 7): ends |
| 75:57:04 | 75.951 | Leg R3 correction (rendezvous burn 8) planned |
| 76:07:04 | 76.118 | Leg R3 correction (rendezvous burn 8): first pulse |
| 76:07:05 | 76.118 | Leg R3 correction (rendezvous burn 8): ends |
| 76:19:30 | 76.325 | Leg R3 arrival (rendezvous burn 9) planned |
| 76:23:58 | 76.399 | The relative position and attitude sensor's first sample, at a range of 253 m: the relative navigation takes it in place of the lidar, and the client's rotation filter starts |
| 76:29:24 | 76.490 | Leg R3 arrival (rendezvous burn 9): first pulse |
| 76:29:37 | 76.494 | Leg R3 arrival (rendezvous burn 9): ends |
| 76:29:38 | 76.494 | The position hold on H3 starts: the translation thrusters in pulses |
| 78:00:00 | 78.000 | The transfer to the station starts: synchronisation, the position control on the station's reference; part 1, to the station's circle |
| 78:30:00 | 78.500 | On the station's circle: the wait for the docking axis |
| 78:48:08 | 78.802 | The docking axis 40.1 deg ahead: part 3, taking up the client's turn |
| 78:54:49 | 78.914 | On station, turning with the client |
| 79:24:41 | 79.411 | The final approach starts: the gap closes along the client's docking axis |
| 79:24:41 | 79.411 | One turn of the client counted on station within the limits: ready |
| 79:37:45 | 79.629 | Contact: the docking planes meet, the capture conditions hold and the two spacecraft are joined into the stack; the flight software has the latch signal with that step's samples and starts the stack coast: nothing commanded, no thruster, the wheels given no torque, the stack turning freely |
| 79:42:45 | 79.712 | The stack coast ends: the stack's detumble on the attitude couples starts |
| 79:43:23 | 79.723 | Every estimated rate below 0.05 deg/s for 30 s: t_b, the wheels take the stack over on the braking ramp (inertial hold) |
| 79:47:21 | 79.789 | The braking ramp ends: the stack's reference at rest |
| 79:47:40 | 79.794 | The stack at rest: its slew to Earth pointing starts, without a ground command |
| 80:42:49 | 80.714 | The stack in Earth pointing |
| 81:00:00 | 81.000 | Orbit uplink |
| 82:00:00 | 82.000 | Orbit uplink; command for slot burn 1 on the +Z translation pair, centred at 302,400 s, against the velocity: leave a semi-major axis of 42,010.00 km |
| 82:50:58 | 82.850 | The stack's slew to the slot burn's attitude starts |
| 83:35:20 | 83.589 | The stack at the burn attitude: holding it on the wheels |
| 83:50:58 | 83.850 | Slot burn 1: the +Z translation pair's ignition |
| 84:09:02 | 84.151 | Slot burn 1: cut-off on the measured delta-V (5.734 m/s planned) |
| 84:09:02 | 84.151 | The wheels take the stack over on the braking ramp (inertial hold) |
| 84:09:18 | 84.155 | The stack at rest: its slew to Earth pointing starts, without a ground command |
| 84:44:07 | 84.735 | The stack in Earth pointing |
| 106:30:00 | 106.500 | Orbit uplink; command for slot burn 2 on the +Z translation pair, centred at 388,086 s, along the velocity: leave a semi-major axis of 42,164.99 km |
| 106:39:04 | 106.651 | The stack's slew to the slot burn's attitude starts |
| 107:11:50 | 107.197 | The stack at the burn attitude: holding it on the wheels |
| 107:39:04 | 107.651 | Slot burn 2: the +Z translation pair's ignition |
| 107:57:08 | 107.952 | Slot burn 2: cut-off on the measured delta-V (5.753 m/s planned) |
| 107:57:08 | 107.952 | The wheels take the stack over on the braking ramp (inertial hold) |
| 107:57:25 | 107.957 | The stack at rest: its slew to Earth pointing starts, without a ground command |
| 108:40:15 | 108.671 | The stack in Earth pointing |
| 110:00:00 | 110.000 | Orbit uplink |
| 110:00:00 | 110.000 | The day at the slot starts: one revolution at the new slot, pointing at the Earth on the wheels |
| 128:56:30 | 128.942 | The stack enters the Earth's shadow |
| 129:49:38 | 129.827 | The stack leaves the Earth's shadow |
| 134:00:00 | 134.000 | End of the simulated mission |

## The injection

The run starts 50 min before separation, in a circular parking orbit inclined 28.5 deg, the servicer attached to the launcher's stage as one point mass (servicer plan, sections 2.1 and 5.1). The stage burns once, along a direction fixed in inertial space, and the burn is planned before the run on the simulation's own force model, so that the osculating orbit the stage leaves at T0 is the orbit it aims at: the scenario's orbit keys, a perigee altitude of 250.00 km and an apogee altitude of 35,850.00 km (semi-major axis 24,428.137 km, eccentricity 0.728668), an inclination of 27 deg, a node of 345 deg, an argument of perigee of 179.8 deg and a true anomaly of 25 deg.

The six controls, found by Newton's method from the impulsive first guess of the plan's table 2.1 (servicer plan, 2.1):

| Control | First guess | Solution |
|---|---|---|
| Parking orbit's altitude at the start | 250.000 km | 253.469 km |
| Burn's duration | 172.741 s | 172.693 s |
| Thrust's angle out of the parking plane | 6.2485 deg | 6.2484 deg |
| Parking orbit's node | 345.0000 deg | 345.1957 deg |
| Argument of latitude at the start | 358.2307 deg | 357.8685 deg |
| Ignition | -0:06:18 (-377.813 s) | -0:06:33 (-392.651 s) |

Each iterate flies the whole leg; the residuals at T0, the leg's elements less the aim's. The plan stops when the semi-major axis is within 1e-6 km, the eccentricity within 1e-10 and every angle within 1e-9 deg; it took 3 Newton steps.

| Iterate | Semi-major axis | Eccentricity | Inclination | Node | Argument of perigee | True anomaly |
|---|---|---|---|---|---|---|
| 0 | 1.61e+03 m | 1.57e-04 | -2.17e-04 deg | -2.83e-01 deg | 7.23e-01 deg | -4.00e-01 deg |
| 1 | -1.94e+04 m | -2.02e-04 | 4.14e-04 deg | -7.69e-05 deg | 3.84e-04 deg | -6.44e-04 deg |
| 2 | 1.63e+01 m | 2.11e-08 | -2.90e-08 deg | -3.86e-08 deg | 4.59e-07 deg | 4.74e-07 deg |
| 3 | -4.81e-06 m | -7.39e-14 | 4.17e-13 deg | -5.34e-12 deg | 6.16e-11 deg | 5.49e-11 deg |

From the start to the ignition the parking orbit's radius stays between 6,627.800 km and 6,631.606 km; it starts at 6,631.606 km (altitudes 249.66 to 253.47 km).

| The stage's burn | Value |
|---|---|
| Ignition | -0:06:33 (-392.651 s from separation) |
| Cut-off | -0:03:40 (-219.958 s from separation) |
| Duration | 172.693 s, over 13.23 deg of the orbit |
| Propellant | 4,304.61 kg of the stage's 4,400 kg |
| Mass at ignition and at cut-off | 10,100.00 kg and 5,795.39 kg |
| Acceleration at ignition and at cut-off | 10.89 m/s^2 and 18.98 m/s^2 |

The velocity the burn gives, by the rocket equation Isp g0 ln(m_ignition / m_cut-off), is 2,451.30 m/s: 0.91 m/s below the one impulse of the plan's table 2.1 for this aim, 2,452.21 m/s. The loss of a finite burn alone would put it above. The two do not start from the same speed: the table starts from the Keplerian circular speed, 7,754.85 m/s, while the stage moves at 7,761.05 m/s at ignition, the speed that holds the parking orbit on the oblate Earth. Here what the table leaves out, that speed first, outweighs the finite burn's loss; the run does not give the size of either alone.

The orbit at T0, the state the attached leg ends in and the six-degree-of-freedom run starts from, beside the aim:

| Element | At T0 | Aim | B1 limit |
|---|---|---|---|
| Semi-major axis | 24,428.137000 km | 24,428.137000 km | 2 km |
| Eccentricity | 0.7286679291 | 0.7286679291 | 1e-4 |
| Inclination | 27.000000000 deg | 27.000000000 deg | 0.005 deg |
| Node | 345.000000000 deg | 345.000000000 deg |  |
| Argument of perigee | 179.800000000 deg | 179.800000000 deg | 0.02 deg |
| True anomaly | 25.000000000 deg | 25.000000000 deg |  |

B1 is **met**: -4.8e-09 km; -7.4e-14; 4.2e-13 deg; 6.2e-11 deg. The plan and the leg share the force model, so B1 measures the solver's residual and the integration's, not how closely a launcher's guidance would reach its aim; a launcher's error enters the mission as the error of its aim (servicer plan, section 8). The leg flown again in Python from the solution's controls, with SciPy's DOP853 and the Python reference forces (`gto_tools.injection_check`), ends 7.0e-05 m and 1.0e-07 m/s from the simulator's state at T0.

![The injection](figures/injection.png)

Altitude and speed from the start in the parking orbit to separation, the stage's burn shaded. The parking orbit is circular on the oblate Earth to within a few kilometres; the burn raises the speed to that of the transfer orbit's perigee, and the stage cuts off before T0, on the rising branch of the transfer orbit.

## The burns

Ignition and cut-off are the true ones; the delta-V measured is the flight software's integration of its accelerometer; propellant is the truth's over each burn, from ignition to cut-off.

| Burn | Kind | Ignition | Duration | Delta-V planned | Delta-V measured | Engine propellant | Thruster propellant | Orbit 60 s after the cut-off |
|---|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.020 h | 76.97 min | 728.20 m/s | 728.21 m/s | 662.2 kg | 4.45 kg | a 27,752.1 km, e 0.5164, i 11.825 deg |
| 2 | perigee trim | 22.057 h | 8.94 s | 1.588 m/s | 1.588 m/s | 1.3 kg | 0.01 kg | a 27,807.0 km, e 0.5174, i 11.827 deg |
| 3 | apogee | 27.985 h | 53.32 min | 627.80 m/s | 627.80 m/s | 458.8 kg | 3.13 kg | a 33,829.8 km, e 0.2464, i 3.914 deg |
| 4 | apogee | 45.338 h | 32.16 min | 450.55 m/s | 450.55 m/s | 276.7 kg | 1.91 kg | a 42,163.7 km, e 2.9e-05, i 0.0070 deg |

Without the trim, the on-board plan predicts a radius at the centre of the next apogee burn 82.5 km short of the radius wanted; with it, 0.085 m from it.

## The final orbit and the propellant

| Quantity | Flown | Target | Criterion A6 |
|---|---|---|---|
| Semi-major axis | 42,163.66 km | 42,164.17 km | within 50 km |
| Eccentricity | 2.86e-05 | 0 | at most 0.005 |
| Inclination | 0.0070 deg | 0 deg | at most 0.15 deg |
| Perigee and apogee altitude | 35,784.3 km and 35,786.7 km | 35,786.0 km |  |

The orbit is taken 45.891 h after separation, the first line 60 s or more after the last cut-off.

| Propellant | Mass |
|---|---|
| At separation | 1,800.0 kg |
| Used by the engine | 1,399.0 kg |
| Used by the thrusters | 9.6 kg |
| Used in all (A7: at most 1,440 kg) | 1,408.5 kg |
| Left for the years on station | 391.5 kg |
| Spacecraft mass at the end | 1,791.5 kg |

## The servicer

The servicer of the servicer plan (sections 3.1 to 3.5): a docking system in place of the reflectors, solar wings stowed through the transfer and deployed at the time the scenario gives, wheels of the plan's section 3.4 and a second star tracker head.

Its mass properties as flown (the truth's build-up, `gto_tools.mass_model`, products of inertia aside), at the rows of the plan's table of section 3.2, the plan's values in brackets:

| Wings | Propellant left | Mass | Centre of mass, z | Ixx | Iyy | Izz |
|---|---|---|---|---|---|---|
| stowed | 100 % | 3,200.0 kg (3,200) | 1.3788 m (1.379) | 2,488.1 (2,488) | 2,501.0 (2,501) | 1,203.8 (1,204) kg m^2 |
| stowed | 50 % | 2,300.0 kg (2,300) | 1.4282 m (1.428) | 2,046.8 (2,047) | 2,059.7 (2,060) | 1,086.8 (1,087) kg m^2 |
| stowed | 22 % | 1,796.0 kg (1,796) | 1.4775 m (1.477) | 1,790.9 (1,791) | 1,803.8 (1,804) | 1,021.3 (1,021) kg m^2 |
| stowed | 0 % | 1,400.0 kg (1,400) | 1.5411 m (1.541) | 1,579.8 (1,580) | 1,592.7 (1,593) | 969.8 (970) kg m^2 |
| deployed | 22 % | 1,796.0 kg (1,796) | 1.4775 m (1.477) | 12,129.8 (12,130) | 1,708.0 (1,708) | 11,456.0 (11,456) kg m^2 |
| deployed | 20 % | 1,760.0 kg (1,760) | 1.4821 m (1.482) | 12,111.1 (12,111) | 1,689.3 (1,689) | 11,451.3 (11,451) kg m^2 |
| deployed | 0 % | 1,400.0 kg (1,400) | 1.5411 m (1.541) | 11,918.7 (11,919) | 1,496.9 (1,497) | 11,404.5 (11,405) kg m^2 |

The wings deploy at 47:00:00 (47.000 h), in Earth pointing. The angular momentum of body and wheels in inertial axes is (-3.407561, 0.833056, 0.788685) N m s on the line just before and (-3.407561, 0.833056, 0.788685) N m s on the line 0.1 s later, at the end of the cycle that starts with the deployment: 1.7e-07 N m s apart (4.6e-08 of its size), which includes the external torques of that cycle. The largest pointing error component in the 600 s after the deployment is 0.0029 deg; from 60 s after it to 48:30:00 it is 0.0326 deg, with the largest wheel at 2.5 % of its capacity.

The time each star tracker head tracks, as a share of the mission and of the time in Earth pointing (either head: 99.9 % of the mission):

| Head | Of the mission | Of Earth pointing |
|---|---|---|
| head 1 | 83.8 % | 80.8 % |
| head 2 | 83.2 % | 100.0 % |

## The client

The client of the servicer plan's section 3.6 is placed at 48:00:00 (48.000 h), when the transfer ends, ahead of the servicer along its own orbit, and is carried through time with the servicer from then on: its orbit under the scenario's forces on its own area and mass, and its rotation under the gravity-gradient and solar radiation torques. It has no actuator.

Its mass properties as the simulator builds them (`gto_sim mass`), in the client's frame (origin at the centre of its -Z face, its docking point); the tensor about the centre of mass, in kg m^2:

| Build | Mass | Centre of mass | Ixx | Iyy | Izz | Ixy | Ixz | Iyz |
|---|---|---|---|---|---|---|---|---|
| nominal (what the flight software is to know) | 2,000.0 kg | (0.0000, 0.0000, 2.8280) m | 25,308.0 | 6,468.2 | 22,647.6 | 0.0 | 0.0 | 0.0 |
| true | 2,000.0 kg | (0.0500, 0.0500, 2.8280) m | 25,308.0 | 6,468.2 | 22,647.6 | 200.0 | 200.0 | 200.0 |

Its osculating elements on the line of its placement, beside the scenario's keys, and the arc of its orbit from the servicer's projection on its orbit plane to the client:

| Element | At its start | Key |
|---|---|---|
| Semi-major axis | 42,164.170000 km | 42,164.170000 km |
| Eccentricity | 0.000200000 | 0.000200000 |
| Inclination | 0.050000000 deg | 0.050000000 deg |
| Node | 80.000000000 deg | 80.000000000 deg |
| Argument of perigee | 30.000000000 deg | 30.000000000 deg |
| True anomaly | 270.523752 deg |  |
| Arc ahead of the servicer | 300.000000 km | 300.000000 km |

The servicer relative to the client, in the client's orbit frame (R along the client's position, W along its orbit normal, S completing the set), and the distance between their centres of mass:

|  | Time | Position R, S, W | Velocity R, S, W | Range |
|---|---|---|---|---|
| At the placement | 48:00:00 (48.000 h) | (-1.846, -299.991, 36.673) km | (0.4553, 0.0771, -1.4732) m/s | 302.230 km |
| At the end | 134:00:00 (134.000 h) | (0.002, -0.000, 0.000) km | (0.0000, 0.0000, 0.0000) m/s | 0.002 km |

The client's body rates are (0.2000, 0.0150, 0.0150) deg/s at its placement and (-0.0000, -0.0042, 0.0000) deg/s at the end. From its placement to the end its angular momentum in inertial axes, 88.7319 N m s, changes by at most 1.1e+00 of its size and its rotational energy, 0.155562 J, by at most 1.0e+00 of its value, under the two torques; the largest | |q| - 1 | of its quaternion before a renormalisation is 4.4e-16.

The relative orbit uplinks delivered, each beside the true values at its time (the size of the difference of each vector):

| Time | Client's position | Client's velocity | Relative position | Relative velocity |
|---|---|---|---|---|
| 48:00:00 (48.000 h) | 199.0 m | 0.0256 m/s | 52.8 m | 0.00324 m/s |
| 63:42:25 (63.707 h) | 177.4 m | 0.0550 m/s | 52.8 m | 0.00182 m/s |
| 65:57:03 (65.951 h) | 339.9 m | 0.0236 m/s | 132.2 m | 0.00213 m/s |
| 66:30:00 (66.500 h) | 307.0 m | 0.0312 m/s | 39.2 m | 0.00332 m/s |
| 71:44:08 (71.736 h) | 224.8 m | 0.0325 m/s | 98.4 m | 0.00258 m/s |
| 72:29:01 (72.484 h) | 423.5 m | 0.0172 m/s | 94.0 m | 0.00245 m/s |

At 48.000 h the relative position uplinked is (103.477, -281.648, 36.514) km against (103.479, -281.603, 36.541) km, and the relative velocity (20.9350, 7.7742, -1.4916) m/s against (20.9325, 7.7756, -1.4900) m/s (inertial axes).

At 63.707 h the relative position uplinked is (-21.212, 28.523, -22.229) km against (-21.166, 28.500, -22.242) km, and the relative velocity (-0.3146, -4.6209, 1.8465) m/s against (-0.3143, -4.6209, 1.8447) m/s (inertial axes).

At 65.951 h the relative position uplinked is (-18.889, -3.253, -4.544) km against (-18.950, -3.290, -4.433) km, and the relative velocity (0.6666, -3.4544, 2.4370) m/s against (0.6669, -3.4562, 2.4360) m/s (inertial axes).

At 66.500 h the relative position uplinked is (-17.494, -9.609, -0.050) km against (-17.490, -9.637, -0.023) km, and the relative velocity (0.7038, -1.2774, 0.0031) m/s against (0.7040, -1.2804, 0.0016) m/s (inertial axes).

At 71.736 h the relative position uplinked is (-1.257, -5.619, -0.082) km against (-1.190, -5.578, -0.024) km, and the relative velocity (0.6404, 0.8393, 0.0027) m/s against (0.6426, 0.8393, 0.0013) m/s (inertial axes).

At 72.484 h the relative position uplinked is (0.324, -3.330, 0.013) km against (0.351, -3.245, -0.016) km, and the relative velocity (0.4789, 0.9013, 0.0044) m/s against (0.4805, 0.9012, 0.0062) m/s (inertial axes).

Of the 36101 lines from the placement to the end, the lidar delivers a sample on 4108 of them (its range limit is 5 km) and the relative position and attitude sensor delivers a sample on 1989 of them (its distance limit is 250 m); the client is never nearer than 0.002 km.

![The client](figures/client.png)

Above, the servicer's position relative to the client along R, S and W; beneath, the client's body rates about its X, Y and Z axes, from its placement to the end of the run.

## The rendezvous

The flight software flies the scenario's 3 legs on its own (servicer plan, sections 2.4 and 6.3). Each leg has a departure at its start, a correction at 0.875 of its duration and an arrival at its end, each planned 600 s before it is due from the two orbits the relative navigation holds. A departure or a correction is found by Newton's method on the on-board orbit model, from the Clohessy-Wiltshire solution, until the servicer carried to the arrival time misses the hold point by less than 0.001 m; an arrival takes out the velocity relative to the hold point. Each burn is flown on the translation thrusters in the attitude the servicer holds, the attitude couples holding the angular momentum meanwhile. Its shares among the body axes are planned in the attitude the servicer is to hold at its middle (the reference of its mode predicted there); each axis's pair of its share's sign fires, centred on the middle, until the accelerometer has measured the share along that body axis, and one trim in inertial axes then takes out what the attitude's turn over the firing left.

Each burn: the impulse planned, beside the Clohessy-Wiltshire guess it started from (a departure or a correction); the Newton steps; the longest pair's planned firing; the velocity gained, as the flight software measured it and as the truth integrated it; the truth's gain less the impulse planned; and the propellant the translation thrusters and the attitude thrusters used over the burn (truth):

| Burn | What | Middle | Impulse | Guess | Newton steps | Longest firing | Gained, measured / true | True gain less plan | Propellant, translation / attitude |
|---|---|---|---|---|---|---|---|---|---|
| 1 | leg R1 departure | 48:30:00 | 3.0570 m/s | 3.0226 m/s | 2 | 204.4 s | 3.0568 / 3.0559 m/s | 2.25 mm/s | 3,147 g / 7.4 g |
| 2 | leg R1 correction | 64:12:25 | 0.0805 m/s | 0.0812 m/s | 1 | 6.4 s | 0.0804 / 0.0807 m/s | 0.40 mm/s | 69 g / 0.0 g |
| 3 | leg R1 arrival | 66:27:03 | 3.2109 m/s |  |  | 219.9 s | 3.2109 / 3.2082 m/s | 3.22 mm/s | 3,259 g / 8.1 g |
| 4 | leg R2 departure | 67:00:00 | 0.8935 m/s | 0.8936 m/s | 1 | 71.4 s | 0.8934 / 0.8934 m/s | 1.92 mm/s | 755 g / 2.0 g |
| 5 | leg R2 correction | 72:14:08 | 0.0921 m/s | 0.0921 m/s | 1 | 7.7 s | 0.0920 / 0.0920 m/s | 0.34 mm/s | 76 g / 0.0 g |
| 6 | leg R2 arrival | 72:59:01 | 0.8952 m/s |  |  | 68.3 s | 0.8951 / 0.8956 m/s | 1.75 mm/s | 778 g / 1.1 g |
| 7 | leg R3 departure | 73:30:00 | 0.1784 m/s | 0.1784 m/s | 1 | 12.3 s | 0.1784 / 0.1774 m/s | 1.02 mm/s | 158 g / 0.1 g |
| 8 | leg R3 correction | 76:07:04 | 0.0156 m/s | 0.0156 m/s | 1 | 1.0 s | 0.0156 / 0.0156 m/s | 0.11 mm/s | 15 g / 0.0 g |
| 9 | leg R3 arrival | 76:29:30 | 0.1848 m/s |  |  | 13.4 s | 0.1848 / 0.1850 m/s | 1.06 mm/s | 163 g / 0.4 g |

Each burn as fired: its shares in body axes of the attitude it was planned in; what the pairs paid, the truth's gain summed in body axes, sum_j |g_b,j|; the trim's velocity per body axis (the pair's nominal acceleration times the trim's on-times); the angle between the attitude planned for the middle and the true attitude there; and the largest pointing error to the reference over the firing and the 200 s after it:

| Burn | Shares, body axes | Paid | Trim | Planned against true attitude | Pointing error |
|---|---|---|---|---|---|
| 1 | (-0.8866, -1.8302, 2.2824) m/s | 4.9968 m/s | (1.72, -0.32, 0.00) mm/s | 0.016 deg | 0.0597 deg |
| 2 | (0.0716, -0.0003, 0.0367) m/s | 0.1092 m/s | (0.00, 0.00, 0.00) mm/s | 0.005 deg | 0.0566 deg |
| 3 | (0.8489, 2.4599, 1.8810) m/s | 5.1870 m/s | (0.74, -0.24, 0.00) mm/s | 0.030 deg | 0.0376 deg |
| 4 | (-0.7999, 0.0037, 0.3982) m/s | 1.2030 m/s | (0.00, 0.60, 0.46) mm/s | 0.004 deg | 0.0792 deg |
| 5 | (-0.0868, -0.0046, 0.0305) m/s | 0.1215 m/s | (0.00, 0.00, 0.00) mm/s | 0.023 deg | 0.0568 deg |
| 6 | (-0.7655, 0.0053, -0.4640) m/s | 1.2353 m/s | (1.39, -0.80, -2.88) mm/s | 0.158 deg | 0.0581 deg |
| 7 | (-0.1134, 0.0024, 0.1376) m/s | 0.2520 m/s | (0.00, 0.39, 0.00) mm/s | 0.014 deg | 0.0465 deg |
| 8 | (-0.0112, -0.0019, 0.0107) m/s | 0.0239 m/s | (0.00, 0.00, 0.00) mm/s | 0.012 deg | 0.0187 deg |
| 9 | (-0.1081, 0.0018, -0.1499) m/s | 0.2591 m/s | (0.00, -0.35, 0.00) mm/s | 0.023 deg | 0.0645 deg |

Each leg: its hold point behind the client and its arrival time; the plan's design delta-V (the two Clohessy-Wiltshire impulses between points on the client's orbit, table 2.4) beside the sizes of the impulses flown and what the pairs paid for them; and, at the last cycle of its arrival burn, the servicer's distance from the hold point formed from the true client's orbit and its speed relative to it, criterion B2:

| Leg | Hold point behind | Arrival | Design delta-V | Impulses | Paid | At the end | B2 |
|---|---|---|---|---|---|---|---|
| R1 | 20,000 m | 66:27:03 | 4.1 m/s | 6.348 m/s | 10.293 m/s | 51.73 m, 3.82 mm/s (range 19,969.1 m) | 1,000 m, 0.1 m/s |
| R2 | 2,000 m | 72:59:01 | 1.8 m/s | 1.881 m/s | 2.560 m/s | 7.68 m, 2.21 mm/s (range 2,003.4 m) | 100 m, 0.02 m/s |
| R3 | 200 m | 76:29:30 | 0.36 m/s | 0.379 m/s | 0.535 m/s | 0.26 m, 1.14 mm/s (range 200.1 m) | 5 m, 0.01 m/s |

The leg burns together ask 8.608 m/s of impulses and the pairs pay 13.388 m/s for them, within the budget of 15.3 m/s; they use 8.419 kg of propellant on the translation thrusters and 19.3 g on the attitude thrusters. The two sums differ because a burn is flown in the attitude held, not turned to its impulse: each body axis's pair pays for its own component, and the components' sizes add up to more than the impulse's.

From the first leg's departure at 48:30:00 to the end of Earth pointing at 66:29:52, the largest pointing error component is 0.0593 deg, at 48:32:06.

In target pointing the largest pointing error to the reference is 1.4993 deg, at 71:44:10, 2 s after relative orbit uplink 5 at 71:44:08, before the lidar's first sample: the uplink moves the relative estimate the reference is formed from, and the wheels follow the reference's step.

Each leg burn's impulse computed again in Python from the navigated states of its plan (`python/gto_tools/reference_rendezvous.py`) differs from the flight software's by at most 2.7e-10 m/s in any component.

![The servicer's path](figures/rendezvous_path.png)

The servicer's true path relative to the client in the client's orbit frame, S against R, with the hold points and the burns marked.

![The range](figures/rendezvous_range.png)

The true range from the servicer to the client against time, on a logarithmic axis, with each burn's firing marked and the hold points' distances drawn.

## The relative navigation

The flight software's relative navigation (servicer plan, section 6.2) starts at 48:00:00 (48.000 h), with the relative orbit uplink of that instant: its estimate of the servicer's position and velocity relative to the client takes the uplink's values and its covariance the uplink's variances, and the client's orbit carried on board is the uplink's. From then on it propagates both orbits with its own model, the relative covariance with the gravity gradient at the client and a process noise, and takes the lidar's range and angles, its three alignment angles held as consider parameters, once the lidar has the client in view.

Its error, the estimate less the truth (r_s - r_c and v_s - v_c, inertial axes), beside one standard deviation of its covariance in brackets, on the line it starts and on the last line:

| Line | Position x [m] | y [m] | z [m] | Velocity x [mm/s] | y [mm/s] | z [mm/s] |
|---|---|---|---|---|---|---|
| At its start, 48:00:00 (48.000 h) | -2.08 (50.00) | -44.94 (50.00) | -27.61 (50.00) | +2.441 (2.000) | -1.411 (2.000) | -1.599 (2.000) |
| At the end, 79:37:45 (79.629 h) | +0.05 (0.02) | -0.03 (0.02) | +0.04 (0.02) | +0.073 (0.124) | -0.037 (0.127) | +0.014 (0.112) |

Over its 13612 lines, the largest ratio of an error component to its standard deviation is 3.97 (position x, y, z: 3.86, 3.53, 3.97; velocity x, y, z: 3.33, 3.68, 3.55).

Its estimate of the client's orbit, less the truth (inertial axes):

| Line | Position | Size | Velocity | Size |
|---|---|---|---|---|
| At its start | (-171.1, 67.9, -75.4) m | 199.0 m | (0.0200, -0.0157, 0.0024) m/s | 0.0256 m/s |
| At the end | (1035.8, -584.7, -541.8) m | 1307.0 m | (0.1268, -0.1036, -0.0394) m/s | 0.1684 m/s |

Over the same lines its error is at most 15011.2 m and 0.9153 m/s: each uplink's error of the client's orbit, carried forward to the next: each of the 6 relative orbit uplinks replaces the client's orbit on board, which nothing else measures.

The accelerometer's bias, averaged by the relative navigation over 2,759,709 coast cycles of the whole mission, is (-4.548, 2.644, -1.069) micro-g on the last line against the truth's (-4.282, 2.865, -1.305) micro-g (body axes): (-0.266, -0.222, 0.236) micro-g apart. The average leaves out every cycle in which a thruster or the engine was commanded; 119 of them came before the flight software had an attitude.

The lidar's first sample comes at 71:56:33 (71.942 h), the true range then 5,001 m; from then to the end the navigation counts 48,135 lidar scalars used and 0 refused.

The share of lines on which each component of the error lies within three standard deviations, and the mean of e^T P^-1 e (six for a filter consistent with its covariance):

| Span | Lines | x | y | z | vx | vy | vz | Mean e^T P^-1 e |
|---|---|---|---|---|---|---|---|---|
| From its start to the lidar's first sample | 9,503 | 100.0 % | 100.0 % | 100.0 % | 100.0 % | 100.0 % | 100.0 % | 4.51 |
| From 60 s after the lidar's first sample to the end | 4,103 | 98.9 % | 99.4 % | 88.2 % | 99.8 % | 99.7 % | 99.8 % | 8.18 |

The error's size at each rendezvous burn's plan time (on the last line at or before it), beside the root sum square of the three standard deviations:

| Burn | Plan time | Position | Velocity |
|---|---|---|---|
| 1 | 48:20:00 | 55.01 m (86.70 m) | 2.666 mm/s (3.602 mm/s) |
| 2 | 64:02:25 | 48.13 m (58.51 m) | 1.347 mm/s (3.180 mm/s) |
| 3 | 66:17:03 | 20.93 m (44.92 m) | 2.192 mm/s (2.739 mm/s) |
| 4 | 66:50:00 | 30.69 m (39.06 m) | 3.282 mm/s (2.826 mm/s) |
| 5 | 72:04:08 | 2.48 m (2.32 m) | 1.521 mm/s (1.465 mm/s) |
| 6 | 72:49:01 | 1.11 m (1.17 m) | 0.601 mm/s (0.600 mm/s) |
| 7 | 73:20:00 | 1.03 m (1.00 m) | 0.313 mm/s (0.443 mm/s) |
| 8 | 75:57:04 | 0.24 m (0.27 m) | 0.177 mm/s (0.285 mm/s) |
| 9 | 76:19:30 | 0.14 m (0.15 m) | 0.101 mm/s (0.251 mm/s) |

![The relative navigation](figures/relative_navigation.png)

The six components of the relative navigation's error with three of its standard deviations either side, position on the left and velocity on the right, from its start to the end of the run, on an axis that is linear near zero and logarithmic beyond, the lidar's first sample marked.

## The inspection hold

The relative position and attitude sensor's first sample comes at 76:23:58 (76.399 h), the true range between the centres of mass then 253.2 m. From that cycle the relative navigation takes the sensor's position of the client's docking point in the servicer's docking frame, three scalars a sample, in place of the lidar's range and angles, with the client's centre of mass against the nominal one as a second group of consider parameters (servicer plan, section 6.2); up to the join it counts 69,755 of the sensor's scalars used and 1 refused. The client's rotation filter starts on the same sample, from the attitude it measures, q_i2b q_d2c, and a rate of zero, and then takes the attitude of each sample as three scalars: 69,753 used and 0 refused.

From 10 min after the first line with a sample of that sensor (76:24:00), over 1809 lines, the rotation filter's attitude is at most 0.110 deg from the truth's and its rate at most 0.0029 deg/s (B3: 0.5 deg and 0.01 deg/s). On the last line before the join its standard deviations are (0.033, 0.033, 0.033) deg and (0.0012, 0.0012, 0.0012) deg/s.

![The client's rotation](figures/client_rotation.png)

The rotation filter's error, its attitude's rotation vector [deg] and its rate [deg/s] in the client's axes, the truth against the estimate, with three of its standard deviations either side, from its start to the join.

The docking point's position, as the flight software estimates it from the relative navigation, the rotation filter and the client's nominal centre of mass, is at most 2.6 cm from the truth's on the lines B3 judges, 72.9 % of B3's limit there (3.60 cm); on the last line before the join, 0.0 m away, its error is (0.10, -0.03, -0.07) cm beside standard deviations of (0.13, 0.13, 0.13) cm. The relative velocity is within 1.08 mm/s of the truth (B3: 2 mm/s).

![The docking point](figures/docking_point.png)

The size of the docking point's error against B3's limit, root sum square of 2 cm and 0.1 % of the distance, and each component's error in the docking frame with three standard deviations either side, from the relative position and attitude sensor's first sample to the join.

Each estimate against its covariance on the same 1809 lines, the share of lines with each component's error within three standard deviations:

| Estimate | Components | Within three standard deviations |
|---|---|---|
| The docking point's position | x, y, z (docking frame) | 99.4 %, 99.7 %, 99.7 % |
| The relative velocity of the centres of mass | x, y, z (inertial) | 99.5 %, 99.3 %, 99.5 % |
| The client's attitude and rate | three angles, three rates (client axes) | 99.9 %, 99.9 %, 99.9 %, 100.0 %, 100.0 %, 100.0 % |
| The relative position of the centres of mass | x, y, z (inertial) | 97.5 %, 98.7 %, 73.3 % |

The last row is lower because the relative position and attitude sensor sees the docking point, not the client's centre of mass: the true centre of mass lies off the nominal one the flight software uses, an offset its covariance carries as consider parameters but cannot take out, and the relative position of the centres of mass is at most 0.164 m in error here.

The position hold starts at the end of the last leg's arrival burn: its first line is 76:29:38 (76.494 h). It holds the servicer on the hold point 200 m behind the client, a reference that moves as a free orbit, with the translation thrusters in pulses (servicer plan, section 6.5), for 90.4 min to the transfer to the station's start (the figures below to then). From 10 min after its start the servicer is at most 0.150 m from the hold point formed from the true client's orbit and moves at most 1.50 mm/s relative to it (0.099 m and 0.99 mm/s on its last line).

It commands 698 pulses, a pair's counted once; the pairs fire 5.01 s, 4.71 s and 4.32 s along body x, y and z, which at the nominal thrust and specific impulse is 35.2 g, 33.1 g and 30.4 g of propellant, 98.8 g in all (the truth's propellant used over the same lines: 98.8 g). The largest wheel momentum is 2.4 % of capacity, and the true +Z axis is at most 0.040 deg from the true direction to the client's centre of mass.

![The inspection hold](figures/inspection_hold.png)

The hold: the true distance from the hold point and the true speed relative to it, each pair axis's on-time summed from the start, and the four wheels' momentum as a share of their capacity, against the time from the hold's start to its end.

## The transfer to the station and the station

At 78:00:00 (78.000 h), t_0, the flight software leaves the hold and enters synchronisation: the position control follows the station's reference in place of the hold point, same gains and same duty modulators, and the wheels follow its attitude. Frozen then, from its own estimates: the client's angular momentum direction h, the hold point 200.0 m from the client's centre of mass and 33.1 deg off the plane across h, and the station 34.75 m from it in the client's axes, the two docking planes 30 m apart.

Part 1 slides the servicer to the station's circle across h in 30 min while the attitude turns from target pointing about the line of sight by a twist of -82.7 deg, to the waiting frame whose +X lies along h. It waits there, its +Z to the client's centre of mass, until the client's docking axis comes round: the trigger comes at 78:48:08, after a wait of 1,088 s, with the docking axis 40.1 deg ahead and coming round at 0.2005 deg/s about h. Part 3 takes up the client's turn over 400.4 s, the azimuth's rate brought to the docking axis's at a constant 5.01e-04 deg/s^2, and the servicer is on station from 78:54:49, turning with the client, one turn of which is 1,791.8 s.

![The transfer to the station: the path](figures/station_path.png)

The servicer's true centre of mass from the client's, in the axes frozen at t_0: across h, along the waiting point's direction u_f and h x u_f, with the station's circle and the station's direction at the trigger and at the station's start; and along h against the time from t_0.

From t_0 to the final approach's start the centres of mass are never nearer than 34.68 m, the true +Z axis is at most 4.95 deg from the true direction from the servicer's docking point to the client's, the relative position and attitude sensor delivers a sample on every line, and the relative navigation and the rotation filter refuse 0 and 0 of that sensor's scalars. From 60 s after t_0 the attitude is at most 0.108 deg from the reference; the wheels are not unloaded on any line.

![The transfer to the station on the wheels](figures/station_attitude.png)

The true body rate's size and the four wheels' momentum as a share of their capacity against the time from t_0, the parts marked.

On station, over 180 lines, the servicer's docking point is at most 5.3 cm from its station in the truth (2.8 cm root mean square) and at most 8.6 cm as the flight software estimates it, against a limit of 10 cm; the misalignment of the two docking frames is at most 0.089 deg in the truth and 0.108 deg as estimated (limit 0.5 deg). The flight software counts the time both have been within their limits without a break. It counts one turn at 79:24:41, 1,792 s after the station's start, and sets `ready`.

The position control's own error to the reference reaches 8.9 cm on station. The reference is the station carried by the rotation filter's estimate of the client's attitude and rate, 34.7 m from the client's centre of mass, so the estimate's noise moves the reference by that lever arm, and the loop follows the part of it within its bandwidth.

From the trigger on, the position law carries an integral of its error in body axes, with an integral time of 170 s and each component held within 0.0002 m/s^2. The rotation filter's rate is off by up to 1.5e-5 rad/s, steady in the client's axes; over the station's lever arm that is a steady velocity of the reference which the proportional and rate terms alone would follow some 3 cm behind, and on station the servicer's axes are the client's, so a body-axis integral takes it out. Over the turn from 78:54:49 to 79:24:41 (180 lines) the control error in body axes has a mean of (+0.03, +0.13, +0.08) cm and a standard deviation of (2.27, 2.42, 0.89) cm; on the turn's last line the integral is (3.06e-05, 1.19e-06, 6.38e-06) m/s^2, and on station it is at most 4.69e-05 m/s^2 in any component.

From the trigger on, the wheel law also carries an integral term, a torque in body axes with an integral time of 100 s and each component held within 0.15 N m. On station the +Z pair gives the force that keeps the servicer on its circle, and its two thrusters, either side of the centre of mass, turn the servicer about body Y when their thrusts differ: a torque steady in body axes, which the law without the integral would hold with a steady misalignment. On the turn's last line the integral is (-0.0054, -0.0030, +0.0053) N m, and on station it is at most 0.0133 N m in any component.

From t_0 the three pairs fire on a common period of 2 s: a pulse shorter than a cycle starts only on the cycle that begins a period, and a pair that owes a whole cycle fires it on any cycle. A cycle with thrust costs the relative navigation the accelerometer's noise in all three axes, and minimum pulses given as the station asks would put thrust in one cycle in five. On station 5.00 % of the cycles carry thrust.

The count is made on the flight software's estimate of the docking point's error low-passed with a time constant of 20 s, with the misalignment as estimated. The estimate carries the filters' noise, some 2.6 cm root sum square, most of it at periods under a minute, which the servicer does not follow. On station the low-passed error is at most 5.9 cm.

Criterion B4, judged from the truth over the turn that ends when the flight software has counted one: the docking point at most 5.3 cm from its station (limit 10 cm), the misalignment at most 0.089 deg (limit 0.5 deg), the wheels at most 22.4 % of their capacity (limit 80 %).

From t_0 to the final approach's start, over 509 lines, the shares of lines with each component's error within three standard deviations:

| Estimate | Components | Within three standard deviations |
|---|---|---|
| The docking point | x, y, z | 99.8 %, 99.8 %, 99.0 % |
| The relative velocity | x, y, z (inertial) | 99.2 %, 99.8 %, 98.2 % |
| The rotation filter | attitude x, y, z; rate x, y, z | 100.0 %, 99.8 %, 99.8 %, 100.0 %, 100.0 %, 100.0 % |
| The relative position of the centres of mass | x, y, z (inertial) | 91.0 %, 96.1 %, 83.9 % |

The centres' share falls below the others because the true client's centre of mass lies some 2.5 standard deviations from the nominal in two axes, and at this range the covariance of the relative position is the consider part alone.

![The station](figures/station_count.png)

On station: the servicer's docking point from its station, the truth's, the estimate's and the estimate low-passed as the count uses it, against the limit; the misalignment of the two docking frames; and the time counted within both limits without a break, against one turn of the client; against the time from the station's start.

The translation thrusters' propellant of each part, from the lines' on-times at the nominal thrust and specific impulse, the pair pulses, the share of cycles with thrust, and each part's largest body rate and wheel momentum:

| Part | From | To | Propellant | Pulses | Cycles with thrust | Largest body rate | Largest wheel momentum |
|---|---|---|---|---|---|---|---|
| part 1, to the station's circle | 78:00:00 | 78:30:00 | 395.4 g | 1,655 | 4.8 % | 0.095 deg/s | 11.1 % |
| the wait | 78:30:00 | 78:48:08 | 9.8 g | 66 | 0.6 % | 0.000 deg/s | 2.8 % |
| part 3, taking up the turn | 78:48:08 | 78:54:49 | 128.0 g | 413 | 5.0 % | 0.200 deg/s | 21.6 % |
| the station, to ready | 78:54:49 | 79:24:41 | 540.2 g | 1,222 | 5.0 % | 0.205 deg/s | 22.4 % |

From t_0 to the final approach's start: 1,073.0 g.

## The final approach and contact

At 79:24:41, t_a, the cycle at which the flight software has counted one turn on station, the final approach starts: the station's reference stays the reference, with the gap between the two docking planes a function of the time from t_a (servicer plan, section 2.5). From 30 m it closes at 0.001 m/s^2 to 50 mm/s, cruises, slows over 30 s from a gap of 6.05 m to 20 mm/s at 5 m and goes on at that speed: the corners are 50, 504 and 534 s after t_a, and the gap asked reaches zero 784 s after it. The position law, its integral term, the pairs' common period and the attitude law are the station's; the mode is the final approach, on the wheels, with no unloading.

Over its 785 lines to contact the true gap is at most 1.6 cm from the gap asked. The lateral offset of the servicer's docking point from the client's docking axis is at most 2.8 cm, 9 % of B5's limit, the root sum square of 10 cm and 2 % of the gap. The attitude is at most 0.108 deg from the reference, the body rate at most 0.203 deg/s and the wheels at most 23.9 % of their capacity; the wheels are unloaded on no line. The relative position and attitude sensor delivers a sample on every line with the gap above 0.5 m, and the two filters refuse 0 of its scalars. Its last sample before contact is at a gap of 33.0 mm, 1.7 s before it; from the line after, at 12.9 mm, the docking point lies outside its cone, and both filters propagate without a sample, as the final approach gives them no lidar sample.

The lever arm from the client's centre of mass falls by the gap closed, so what the integral term holds falls with it. The position control's error in body axes (the true attitude) has a mean of (-0.55, -0.28, -0.10) cm over the cruise at 50 mm/s (454 lines) and (-0.84, +0.01, +0.19) cm over the last 100 s before contact (101 lines), z along the docking axis. From the approach's first line to contact the translation thrusters use 291 g (the truth's; 291 g from the lines' on-times at the nominal thrust and specific impulse) in 850 pair pulses.

![The final approach in the client's frame](figures/approach_path.png)

The servicer's docking point in the client's frame from the truth: across the docking axis, and the lateral offset against the gap with B5's limit and the capture condition's.

![The gap and the closing speed](figures/approach_gap.png)

The gap asked and the true gap, and the closing speed asked and the true one from the differences of the true gap between lines, against the time from t_a.

Contact comes at 79:37:45, 783.9 s after t_a: the first step at whose end the true gap is at or below zero (0.90 mm at the end of the step before, -1.09 mm at its own). The simulation judges the capture conditions of criterion B5 from the truth there:

| Condition | At contact | Limit |
|---|---|---|
| Lateral offset | 0.60 cm | at most 5 cm |
| Closing speed | 19.98 mm/s | 10 to 40 mm/s |
| Lateral speed | 0.055 mm/s | at most 10 mm/s |
| Misalignment | 0.085 deg | at most 1 deg |
| Relative rate | 0.0029 deg/s | at most 0.05 deg/s |

All five hold: the two spacecraft are joined into the stack at that step. The stack is one rigid body whose frame is the servicer's body frame, with the client's frame at the servicer's docking point and its axes parallel, the docked geometry of the plan's section 3.7; its centre of mass keeps the two centres' common position and velocity, it takes the servicer's attitude, and its rate is the one whose angular momentum, the wheels' included, is the two bodies' about their common centre of mass. The flight software has the latch signal with the samples of that step's end and flies the stack from the cycle that follows the join (the next section); its relative filters take no sample from then on and the translation thrusters do not fire.

The join computed again in Python from the contact log's two bodies, none of the simulator's sums used: the stack's mass 3,781.56 kg, its centre of mass (0.0264, 0.0264, 3.9908) m in its frame and its tensor (Ixx, Iyy, Izz) = (58,680, 29,419, 34,106) kg m^2 with products (205.6, -28.7, -17.7) kg m^2, each equal to the simulator's to the last bit. The linear momentum is (-8,033,920.097, -8,408,836.078, 6,385.780) kg m/s, a relative change through the join of 8.0e-17; the angular momentum about the common centre of mass is (63.8998, 40.7833, 140.3099) N m s, the wheels' included, a relative change of 2.2e-16 (B12: 1e-9). The stack turns at (0.19697, -0.00240, 0.02962) deg/s, beside the client's (0.19877, -0.00490, 0.02945) deg/s before the join in the same axes, 1.5 % of it apart. The kinetic energy, the wheels' left out, falls from 0.5394 J to 0.3513 J: a join that holds keeps momentum and loses energy, of the order of the relative motion's.

## Post-capture detumbling, wheel handover and Earth acquisition

From the cycle at 79:37:45 whose samples carry the latch signal, t_c, the flight software flies the stack to the end of the run. It first leaves the stack to turn freely, the stack coast (servicer plan, section 6.7), then flies the transfer's modes (detumble, inertial hold, slew, Earth pointing) with the stack's numbers (servicer plan, sections 6.1, 6.4 and 6.6): its own mass properties of the stack, the wheel loop at 0.02 rad/s, slews at up to 0.05 deg/s and 0.0001 deg/s^2; the telemetry's `captured` column says which lines are flown so. Neither relative filter takes a sample and the translation thrusters do not fire. The on-board orbit goes on as it is: its position stands for the stack's centre of mass, 2.51 m from the servicer's own at the join, far below the orbit's error.

The on-board stack is the servicer's deployed mass table at the propellant the flight software counts, read linearly between its rows, joined to the client's nominal build with the client's frame at the docking point and its axes parallel (plan, section 3.7); the flight software forms it again at t_b. Beside it the true stack the simulation formed at the join, from the contact log:

| Stack | Propellant | Mass | Centre of mass | Ixx, Iyy, Izz [kg m^2] | Ixy, Ixz, Iyz [kg m^2] |
|---|---|---|---|---|---|
| On board, at the latch | 381.555 kg | 3,781.56 kg | (0.0000, 0.0000, 3.9919) m | 58,656, 29,395, 34,102 | 0.0, 0.0, 0.0 |
| On board, at t_b | 381.477 kg | 3,781.48 kg | (0.0000, 0.0000, 3.9919) m | 58,656, 29,394, 34,102 | 0.0, 0.0, 0.0 |
| The truth, at the join |  | 3,781.56 kg | (0.0264, 0.0264, 3.9908) m | 58,680, 29,419, 34,106 | 205.6, -28.7, -17.7 |

Built a second time in Python from the scenario's component keys at the log's propellant (`python/gto_tools/reference_stack.py`), the on-board stack agrees with the log's to 4e-16 of its size in mass, centre of mass and tensor. The on-board centre of mass is 3.7 cm from the true one and its diagonal (-24, -24, -5) kg m^2 from the truth's: the client's true centre of mass and both bodies' products of inertia are not known on board, and the table's straight line between its rows departs from the build-up between them.

**The stack coast.** At t_c the mode is the stack coast (mode 0, the number of the separation coast): for 300.0 s the flight software commands nothing. No thruster fires (the 301 lines of the coast carry no on-time over the twelve attitude and twelve translation thrusters), the wheels' motors are given no torque and keep the (-23.2, +13.6, +16.1, -20.7) N m s they hold at capture (no wheel's momentum changes on any line of the coast), and the momentum unloading does not start (no line unloading). A real docking mechanism takes minutes from capture to a rigid joint, and a thruster fired in that time would load a joint not yet made; the coast stands for that time (plan, sections 6.7 and 11), and it shows the stack's own motion before any control acts on it. The attitude filter and the on-board orbit run through it. The stack turns freely with the angular momentum the two spacecraft brought to it: through 59.9 deg, its rate going from 0.1992 deg/s, (+0.1970, -0.0024, +0.0296), to 0.2004 deg/s, (+0.1964, -0.0313, +0.0248). The turn stays close to X, the axis of largest inertia of the client and of the stack, while the rate across it wanders: the free motion of a body whose turn is not exactly about a principal axis and whose wheels carry momentum. The stack's inertial angular momentum, body and wheels, changes over the coast by 0.149 N m s, the environment's torque alone (plan: at most 0.23 N m s, the environment's torque bound over 300 s). Integrated a second time in Python as a rigid body carrying wheels of fixed momentum with no external torque (`reference_stack.free_rotation`, SciPy's DOP853 from the truth on the first line after contact, with the true stack's tensor about its true centre of mass), the free rotation ends 4.5e-04 rad and 3.2e-06 rad/s from the truth: what the environment's torque turns in 300 s.

**The detumble.** At 79:42:45, t_d, the first cycle 300.0 s after t_c, the mode is detumble on the stack's tensor: the transfer's rate law about a zero rate through the attitude couples' modulators, with its dead band, their debts dropped at its start, while the wheels' motors are still given no torque. Every true rate is below 0.05 deg/s from 9.3 s after t_d on, 309.3 s after t_c (the last line at or above it 308.3 s after t_c); the rates stay below it for 30 s, and at 79:43:23, t_b, 38.4 s after t_d and 338.4 s after t_c, the detumble ends. The couples fire 116 pulses and use 78.1 g from the lines' on-times at the nominal thrust and specific impulse (78.1 g in the truth; B6: 1 kg, from capture, the coast included). At t_b the true rates are (+0.0138, -0.0134, +0.0140) deg/s and the estimated (+0.0137, -0.0137, +0.0137) deg/s: what the dead band leaves. The wheel study's flight of the same manoeuvre on its own model of the stack (its case S6, `docs/wheel_study/`), from 0.2 deg/s about X, ends its detumble in 38.6 s with 73.8 g and leaves (+0.0150, +0.0019, +0.0016) deg/s; this flight's detumble starts at (+0.1964, -0.0313, +0.0248) deg/s, takes over 38.4 s after its start with 78.1 g and leaves (+0.0138, -0.0134, +0.0140) deg/s.

![The stack coast and detumble](figures/stack_detumble.png)

The true body rates over the stack coast and the detumble, from capture to a minute after the wheels take over (a line a second to t_b); then the detumble alone, the rates and the attitude couples' on-times on each line, by seconds from t_d.

**The take-over.** At t_b the wheels take the stack over in the inertial hold on a braking ramp (plan, section 6.7): the reference starts at the estimated attitude q_b turning at the estimated rate, W = 0.0238 deg/s about the body axis (+0.578, -0.579, +0.576), and its rate falls to zero at 0.0001 deg/s^2 over T_b = 237.56 s, a turn of 2.8218 deg, W^2 / (2 a); then the reference is at rest. It starts where the stack is, so the wheels take it over without a step in the error, and asks them the smallest steady torque that stops it. Written a second time in Python from the stack log's t_b, q_b and w_b and the scenario's acceleration, the reference agrees with the flight software's on every one of the 26 lines of the hold: the attitude within 3.8e-16 rad (limit 1e-9 rad), the rate and the acceleration to the last bit (limits 1e-9 of their size, at least 1e-12 rad/s and 1e-14 rad/s^2); T_b to the last bit and the rest attitude to the last bit.

When the ramp has ended at 79:47:21 and the slew-done rule holds on the rest attitude, at 79:47:40, the flight software starts a slew to Earth pointing with the stack's limits, without a ground command (a ground command that came before Earth pointing would wait for it); the stack reaches Earth pointing at 80:42:49, 1.08 h after capture, having turned 140.4 deg.

From t_b to the first slot burn's slew at 82:50:58 the true attitude's error to the reference is at most 0.1171 deg (0.0098 deg in the hold; 0.0032 deg in the slew; 0.1171 deg in Earth pointing), the largest at 80:43:30, 41 s after the first line of Earth pointing. On that first line the error is already 0.040 deg: the Earth-pointing frame has turned on while the slew-done rule was counted. The stack arrives at rest while the frame turns at 0.0042 deg/s, and the wheel loop at 0.02 rad/s takes that rate up with the error growing to the largest; from 10 min into Earth pointing it is at most 0.0069 deg. The wheels' attitude torque is scaled down to what the motors give on no cycle. The fullest wheel from capture to the end of the run is wheel 3, at 34.2 % of its capacity at 108:16:40 (B7: 80 %); then the wheels hold (+0.7, -4.6, -21.2, -15.9) N m s. From capture to the end of the run the momentum is unloaded on no line, and from t_b to the first slot burn's slew at 82:50:58 the stack uses 0.0 g of propellant.

In Earth pointing, on the 439 lines from capture + 2 h to the first slot burn's slew at 82:50:58, the true attitude is at most (0.0019, 0.0027, 0.0020) deg per axis from the Earth-pointing frame formed from the stack's true position and velocity (B7: 0.1 deg), and at most 0.0026 deg in a component from the flight software's own reference, the frame it forms from its on-board orbit; the difference between the two is the on-board orbit's error. The orbit is uplinked at 81:00:00 (81.0 h): on the line before it the reference is 0.0080 deg from the frame of the true orbit and on its line 0.0006 deg, a step of 0.0080 deg in the reference. The orbit is uplinked at 82:00:00 (82.0 h): on the line before it the reference is 0.0005 deg from the frame of the true orbit and on its line 0.0003 deg, a step of 0.0007 deg in the reference.

![The stack on the wheels](figures/stack_pointing.png)

From t_b to the first slot burn's slew at 82:50:58: the size of the attitude's error to the reference (log scale), the four wheels against B7's 80 %, and from the first line in Earth pointing each component of the error to the Earth-pointing frame of the true orbit, B7's 0.1 deg drawn from capture + 2 h.

**The angular momentum's book.** Over the stack coast and the detumble the stack's inertial angular momentum, body and wheels, changes by (-86.743, -47.861, -158.588) N m s from the join to t_b; the attitude thrusters' angular impulse formed in Python from the 342 lines' on-times, the thrusters' positions and directions and the true stack's centre of mass is (-86.753, -47.890, -158.752) N m s, 0.166 N m s apart (0.09 % of its size), the gravity gradient and the solar radiation making the rest. From t_b to the first slot burn's slew at 82:50:58, with no unloading, it changes by at most 1.688 N m s, and by at most 5.24e-4 N m times the time elapsed from t_b on any line: the environment's torques alone, the wheels exchanging momentum with the body. Their bound for this stack (`reference_stack.environment_torque_bound`, the plan's section 3.8) is 7.67e-4 N m: the radiation force on the two spacecraft's areas with the Sun at its nearest, 8.39e-4 N, times the 0.636 m from the true centre of mass to the centre of pressure, 5.34e-4 N m, plus the gravity gradient at the smallest radius of these lines, 42,154.8 km, 2.34e-4 N m. The torque is largest with the Sun square to the stack's long axis, along which the centre of pressure lies from the centre of mass, and with that axis 45 deg from the radius, between the axes of the largest and the smallest moments of inertia.

## GEO longitude relocation

From T0 + 82.0 h the ground moves the stack 2.0 deg east in geostationary orbit (servicer plan, sections 2.6 and 6.8) with two burns of the +Z translation pair, each commanded with an orbit uplink in the same cycle: the first against the velocity to a lower, faster drift orbit, the second along it, at the same place a drift later, back to the geostationary radius. The flight software plans each burn on board when the command arrives: from the on-board orbit it coasts its own model (point-mass gravity and J2) to the burn's middle t_m, takes the thrust direction d along or against the velocity there, and finds the duration T whose burn, centred on t_m with the pair's 2 F along d and the mass falling, leaves the semi-major axis a_T asked, by the secant method from the impulsive guess.

| Burn | Command | Sense | a_0 to a_T | Middle | Ignition | Duration | Delta-V | Steps, residual |
|---|---|---|---|---|---|---|---|---|
| 1 | 82:00:00 | against v | 42,166.520 to 42,010.00 km | 84:00:00 | 83:50:58 | 1,083.09 s | 5.7342 m/s | 2, 2e-12 |
| 2 | 106:30:00 | along v | 42,007.976 to 42,164.99 km | 107:48:06 | 107:39:04 | 1,084.29 s | 5.7528 m/s | 2, -2e-12 |

The plans made again in Python (`python/gto_tools/reference_slot.py`: its own J2 model integrated by an eighth-order adaptive method, its own root finding) from the slot log's orbit, mass and command give durations within 5e-10 of the flight software's and directions within 8e-14 rad; flown by that model, the logged plans leave a_T to 2e-12 of itself.

**The sequence.** At 60 min before each ignition the stack slews from Earth pointing to the burn attitude, +Z along d and +Y along the negative orbit normal, with the stack's slew limits, and holds it on the wheels. At the ignition the pair fires whole cycles and the attitude couples hold the burn attitude by the transfer's burn law (its integral of the attitude error from the ignition) with the stack's tensor, at 0.1 rad/s and an integral time of 20 s; the wheels take the null-space term alone. The flight software sums the accelerometer's samples, less the coast average's bias, in inertial axes from the ignition, and cuts the burn off when the sum along d reaches the plan's delta-V, the last pulse by the translation burn's pulse rule. At the cut-off cycle the wheels take the stack over on a braking ramp, as after the detumble, then slew it back to Earth pointing without a ground command. In the stack configuration the on-board orbit counts a cycle as thrust above 0.0025 m/s^2.

| Burn | Slew starts | Slew | Burn hold | Ignition | Cut-off | Slew to the Earth | Earth pointing | After the cut-off |
|---|---|---|---|---|---|---|---|---|
| 1 | 82:50:58 | 107.3 deg | 83:35:20 | 83:50:58 | 84:09:02 | 84:09:18 | 84:44:07 | 0.58 h |
| 2 | 106:39:04 | 72.7 deg | 107:11:50 | 107:39:04 | 107:57:08 | 107:57:25 | 108:40:15 | 0.72 h |

Times are those of the telemetry's lines (a line a second from 300 s before each ignition to 60 s after its cut-off, a line every 10 s in the slews and holds); ignition and cut-off are the pair's, from its on-times. The take-overs' braking ramps start from 0.0005 deg/s (5.21 s) after burn 1 and 0.0006 deg/s (6.37 s) after burn 2: what the burn law leaves at the cut-off.

**The firing.** The delta-V measured on board along d at the cut-off, and across it; the delta-V formed in Python from the lines' on-times of the pair, its true thrust and the true mass (`reference_slot.pair_delta_v`); the pair's on-time; the true propellant of the pair, beside the rocket equation's for the plan's delta-V at the nominal specific impulse, and of the attitude couples; and B8's two angles, the true attitude to the burn attitude over the 300 s before the ignition and the true +Z to d from 30 s after it to the cut-off:

| Burn | Measured along d | Across d | From the lines (to the plan) | Pair's on-time | Pair's propellant (rocket equation) | Couples' propellant | Burn attitude (B8) | +Z to d (B8) |
|---|---|---|---|---|---|---|---|---|
| 1 | 5.73418 m/s | 10.42 mm/s | 5.73751 m/s (+0.058 %) | 1,083.66 s | 7.621 kg (7.617 kg) | 0.424 kg | 0.0034 deg | 0.050 deg |
| 2 | 5.75285 m/s | 2.39 mm/s | 5.75157 m/s (-0.021 %) | 1,084.00 s | 7.623 kg (7.625 kg) | 0.427 kg | 0.0029 deg | 0.050 deg |

![The slot burns](figures/slot_burns.png)

For each burn, from 300 s before its ignition to 60 s after its cut-off: the true attitude's angle to the burn attitude, the true +Z's angle to d, and the attitude couples' on-time on each line by the axis of their couples. The pair's line of thrust does not pass through the stack's true centre of mass, and the couples hold the attitude against that torque through the burn.

**The move.** 60 s after the first cut-off the true osculating orbit has a semi-major axis of 42,007.467 km and an eccentricity of 0.00374, drifting east at 2.022 deg a day. On B9's line, 107:58:08, 60 s after the second cut-off, the true mean longitude less the Greenwich mean sidereal angle is 2.0196 deg east of that at 82:00:00 (B9: 2.0 +/- 0.05 deg), the semi-major axis 42,164.596 km (B9: within 2 km of 42,164.17 km) and the eccentricity 2.5e-04 (B9: 0.001). The mean longitude is formed from equinoctial elements, and again from the classical elements in `reference_slot.py` to the same value.

The on-board orbit takes the accelerometer's samples over a burn as they come, the bias with them, and carries the error to the next uplink: in Earth pointing the reference, the frame of the on-board orbit, stands 0.0005 deg from the frame of the true orbit on the line before the uplink at 82:00:00, 0.0003 deg on its line; 0.0257 deg from the frame of the true orbit on the line before the uplink at 106:30:00, 0.0009 deg on its line; on the last line before the day at the slot, 0.0019 deg.

![The slot move](figures/slot_orbit.png)

From T0 + 82.0 h to the end of the mission: the true mean longitude's change, east positive, and the true osculating semi-major axis, the two burns shaded, with B9's limits at its line.

From T0 + 82.0 h to the day at the slot, 110:00:00, the fullest wheel is at 34.2 % of its capacity, the momentum is unloaded on no line, and the stack uses 16.095 kg of propellant, 15.244 kg of it the pair's and 0.851 kg the couples' in the burns. The first burn's plan is made 1.85 h before its ignition.

## One revolution at the new longitude

The move done, the mission goes on for one more revolution (servicer plan, section 2.6): the stack as it works from then on, at its new slot, pointing at the Earth on its wheels. The ground uplinks the orbit at 110:00:00, after the second slot burn, and the day at the slot is counted from that uplink's line to the end of the mission at 134:00:00, 24.0 h and 8,641 lines, of which 8,641 are in Earth pointing. The wheels alone hold the attitude: the thrusters fire for 0.0 s in the day, the stack uses 0.000 kg of propellant, and the momentum is unloaded on no line.

**The pointing.** On every line of the day the true attitude is within 0.0041, 0.0272 and 0.0031 deg about x, y and z of the Earth-pointing frame of the true orbit (+Z along -r, +Y along -(r x v), B10's quantity), 0.0272 deg at most, and within 0.0047 deg per axis of the flight software's own reference. That reference is the frame of the on-board orbit, propagated from the uplink with point-mass gravity and J2 (servicer plan, section 6.2): it stands 0.0003 deg from the frame of the true orbit on the uplink's line and 0.0235 deg on the last line (0.0253 deg at most), as the forces the on-board model leaves out, the Sun's and the Moon's pull and the radiation pressure, move the true orbit away from it. Most of the error to the true orbit's frame over the day is that difference. B10, judged on the day's last hour, reads 0.0269 deg (limit 0.1 deg).

**The wheels and the torques.** The fullest wheel in the day holds 25.4 % of its capacity. Over each ten minutes the wheels' torques reach 1.35 mN m at most and the environment's, the change of the stack's total angular momentum, body and wheels, which the wheels cannot change, 0.515 mN m in size. That torque moves the stack's angular momentum by up to 9.32 N m s from its value on the day's first line (117:14:00) and leaves 1.61 N m s after the revolution: in Earth pointing the gravity gradient and the radiation pressure turn with the stack once a revolution, and most of what they give on one side of the orbit they take back on the other.

**The Earth's shadow.** The stack passes through the Earth's shadow once in the day: from 128:56:30 to 129:49:38, 53.1 min, the truth's cylindrical shadow (behind the Earth and nearer the Sun line than the Earth's radius) on the true position, each wall placed between two lines where the distance from the Sun line, interpolated, equals the Earth's radius. For a circular orbit the closed form is 2 acos(cos rho / cos delta) / n, with rho = asin(R_E / r) = 8.702 deg, the Sun -5.63 deg from the orbit's plane at the passage's middle and n the mean motion: 53.0 min, +0.22 % from the flight's. In the shadow the radiation pressure's torque is gone, which the environment's torque shows.

![A day at the slot](figures/slot_day.png)

From the day's first line to the end: the error of the true attitude to the Earth-pointing frame of the true orbit per axis, the wheels' momenta as shares of their capacity, and the environment's torque in body axes, the change of the stack's total angular momentum over each ten minutes; the passage through the Earth's shadow shaded.

## Figures

### The transfer

![The transfer](figures/orbit_transfer.png)

The orbit from separation to the end, coast arcs in blue from light (the transfer orbit) to dark (the final orbit), burns in orange. The apogee burns (1, 3, 4) all fire at the apogee, which stays at the geostationary radius while the perigee rises to it; the trim (burn 2) fires at the perigee. Edge-on, the plane turns down to the equator.

### The orbital elements

![The orbital elements](figures/orbit_elements.png)

The perigee rises from 250 km to 35,775 km of altitude in steps, one per apogee burn, and the inclination falls from 27.00 deg to 0.0567 deg.

### The modes

![The modes](figures/mode_timeline.png)

The modes in order: coast, detumble on thrusters, attitude acquisition, the slew to cruise, then for each burn a slew to the burn attitude, a hold, the burn and the slew back, then Earth pointing, then a slew to target pointing and target pointing, in which the rendezvous burns are flown without a mode of their own, then synchronisation and the final approach, and from the capture the stack coast (the coast's mode, nothing commanded), the stack's detumble, inertial hold, slew and Earth pointing. The perigee trim's burn mode lasts 8.9 s and is drawn wider than it is.

### Separation and detumble

![Separation and detumble](figures/separation_tumble.png)

The thrusters are enabled 60 s after separation; the rates fall below 0.05 deg/s 13 s later (A1), and detumble ends after they have stayed there for 30 s. The couples fire 140 pulses in the first 180 s. At 163 s the star tracker has not locked, 60 s after detumble ends, so attitude acquisition starts its search turn about body Y at 0.3 deg/s (plan, section 6.1).

### Attitude knowledge

![Attitude knowledge](figures/attitude_knowledge.png)

The components of the estimate's error lie inside the filter's three-sigma band on 99.7 % of the samples (each component at each line). Where the star tracker has tracked for 5 min the largest component is 8.7 arcsec (A2: 72 arcsec). The star tracker does not track for 0.12 h in all, shaded; there the band widens on the gyro alone.

### Pointing on the wheels

![Pointing on the wheels](figures/pointing.png)

In cruise, from 120 s after each entry, the largest pointing error component is 0.0027 deg (A3: 0.05 deg); in the slews the largest error to the moving reference is 0.0899 deg. In cruise body +Y stays within 0.0034 deg of the Sun.

### The burns

![The burns](figures/burns.png)

The thrust axis leaves the axis commanded by at most 0.23 deg in the first 30 s of a burn, when the engine's misalignment torque first acts, and by at most 0.027 deg after (A5). The velocity still to be gained falls to zero at the cut-off; the couples' duty shows the work of holding the attitude against the engine.

### Wheels and propellant

![Wheels and propellant](figures/wheels_and_propellant.png)

The largest wheel momentum is 7.6 % of capacity (A4: 80 %). Of the 1,408.5 kg of propellant used (A7: 1,440 kg), 1,408.5 kg is used in the burns and 0.05 kg outside them.

### The deployment of the wings

![The deployment of the wings](figures/deployment.png)

The pointing error and the wheels from 10 min before the deployment at 47.000 h to an hour after it. The deployed wheel loop is slower; from 60 s after the deployment to 48:30:00 the largest pointing error component is 0.0326 deg. Beneath, when each star tracker head tracks over the whole mission.

## Independent verification

- The verdict (`python/gto_tools/verdict.py`) recomputes every criterion in Python from the true columns of the telemetry, with its own quaternion arithmetic, Sun model and orbital elements; it does not read the simulator's error columns. A2 counts the star tracker as tracking when either head tracks.
- The servicer's mass properties, stowed and deployed, built up a second time in numpy (`python/gto_tools/mass_model.py`) and compared with the simulator's (`gto_sim mass`), with the plan's table of section 3.2 and with the wheel study's model of the servicer: `python3 -m pytest python/tests/test_mass_properties.py`.
- The deployment against the conservation of angular momentum, and the mass table against the plan, in the C++ unit tests: `make -C cpp test`.
- The attached leg flown a second time in Python from the plan's controls, with SciPy's DOP853 and the Python reference forces with the thrust and the mass flow added (`python/gto_tools/injection_check.py`), its state at T0 against the simulator's; the first guess for the transfer plan's target orbit against the servicer plan's table 2.1: `python3 -m pytest python/tests/test_injection.py`.
- The burn against the rocket equation (the velocity gained and the propellant burnt), the plan's convergence, the parking orbit's radius, the solution against a reference solution with zonal gravity only, and the plan for aims moved by three times their one-sigma dispersion, in the C++ unit tests: `make -C cpp test`.
- The client written a second time in Python (`python/gto_tools/reference_client.py`): its mass properties against the simulator's and the wheel study's model of the client; its rotation without torques against SciPy's DOP853; its rotation with its torques to T0 + 72 h, and its orbit and the servicer's from the placement, against the Python references; the relative state of the telemetry recomputed from the inertial columns; and the numbers of this section against the telemetry: `python3 -m pytest python/tests/test_client.py`.
- The translation thrusters in the Python six-degree-of-freedom reference against the simulator: `python3 -m pytest python/tests/test_sixdof_crosscheck.py`.
- The client's mass properties against the plan's table 3.6, its rotation's conservation of angular momentum and energy, its step against the servicer's own propagator, the relative motion against the Clohessy-Wiltshire closed form, the placement, the docking geometry, each translation pair's force and torque and the rocket equation, and the relative sensors' statistics, periods and limits, in the C++ unit tests: `make -C cpp test`.
- The relative navigation written a second time in Python (`python/gto_tools/reference_relative_filter.py`: SciPy's matrix exponential for the transition, Van Loan's process noise, the augmented covariance in Joseph's form for every update, its own Runge-Kutta step of point mass and J2) replays every cycle's inputs of the bench `gto_sim relnav` (two orbits of the truth, three relative uplinks, the lidar from the first hour on and two burns) and is compared with the simulator on every line; the bench's normalised errors for ten seeds recomputed in numpy: `python3 -m pytest python/tests/test_relative_navigation.py`.
- The covariance's propagation against a transition matrix by central differences of the on-board orbit model, the uplink's update, each lidar scalar against the augmented Joseph form, the accelerometer's average, and on the bench over 50 seeds with drawn lidar misalignments the normalised error's mean, each component's share inside three standard deviations and the error once the lidar has been in use five minutes, in the C++ unit tests: `make -C cpp test`.
- The rendezvous guidance written a second time in Python (`python/gto_tools/reference_rendezvous.py`: SciPy's DOP853 on point mass and J2, the hold point by integration back in time, Newton's method from zero with the transition matrix of the variational equations) recomputes each leg burn's impulse from the navigated states the rendezvous burn log records; burns commanded from the ground fly the burn and the momentum hold with a pair's thrusts 6 % apart; the truth's velocity gain and the propellant of each leg burn against the impulse and the rocket equation; the relative navigation against its covariance in two spans; the line of sight to the client in target pointing; each leg burn's planned attitude against the truth's at its middle, and its trim against its shares: `python3 -m pytest python/tests/test_rendezvous.py`.
- The hold point against its closed form on a circular orbit, the Clohessy-Wiltshire guess against the plan's design impulses, the targeting in a world that is the on-board model itself, the target-pointing reference against differences and against the bench's attitude, and a burn's shares and starts, the pulse rule, a main firing, the trim and the timeout on given numbers, in the C++ unit tests: `make -C cpp test`.
- The relative navigation with the relative position and attitude sensor and the client's rotation filter written a second time in Python (`python/gto_tools/reference_relative_filter.py`, with the docking point's three scalars and the client's centre of mass as a second group of consider parameters in its 12 x 12 augmented covariance; `python/gto_tools/reference_client_rotation.py`, with its own quaternion arithmetic and Joseph's form on full matrices) replay the mission's navigation input log, every cycle of a window that holds that sensor's first sample, from the snapshot of the cycle before it, and are compared with the simulator on every line; the Python rotation filter on its own torque-free truth (SciPy's DOP853) over 20 seeds; the hold's distance from its hold point and speed relative to it, its propellant, the wheels and the pointing, and each estimate's share of lines within three standard deviations: `python3 -m pytest python/tests/test_proximity.py`.
- The rotation filter's transition matrix against central differences of its own propagation, the rotation filter over 20 seeds on a torque-free client, one update on a sample of the relative position and attitude sensor against the augmented Joseph form on a 12 x 12 matrix, the position law and the duty modulators on given numbers, in the C++ unit tests: `make -C cpp test`.
- The station's reference written a second time in Python (`python/gto_tools/reference_station.py`, scalar arithmetic in the C++'s order) from each line's estimates and frozen values, against the flight software's on every line from the transfer's start; the distance between the centres of mass, the angle to the client's docking point and the relative position and attitude sensor's samples; `ready` within 120 s of one turn after the station's start; the wheels, the propellant to `ready`, each estimate against its covariance, the attitude error from the transfer's start, the position control's mean error in body axes over the turn and the share of cycles with thrust on station: `python3 -m pytest python/tests/test_station.py`.
- The reference alone on 200 random clients that turn free of torque: its joins, body Z along the line to the client, its rates on station against their closed forms and the largest rate, torque, momentum and acceleration it asks; the trigger and the count on given numbers; the position law's integral term on a point mass under a disturbance fixed in a turning body, the pairs' common period on constant duties, and the count's low-pass on steps of the error, in the C++ unit tests: `make -C cpp test`.
- The final approach's gap and reference written a second time in Python (`python/gto_tools/reference_station.py`) against the flight software's on every line from t_a to contact; the join written a second time (`python/gto_tools/reference_join.py`: the stack's mass properties by the parallel-axis theorem, both momenta from the contact log's two bodies and from the stack after it); the contact's time and its five values, the lateral offset, the wheels, the attitude, the relative position and attitude sensor's samples and the propellant of the approach and each estimate against its covariance: `python3 -m pytest python/tests/test_contact.py`.
- The gap's values, corners and continuity, the approach's reference on 50 random clients against its analytic forms, the capture conditions on constructed states each just inside and just outside its limit, the join on constructed bodies (both momenta, and a pair turning together that must turn on as one) and the latch, in the C++ unit tests: `make -C cpp test`.
- The stack written a second time in Python (`python/gto_tools/reference_stack.py`): the on-board stack from the component keys against the stack log; the braking reference against the flight software's on every line of the hold; the stack coast's free rotation integrated again by DOP853 from the truth after contact, with the true stack's tensor and the wheels' momenta held, against the truth at the detumble's start; and the angular momentum's book, the stack's true angular momentum over the coast and against the attitude thrusters' impulse formed from the lines' on-times, the thrusters' geometry and the true centre of mass. With them the coast's silence (no on-time, no wheel change, no unloading), the detumble's rates, time and propellant, the attitude error, the wheels and the time to Earth pointing: `python3 -m pytest python/tests/test_stack.py`.
- The on-board stack against the plan's table 3.7 and against the truth's join of the same bodies, the braking ramp (continuity at its start and end, the angle turned, the rest attitude), the mode sequence from the latch through the stack coast to Earth pointing with a ground command that waits, the coast of 0 s and the separation coast, and the flight software at the latch (nothing commanded in the coast, the detumble at its end), in the C++ unit tests: `make -C cpp test`.
- The slot move written a second time in Python (`python/gto_tools/reference_slot.py`): each burn's plan from the slot log's on-board orbit, mass and command, with its own J2 model integrated by an eighth-order adaptive method and its own root finding, and the logged plan flown by that model; the mean longitude from the classical elements against the verdict's from equinoctial ones; each burn's delta-V from the pair's on-times, true thrust and true mass. With them B8 to B11, the burns' propellant against the rocket equation, the times to Earth pointing, the wheels and each take-over's braking reference: `python3 -m pytest python/tests/test_slot.py`.
- The slot burn's plan against numbers from that separate propagation, a command of the wrong sense and one that does not converge, the cut-off rule on given samples, the mode sequence from Earth pointing through the burn to Earth pointing again, and a flight with commands before the latch, of the wrong sense and in the stack's slew to the Earth, in the C++ unit tests: `make -C cpp test`.
- The stack's two loops built again by the same Simulink scripts from cases of this mission's flight (`python/gto_tools/simulink_cases.py`): the docked stack's 107.3 deg slew on the wheels from Earth pointing to the first slot burn's attitude, with the environment's torque the C++ run measured, and the first 300 s of the first slot burn on the couples with the +Z pair's torque in the engine's place, flown from the C++'s state and compared with the C++ (the figure below). S5: the two attitudes at most 0.0023 deg apart (limit 0.01) and the wheel momenta within 0.0249 N m s (0.1) on 632 lines; S6: over the 300 s before the ignition the attitude within 0.0021 deg of the burn attitude (0.05) and every rate at most 1.4e-07 deg/s (0.001); S7: the angles of +Z to d at most 0.0012 deg apart (0.005) on 3,001 lines, the largest in the first 60 s 0.0539 deg in Simulink and 0.0534 deg in the C++, from 120 s at most 0.0006 and 0.0012 deg (0.005); S8: the wheel loop with the wings deployed and on the stack and the stack burn loop, on each principal axis, gain margins of at least 39.5 dB (6) and phase margins of at least 66.2 deg (30), the stack burn loop's gain-reduction margin -17.5 dB (at most -6). `simulink/run_simulink_checks.m` in MATLAB, and `python3 -m pytest python/tests/test_simulink_comparison.py` against a fresh C++ run.
- The day at the slot: every line in Earth pointing; the error of the true attitude to the frame formed from the true position and velocity, with the test's own quaternion arithmetic, on every line against the report's; the wheels; and the passage through the Earth's shadow against the closed form for a circular orbit, 2 acos(cos rho / cos delta) / n: `python3 -m pytest python/tests/test_slot.py`.
- This report, the criteria A1 to A8 on the servicer's transfer and B1 on the injection, B2 at the hold points and B3 on the lidar and the relative position and attitude sensor, B4 on station, B5 and B12 at contact and the join, B6 and B7 on the stack, B8 to B11 on the slot move and the day at the slot, Earth pointing after the deployment, the second head in Earth pointing, attitude knowledge with the first head switched off, and the relative navigation's error within three standard deviations on every line of its first half hour, its client's orbit then and the accelerometer's bias, the rendezvous's three hold points and the delta-V of its leg burns: `python3 -m pytest python/tests/test_servicer_transfer.py`.

![The stack's control loops in Simulink against the C++](figures/stack_simulink_comparison.png)

## Model fidelity and scope limitations

- Before separation the stage and the servicer are one point mass, the stage's attitude is held by it and not simulated, and its thrust keeps one direction in inertial space. The burn is planned once, before the run, on the simulation's own forces, so it reaches its aim to the solver's tolerance; a launcher's real injection error enters only as the error of the aim (servicer plan, section 8).
- The client is one rigid body with fixed errors in its centre of mass and its products of inertia; it carries no propellant that moves and no wing that bends. The relative sensors are error models of their class: white noise of a fixed size and, for the lidar, a fixed misalignment.
- The accelerometer's bias is constant, so its average is not tested against a bias that drifts (servicer plan, section 11).
- Every translation thruster gives its nominal thrust in this flight, so the attitude couples' momentum hold has little to do here; it is flown against a pair whose two thrusts are 6 % apart by the tests named above. The run ends a day after the move to the new slot, the stack pointing at the Earth there.
- The docking mechanism's pull-in is not flown: the join places the client in the docked geometry, taking out the lateral offset and the misalignment left at contact, in one step (servicer plan, section 5.6). Contact is one instant of the truth, with no contact force, no rebound and no latching time; the stack coast's 300 s, in which the flight software commands nothing, stand for the time a mechanism takes to make the joint rigid (servicer plan, sections 6.7 and 11).
- The stack's place at the new slot is not kept (servicer plan, section 11): no station-keeping burn is made, and over the day at the slot the stack moves with what the two slot burns leave, the orbit's eccentricity, which swings its longitude once a revolution, and the drift of its semi-major axis.
- The stack is one rigid body: the docking interface does not bend, and the client's propellant does not move. On board, the stack's mass properties are the servicer's table and the client's nominal build; the client's true centre of mass and both bodies' products of inertia are not estimated.
- One run with one seed (20270301) and the fixed errors of the nominal mission. Criterion A9, 100 dispersed missions with every criterion met, belongs to the Monte Carlo campaign and is not judged by one run.
- The Earth turns by sidereal time only, and the Sun and Moon come from low-precision series (about 0.01 and 0.3 deg). The burns are planned from the navigated orbit, which absorbs both.
- Gravity has zonal terms only, J2 to J4. The tesseral terms that drive station keeping act over weeks; station acquisition and station keeping are outside the mission.
- The propellant is rigid (no slosh) and so are the wings: they deploy in one step and have no bending modes, which the deployed wheel loop's lower natural frequency is meant to stay below (servicer plan, section 11). Slosh is a real driver of thruster activity in a burn.
- Thruster pulses are rectangular and the six couples are ideal: firing them does not push the orbit.
- Two star tracker heads, each with its own exclusion cones: where neither tracks, the filter runs on the gyro alone.
- The orbit knowledge is a model of the ground's answer, the true orbit plus an error, not an orbit determination.
- The perigee trim sets the apogee's radius once; what the Sun and the Moon do to it over the next day stays in the final orbit as an eccentricity of the order of 1e-4.

## Run record

| Item | Value |
|---|---|
| Command | `python3 python/run_mission.py config/servicer_mission.txt --docs` |
| Scenario file | `config/servicer_mission.txt` |
| Overrides | none |
| Output settings of the runs | mission: `output_interval_s=10`, `burn_output_interval_s=1`, `burn_log=burns.csv`; first two hours `output_interval_s=1`; first three minutes `output_interval_s=0.1`; tumble `gravity_gradient_torque=false`, `aero_torque=false`, `solar_torque=false`, `open_loop_count=0`, `duration_s=3600`, `output_interval_s=60`; the attached leg every `injection_output_interval_s`, beside the mission's telemetry |
| Seed | 20270301 |
| Python and packages | Python 3.10.9, numpy 1.25.2, scipy 1.15.3, matplotlib 3.8.2 |
| Compiler | Apple clang version 16.0.0 (clang-1600.0.26.6); flags -std=c++17 -O2 -Wall -Wextra -Wpedantic -Werror -ffp-contract=off |
| Machine | Apple M1, 8 GB |
| Run time | flying the 134 h mission took 22.0 s; the whole command, the short runs and the figures included, 42 s |
