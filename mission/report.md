# Mission report: baseline

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

The `baseline` scenario (`config/baseline.txt`) flies 48 h from separation in six degrees of freedom: the launcher delivers a perigee altitude of 250 km, an apogee altitude of 35,850 km, an inclination of 27 deg, a right ascension of the ascending node of 345 deg and an argument of perigee of 179.8 deg, with a tip-off of (1.5, -2, 1) deg/s; the sensors draw from seed 20270301. All 8 criteria judged here, A1 to A8, are met. The final orbit, 45.89 h after separation, has a semi-major axis of 42,163.66 km (0.51 km below the geostationary radius), an eccentricity of 2.8e-05 and an inclination of 0.0070 deg.

## Verdict

Each criterion of the plan's section 7, judged in Python from the true columns of the telemetry (A8's angular momentum and energy from a one-hour torque-free tumble flown by the same simulator).

|  | Criterion | Measured | Limit | Verdict |
|---|---|---|---|---|
| A1 | detumble: every body rate below 0.05 deg/s | 13.0 s after the thrusters' enabling | within 600 s | met |
| A2 | attitude knowledge per axis, 5 min after lock; gyro bias after 30 min | 0.0024 deg; 0.0262 deg/h | 0.02 deg; 0.05 deg/h | met |
| A3 | cruise pointing error per axis, settled; body +Y to the Sun | 0.0055 deg; 0.0058 deg | 0.05 deg; 0.075 deg | met |
| A4 | burn attitude per axis from 5 min before each ignition; wheel momentum | 0.0044 deg; 11.4 % of capacity | 0.1 deg; 80 % | met |
| A5 | thrust axis to the axis commanded: first 30 s of a burn; then to cut-off | 0.243 deg; 0.027 deg | 2 deg; 0.5 deg | met |
| A6 | orbit 60 s after the last cut-off: semi-major axis, eccentricity, inclination | 42,163.66 km; 2.8e-05; 0.0070 deg | 42,164.17 +/- 50 km; 0.005; 0.15 deg | met |
| A7 | propellant used, engine and thrusters | 1,408.4 kg | 1,440 kg | met |
| A8 | numerical health: quaternion norm error, mission and tumble; momentum and energy over 1 h of tumble | 4.4e-16; 5.1e-13 and 1.3e-14 | 1e-9; 1e-8 | met |

A9, the Monte Carlo campaign of 100 dispersed missions, is not judged by one run.

## The mission as flown

Times from separation. Mode changes are read from the telemetry's lines: to the second in the first two hours and around the burns, to 10 s elsewhere; ignitions and cut-offs come from the burn log, to the cycle.

| Time (h:mm:ss) | Hours | Event |
|---|---|---|
| 0:00:00 | 0.000 | Separation from the launcher, tumbling |
| 0:00:00 | 0.000 | Orbit uplink |
| 0:01:00 | 0.017 | Thrusters enabled: detumble |
| 0:01:13 | 0.020 | Every body rate below 0.05 deg/s (A1) |
| 0:01:43 | 0.029 | Rates held below the limit for 30 s: attitude acquisition |
| 0:07:35 | 0.126 | Star tracker locks |
| 0:08:23 | 0.140 | Slew to the cruise attitude starts |
| 0:20:47 | 0.346 | Cruise reached |
| 10:23:20 | 10.389 | Star tracker stops tracking |
| 10:38:00 | 10.633 | Star tracker tracks again |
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
| 27:59:04 | 27.985 | Burn 3 (apogee burn): ignition |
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
| 46:36:30 | 46.608 | Star tracker stops tracking |
| 46:42:00 | 46.700 | Earth pointing reached |
| 48:00:00 | 48.000 | End of the simulated mission |

## The burns

Ignition and cut-off are the true ones; the delta-V measured is the flight software's integration of its accelerometer; propellant is the truth's over each burn, from ignition to cut-off.

