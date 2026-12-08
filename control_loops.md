# The control loops in Simulink

The two attitude control loops of the flight software, the wheel loop and the burn loop, are built a second time as Simulink block diagrams, by script, and flown in a simulator whose integrator and quaternion algebra are MathWorks' own. This page gives the two models, their stability margins, and how they compare with the C++ flying the same two cases; then the servicer's loops, the same laws with the wings deployed and on the docked stack, with their margins and the stack's two cases. Units are SI; angles are in degrees.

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

Each loop is taken as a sampled loop: the body 1 / (I s^2) held over a cycle, times the law as the flight software computes it, the rate as a first difference of the angle and the pulse modulator as a gain of one, on each principal axis of the true inertia with full and with empty tanks, or for the docked stack with its propellant at capture and at the end of the mission. Each line gives the smallest margins over the three axes; the servicer's loops (wheel deployed, wheel station, wheel stack, burn stack) are described in [the servicer's loops](#the-servicers-loops). The plan asks for at least 6 dB and 30 deg; the burn loop's integral term makes it conditionally stable, so it also has a margin for a gain that falls, the gain-reduction margin, which the plan asks to be at least 6 dB as well.

| Loop | Case | Gain margin [dB] | Gain-reduction margin [dB] | Phase margin [deg] | Crossover [rad/s] |
|---|---|---|---|---|---|
| wheel | full tanks | 35.80 | none | 68.09 | 0.342 |
| wheel | empty tanks | 35.80 | none | 68.09 | 0.342 |
| burn | full tanks | 28.37 | -20.23 | 63.78 | 0.780 |
| burn | empty tanks | 28.36 | -20.23 | 63.78 | 0.779 |
| wheel | slew case, the Simulink model linearised | 35.81 | none | 68.10 | 0.343 |
| wheel deployed | full tanks | 47.93 | none | 69.42 | 0.085 |
| wheel deployed | empty tanks | 47.93 | none | 69.42 | 0.085 |
| wheel station | full tanks | 47.93 | -18.06 | 67.83 | 0.082 |
| wheel station | empty tanks | 47.93 | -18.06 | 67.83 | 0.082 |
| wheel stack | the stack at capture | 55.91 | none | 69.68 | 0.034 |
| wheel stack | the stack at the end | 55.91 | none | 69.67 | 0.034 |
| burn stack | the stack at capture | 39.50 | -17.55 | 66.18 | 0.217 |
| burn stack | the stack at the end | 39.50 | -17.55 | 66.17 | 0.217 |

## The comparison with the C++

![The control loops in Simulink against the C++](mission/figures/simulink_comparison.png)

| Case | Compared | Limit of the check | Measured |
|---|---|---|---|
| Wheel slew, 901 instants a second apart | the angle between the Simulink attitude and the C++ true attitude | 0.01 deg | 0.0022 deg |
| Wheel slew | each wheel's momentum | 0.1 N m s | 0.0070 N m s |
| Burn loop, 1,201 instants 0.1 s apart | the thrust axis error, Simulink against the C++ | 0.03 deg | 0.0024 deg |
| Burn loop | the largest thrust axis error in the first 30 s | within 0.03 deg of each other | Simulink 0.2431 deg, C++ 0.2434 deg |

The numbers are computed by the build of this folder from the committed Simulink results and the C++ histories of the two cases. The C++ flies with its sensors, its filter and the environment's torques; the Simulink models fly the true state, with the engine's torque in the burn case and no environmental torque. The differences are of the size of the filter's attitude error.

## The servicer's loops

The servicer flies the transfer's two laws with the tensor of the configuration it is in, and slower, to stay well below the first bending frequency of its long wings, which the rigid model does not contain:

| Loop | Configuration | Law |
|---|---|---|
| wheel deployed | the servicer with its wings deployed, from the deployment to the station | the wheel law at 0.05 rad/s and a damping ratio of 0.8 |
| wheel station | the same, from taking up the client's turn to contact | the same law with an integral term, integral time 100 s, each component of its torque held within 0.15 N m: it takes out the steady torque of the +Z pair that keeps the servicer on its circle round the client |
| wheel stack | the docked stack, from the wheels' take-over after the detumble | the wheel law at 0.02 rad/s and a damping ratio of 0.8, the four wheels of 0.2 N m |
| burn stack | the docked stack in a slot burn, the +Z translation pair firing | proportional, rate and integral terms at 0.1 rad/s, a damping ratio of 0.8 and an integral time of 20 s, on the attitude couples |

The smallest margins over the three axes and the two mass cases of each (the plan asks for 6 dB and 30 deg, and for the loops with an integral term a gain-reduction margin of 6 dB as well):

- Wheel loop with the wings deployed: gain margin 47.9 dB, phase margin 69.4 deg at 0.085 rad/s.
- The same on station, with its integral term: gain margin 47.9 dB, gain-reduction margin -18.1 dB, phase margin 67.8 deg at 0.082 rad/s.
- Wheel loop on the stack: gain margin 55.9 dB, phase margin 69.7 deg at 0.034 rad/s.
- Burn loop on the stack: gain margin 39.5 dB, gain-reduction margin -17.5 dB, phase margin 66.2 deg at 0.217 rad/s.

### The stack's two cases

The two Simulink models above are built a second time by the same scripts from the stack's case files: the wheel loop with the stack's tensor, its four wheels and the environment's torque the C++ measured on the stack, held over each interval of the C++ history and turned into body axes (over the slew's hour the gravity gradient and the radiation pressure turn the stack's momentum by about 1.3 N m s, which the wheels take up); the burn loop with the stack's tensor and the couples, and in the engine torque's place the +Z pair's true torque about the stack's true centre of mass, constant over the case; a slot burn starts its integral from zero.

![The stack's control loops in Simulink against the C++](servicer/figures/stack_simulink_comparison.png)

| Case | Compared | Limit of the check | Measured |
|---|---|---|---|
| Stack slew, from Earth pointing to the first slot burn's attitude, 632 lines of the C++ history over 60 min | the angle between the Simulink attitude and the C++ true attitude | 0.01 deg | 0.0023 deg |
| Stack slew | each wheel's momentum | 0.1 N m s | 0.0250 N m s |
| Stack burn, the first 300 s of the first slot burn, 3,001 lines 0.1 s apart | the angle between body +Z and the burn's direction, Simulink against the C++ | 0.005 deg | 0.0012 deg |
| Stack burn | the largest such angle in the first 60 s | within 0.005 deg of each other | Simulink 0.0539 deg, C++ 0.0534 deg |
| Stack burn | the angle from 120 s on, both runs | below 0.005 deg | at most 0.0012 deg |

The stack's cases start more than three days into the mission, where the last digits of a machine's arithmetic decide single thruster pulses of the rendezvous and the approach, and each pulse what follows; so the Simulink results are held to the committed C++ history they were flown from, and that history is held to a fresh flight within what a flight of the same design can differ by between machines.

## What the Simulink models leave out

- The sensors and the attitude filter: the laws see the true attitude and rate, sampled as the flight software samples them.
- The environment's torques: gravity gradient, drag and radiation pressure.
- The orbit, the mode logic, the guidance other than the slew profile and the fixed burn attitude, and the burn's own cut-off.
- The change of inertia with the propellant over a case: each case flies with the true inertia of its start, constant.
- In the stack's cases, the client's own flexibility and the docking mechanism's stiffness: the stack is one rigid body, as in the C++.
