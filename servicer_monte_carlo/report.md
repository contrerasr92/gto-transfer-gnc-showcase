# Monte Carlo campaign of the servicing mission: 100 dispersed missions

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

Criterion B13 asks that A1 to A7 and B1 to B11 be met in every one of 100 missions flown with the dispersions of the servicer plan's section 8; they are all met in 92 of the 100. B13 is missed: B3 in 6 cases and B4 in 2 cases.

## Results by criterion

Each case is judged as the servicer's mission report judges the nominal mission (`python/gto_tools/verdict.py`), from the true columns of its telemetry and its logs. One row per value a criterion measures; the statistics are over the 100 cases, the worst value is the one with the largest share of its limit (1 at the limit, whichever side the limit is on); a case whose run never comes to a value counts among the cases outside.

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
| B2 | H1: distance from the hold point [m] | at most 1,000 m | 59.8 | 157 | 82 | 15.7 % | 0 |
| B2 | H1: speed relative to the hold point [mm/s] | at most 100 mm/s | 3.18 | 9.24 | 48 | 9.2 % | 0 |
| B2 | H2: distance from the hold point [m] | at most 100 m | 5.62 | 11.7 | 1 | 11.7 % | 0 |
| B2 | H2: speed relative to the hold point [mm/s] | at most 20 mm/s | 1.32 | 2.87 | 38 | 14.3 % | 0 |
| B2 | H3: distance from the hold point [m] | at most 5 m | 0.417 | 0.865 | 97 | 17.3 % | 0 |
| B2 | H3: speed relative to the hold point [mm/s] | at most 10 mm/s | 0.546 | 1.28 | 61 | 12.8 % | 0 |
| B3 | lidar: position error, share of its limit [%] | at most 100 % | 6.11 | 8.81 | 13 | 8.8 % | 0 |
| B3 | lidar: velocity error [mm/s] | at most 5 mm/s | 1.94 | 3.72 | 1 | 74.4 % | 0 |
| B3 | position and attitude sensor: docking point error, share of its limit [%] | at most 100 % | 83.0 | 110 | 99 | 110.2 % | 6 |
| B3 | position and attitude sensor: velocity error [mm/s] | at most 2 mm/s | 0.902 | 1.24 | 82 | 61.9 % | 0 |
| B3 | position and attitude sensor: client's attitude error [deg] | at most 0.5 deg | 0.119 | 0.150 | 66 | 30.1 % | 0 |
| B3 | position and attitude sensor: client's rate error [deg/s] | at most 0.01 deg/s | 0.00262 | 0.00482 | 66 | 48.2 % | 0 |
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
| B6 | time from capture to every rate below 0.05 deg/s [s] | at most 600 s | 310 | 315 | 83 | 52.5 % | 0 |
| B6 | attitude thrusters' propellant to the take-over [kg] | at most 1 kg | 0.0837 | 0.126 | 26 | 12.6 % | 0 |
| B7 | Earth pointing error, largest component [deg] | at most 0.1 deg | 0.00219 | 0.00296 | 72 | 3.0 % | 0 |
| B7 | largest wheel momentum from capture [% of capacity] | at most 80 % of capacity | 37.6 | 60.1 | 68 | 75.1 % | 0 |
| B8 | slot burn 1: burn attitude error before ignition [deg] | at most 0.1 deg | 0.00293 | 0.00487 | 54 | 4.9 % | 0 |
| B8 | slot burn 1: thrust axis error [deg] | at most 1 deg | 0.0246 | 0.108 | 79 | 10.8 % | 0 |
| B8 | slot burn 2: burn attitude error before ignition [deg] | at most 0.1 deg | 0.00287 | 0.00389 | 73 | 3.9 % | 0 |
| B8 | slot burn 2: thrust axis error [deg] | at most 1 deg | 0.0241 | 0.109 | 79 | 10.9 % | 0 |
| B9 | mean longitude gained [deg] | 2.0 +/- 0.05 deg | 2.0007 | 1.9749 | 42 | 50.2 % | 0 |
| B9 | semi-major axis [km] | 42,164.17 +/- 2 km | 42,164.14 | 42,162.66 | 81 | 75.6 % | 0 |
| B9 | eccentricity | at most 0.001 | 1.99e-04 | 4.42e-04 | 82 | 44.2 % | 0 |
| B10 | Earth pointing error over the last hour, largest component [deg] | at most 0.1 deg | 0.0245 | 0.0411 | 100 | 41.1 % | 0 |
| B11 | propellant from T0 + 48 h [kg] | at most 45 kg | 24.9 | 28.7 | 75 | 63.7 % | 0 |
| B12 | linear momentum through the join, relative change | at most 1e-09 | 8.04e-17 | 2.24e-16 | 91 | 0.0 % | 0 |
| B12 | angular momentum through the join, relative change | at most 1e-09 | 3.14e-16 | 9.63e-16 | 4 | 0.0 % | 0 |
| B12 | client's quaternion norm error | below 1e-09 | 4.44e-16 | 4.44e-16 | 1 | 0.0 % | 0 |