| Burn | Kind | Ignition | Duration | Delta-V planned | Delta-V measured | Engine propellant | Thruster propellant | Orbit 60 s after the cut-off |
|---|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.020 h | 76.97 min | 728.20 m/s | 728.21 m/s | 662.2 kg | 4.41 kg | a 27,752.1 km, e 0.5164, i 11.825 deg |
| 2 | perigee trim | 22.057 h | 8.94 s | 1.588 m/s | 1.588 m/s | 1.3 kg | 0.01 kg | a 27,807.0 km, e 0.5174, i 11.827 deg |
| 3 | apogee | 27.985 h | 53.32 min | 627.80 m/s | 627.80 m/s | 458.8 kg | 3.06 kg | a 33,829.8 km, e 0.2464, i 3.914 deg |
| 4 | apogee | 45.338 h | 32.16 min | 450.55 m/s | 450.55 m/s | 276.7 kg | 1.88 kg | a 42,163.7 km, e 2.8e-05, i 0.0070 deg |

Without the trim, the on-board plan predicts a radius at the centre of the next apogee burn 82.5 km short of the radius wanted; with it, 0.085 m from it.

## The final orbit and the propellant

| Quantity | Flown | Target | Criterion A6 |
|---|---|---|---|
| Semi-major axis | 42,163.66 km | 42,164.17 km | within 50 km |
| Eccentricity | 2.85e-05 | 0 | at most 0.005 |
| Inclination | 0.0070 deg | 0 deg | at most 0.15 deg |
| Perigee and apogee altitude | 35,784.3 km and 35,786.7 km | 35,786.0 km |  |

The orbit is taken 45.891 h after separation, the first line 60 s or more after the last cut-off.

| Propellant | Mass |
|---|---|
| At separation | 1,800.0 kg |
| Used by the engine | 1,399.0 kg |
| Used by the thrusters | 9.4 kg |
| Used in all (A7: at most 1,440 kg) | 1,408.4 kg |
| Left for the years on station | 391.6 kg |
| Spacecraft mass at the end | 1,791.6 kg |

## Figures

### The transfer

![The transfer](figures/orbit_transfer.png)

The orbit from separation to the end, coast arcs in blue from light (the transfer orbit) to dark (the final orbit), burns in orange. The apogee burns (1, 3, 4) all fire at the apogee, which stays at the geostationary radius while the perigee rises to it; the trim (burn 2) fires at the perigee. Edge-on, the plane turns down to the equator.

### The orbital elements

![The orbital elements](figures/orbit_elements.png)

The perigee rises from 250 km to 35,783 km of altitude in steps, one per apogee burn, and the inclination falls from 27.00 deg to 0.0070 deg.

### The modes

![The modes](figures/mode_timeline.png)

The modes in order: coast, detumble on thrusters, attitude acquisition, the slew to cruise, then for each burn a slew to the burn attitude, a hold, the burn and the slew back, and at the end Earth pointing. The perigee trim's burn mode lasts 8.9 s and is drawn wider than it is.

### Separation and detumble

![Separation and detumble](figures/separation_tumble.png)

The thrusters are enabled 60 s after separation; the rates fall below 0.05 deg/s 13 s later (A1), and detumble ends after they have stayed there for 30 s. The couples fire 148 pulses in the first 180 s. At 162 s the star tracker has not locked, 60 s after detumble ends, so attitude acquisition starts its search turn about body Y at 0.3 deg/s (plan, section 6.1).

### Attitude knowledge

![Attitude knowledge](figures/attitude_knowledge.png)

The components of the estimate's error lie inside the filter's three-sigma band on 99.6 % of the samples (each component at each line). Where the star tracker has tracked for 5 min the largest component is 8.7 arcsec (A2: 72 arcsec). The star tracker does not track for 1.76 h in all, shaded; there the band widens on the gyro alone.

### Pointing on the wheels

![Pointing on the wheels](figures/pointing.png)

In cruise, from 120 s after each entry, the largest pointing error component is 0.0055 deg (A3: 0.05 deg); in the slews the largest error to the moving reference is 0.0371 deg. In cruise body +Y stays within 0.0058 deg of the Sun.

### The burns

![The burns](figures/burns.png)

The thrust axis leaves the axis commanded by at most 0.24 deg in the first 30 s of a burn, when the engine's misalignment torque first acts, and by at most 0.027 deg after (A5). The velocity still to be gained falls to zero at the cut-off; the couples' duty shows the work of holding the attitude against the engine.

