# The orbital transfer on its own

The orbit transfer simulated on its own, with the bus on which the servicer is based: solar arrays stowed, the smaller reaction wheels, no docking system, and its own scenario. The servicing mission ([the front page](README.md)) flies the same transfer over its first two days with the servicer's mass and wheels, so its results for the transfer differ slightly from those given here.

A six-degree-of-freedom simulation, with quaternion attitude kinematics and the flight software in the loop, of a geostationary satellite's transfer from the launcher's injection orbit to geostationary orbit.
In the nominal mission the spacecraft finishes 0.51 km from the geostationary radius at an inclination of 0.0070 deg, having used 1,408.4 kg of its 1,800 kg propellant load.
Every one of the 100 dispersed missions of the Monte Carlo campaign meets every acceptance criterion.

[The result in brief](#the-result-in-brief) · [The mission](#the-mission) · [Software architecture](README.md#simulation-and-flight-software-architecture) · [Design drivers](#design-drivers-and-how-they-are-met) · [Verification methodology](#verification-methodology) · [Monte Carlo](#monte-carlo-robustness-assessment) · [Simulink](gnc.md#the-loops-in-simulink) · [Model fidelity](#model-fidelity-and-scope-limitations) · [Read more](#read-more)

## The result in brief

The mission plan defines nine acceptance criteria, A1 to A9, fixed before any code was run: A1 to A8 are evaluated on the nominal mission, A9 on the Monte Carlo campaign. The nominal mission starts from a representative injection: an apogee 80 km low and an argument of perigee 0.2 deg from the target injection orbit, tip-off rates of (1.5, -2.0, 1.0) deg/s, and a main engine thrust line offset by 5 mm and tilted by 0.2 deg. All 8 criteria evaluated on it, A1 to A8, are met.

- **Detumbling.** All body rates are below 0.05 deg/s 13 s after the thrusters are enabled, using the gyro alone.
- **Attitude determination.** Five minutes after star tracker acquisition the filter's attitude error is at most 0.0024 deg per axis, and its gyro bias error is at most 0.0262 deg/h after 30 min.
- **Pointing.** In cruise under reaction-wheel control the pointing error is at most 0.0055 deg per axis. During burns, under thruster control, the thrust axis stays within 0.243 deg of the commanded axis in the first 30 s and within 0.027 deg thereafter.
- **Final orbit.** Three apogee burns and one perigee trim burn, each planned on board. 60 s after the last cut-off the semi-major axis is 42,163.66 km against a target of 42,164.17 km, the eccentricity is 2.8e-05 and the inclination is 0.0070 deg.
- **Propellant.** 1,408.4 kg used against the 1,440 kg transfer allocation (A7), 9.4 kg of it by the attitude thrusters; 391.6 kg of the 1,800 kg load remains for the years on station.
- **Robustness to dispersions.** Over the 100 missions of the Monte Carlo campaign the largest semi-major axis error is 10.4 km and the largest propellant use is 1,429.5 kg.

## The mission

![The transfer, animated](animations/transfer.gif)

The complete transfer viewed from above the north pole, drawn from the telemetry: the orbit as flown, each burn in orange as it occurs, and the perigee, the apogee and the inclination below.

The burns as flown. Ignition time and duration are truth values; the measured delta-V is the flight software's integration of the accelerometer output; the propellant is that of the main engine and the thrusters over the burn; the orbit is evaluated 60 s after cut-off.

| Burn | Kind | Ignition [h] | Duration | Delta-V planned [m/s] | Delta-V measured [m/s] | Propellant [kg] | a after [km] | e after | i after [deg] |
|---|---|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.02 | 77.0 min | 728.20 | 728.21 | 666.6 | 27,752.1 | 0.5164 | 11.825 |
| 2 | perigee trim | 22.06 | 8.9 s | 1.59 | 1.59 | 1.3 | 27,807.0 | 0.5174 | 11.827 |
| 3 | apogee | 27.98 | 53.3 min | 627.80 | 627.80 | 461.9 | 33,829.8 | 0.2464 | 3.914 |
| 4 | apogee | 45.34 | 32.2 min | 450.55 | 450.55 | 278.6 | 42,163.7 | 2.8e-05 | 0.0070 |

The four burns use 1,408.38 kg of propellant and the thrusters use 0.05 kg outside the burns, 1,408.43 kg in total.

A burn does not change the orbit radius at the point where it is applied, so three apogee burns cannot correct an apogee radius error left by the launcher. The perigee trim, a burn of 8.9 s at the perigee between the first two apogee burns, corrects the apogee radius: without it the on-board plan predicts a radius 82.5 km short of the geostationary radius at the centre of the next apogee burn; with it, 0.085 m from it.

The simulation and flight software architecture, one cycle of the closed loop and the three tools are described [on the front page](README.md#simulation-and-flight-software-architecture).

## Design drivers and how they are met

| Design driver | Design response | Result |
|---|---|---|
| A tumble of 2.7 deg/s carries 105 N m s of angular momentum; each wheel stores 70 N m s | the attitude thrusters null the rates using the gyro alone, with a rate-damping law and a 0.015 deg/s dead band, before handover to the reaction wheels | all rates below 0.05 deg/s 13 s after the thrusters are enabled |
| A single star tracker head, blinded within 25 deg of the Earth's limb and 35 deg of the Sun | the filter propagates on the gyro alone through each outage, with growing covariance, and resumes updates when the tracker reacquires | total star tracker outage of 1.76 h; the estimation error lies within the filter's three-sigma bounds for 99.6 % of the samples |
| The main engine's 5 mm thrust-line offset and 0.2 deg tilt produce a disturbance torque of up to 4.4 N m, twenty times the 0.23 N m available from the four wheels about a body axis; 2.6 N m in the nominal mission, where the two contributions partly cancel | the attitude thrusters control the attitude during a burn with proportional, rate and integral terms; the integral torque at cut-off initialises the next burn | thrust axis error in the first 30 s: 0.243 deg in burn 1, 0.0046 and 0.0105 deg in the second and third apogee burns (burns 3 and 4) |
| Burns up to 77 min long, spanning 8 to 13 deg of orbital arc, designed as impulsive | each burn is planned on board from the navigated orbit by Newton's method on its duration and two thrust angles in the on-board model, then steered along the velocity to be gained and cut off on the measured delta-V | burn 1: 728.20 m/s planned, 728.21 m/s measured |
| Apogee burns cannot correct the apogee radius: an apogee error of 100 km remains as an eccentricity of 0.0024 | a perigee trim burn between the first two apogee burns, sized on board by the secant method | trim of 1.59 m/s; final eccentricity 2.8e-05 |
| A single quaternion convention across C++, Python and Simulink | scalar first, Hamilton product, with the attitude quaternion transforming inertial components to body components: the convention of MATLAB's Aerospace Toolbox | MATLAB's functions agree with it to 1e-14 on 1,000 random quaternions (the test tolerance); the Simulink slew stays within 0.0022 deg of the C++ |

## Verification methodology

Each result is reproduced by an independent implementation that shares no code with the first. Every test below runs on each change to the repository: the C++ tests with two compilers and again under the address and undefined-behaviour sanitizers, the Python tests on the oldest supported and a recent Python version. A passing test means agreement within the stated tolerance, which was fixed before the code was run. A measured value is given where a results file of this repository records one. These checks establish the numerical correctness of the implementation for the formulations and conditions tested; they do not validate the physical models against hardware or flight data.

| Result | Independent check | Required agreement |
|---|---|---|
| Orbit propagation | the same force model coded independently in Python and integrated with SciPy's DOP853 | 1 m and 1e-3 m/s over one revolution, each force model in turn; 10 m over 48 h with every force |
| Six-degree-of-freedom truth model | its equations coded independently in Python and integrated with DOP853 | a torque-free tumble for 1 h: 1e-6 rad and 1e-8 rad/s; every force, torque and actuator for 1,200 s: 0.1 m and 1e-5 rad |
| Rigid-body rotation | conservation of angular momentum and energy over 1 h of torque-free tumble (A8) | 1e-8 relative for each; measured 5.1e-13 and 1.3e-14 |
| Rigid-body rotation | the analytical solution for an axisymmetric body | 1e-10 rad/s over 1 h |
| Attitude filter | an independent filter in Python, using SciPy's matrix exponential, replaying the same sensor samples | 1e-9 rad in attitude, 1e-12 rad/s in bias, 1e-5 of each standard deviation |
| Attitude filter | its errors compared with its own covariance over 50 seeds | mean of e^T P^-1 e within 4.5 to 7.5; each component inside three sigma on at least 98 % of samples; measured in the nominal mission, 99.6 % inside three sigma |
| Burn plans | an independent burn guidance implementation in Python, using SciPy's integrator, event location and root finders | ignition and duration within 0.1 s, direction within 0.002 deg |
| Transfer design | the analytical values in the mission plan's table | 0.05 m/s per burn |
| Time, elements, Sun and Moon | Vallado's worked examples | Kepler's equation 1e-10 deg (example 2-1), sidereal time 2e-7 deg (3-5), Sun 3e-6 AU (5-1), Moon 0.01 km (5-3) |
| Wheel control loop | the loop rebuilt in Simulink and run through a 150 deg slew from the C++ state | 0.01 deg in attitude, 0.1 N m s per wheel; measured 0.0022 deg and 0.0070 N m s |
| Burn control loop | the loop rebuilt in Simulink and run through the first 120 s of burn 1 | 0.03 deg in thrust axis error; measured 0.0024 deg |
| Evaluation of each criterion | recomputed in Python from the truth columns of the telemetry, with independent quaternion arithmetic, Sun model and orbital element routines | final semi-major axis, eccentricity and inclination within 1 m, 1e-7 and 1e-5 deg of the simulator's values |

## Monte Carlo robustness assessment

100 missions, each with an independent draw of the dispersions defined in the plan: injection, tip-off rates and attitude at separation, main engine thrust, specific impulse, tilt and thrust-line offset, the thrust of each thruster, mass properties and all sensor errors. 100 of 100 dispersed missions meet every criterion A1 to A7, so A9 is met. With no miss in 100 cases, the underlying proportion of missions that miss a criterion could still be as high as 3.0 % at 95 % confidence: the result is an observed success rate under the modelled dispersions, not an established reliability.

|  | Quantity | Limit | Smallest | Median | 95th percentile | Largest | Cases outside the limit |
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

## Model fidelity and scope limitations

- **The gravity model has zonal harmonics only, J2 to J4.** Tesseral harmonics act over weeks; station acquisition and station keeping, which they drive, are outside the mission scope.
- **Earth orientation uses sidereal time only, and the Sun and Moon positions come from low-precision series** (about 0.01 and 0.3 deg). Burns are planned from the navigated orbit, which absorbs both effects; propagation over months would need higher-fidelity models.
- **Propellant is modelled as rigid.** Slosh is a significant driver of thruster activity during burns; with it, attitude control during burns would use more thruster propellant and the control gains would need margin against slosh modes.
- **The solar arrays remain stowed.** No flexible modes are modelled, so structural flexibility does not constrain the control bandwidths.
- **Thruster pulses are rectangular and attitude thruster couples are ideal.** Real valves have rise and decay times, and unequal thrust within a couple produces a net force that perturbs the orbit.
- **A single star tracker head.** A real spacecraft carries two or three so that one is always clear of the Sun and the Earth; here the filter propagates on the gyro alone through each outage.
- **Ground orbit knowledge is modelled as the true orbit plus an error**, not as the product of an orbit determination from tracking data.
- **No failure detection, no safe mode, no flight software timing, memory or redundancy management.**
- **The perigee trim corrects the apogee radius once.** The lunisolar perturbation of the apogee over the following day remains in the final orbit as an eccentricity of the order of 1e-4.

## Read more

- [The nominal mission's report](mission/report.md): compliance with each criterion, the event timeline, the burns, nine figures and the run record.
- [The Monte Carlo report](monte_carlo/report.md): results by criterion, missed criteria, parameter sensitivity and the dispersions as sampled.
- [The mission plan](design/mission_plan.md): the design baseline and the acceptance criteria, fixed before any code was run.
- [Guidance, navigation and control](gnc.md): the control loops and the equations.
- [The control loops in Simulink](control_loops.md): the two Simulink models, their margins and the comparison with the C++.
- [The servicing mission](README.md): the mission that begins with this transfer, with its architecture, feasibility assessment and verification evidence.