Cases meeting each criterion, of 100: A1 100, A2 100, A3 100, A4 100, A5 100, A6 100, A7 100, A8 100, B1 100, B2 100, B3 94, B4 98, B5 100, B6 100, B7 100, B8 100, B9 100, B10 100, B11 100, B12 100. A8 and B12, numerical health, are judged on each case too and are not part of B13.

Each mission ends with a day at the new slot, one revolution pointing at the Earth on the wheels from the orbit uplink at T0 + 110.0 h to the end at T0 + 134.0 h (servicer plan, section 2.6), whose last hour B10 judges. Over the whole day, on every line, the largest component of the error of the true attitude to the Earth-pointing frame of the true orbit (the summary's `day_error_deg`, a quantity reported per case, not a criterion) is 0.00630 to 0.0412 deg (median 0.0251 deg, the largest in case 100) in the 100 of 100 cases that fly the day.

## Missed criteria

8 misses. A case is flown again, with its telemetry kept, by `python3 python/run_mission.py config/servicer_mission.txt --out <folder>` with the keys `gto_tools.servicer_monte_carlo.case_overrides` gives for its number.

| Case | Criterion | Measured | Limit | Dispersions that act on it, furthest from their centres | Mechanism |
|---|---|---|---|---|---|
| 14 | B3 | position and attitude sensor: docking point error, share of its limit 102 % | at most 100 % | Ixz [kg m^2] -175 (-1.7 sigma); centre of mass offset in x [mm] -23.4 (-1.2 sigma); centre of mass offset in z [mm] 22.5 (+1.1 sigma) | From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. |
| 16 | B4 | docking point from its station 0.101 m (101.1 % of the limit) | at most 0.1 m | Ixx, true over nominal 0.928 (-2.4 sigma); translation thruster 1 thrust, true over nominal 1.05 (+1.8 sigma); translation thruster 11 thrust, true over nominal 0.956 (-1.5 sigma) | The docking point is judged from the truth, while the servicer flies the station on the client's attitude as the rotation filter estimates it and counts its turn on its own estimate of the error; an error of 0.1 deg in that attitude moves the station by 5.6 cm over the 32 m from the client's docking point to the servicer's centre of mass. |
| 52 | B4 | docking point from its station 0.100 m (100.4 % of the limit) | at most 0.1 m | Ixx, true over nominal 0.917 (-2.8 sigma); translation thruster 2 thrust, true over nominal 1.06 (+1.8 sigma); centre of mass offset in x [mm] -35.0 (-1.7 sigma) | The docking point is judged from the truth, while the servicer flies the station on the client's attitude as the rotation filter estimates it and counts its turn on its own estimate of the error; an error of 0.1 deg in that attitude moves the station by 5.6 cm over the 32 m from the client's docking point to the servicer's centre of mass. |
| 61 | B3 | position and attitude sensor: docking point error, share of its limit 103 % | at most 100 % | Ixz [kg m^2] 183 (+1.8 sigma); Iyz [kg m^2] 166 (+1.7 sigma); centre of mass offset in y [mm] -28.9 (-1.4 sigma) | From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. |
| 62 | B3 | position and attitude sensor: docking point error, share of its limit 101 % | at most 100 % | Ixz [kg m^2] 300 (+3.0 sigma); centre of mass offset in x [mm] -21.7 (-1.1 sigma); Iyz [kg m^2] -107 (-1.1 sigma) | From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. |
| 79 | B3 | position and attitude sensor: docking point error, share of its limit 108 % | at most 100 % | Iyy, true over nominal 1.10 (+3.5 sigma); centre of mass offset in x [mm] 48.1 (+2.4 sigma); Ixx, true over nominal 0.946 (-1.8 sigma) | From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. |
| 88 | B3 | position and attitude sensor: docking point error, share of its limit 106 % | at most 100 % | Ixz [kg m^2] -137 (-1.4 sigma); centre of mass offset in x [mm] 26.6 (+1.3 sigma); Izz, true over nominal 1.03 (+1.1 sigma) | From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. |
| 99 | B3 | position and attitude sensor: docking point error, share of its limit 110 % | at most 100 % | Iyz [kg m^2] 184 (+1.8 sigma); Iyy, true over nominal 1.04 (+1.2 sigma); X axis's inertial direction, z component -0.998 (-1.0 of the half-range) | From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. |

**B3**, missed in cases 14, 61, 62, 79, 88 and 99. Outside the limit, as a share of it: case 14, position and attitude sensor: docking point error, share of its limit 102.1 %; case 61, position and attitude sensor: docking point error, share of its limit 102.9 %; case 62, position and attitude sensor: docking point error, share of its limit 100.9 %; case 79, position and attitude sensor: docking point error, share of its limit 107.6 %; case 88, position and attitude sensor: docking point error, share of its limit 105.6 %; case 99, position and attitude sensor: docking point error, share of its limit 110.2 %. From the relative position and attitude sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise, 0.5 cm and 0.2 % of the distance per axis, some 6 cm at the station's 30 m against a limit of 3.6 cm there; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. Over the 100 finished cases the share of the limit of its position and attitude sensor: docking point error, share of its limit correlates most strongly with these quantities (Pearson's r): Ixz [kg m^2] -0.23; Iyy, true over nominal +0.17; size of the true client's centre of mass offset [mm] -0.10. In the 6 cases that miss it every criterion after it is met: the miss does not carry into what follows.