### Wheels and propellant

![Wheels and propellant](figures/wheels_and_propellant.png)

The largest wheel momentum is 11.4 % of capacity (A4: 80 %). Of the 1,408.4 kg of propellant used (A7: 1,440 kg), 1,408.4 kg is used in the burns and 0.05 kg outside them.

## Independent verification

- The verdict (`python/gto_tools/verdict.py`) recomputes every criterion in Python from the true columns of the telemetry, with its own quaternion arithmetic, Sun model and orbital elements; it does not read the simulator's error columns.
- A second implementation of the burn guidance, with SciPy's integrator, event location and root finders, recomputes each burn's plan from the inputs the burn log records, and the verdict's final orbit is compared with the one the simulator records: `python3 -m pytest python/tests/test_mission.py`.
- The simulator's orbit and six-degree-of-freedom truth against second implementations integrated by SciPy's DOP853; the filter against a second filter replaying the same sensor samples; the mass properties and the transfer design against the plan's tables: `python3 -m pytest python/tests -q`.
- The C++ unit tests: Vallado's worked examples, conservation of momentum and energy, the sensors against their specifications, the filter over many seeds, the control loops against their closed forms, and the whole mission against A3 to A7 in three cases: `make -C cpp test`.
- The two attitude loops built again as Simulink block diagrams, with MathWorks' quaternion functions and integrator: a 150 deg slew on the wheels and the first 120 s of the first burn on thrusters, flown from the C++'s state and compared with the C++, and the loops' gain and phase margins (the figure below; `simulink/run_simulink_checks.m` in MATLAB, and `python3 -m pytest python/tests/test_simulink_comparison.py` against a fresh C++ run).
- This report, its figures and the criteria A1 to A8 on the nominal mission: `python3 -m pytest python/tests/test_mission_report.py`.

![The control loops in Simulink against the C++](figures/simulink_comparison.png)

## Model fidelity and scope limitations

- One run with one seed (20270301) and the fixed errors of the nominal mission. Criterion A9, 100 dispersed missions with every criterion met, belongs to the Monte Carlo campaign and is not judged by one run.
- The Earth turns by sidereal time only, and the Sun and Moon come from low-precision series (about 0.01 and 0.3 deg). The burns are planned from the navigated orbit, which absorbs both.
- Gravity has zonal terms only, J2 to J4. The tesseral terms that drive station keeping act over weeks; station acquisition and station keeping are outside the mission.
- The propellant is rigid (no slosh) and the solar wings stay stowed (no flexible modes). Slosh is a real driver of thruster activity in a burn.
- Thruster pulses are rectangular and the six couples are ideal: firing them does not push the orbit.
- A single star tracker head: it stops tracking where the Earth or the Sun enters its exclusion cones, and the filter then runs on the gyro alone; in Earth pointing it stops tracking at 46.61 h and does not track again before the end.
- The orbit knowledge is a model of the ground's answer, the true orbit plus an error, not an orbit determination.
- The perigee trim sets the apogee's radius once; what the Sun and the Moon do to it over the next day stays in the final orbit as an eccentricity of the order of 1e-4.

## Run record

| Item | Value |
|---|---|
| Command | `python3 python/run_mission.py config/baseline.txt --docs` |
| Scenario file | `config/baseline.txt` |
| Overrides | none |
| Output settings of the runs | mission: `output_interval_s=10`, `burn_output_interval_s=1`, `burn_log=burns.csv`; first two hours `output_interval_s=1`; first three minutes `output_interval_s=0.1`; tumble `gravity_gradient_torque=false`, `aero_torque=false`, `solar_torque=false`, `open_loop_count=0`, `duration_s=3600`, `output_interval_s=60` |
| Seed | 20270301 |
| Python and packages | Python 3.10.9, numpy 1.25.2, scipy 1.15.3, matplotlib 3.8.2 |
| Compiler | Apple clang version 16.0.0 (clang-1600.0.26.6); flags -std=c++17 -O2 -Wall -Wextra -Wpedantic -Werror -ffp-contract=off |
| Machine | Apple M1, 8 GB |
| Run time | flying the 48 h mission took 5.0 s; the whole command, the short runs and the figures included, 10 s |
