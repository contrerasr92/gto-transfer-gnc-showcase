# GTO to GEO: guidance, navigation and control of a satellite's transfer

A simulation, in six degrees of freedom with the attitude as a quaternion, of a geostationary satellite's transfer from the launcher's orbit to geostationary orbit, with its flight software in the loop.
In the nominal mission the spacecraft ends 0.51 km from the geostationary radius at an inclination of 0.0070 deg, having used 1,408.4 kg of its 1,800 kg of propellant.
Every one of the 100 dispersed missions of the Monte Carlo campaign meets every acceptance criterion.

[The result in brief](#the-result-in-brief) · [The mission](#the-mission) · [How it is put together](#how-it-is-put-together) · [What is hard](#what-is-hard-about-it-and-what-is-done) · [How the results are checked](#how-the-results-are-checked) · [Monte Carlo](#the-monte-carlo-campaign) · [Simulink](#the-control-loops-in-simulink) · [Limits](#what-it-does-not-do) · [Read more](#read-more)

![Separation: the tumble stopped on thrusters](animations/separation.gif)

The first minutes after separation, drawn from the simulator's true attitude: the thrusters stop the tumble, and the spacecraft turns slowly about its Y axis until the star tracker locks.

## The result in brief

The mission plan fixes nine acceptance criteria, A1 to A9, before any code ran: A1 to A8 are judged on the nominal mission, A9 on the Monte Carlo campaign. The nominal mission flies a typical delivery: an apogee 80 km low and an argument of perigee 0.2 deg off the launcher's target, a tip-off of (1.5, -2.0, 1.0) deg/s, and an engine whose line of action is 5 mm off and 0.2 deg tilted. All 8 criteria judged on it, A1 to A8, are met.

- **The tumble is stopped.** Every body rate is below 0.05 deg/s 13 s after the thrusters are enabled, on the gyro alone (A1: within 600 s).
- **The attitude is known.** Five minutes after the star tracker locks, the filter's attitude error is at most 0.0024 deg per axis, and its gyro bias error at most 0.0262 deg/h after 30 min (A2: 0.02 deg and 0.05 deg/h).
- **The pointing is held.** In cruise on the wheels the pointing error is at most 0.0055 deg per axis (A3: 0.05 deg). In the burns, on thrusters, the thrust axis stays within 0.243 deg of the commanded axis in the first 30 s and within 0.027 deg after (A5: 2 deg and 0.5 deg).
- **The orbit is reached.** Three apogee burns and one perigee trim, each planned on board. 60 s after the last cut-off the semi-major axis is 42,163.66 km against 42,164.17 km, the eccentricity 2.8e-05 and the inclination 0.0070 deg (A6: within 50 km, 0.005, 0.15 deg).
- **The propellant suffices.** 1,408.4 kg used, 9.4 kg of it by the attitude thrusters; 391.6 kg is left for the years on station (A7: at most 1,440 kg used).
- **The design holds under dispersion.** Over the 100 missions of the campaign the largest semi-major axis error is 10.4 km (A6: 50 km) and the largest propellant use 1,429.5 kg (A7: 1,440 kg).

## The mission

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

![The first apogee burn](animations/burn.gif)

The first apogee burn: the slew to the burn attitude, then the first minute after ignition, when the engine's misalignment torque first acts and the thrusters take the attitude back.

A burn at a point of the orbit changes the orbit everywhere except at that point's radius, so three burns at the apogee cannot correct an apogee the launcher left too low or too high. The perigee trim, a burn of 8.9 s at the perigee between the first two apogee burns, moves that apogee: without it the on-board plan predicts a radius 82.5 km short of the geostationary radius at the centre of the next apogee burn, with it 0.085 m from it.

## How it is put together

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

## What is hard about it, and what is done

| Difficulty | What the design does | What it gives |
|---|---|---|
| A tumble of 2.7 deg/s carries 105 N m s; each wheel holds 70 N m s | the thrusters remove the tumble on the gyro alone, with a rate law and a 0.015 deg/s dead band, before the wheels take over | rates below 0.05 deg/s 13 s after the thrusters are enabled |
| One star tracker head, blind within 25 deg of the Earth's limb and 35 deg of the Sun | the filter propagates on the gyro alone through each outage, its covariance growing, and corrects again when the tracker returns | the tracker is out for 1.76 h in all; the estimate's error lies inside the filter's three-sigma band on 99.6 % of the samples |
| The engine's 5 mm offset and 0.2 deg tilt give up to 4.4 N m, twenty times the 0.23 N m the four wheels give about a body axis; 2.6 N m in the nominal mission, where the two partly cancel | the thrusters hold the attitude in a burn with proportional, rate and integral terms; the integral's torque at cut-off is the starting value at the next ignition | thrust axis error in the first 30 s: 0.243 deg in burn 1, 0.0046 and 0.0105 deg in the second and third apogee burns (burns 3 and 4) |
| Burns up to 77 min long, over 8 to 13 deg of orbit, designed as impulses | each burn is planned on board from the navigated orbit: Newton's method on its duration and two thrust angles in the on-board model, then steered along the velocity still to be gained and cut off on the measured delta-V | burn 1: 728.20 m/s planned, 728.21 m/s measured |
| An apogee the apogee burns cannot move: 100 km of apogee error stays as an eccentricity of 0.0024 | a trim at the perigee between the first two apogee burns, sized on board by the secant method | trim of 1.59 m/s; final eccentricity 2.8e-05 |
| One quaternion convention across C++, Python and Simulink | scalar first, Hamilton product, the attitude turning inertial components into body components: the convention of MATLAB's Aerospace Toolbox | MATLAB's functions match it to 1e-14 on 1,000 random quaternions (the check's limit); the Simulink slew stays within 0.0022 deg of the C++ |

## How the results are checked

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

## The Monte Carlo campaign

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

## The control loops in Simulink

![The control loops in Simulink against the C++](mission/figures/simulink_comparison.png)

A 150 deg slew on the wheels and the first 120 s of burn 1 on thrusters, each flown by the Simulink model and by the C++: the two attitudes differ by at most 0.0022 deg in the slew, and the two thrust axis errors by at most 0.0024 deg in the burn.

The smallest margins over the three axes, with full and with empty tanks (the plan asks for 6 dB and 30 deg):

- Wheel loop: gain margin 35.8 dB, phase margin 68.1 deg at 0.342 rad/s.
- Burn loop: gain margin 28.4 dB, gain-reduction margin -20.2 dB (its integral term makes it conditionally stable), phase margin 63.8 deg at 0.779 rad/s.

The two models, the margins table and the comparison with the C++: [the control loops](control_loops.md).

## What it does not do

- **Gravity has zonal terms only, J2 to J4.** The tesseral terms act over weeks; station acquisition and station keeping, which they drive, are outside the mission.
- **The Earth turns by sidereal time only, and the Sun and Moon come from low-precision series** (about 0.01 and 0.3 deg). The burns are planned from the navigated orbit, which absorbs both; a propagation over months would need better models.
- **The propellant is rigid.** Slosh is a real driver of thruster activity in a burn; with it, the burn hold would use more thruster propellant and its gains would need a slosh margin.
- **The solar wings stay stowed.** There are no flexible modes, so nothing limits the loops' bandwidth from that side.
- **Thruster pulses are rectangular and the couples are ideal.** Real valves have rise and tail-off times, and a couple's two thrusts differ, which pushes the orbit.
- **One star tracker head.** A real spacecraft carries two or three so that one is always clear of the Sun and the Earth; here the filter runs on the gyro alone through each outage.
- **The orbit knowledge is a model of the ground's answer**, the true orbit plus an error, not an orbit determination from tracking.
- **No failure detection, no safe mode, no flight software timing, memory or redundancy management.**
- **The trim sets the apogee's radius once.** What the Sun and the Moon do to it over the following day stays in the final orbit as an eccentricity of the order of 1e-4.

## Read more

- [The nominal mission's report](mission/report.md): the verdict, the events, the burns, nine figures and the run record.
- [The Monte Carlo campaign's report](monte_carlo/report.md): the distributions, every miss, what drives what, the dispersions as drawn.
- [The control loops](control_loops.md): the two Simulink models, their margins and the comparison with the C++.
- [The mission plan](design/mission_plan.md): the design baseline and the acceptance criteria, fixed before any code ran.
- [Code excerpts](code_excerpts.md): six short passages that show how the code is written.
- [Notice](NOTICE.md): what this folder is, its rights and its references.