**B4**, missed in cases 16 and 52. Outside the limit, as a share of it: case 16, docking point from its station 101.1 %; case 52, docking point from its station 100.4 %. The docking point is judged from the truth, while the servicer flies the station on the client's attitude as the rotation filter estimates it and counts its turn on its own estimate of the error; an error of 0.1 deg in that attitude moves the station by 5.6 cm over the 32 m from the client's docking point to the servicer's centre of mass. Over the 100 finished cases the share of the limit of its docking point from its station correlates most strongly with these quantities (Pearson's r): Ixx, true over nominal -0.23; translation thruster 7 thrust, true over nominal +0.13; Iyz [kg m^2] +0.11. In the 2 cases that miss it every criterion after it is met: the miss does not carry into what follows.

## Figures

### B3's part on the relative position and attitude sensor

B3's part on the relative position and attitude sensor is the docking point's error against sqrt(0.02^2 + (0.001 d)^2) m on every line from 10 minutes after that sensor's first sample; the figure gives each case's largest share of that limit. Its median is 83.0 %, its 95th percentile 100.9 % and its largest 110.2 % (case 99); 6 cases lie above 100 %. The nominal mission's value is 72.9 %. The true client's centre of mass lies 5.23 to 89.0 mm from the nominal one, and the share's correlation with that distance is -0.10, with the client's rate about X +0.00.

