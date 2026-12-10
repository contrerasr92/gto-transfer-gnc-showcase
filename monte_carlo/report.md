# Monte Carlo campaign: 100 dispersed missions

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

Criterion A9 asks that A1 to A7 be met in every one of 100 missions flown with the dispersions of the plan's section 8; they are all met in 100 of the 100. No criterion is missed in any case, so A9 is met.

## Results by criterion

Each case is judged as the nominal mission is (`python/gto_tools/verdict.py`), from the true columns of its telemetry. One row per quantity measured; the statistics are over the 100 cases.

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

Cases meeting each criterion, of 100: A1 100, A2 100, A3 100, A4 100, A5 100, A6 100, A7 100, A8 100. A8, numerical health, is judged on each case too (the mission's quaternion norm and a one-hour torque-free tumble of the case's spacecraft) and is not part of A9.

![Each quantity against its limit](figures/criteria.png)

![The final orbits](figures/final_orbit.png)

## Missed criteria

No case misses a criterion: in each of the 100 cases every quantity of the table above lies within its limit, and every run finishes.

## Parameter sensitivity

### The trim against the injection's apogee

The trim's delta-V follows the injection's apogee error: over the 89 cases whose trim is flown the least-squares slope is -0.0191 m/s per km (correlation -0.999), against -0.0192 m/s per km from the impulsive relation d(r_apogee) = 4 a^2 v_p dv / mu on the orbit the first burn is commanded to leave. The largest trim is 2.98 m/s. In 11 cases the trim is planned shorter than 1 s and not flown.

![The trim against the injection's apogee](figures/trim.png)

### Propellant against the engine's torque

The thrusters' propellant grows with the engine's torque about the centre of mass, 4.54 kg per N m (correlation 0.976): the couples hold the attitude against that torque for the whole of each burn. The thrusters use 1.02 kg to 35.3 kg. The propellant used in all, 1,396.3 kg to 1,429.5 kg, follows the torque by 3.42 kg per N m (correlation 0.802); its correlation with the engine's specific impulse is -0.396, a more efficient engine burning less for the same delta-V.

![Propellant against the engine's torque](figures/propellant.png)

### The first ignition against the engine's torque

The thrust axis's largest error in the first 30 s of the first burn grows with the same torque, 0.094 deg per N m (correlation 0.998): at the first ignition the burn law's integral term starts from zero and the axis moves until it has built up the torque. The largest is 0.686 deg against A5's 2 deg. The third panel of the figure above shows it.

## Dispersions as sampled

Each case draws its own dispersions (`python/gto_tools/monte_carlo.py`, in the order its docstring gives) from a generator seeded with the campaign's seed and the case number. The sample's statistics over the 100 cases beside the plan's specification:

| Group | Quantity | Draws | Specified (plan, section 8) | Sample mean | Sample standard deviation |
|---|---|---|---|---|---|
| Injection | semi-major axis [km] | 100 | mean 24,468.1, standard deviation 40 | 24,470.5 | 37.3 |
| Injection | eccentricity | 100 | mean 0.729111, standard deviation 0.00045 | 0.729138 | 0.000511 |
| Injection | inclination [deg] | 100 | mean 27, standard deviation 0.02 | 26.9987 | 0.0173 |
| Injection | node [deg] | 100 | mean 345, standard deviation 0.2 | 344.994 | 0.212 |
| Injection | argument of perigee [deg] | 100 | mean 179.6, standard deviation 0.2 | 179.605 | 0.216 |
| Separation | body rate about each axis [deg/s] | 300 | uniform in -2 to 2: mean 0, standard deviation 1.15 | -0.03 | 1.19; drawn from -2.00 to 2.00 |
| Apogee engine | thrust, true over nominal | 100 | mean 1, standard deviation 0.005 | 0.99964 | 0.00420 |
| Apogee engine | specific impulse, true over nominal | 100 | mean 1, standard deviation 0.003 | 1.00012 | 0.00251 |
| Apogee engine | tilt toward X and toward Y [deg] | 200 | mean 0, standard deviation 0.15 | 0.011 | 0.153 |
| Apogee engine | line of action in X and in Y [mm] | 200 | mean 0, standard deviation 3 | -0.15 | 3.03 |
| Thrusters | each thrust, true over nominal | 1200 | mean 1, standard deviation 0.03 | 0.9979 | 0.0302 |
| Mass properties | dry mass offset [kg] | 100 | mean 0, standard deviation 5 | 0.07 | 5.11 |
| Mass properties | Ixx, Iyy, Izz, true over nominal | 300 | mean 1, standard deviation 0.03 | 1.0001 | 0.0308 |
| Mass properties | Ixy, Ixz, Iyz [kg m^2] | 300 | mean 0, standard deviation 10 | 0.2 | 10.1 |
| Separation | attitude: q0^2, q1^2, q2^2, q3^2 | 400 | uniform over all orientations: each mean 0.25, standard error of 100 draws 0.025 | 0.228, 0.212, 0.280, 0.279 |  |
| Sensors and orbit knowledge | the scenario's seed | 100 | the campaign's seed plus the case number | 20270302 to 20270401 |  |

## Model fidelity and scope limitations

- 100 cases bound the rate of missions that miss a criterion only loosely: with no miss in 100, the rate can still be up to 3.0 % at 95 % confidence (1 - 0.05^(1/100)).
- Each dispersion is drawn independently of the others, from the distributions of the plan's section 8. Errors that real hardware can share, such as a batch of thrusters all strong, come together here only as often as chance makes them.
- The centre of mass is not shifted sideways in any case (`truth_cm_offset_mm` stays at 0 0); the plan's section 8 disperses the engine's line of action instead, which sets the same lever. The sensors and the orbit knowledge keep their specified errors and differ from case to case only by their seed.
- The propellant is rigid (no slosh), the solar wings stay stowed (no flexible modes), and thruster pulses are rectangular. With the thrusts dispersed, the two thrusters of a couple differ, so each firing pushes the orbit by the difference of their forces; the flight software is not told.
- The Earth turns by sidereal time only, the Sun and the Moon come from low-precision series, and gravity has zonal terms only; the burns are planned from the navigated orbit, which absorbs all three.
- A single star tracker head, which the Sun and the Earth blind for parts of the mission. The orbit knowledge is a model of the ground's answer, the true orbit plus an error, not an orbit determination.
- The perigee trim sets the apogee's radius once; what the Sun and the Moon do to it over the next day stays in the final orbit as an eccentricity of the order of 1e-4.

## Run record

| Item | Value |
|---|---|
| Command | `python3 python/run_monte_carlo.py --cases 100 --docs` |
| Scenario file | `config/baseline.txt`, with each case's keys |
| Campaign seed | 20270301 |
| Cases | 100 |
| Workers | 3 processes, each flying one case at a time |
| Runs of each case | mission: `output_interval_s=10`, `burn_output_interval_s=1`, `burn_log=burns.csv`; first two hours `output_interval_s=1`; first three minutes `output_interval_s=0.1`; tumble `gravity_gradient_torque=false`, `aero_torque=false`, `solar_torque=false`, `open_loop_count=0`, `duration_s=3600`, `output_interval_s=60`; the telemetry deleted once judged |
| Python and packages | Python 3.10.9, numpy 1.25.2, scipy 1.15.3, matplotlib 3.8.2 |
| Compiler | Apple clang version 16.0.0 (clang-1600.0.26.6); flags -std=c++17 -O2 -Wall -Wextra -Wpedantic -Werror -ffp-contract=off |
| Machine | Apple M1, 8 GB |
| Run time | 4.7 min for the campaign, about 8 s of one worker per case |
