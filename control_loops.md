# The control loops in Simulink

The two attitude control loops of the flight software, the wheel loop and the burn loop, are rebuilt as Simulink block diagrams, by script, and run in Simulink, whose integrator and quaternion algebra are independent of the C++ code. This page describes the two models, their stability margins and their comparison with the C++ for the same two cases; then the servicer's loops, which use the same control laws with the solar arrays deployed and on the docked stack, with their margins and the two stack cases. Units are SI; angles are in degrees.

## The wheel loop

![The wheel loop](figures/simulink_wheel_loop.png)

The diagram is wide; it is legible at full size when the image is opened.

The model runs a 150 deg slew on the reaction wheels, commanded 7,200 s after separation, starting from the C++ truth state at the command.

| Block group | Content |
|---|---|
| Cycle clock, slew reference | the eigenaxis slew: the reference attitude, rate and acceleration of a trapezoidal rate profile, at most 0.3 deg/s and 0.002 deg/s^2 |
| Attitude error | dq = inverse(q_ref) * q and its small-angle rotation vector 2 sign(dq0) dq_v |
| Wheel law | the quaternion feedback law at 0.2 rad/s and a damping ratio of 0.8, using the flight software's inertia tensor, with feed-forward of the reference acceleration and cancellation of the gyroscopic term w x (I w + h) |
| Wheel torques | the torque distributed among the four wheels of the pyramid by the pseudo-inverse, with all four commands scaled together at a motor's 0.1 N m limit, and the null-space momentum combination driven to zero |
| Reaction on the body, Euler's equation, body rate | Euler's equation for a rigid body carrying wheels, with the true inertia tensor |
| Quaternion kinematics, attitude | dq/dt = 0.5 q * (0, w), integrated |
| Wheel momenta, gyro angle | the momenta of the four wheels, and the integral of the body rate measured by the gyro |
| Sample blocks, mean rate over the cycle | the inputs to the flight software: the attitude at the start of each 0.1 s cycle and the mean rate over the preceding cycle |

## The burn loop

![The burn loop](figures/simulink_burn_loop.png)

The diagram is wide; it is legible at full size when the image is opened.

The model runs the first 120 s of the first apogee burn, starting from the C++ truth state at ignition, with the main engine's disturbance torque acting on the body.

| Block group | Content |
|---|---|
| Burn attitude, attitude error | the burn attitude, held fixed in inertial space, and the error rotation vector |
| Burn law, integral a cycle before | proportional, rate and integral terms at 0.4 rad/s, a damping ratio of 0.8 and an integral time of 10 s, using the flight software's inertia tensor; the integral term starts from the torque stored at the cut-off of the previous burn, as on board |
| Pulse modulators, debt a cycle before | the commanded torque about each axis converted to on-times of that axis's couple, with the impulse deficit carried to the next cycle and no pulse fired below the 20 ms minimum on-time |
| Couples, valves open, thruster torque | each couple's torque applied for its on-time within the cycle; the solver locates each valve closure by zero-crossing detection |
| Engine torque, torque on the body | the main engine's misalignment torque, constant over the case, added to the torque of the couples |
| Euler's equation, quaternion kinematics | the rigid body, as in the wheel loop |
| Sample blocks, mean rate over the cycle | the inputs to the flight software, as in the wheel loop |

## The margins

