# The control loops in Simulink

The two attitude control loops of the flight software, the wheel loop and the burn loop, are built a second time as Simulink block diagrams, by script, and flown in a simulator whose integrator and quaternion algebra are MathWorks' own. This page gives the two models, their stability margins, and how they compare with the C++ flying the same two cases. Units are SI; angles are in degrees.

## The wheel loop

![The wheel loop](figures/simulink_wheel_loop.png)

The diagram is wide; it reads at full size when the image is opened.

It flies a 150 deg slew on the reaction wheels, commanded 7,200 s after separation, from the C++'s true state at the command.

| Block group | What it is |
|---|---|
| Cycle clock, slew reference | the eigenaxis slew: the reference attitude, rate and acceleration of a trapezoidal rate profile, at most 0.3 deg/s and 0.002 deg/s^2 |
| Attitude error | dq = inverse(q_ref) * q and its small-angle rotation vector 2 sign(dq0) dq_v |
| Wheel law | the quaternion feedback law at 0.2 rad/s and a damping ratio of 0.8, with the flight software's inertia, with the reference's feed-forward and the gyroscopic term w x (I w + h) cancelled |
| Wheel torques | the torque shared among the four wheels of the pyramid by the pseudo-inverse, scaled as a whole at a motor's 0.1 N m limit, and the momentum combination the body does not feel driven to zero |
| Reaction on the body, Euler's equation, body rate | Euler's equation of a rigid body carrying wheels, with the true inertia |
| Quaternion kinematics, attitude | dq/dt = 0.5 q * (0, w), integrated |
| Wheel momenta, gyro angle | the four wheels' momenta, and the integral of the body rate that the gyro reads |
| Sample blocks, mean rate over the cycle | what the flight software sees: the attitude at the start of each 0.1 s cycle and the mean rate over the cycle just ended |

## The burn loop

![The burn loop](figures/simulink_burn_loop.png)

The diagram is wide; it reads at full size when the image is opened.

It flies the first 120 s of the first apogee burn, from the C++'s true state at ignition, with the engine's torque on the body.

| Block group | What it is |
|---|---|
| Burn attitude, attitude error | the burn attitude, held fixed in inertial space, and the error rotation vector |
| Burn law, integral a cycle before | proportional, rate and integral terms at 0.4 rad/s, a damping ratio of 0.8 and an integral time of 10 s, with the flight software's inertia; the integral starts from the torque kept at the cut-off of the burn before, as on board |
| Pulse modulators, debt a cycle before | the torque asked about each axis turned into on-times of that axis's couple, the impulse still owed carried to the next cycle, nothing fired below the 20 ms minimum on-time |
| Couples, valves open, thruster torque | each couple's torque on for its on-time within the cycle; the solver finds each valve's closing by zero-crossing detection |
| Engine torque, torque on the body | the engine's misalignment torque, constant over the case, added to the couples' |
| Euler's equation, quaternion kinematics | the rigid body, as in the wheel loop |
| Sample blocks, mean rate over the cycle | what the flight software sees, as in the wheel loop |

## The margins

Each loop is taken as a sampled loop: the body 1 / (I s^2) held over a cycle, times the law as the flight software computes it, the rate as a first difference of the angle and the pulse modulator as a gain of one, on each principal axis of the true inertia with full and with empty tanks. Each line gives the smallest margins over the three axes. The plan asks for at least 6 dB and 30 deg; the burn loop's integral term makes it conditionally stable, so it also has a margin for a gain that falls, the gain-reduction margin, which the plan asks to be at least 6 dB as well.

| Loop | Case | Gain margin [dB] | Gain-reduction margin [dB] | Phase margin [deg] | Crossover [rad/s] |
|---|---|---|---|---|---|
| wheel | full tanks | 35.80 | none | 68.09 | 0.342 |
| wheel | empty tanks | 35.80 | none | 68.09 | 0.342 |
| burn | full tanks | 28.37 | -20.23 | 63.78 | 0.780 |
| burn | empty tanks | 28.36 | -20.23 | 63.78 | 0.779 |
| wheel | slew case, the Simulink model linearised | 35.81 | none | 68.10 | 0.343 |

## The comparison with the C++

![The control loops in Simulink against the C++](mission/figures/simulink_comparison.png)

| Case | Compared | Limit of the check | Measured |
|---|---|---|---|
| Wheel slew, 901 instants a second apart | the angle between the Simulink attitude and the C++ true attitude | 0.01 deg | 0.0022 deg |
| Wheel slew | each wheel's momentum | 0.1 N m s | 0.0070 N m s |
| Burn loop, 1,201 instants 0.1 s apart | the thrust axis error, Simulink against the C++ | 0.03 deg | 0.0024 deg |
| Burn loop | the largest thrust axis error in the first 30 s | within 0.03 deg of each other | Simulink 0.2431 deg, C++ 0.2434 deg |

The numbers are computed by the build of this folder from the committed Simulink results and the C++ histories of the two cases. The C++ flies with its sensors, its filter and the environment's torques; the Simulink models fly the true state, with the engine's torque in the burn case and no environmental torque. The differences are of the size of the filter's attitude error.

## What the Simulink models leave out

- The sensors and the attitude filter: the laws see the true attitude and rate, sampled as the flight software samples them.
- The environment's torques: gravity gradient, drag and radiation pressure.
- The orbit, the mode logic, the guidance other than the slew profile and the fixed burn attitude, and the burn's own cut-off.
- The change of inertia with the propellant over a case: each case flies with the true inertia of its start, constant.