![B3's part on the relative position and attitude sensor](figures/pose_error.png)

### The station error against the client's rate

B4's station error, the docking point's largest distance from its station over the turn that ends at `ready`, against the client's rate about X: its median is 6.5 cm and its largest 10.1 cm of 10 (case 16, at 0.142 deg/s); its correlation with the rate is +0.05, and with the largest error of the client's attitude as estimated, which carries the station over the 32 m from the client's docking point to the servicer's centre of mass, +0.37. The misalignment reaches 0.291 deg of 0.5 (case 28); its correlation with the rate is +0.21, and with the +Z pair's thrust difference times the square of the rate, which sets the pair's torque about body Y on station, +0.70.

![The station error against the client's rate](figures/station_error.png)

### The time to the stack's Earth pointing

From the transfer to the station's start t_0 (T0 + 78.00 h) to the stack's first line in Earth pointing takes 1.91 to 3.34 h (median 2.61 h; correlation with the client's rate -0.43). The time holds the wait on the station's circle, the turn counted on station, which lasts at least one turn of the client, the final approach, the stack coast, the detumble and the slew to the Earth. 100 cases are in Earth pointing before the first slot burn's command at T0 + 82.0 h, the latest of them (case 53) 0.66 h before it.

![The time to the stack's Earth pointing](figures/earth_pointing_time.png)

### The slot reached

60 s after the second slot burn the stack has gained 1.9749 to 2.0196 deg of mean longitude (median 2.0007) against B9's 2.0 +/- 0.05 deg, with a semi-major axis -1.51 to +1.25 km from 42,164.17 km against +/- 2 km and an eccentricity of at most 4.4e-04 against 0.001. The correlation of the two is -0.03.

![The slot reached](figures/slot.png)

## Timeline and propellant by phase

Each time is the first line on which the event is seen (T0 + hh:mm:ss); the slot burns' times are the +Z pair's firing in the truth.

| Event | Earliest | Median | Latest |
|---|---|---|---|
| the transfer to the station's start t_0 | 78:00:00 | 78:00:00 | 78:00:00 |
| `ready`, one turn counted on station | 79:00:47 | 79:19:13 | 80:11:09 |
| contact | 79:13:51 | 79:32:16 | 80:24:13 |
| the wheels' take-over of the stack | 79:19:35 | 79:37:56 | 80:29:46 |
| the stack's first line in Earth pointing | 79:54:48 | 80:36:46 | 81:20:16 |
| slot burn 1, ignition | 83:50:58 | 83:51:03 | 83:51:10 |
| slot burn 1, cut-off | 84:08:16 | 84:08:53 | 84:10:20 |
| slot burn 2, ignition | 107:39:05 | 107:39:10 | 107:39:20 |
| slot burn 2, cut-off | 107:56:21 | 107:56:58 | 107:58:23 |

The propellant from T0 + 48 h by phase [kg], which adds up to B11's (median 24.9 kg, largest 28.7 kg of 45). A phase's propellant is a difference of the true propellant left at its two ends, so a phase in which no thruster fires shows that difference's rounding, of order 1e-9 kg; it is written 0 below 1e-06 kg:

| Phase | Smallest | Median | Largest |
|---|---|---|---|
| leg 1, from T0 + 48 h to leg 2's departure | 3.72 | 6.47 | 9.88 |
| leg 2, to leg 3's departure | 1.22 | 1.27 | 1.36 |
| leg 3, to the hold's start | 0.242 | 0.251 | 0.266 |
| the inspection hold, to t_0 | 0.0850 | 0.0984 | 0.109 |
| the transfer to the station and the station, to the final approach | 0.672 | 1.12 | 1.63 |
| the final approach, to contact | 0.131 | 0.324 | 0.486 |
| the stack coast and the stack's detumble, from contact to the take-over | 0.0374 | 0.0842 | 0.126 |
| slot burn 1, the +Z pair | 7.42 | 7.56 | 7.68 |
| slot burn 1, the attitude couples | 0.0277 | 0.199 | 0.544 |
| slot burn 2, the +Z pair | 7.37 | 7.54 | 7.70 |
| slot burn 2, the attitude couples | 0.0280 | 0.200 | 0.548 |
| the stack besides the slot burns, from the take-over to the end | 0 | 0 | 0.0443 |

## Numerical repeatability

The nominal mission is flown as a case, and twice more with `srp_coefficient` changed in its tenth digit (`srp_coefficient 1.3000000001`, `srp_coefficient 1.2999999999`): a change of the radiation pressure's acceleration below its last digit, as another mathematics library or processor makes. Every criterion's verdict in both is the nominal flight's. The largest change against its limit is the largest wheel momentum (B4), 0.543 % of capacity, 0.68 % of the limit. The table gives, for each value a criterion measures, the nominal flight's value, the larger of the two flights' changes from it, that change as a share of the limit, and the number of the campaign's cases whose value lies that close to its limit.

|  | Quantity | Nominal | Largest change | Share of the limit | Cases as near their limit |
|---|---|---|---|---|---|
| A1 | time to every body rate below 0.05 deg/s [s] | 13.0 | 0 | 0 % | 0 |
| A2 | attitude knowledge error, largest component [deg] | 0.00242 | 2.50e-14 | 1.3e-10 % | 0 |
| A2 | gyro bias error, largest component [deg/h] | 0.0262 | 1.37e-10 | 2.7e-07 % | 0 |
| A3 | cruise pointing error, largest component [deg] | 0.00271 | 4.42e-08 | 8.8e-05 % | 0 |
| A3 | body +Y to the Sun in cruise [deg] | 0.00340 | 1.52e-08 | 2e-05 % | 0 |
| A4 | burn attitude error before ignition, largest component [deg] | 0.00442 | 3.92e-08 | 3.9e-05 % | 0 |
| A4 | largest wheel momentum [% of capacity] | 7.61 | 0.0276 | 0.035 % | 0 |
| A5 | thrust axis error, first 30 s of a burn [deg] | 0.235 | 2.77e-14 | 1.4e-12 % | 0 |
| A5 | thrust axis error, 30 s to cut-off [deg] | 0.0266 | 6.90e-13 | 1.4e-10 % | 0 |
| A6 | semi-major axis from 42,164.17 km, absolute [km] | 0.510 | 2.57e-04 | 0.00051 % | 0 |
| A6 | eccentricity | 2.86e-05 | 5.06e-08 | 0.001 % | 0 |
| A6 | inclination [deg] | 0.00700 | 7.53e-07 | 0.0005 % | 0 |
| A7 | propellant used, engine and thrusters [kg] | 1,408.5 | 0.00144 | 0.0001 % | 0 |
| A8 | quaternion norm error, mission and tumble | 2.22e-16 | 0 | 0 % | 0 |
| A8 | angular momentum change over 1 h of tumble, relative | 5.49e-13 | 0 | 0 % | 0 |
| A8 | energy change over 1 h of tumble, relative | 2.15e-14 | 0 | 0 % | 0 |
| B1 | semi-major axis at T0 less the aim's [km] | -4.81e-09 | 0 | 0 % | 0 |
| B1 | eccentricity at T0 less the aim's | -7.39e-14 | 0 | 0 % | 0 |
| B1 | inclination at T0 less the aim's [deg] | 4.17e-13 | 0 | 0 % | 0 |
| B1 | argument of perigee at T0 less the aim's [deg] | 6.21e-11 | 0 | 0 % | 0 |
| B2 | H1: distance from the hold point [m] | 51.7 | 0.0991 | 0.0099 % | 0 |
| B2 | H1: speed relative to the hold point [mm/s] | 3.82 | 0.00451 | 0.0045 % | 0 |
| B2 | H2: distance from the hold point [m] | 7.68 | 4.11e-04 | 0.00041 % | 0 |
| B2 | H2: speed relative to the hold point [mm/s] | 2.21 | 1.74e-05 | 8.7e-05 % | 0 |
| B2 | H3: distance from the hold point [m] | 0.256 | 1.15e-05 | 0.00023 % | 0 |
| B2 | H3: speed relative to the hold point [mm/s] | 1.14 | 1.38e-06 | 1.4e-05 % | 0 |
| B3 | lidar: position error, share of its limit [%] | 6.57 | 6.76e-07 | 6.8e-07 % | 0 |
| B3 | lidar: velocity error [mm/s] | 1.83 | 1.02e-05 | 0.0002 % | 0 |
| B3 | position and attitude sensor: docking point error, share of its limit [%] | 72.9 | 0.0188 | 0.019 % | 0 |
| B3 | position and attitude sensor: velocity error [mm/s] | 1.08 | 0.00503 | 0.25 % | 0 |
| B3 | position and attitude sensor: client's attitude error [deg] | 0.110 | 1.24e-11 | 2.5e-09 % | 0 |
| B3 | position and attitude sensor: client's rate error [deg/s] | 0.00288 | 1.08e-11 | 1.1e-07 % | 0 |
| B4 | docking point from its station [m] | 0.0525 | 5.57e-05 | 0.056 % | 0 |
| B4 | misalignment [deg] | 0.0894 | 5.77e-07 | 0.00012 % | 0 |
| B4 | largest wheel momentum [% of capacity] | 22.4 | 0.543 | 0.68 % | 0 |
| B5 | centres of mass before the final approach, smallest distance [m] | 34.7 | 0.00842 | 0.028 % | 0 |
| B5 | lateral offset in the final approach, share of its limit [%] | 9.05 | 8.35e-05 | 8.3e-05 % | 0 |
| B5 | lateral offset at contact [m] | 0.00595 | 1.20e-07 | 0.00024 % | 0 |
| B5 | closing speed at contact [m/s] | 0.0200 | 3.63e-09 | 9.1e-06 % | 0 |
| B5 | lateral speed at contact [m/s] | 5.51e-05 | 8.20e-09 | 8.2e-05 % | 0 |
| B5 | misalignment at contact [deg] | 0.0850 | 1.52e-06 | 0.00015 % | 0 |
| B5 | relative rate at contact [deg/s] | 0.00287 | 8.25e-08 | 0.00016 % | 0 |
| B6 | time from capture to every rate below 0.05 deg/s [s] | 309 | 0 | 0 % | 0 |
| B6 | attitude thrusters' propellant to the take-over [kg] | 0.0781 | 5.49e-05 | 0.0055 % | 0 |
| B7 | Earth pointing error, largest component [deg] | 0.00269 | 8.20e-07 | 0.00082 % | 0 |
| B7 | largest wheel momentum from capture [% of capacity] | 34.2 | 0.355 | 0.44 % | 0 |
| B8 | slot burn 1: burn attitude error before ignition [deg] | 0.00344 | 5.05e-07 | 0.0005 % | 0 |
| B8 | slot burn 1: thrust axis error [deg] | 0.0500 | 4.94e-07 | 4.9e-05 % | 0 |
| B8 | slot burn 2: burn attitude error before ignition [deg] | 0.00286 | 4.99e-07 | 0.0005 % | 0 |
| B8 | slot burn 2: thrust axis error [deg] | 0.0502 | 3.79e-07 | 3.8e-05 % | 0 |
| B9 | mean longitude gained [deg] | 2.0196 | 6.53e-09 | 1.3e-05 % | 0 |
| B9 | semi-major axis [km] | 42,164.60 | 8.16e-05 | 0.0041 % | 0 |
| B9 | eccentricity | 2.53e-04 | 3.71e-11 | 3.7e-06 % | 0 |
| B10 | Earth pointing error over the last hour, largest component [deg] | 0.0269 | 2.51e-07 | 0.00025 % | 0 |
| B11 | propellant from T0 + 48 h [kg] | 26.1 | 0.00229 | 0.0051 % | 0 |
| B12 | linear momentum through the join, relative change | 8.01e-17 | 6.98e-23 | 7e-12 % | 0 |
| B12 | angular momentum through the join, relative change | 2.18e-16 | 3.39e-17 | 3.4e-06 % | 0 |
| B12 | client's quaternion norm error | 4.44e-16 | 0 | 0 % | 0 |

A case whose value lies nearer its limit than the change in the table can have the other verdict on another machine; 0 case values of the campaign lie that near. Every other verdict of the table above is the machine's own only in digits that do not decide it.

## Dispersions as sampled

Each case draws its own dispersions (`python/gto_tools/servicer_monte_carlo.py`, in the order its docstring gives) from a generator seeded with the campaign's seed and the case number; the sensors' seed is the campaign's seed plus the case number (20271102 to 20271201). The sample's statistics over the 100 cases beside the plan's specification, each with the z-score of its mean and of its standard deviation; the largest |z| is 2.66.

| Group | Quantity | Specified (plan, section 8) | Sample mean | Sample sd | z of the mean | z of the sd |
|---|---|---|---|---|---|---|
| Injection | semi-major axis [km] | normal, mean 24,468.1, sd 40 | 24,472.4 | 36.2 | +1.06 | -1.33 |
| Injection | eccentricity | normal, mean 0.729111, sd 0.00045 | 0.729101 | 0.000452 | -0.24 | +0.05 |
| Injection | inclination [deg] | normal, mean 27, sd 0.02 | 26.9990 | 0.0191 | -0.50 | -0.61 |
| Injection | node [deg] | normal, mean 345, sd 0.2 | 344.967 | 0.214 | -1.65 | +1.02 |
| Injection | argument of perigee [deg] | normal, mean 179.6, sd 0.2 | 179.581 | 0.210 | -0.97 | +0.67 |
| Separation | body rate about X [deg/s] | uniform in -2 to 2 (sd 1.15) | 0.00 | 1.16 | +0.04 | +0.17 |
| Separation | body rate about Y [deg/s] | uniform in -2 to 2 (sd 1.15) | 0.05 | 1.14 | +0.41 | -0.25 |
| Separation | body rate about Z [deg/s] | uniform in -2 to 2 (sd 1.15) | 0.07 | 1.15 | +0.62 | -0.02 |
| Apogee engine | thrust, true over nominal | normal, mean 1, sd 0.005 | 0.99957 | 0.00522 | -0.86 | +0.61 |
| Apogee engine | specific impulse, true over nominal | normal, mean 1, sd 0.003 | 1.00010 | 0.00275 | +0.35 | -1.18 |
| Apogee engine | tilt toward X [deg] | normal, mean 0, sd 0.15 | -0.014 | 0.140 | -0.91 | -0.93 |
| Apogee engine | tilt toward Y [deg] | normal, mean 0, sd 0.15 | 0.000 | 0.141 | +0.00 | -0.89 |
| Apogee engine | line of action in X [mm] | normal, mean 0, sd 3 | 0.28 | 2.82 | +0.94 | -0.84 |
| Apogee engine | line of action in Y [mm] | normal, mean 0, sd 3 | 0.37 | 2.89 | +1.23 | -0.52 |
| Thrusters | thruster 1 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9992 | 0.0328 | -0.26 | +1.31 |
| Thrusters | thruster 2 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9991 | 0.0283 | -0.30 | -0.82 |
| Thrusters | thruster 3 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9974 | 0.0308 | -0.86 | +0.37 |
| Thrusters | thruster 4 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9988 | 0.0308 | -0.39 | +0.39 |
| Thrusters | thruster 5 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0011 | 0.0303 | +0.38 | +0.13 |
| Thrusters | thruster 6 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9993 | 0.0297 | -0.23 | -0.14 |
| Thrusters | thruster 7 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0009 | 0.0282 | +0.29 | -0.83 |
| Thrusters | thruster 8 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0017 | 0.0289 | +0.58 | -0.51 |
| Thrusters | thruster 9 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0012 | 0.0318 | +0.41 | +0.84 |
| Thrusters | thruster 10 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9920 | 0.0290 | -2.66 | -0.48 |
| Thrusters | thruster 11 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9950 | 0.0315 | -1.67 | +0.70 |
| Thrusters | thruster 12 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0007 | 0.0322 | +0.22 | +1.05 |
| Mass properties | dry mass offset [kg] | normal, mean 0, sd 5 | -0.56 | 4.96 | -1.12 | -0.11 |
| Mass properties | Ixx, true over nominal | normal, mean 1, sd 0.03 | 0.9973 | 0.0314 | -0.89 | +0.67 |
| Mass properties | Iyy, true over nominal | normal, mean 1, sd 0.03 | 0.9965 | 0.0342 | -1.17 | +1.98 |
| Mass properties | Izz, true over nominal | normal, mean 1, sd 0.03 | 1.0039 | 0.0302 | +1.31 | +0.07 |
| Mass properties | Ixy [kg m^2] | normal, mean 0, sd 10 | -0.0 | 9.8 | -0.02 | -0.21 |
| Mass properties | Ixz [kg m^2] | normal, mean 0, sd 10 | -0.4 | 10.1 | -0.35 | +0.10 |
| Mass properties | Iyz [kg m^2] | normal, mean 0, sd 10 | -0.9 | 10.4 | -0.87 | +0.51 |
| Translation thrusters | translation thruster 1 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9989 | 0.0313 | -0.38 | +0.63 |
| Translation thrusters | translation thruster 2 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9959 | 0.0330 | -1.36 | +1.41 |
| Translation thrusters | translation thruster 3 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0022 | 0.0305 | +0.72 | +0.23 |
| Translation thrusters | translation thruster 4 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0005 | 0.0328 | +0.17 | +1.30 |
| Translation thrusters | translation thruster 5 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0064 | 0.0289 | +2.15 | -0.50 |
| Translation thrusters | translation thruster 6 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9971 | 0.0272 | -0.97 | -1.32 |
| Translation thrusters | translation thruster 7 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0068 | 0.0301 | +2.26 | +0.04 |
| Translation thrusters | translation thruster 8 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9961 | 0.0298 | -1.29 | -0.10 |
| Translation thrusters | translation thruster 9 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0010 | 0.0318 | +0.32 | +0.83 |
| Translation thrusters | translation thruster 10 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0019 | 0.0274 | +0.65 | -1.25 |
| Translation thrusters | translation thruster 11 thrust, true over nominal | normal, mean 1, sd 0.03 | 0.9995 | 0.0281 | -0.18 | -0.90 |
| Translation thrusters | translation thruster 12 thrust, true over nominal | normal, mean 1, sd 0.03 | 1.0034 | 0.0318 | +1.14 | +0.84 |
| Client's orbit | eccentricity | uniform in 0 to 0.0004 (sd 0.000115) | 0.000199 | 0.000110 | -0.11 | -0.98 |
| Client's orbit | inclination [deg] | uniform in 0 to 0.1 (sd 0.0289) | 0.0565 | 0.0283 | +2.24 | -0.46 |
| Client's orbit | node [deg] | uniform in 0 to 360 (sd 104) | 164 | 99 | -1.53 | -1.08 |
| Client's orbit | argument of perigee [deg] | uniform in 0 to 360 (sd 104) | 190 | 106 | +0.92 | +0.54 |
| Client's orbit | arc ahead of the servicer [km] | normal, mean 300, sd 10 | 298.4 | 10.8 | -1.61 | +1.17 |
| Client's motion | rate about its X axis [deg/s] | uniform in 0.1 to 0.3 (sd 0.0577) | 0.2109 | 0.0543 | +1.89 | -1.32 |
| Client's motion | X axis's inertial direction, x component | uniform in -1 to 1 (sd 0.577) | 0.036 | 0.593 | +0.63 | +0.62 |
| Client's motion | X axis's inertial direction, y component | uniform in -1 to 1 (sd 0.577) | -0.025 | 0.573 | -0.44 | -0.15 |
| Client's motion | X axis's inertial direction, z component | uniform in -1 to 1 (sd 0.577) | -0.014 | 0.572 | -0.25 | -0.21 |
| Client's motion | rate across X, as a fraction of a tenth of the rate about X | uniform in 0 to 1 (sd 0.289) | 0.515 | 0.298 | +0.51 | +0.70 |
| Client's motion | rate across X, its direction from +Y toward +Z [deg] | uniform in 0 to 360 (sd 104) | 181 | 105 | +0.05 | +0.21 |
| Client's motion | attitude about X [deg] | uniform in 0 to 360 (sd 104) | 174 | 106 | -0.60 | +0.35 |
| Client's mass properties | mass offset [kg] | normal, mean 0, sd 20 | 1.7 | 21.0 | +0.87 | +0.73 |
| Client's mass properties | centre of mass offset in x [mm] | normal, mean 0, sd 20 | 0.5 | 21.1 | +0.23 | +0.81 |
| Client's mass properties | centre of mass offset in y [mm] | normal, mean 0, sd 20 | 0.1 | 21.2 | +0.05 | +0.83 |
| Client's mass properties | centre of mass offset in z [mm] | normal, mean 0, sd 20 | 1.5 | 21.4 | +0.73 | +0.96 |
| Client's mass properties | Ixx, true over nominal | normal, mean 1, sd 0.03 | 1.0029 | 0.0314 | +0.98 | +0.65 |
| Client's mass properties | Iyy, true over nominal | normal, mean 1, sd 0.03 | 0.9985 | 0.0342 | -0.50 | +1.98 |
| Client's mass properties | Izz, true over nominal | normal, mean 1, sd 0.03 | 1.0020 | 0.0265 | +0.67 | -1.64 |
| Client's mass properties | Ixy [kg m^2] | normal, mean 0, sd 100 | -5 | 84 | -0.48 | -2.25 |
| Client's mass properties | Ixz [kg m^2] | normal, mean 0, sd 100 | 9 | 102 | +0.85 | +0.35 |
| Client's mass properties | Iyz [kg m^2] | normal, mean 0, sd 100 | 12 | 96 | +1.24 | -0.55 |
| Separation | attitude: q0^2 | uniform rotation: mean 0.25, standard error 0.025 | 0.250 |  | -0.01 |  |
| Separation | attitude: q1^2 | uniform rotation: mean 0.25, standard error 0.025 | 0.235 |  | -0.59 |  |
| Separation | attitude: q2^2 | uniform rotation: mean 0.25, standard error 0.025 | 0.262 |  | +0.48 |  |
| Separation | attitude: q3^2 | uniform rotation: mean 0.25, standard error 0.025 | 0.253 |  | +0.13 |  |

## Model fidelity and scope limitations

- 100 cases bound the rate of missions that miss a criterion only loosely: 8 in 100 puts it between 3.5 % and 15.2 % at 95 % confidence (Clopper-Pearson).
- Each dispersion is drawn independently of the others; errors that hardware can share come together here only as often as chance makes them.
- The ground's commands and their times are the scenario's in every case: the rendezvous legs, the transfer to the station's start, the orbit uplinks and the slot burns' commands and their target orbits, which the ground would compute again for each real mission.
- The sensors and the uplinks keep their specified errors and differ from case to case only by their seed; the lidar's misalignment is the scenario's in every case.
- The client is a rigid body of five uniform solids; its solar wings do not bend and it holds no liquid. The servicer's propellant is rigid as well.
- A run's values depend on the machine in their last digits, and from the rendezvous on a last digit decides single thruster pulses: the section above measures by how much.

## Run record

| Item | Value |
|---|---|
| Command | `python3 python/run_servicer_monte_carlo.py --cases 100 --docs` |
| Scenario file | `config/servicer_mission.txt`, with each case's keys |
| Campaign seed | 20271101 |
| Cases | 100, and the 3 flights of the last digits |
| Workers | 2 processes, each flying one case at a time |
| Runs of each case | mission: `output_interval_s=10`, `burn_output_interval_s=1`, `burn_log=burns.csv`, `nav_log_duration_s=0`; first two hours `output_interval_s=1`; first three minutes `output_interval_s=0.1`; tumble `gravity_gradient_torque=false`, `aero_torque=false`, `solar_torque=false`, `open_loop_count=0`, `duration_s=3600`, `output_interval_s=60`; `gto_sim mass`; the telemetry deleted once judged |
| Python and packages | Python 3.10.9, numpy 1.25.2, scipy 1.15.3, matplotlib 3.8.2 |
| Compiler | Apple clang version 16.0.0 (clang-1600.0.26.6); flags -std=c++17 -O2 -Wall -Wextra -Wpedantic -Werror -ffp-contract=off |
| Machine | Apple M1, 8 GB |
| Run time | 27.4 min for the campaign, about 32 s of one worker per flight |