Each loop is analysed as a sampled-data loop: the plant 1 / (I s^2) with a zero-order hold over one cycle, in series with the control law as the flight software computes it, with the rate formed as a first difference of the angle and the pulse modulator represented by unity gain, on each principal axis of the true inertia tensor with full and with empty tanks, or for the docked stack with its propellant at capture and at the end of the mission. Each row gives the smallest margins over the three axes; the servicer's loops (wheel deployed, wheel station, wheel stack, burn stack) are described in [the servicer's loops](#the-servicers-loops). The plan requires at least 6 dB and 30 deg; the burn loop's integral term makes it conditionally stable, so it also has a margin against a reduction in gain, the gain-reduction margin, which the plan also requires to be at least 6 dB.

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

| Case | Quantity compared | Test tolerance | Measured |
|---|---|---|---|
| Wheel slew, 901 instants a second apart | the angle between the Simulink attitude and the C++ true attitude | 0.01 deg | 0.0022 deg |
| Wheel slew | each wheel's momentum | 0.1 N m s | 0.0070 N m s |
| Burn loop, 1,201 instants 0.1 s apart | the thrust axis error, Simulink against the C++ | 0.03 deg | 0.0024 deg |
| Burn loop | the largest thrust axis error in the first 30 s | within 0.03 deg of each other | Simulink 0.2431 deg, C++ 0.2434 deg |

The values are computed when these pages are built, from the committed Simulink results and the C++ histories of the two cases. The C++ runs with its sensor models, its attitude filter and the environmental torques; the Simulink models use the true state, with the main engine's torque in the burn case and no environmental torque. The differences are comparable in magnitude to the filter's attitude error. The comparison verifies the implementation of the control laws and the rigid-body dynamics against an independent implementation of the same equations; it does not validate the plant model against hardware.

## The servicer's loops

The servicer uses the two control laws of the transfer with the inertia tensor of its current configuration and at reduced bandwidth, to stay well below the first bending frequency of its long solar arrays, which the rigid-body model does not include:

| Loop | Configuration | Control law |
|---|---|---|
| wheel deployed | the servicer with its solar arrays deployed, from deployment to the station | the wheel law at 0.05 rad/s and a damping ratio of 0.8 |
| wheel station | the same, from the acceleration to the client's rotation rate to contact | the same law with an integral term, integral time 100 s, each component of its torque limited to 0.15 N m: it rejects the steady disturbance torque of the +Z thruster pair that supplies the centripetal force on station |
| wheel stack | the docked stack, from the handover to the reaction wheels after detumbling | the wheel law at 0.02 rad/s and a damping ratio of 0.8, the four wheels of 0.2 N m |
| burn stack | the docked stack in a slot burn, the +Z translation pair firing | proportional, rate and integral terms at 0.1 rad/s, a damping ratio of 0.8 and an integral time of 20 s, on the attitude couples |

The smallest margins over the three axes and the two mass cases of each loop (the plan requires 6 dB and 30 deg, and a gain-reduction margin of 6 dB for the loops with an integral term):

- Wheel loop with the solar arrays deployed: gain margin 47.9 dB, phase margin 69.4 deg at 0.085 rad/s.
- The same on station, with its integral term: gain margin 47.9 dB, gain-reduction margin -18.1 dB, phase margin 67.8 deg at 0.082 rad/s.
- Wheel loop on the stack: gain margin 55.9 dB, phase margin 69.7 deg at 0.034 rad/s.
- Burn loop on the stack: gain margin 39.5 dB, gain-reduction margin -17.5 dB, phase margin 66.2 deg at 0.217 rad/s.

### The stack's two cases

The two Simulink models above are generated again by the same scripts from the stack's case files: the wheel loop with the stack's inertia tensor, its four wheels and the environmental torque recorded by the C++ for the stack, held constant over each interval of the C++ history and expressed in body axes (over the hour of the slew the gravity-gradient and radiation-pressure torques change the stack's momentum by about 1.3 N m s, which the wheels absorb); the burn loop with the stack's inertia tensor and the attitude thruster couples and, in place of the main engine torque, the true torque of the +Z pair about the stack's true centre of mass, constant over the case; a slot burn starts its integral term from zero.

![The stack's control loops in Simulink against the C++](servicer/figures/stack_simulink_comparison.png)

| Case | Quantity compared | Test tolerance | Measured |
|---|---|---|---|
| Stack slew, from Earth pointing to the first slot burn attitude, 632 lines of the C++ history over 60 min | the angle between the Simulink attitude and the C++ true attitude | 0.01 deg | 0.0023 deg |
| Stack slew | each wheel's momentum | 0.1 N m s | 0.0249 N m s |
| Stack burn, the first 300 s of the first slot burn, 3,001 lines 0.1 s apart | the angle between body +Z and the burn direction, Simulink against the C++ | 0.005 deg | 0.0012 deg |
| Stack burn | the largest such angle in the first 60 s | within 0.005 deg of each other | Simulink 0.0539 deg, C++ 0.0534 deg |
| Stack burn | the angle from 120 s on, both runs | below 0.005 deg | at most 0.0012 deg |

The stack cases start more than three days into the mission. By then, floating-point rounding differences between machines have changed individual thruster pulses during the rendezvous and the approach, and each such pulse changes the subsequent trajectory. The Simulink results are therefore compared with the committed C++ history from which they were initialised, and that history is compared with a new run to within the variation expected between machines for the same design.

## Limitations of the Simulink models

- The sensors and the attitude filter: the control laws use the true attitude and rate, sampled at the flight software's rate.
- The environmental torques: gravity gradient, drag and radiation pressure.
- The orbit, the mode logic, guidance other than the slew profile and the fixed burn attitude, and the burn cut-off logic.
- The change of inertia with propellant mass during a case: each case uses the true inertia tensor at its start, held constant.
- In the stack cases, the client's flexibility and the docking mechanism's stiffness: the stack is a single rigid body, as in the C++.
