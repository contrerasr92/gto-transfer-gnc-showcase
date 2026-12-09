# Servicing a satellite in geostationary orbit: guidance, navigation and control

A simulation, in six degrees of freedom with the attitude as a quaternion and its flight software in the loop, of a servicing mission. A servicer leaves a circular parking orbit 253 km up, flies the transfer to the geostationary ring, meets a client satellite that turns at 0.2 deg/s, docks to it, stops the stack's rotation, moves the stack 2.02 deg east along the ring, and flies one revolution at the new slot pointing at the Earth; the nominal mission meets 20 of the 20 criteria it is judged on.
Of the 100 dispersed servicing missions of its Monte Carlo campaign, 92 meet every criterion and 8 miss at least one (B3 in 6, B4 in 2), so the campaign's criterion, B13, is missed; all 100 dock within the contact conditions and reach the slot.
The transfer flown on its own, by the bus the servicer is built on, has [a page of its own](transfer.md) and its own campaign, which judges criterion A9: 100 of 100 dispersed missions meet every criterion A1 to A7, so A9 is met.

[The mission in order](#the-mission-in-order): [1. parking orbit](#1-from-the-parking-orbit-to-the-transfer-orbit) · [2. transfer](#2-the-transfer-to-the-geostationary-ring) · [3. rendezvous](#3-the-rendezvous) · [4. station and docking](#4-the-station-and-the-docking) · [5. stopping the turn](#5-stopping-the-turn) · [6. slot](#6-the-move-to-the-slot) · [7. a day at the slot](#7-a-day-at-the-new-slot) · [The control loops](#the-control-loops) · [The equations](#the-equations) · [The servicing mission](#the-servicing-mission): [the result in brief](#the-result-in-brief) · [sizing the wheels](#sizing-the-wheels-for-the-docked-stack) · [what is hard](#what-is-hard-about-it-and-what-is-done) · [how it is checked](#how-the-results-are-checked) · [the campaign](#the-campaign) · [How it is put together](#how-it-is-put-together) · [Limits](#what-it-does-not-do) · [Read more](#read-more)

## The mission in order

One flight, the nominal mission, told in the order it happens; every number in this part is that flight's.

### 1. From the parking orbit to the transfer orbit

![From the parking orbit to the geostationary ring](animations/leo_to_geo.gif)

The servicer's path from the parking orbit to the geostationary ring and once round it, drawn from the telemetry a line a frame and seen from above the north pole: the stage's burn in aqua, the servicer's own burns in orange. Beside it each burn's delta-V fills as the burn is flown, with its duration and its propellant once it is over; beneath, the perigee, the apogee and the inclination. It runs through this phase and the next and ends with one revolution on the ring, the meridian that lay under the servicer at its arrival turning with it.

The servicer starts attached to the launcher's upper stage, on a circular parking orbit 253 km up at an inclination of 28.5 deg. The stage makes one burn, at the parking orbit's descending node: 172.7 s and 2,451 m/s, which raise the apogee to the geostationary altitude and turn the plane through 1.5 deg to the transfer orbit's 27.0 deg. Separation is T0, from which every time is counted; the orbit there is the one aimed at to 4.8e-09 km of semi-major axis (B1: within 2 km).

This burn is the launcher's work, not the servicer's: the stage gives 110 kN, where the servicer's engine gives 450 N.

### 2. The transfer to the geostationary ring

**Why three burns at apogee.** The transfer orbit is made circular and its 27 deg of inclination taken out in one manoeuvre at apogee, where the spacecraft is slowest and a change of direction costs least: 1,800.3 m/s for both together. The 450 N engine needs 162 minutes to deliver that, too long to count as one push at one apogee, so the manoeuvre is cut into three burns along one direction at three consecutive apogees, of 40, 35 and 25 per cent. Along one direction the three cost what the single push costs. The largest is flown first, on the orbit where the spacecraft is slowest at apogee and a long burn covers the smallest arc; the smallest is flown last, where an execution error can no longer be corrected. A short burn at perigee, after the first apogee burn, trims the apogee's radius, which the launcher leaves 82.5 km low and which burns at apogee cannot move. Each burn is planned on board from the navigated orbit, so each takes out what the one before left.

The burns as flown. Ignition and duration are the truth's; the delta-V measured is the flight software's integration of its accelerometer; the propellant is the engine's and the attitude thrusters' over the burn.

| Burn | Kind | Ignition [h] | Duration | Delta-V planned [m/s] | Delta-V measured [m/s] | Engine's propellant [kg] | Thrusters' propellant [kg] |
|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.02 | 77.0 min | 728.20 | 728.21 | 662.2 | 4.45 |
| 2 | perigee trim | 22.06 | 8.9 s | 1.59 | 1.59 | 1.3 | 0.01 |
| 3 | apogee | 27.98 | 53.3 min | 627.80 | 627.80 | 458.8 | 3.13 |
| 4 | apogee | 45.34 | 32.2 min | 450.55 | 450.55 | 276.7 | 1.91 |

**How the spacecraft is held in the transfer.** It is three-axis stabilised from the first minute to the last, and never spun. The launcher releases it tumbling; its thrusters stop the tumble on the gyro alone, in 13 s, the star tracker locks, and from then on the reaction wheels hold it. Between burns it keeps its +Y face, a stowed solar wing, on the Sun, with its +Z axis as near the celestial north pole as that allows: one fixed attitude, which stands in for the power and thermal budgets the simulation does not model. Before each burn the wheels turn it about one axis until the engine's thrust line lies along the burn's direction, which is fixed in inertial space. In the burn the thrusters take over, because the engine's thrust does not pass through the centre of mass: its torque, up to 4.4 N m, is some ten times the 0.46 N m the four wheels give about a body axis. After the cut-off the wheels turn it back to the Sun.

**Why it is not spun.** A spinning spacecraft holds its thrust direction by its own angular momentum and averages the engine's offset torque away; transfer stages with solid motors were flown so. Three things speak against it here. The burns are long, 32 to 77 min, and each is steered: the flight software measures the velocity gained and cuts off on it, and holds the thrust axis within 0.027 deg of the direction planned, which a spinner cannot do within a burn. The servicer needs three-axis control for everything after the transfer, the rendezvous, the docking and the stack, so the wheels, the thrusters, the gyro and the star tracker are on board anyway; and that star tracker gives no output above 1.0 deg/s, so a spun transfer would need sensors of its own besides a spin-up and a spin-down. And what three-axis control costs in the burns is small: 9.5 kg through the thrusters, against 1,399 kg through the engine.

![Separation: the tumble stopped on thrusters](animations/separation.gif)

The first minutes after separation, drawn from [the transfer flown on its own](transfer.md) by the same bus under the same laws: the thrusters stop the tumble, and the spacecraft turns slowly about its Y axis until the star tracker locks. One small view shows where it is on the transfer orbit, just past the perigee; the other shows the four reaction wheels in their pyramid, which stand idle here, the tumble's angular momentum being more than they hold, and take the attitude over once the star tracker has locked.

![The first apogee burn](animations/burn.gif)

The first apogee burn of [the transfer flown on its own](transfer.md), by the same bus under the same laws: the slew to the burn attitude, then the first minute after ignition, when the engine's misalignment torque first acts and the thrusters take the attitude back.

After the last apogee burn the orbit is 0.51 km from the geostationary radius, with an eccentricity of 2.9e-05 and an inclination of 0.0070 deg (A6: within 50 km, 0.005, 0.15 deg); the transfer has used 1,408.5 kg of propellant (A7: at most 1,440 kg). At T0 + 47 h, pointing at the Earth on its wheels, the servicer deploys its two solar wings.

### 3. The rendezvous

At T0 + 48 h the client is on the ring 302 km ahead of the servicer, turning at 0.2 deg/s. Three legs bring the servicer to hold points 20 km, 2 km and 200 m behind it. Each leg is a pair of impulses on the 10 N translation thrusters, a departure burn and an arrival burn, with a correction late in the leg, each planned on board from the navigated relative state; in a leg's burns the attitude couples hold the attitude.

What the servicer navigates on changes as it closes: the ground's uplinks of the two orbits first, then the lidar's range and bearing from 5 km, then, from 253 m, the pose sensor's position and attitude of the client. Each arrival at its hold point is within H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s (B2: H1: 1 km, 0.1 m/s; H2: 100 m, 0.02 m/s; H3: 5 m, 0.01 m/s).

![The servicer's path relative to the client](servicer/figures/rendezvous_path.png)

The servicer's true path relative to the client, in the client's orbit frame, with the hold points and the burns marked: the three legs, then the last two and the last one enlarged.

### 4. The station and the docking

At the 200 m hold the pose sensor measures the client's attitude and the flight software estimates its turn, over 90 min; the estimate's attitude stays within 0.110 deg of the truth and its rate within 0.0029 deg/s. The servicer then moves to its station, the point 30 m out on the client's docking axis, and goes round with the client on it, its +Z along the axis. Over a whole turn of the client counted on station the servicer's docking point stays within 0.053 m of its station, its axes within 0.089 deg of the client's, and its wheels within 22.4 % of capacity (B4: 0.10 m, 0.5 deg, 80 %).

Then the final approach along the axis. 784 s after it starts, the docking points meet 0.0060 m apart across the axis, closing at 0.0200 m/s, the axes 0.085 deg apart and turning 0.0029 deg/s relative to each other (B5: 0.05 m, 0.01 to 0.04 m/s, 1 deg, 0.05 deg/s), and the two are joined into one rigid body, the stack.

![The final approach and contact](animations/docking.gif)

The final approach as flown, drawn from the true states a telemetry line a frame: from the station 30 m out to contact 784 s later and the first half-minute of the stack, the camera fixed in inertial space at the client. The client turns with its true attitude, the servicer turns with it on its docking axis and closes along it, and each thruster that fired since the frame before shows as a plume.

### 5. Stopping the turn

![Stopping the stack's turn](animations/detumble.gif)

The capture in four acts, drawn from the telemetry: the client's turn as the servicer closes, in time-lapse; the stack turning freely after contact, as the client did, with nothing commanded; the attitude couples stopping the turn, line by line; and the stack at rest on the wheels, then turned to the Earth more slowly than the client turned. The dots fixed behind the scene and the readout of the rate show how fast it turns, and the panels give the rates, the couples' firing and the stack's angular momentum against one wheel's capacity.

At capture the two become one body, and it turns as the client did. For 300 s the flight software commands nothing: a real docking mechanism takes minutes to make the joint rigid, and no thruster should load it before then. In that time the stack turns through 60 deg, at 0.199 deg/s when it starts and 0.200 deg/s when it ends, and its angular momentum, body and wheels together, changes by 0.149 N m s, the environment's torque alone.

The plan puts the stack's angular momentum at 204 N m s (its section 3.8): more than the four wheels can take up about an arbitrary axis, 133 N m s, and twice one wheel's 100 N m s. So the attitude couples stop the turn, with an impulse of 187 N m s in this flight, and the wheels take over only once the rates are small. Every rate of the stack is below 0.05 deg/s 9.3 s after the couples start, 309.3 s after capture, on 0.078 kg of propellant (B6: within 600 s of capture, 1 kg).

The last panel's curve is the momentum of the stack and its wheels together, which only the thrusters can change: level through the free turn, it falls as the couples fire. It lies below the plan's figure because the servicer's wheels, which turned it with the client before contact, hold their share the other way; it passes close to zero where the two cancel; and what is left when the wheels take over is what they hold from then on.

When every rate has stayed below 0.05 deg/s for 30 s, 38.4 s after the couples start, the wheels take the stack over: a braking ramp of 238 s brings it to rest, and a slew of 140 deg turns it to the Earth, which it points at 1.08 h after capture.

### 6. The move to the slot

A lower orbit goes round faster than the ring turns. The first slot burn, against the velocity, lowers the stack's semi-major axis to 42,007.5 km, and the stack runs ahead of the ring, east, at 2.02 deg a day; one revolution of that drift orbit later, at the same place, the second burn, along the velocity, puts it back on the ring. Both burns are made on the stack's +Z pair of translation thrusters.

![The move to the slot, seen from the turning Earth](animations/slot_move.gif)

The move as it looks from the Earth, drawn from the telemetry: the distance east of the old slot along the ring against the height relative to the ring, the height drawn larger than the distance. The first burn makes the stack's place the top of a lower orbit: it falls a little behind at first, slower there than the ring, then drops below the ring and runs east. One revolution later it is back at the ring's height, 2.02 deg east, and the second burn keeps it there, inside B9's band. Beneath, the semi-major axis falls at the first burn and returns at the second.

![The first slot burn](animations/slot_burn.gif)

The first slot burn as flown: the slew to the burn attitude on the wheels, the hold, the +Z pair's plumes and the couples' pulses holding the axis, the cut-off and the turn back to the Earth.

The two slot burns as flown. The duration and the delta-V planned are the on-board plan's; the delta-V measured is the accelerometer's along the burn's direction; the thrust axis error is the largest angle between the true +Z and that direction from 30 s after the ignition to the cut-off.

| Burn | Ignition [h] | Duration planned [s] | Delta-V planned [m/s] | Delta-V measured [m/s] | +Z pair's propellant [kg] | Couples' propellant [kg] | Thrust axis error [deg] |
|---|---|---|---|---|---|---|---|
| 1 | 83.85 | 1,083.1 | 5.734 | 5.734 | 7.62 | 0.424 | 0.050 |
| 2 | 107.65 | 1,084.3 | 5.753 | 5.753 | 7.62 | 0.427 | 0.050 |

The stack is settled within 0.0034 and 0.0029 deg of each burn's attitude over the 5 minutes before its ignition, and its thrust axis within 0.050 and 0.050 deg of the burn's direction (B8: 0.1 deg, 1 deg). 60 s after the second burn the stack has gained 2.0196 deg of mean longitude, on an orbit of semi-major axis 42,164.60 km and eccentricity 2.5e-04 (B9: 2.0 +/- 0.05 deg, 42,164.17 +/- 2 km, 0.001).

### 7. A day at the new slot

![One revolution at the new slot, pointing at the Earth, with the torques](animations/earth_pointing.gif)

The move done, the mission goes on for one more revolution: the stack as it works from then on, at its new slot, pointing at the Earth on its wheels. The animation shows that revolution, from the orbit uplink at T0 + 110 h to the end of the mission, seen from above the north pole, the stack drawn a million times its size with its +Z axis on the Earth's centre. Beside it the pointing error to the Earth-pointing frame of the true orbit, with criterion B10's limit dashed, and two torques read from the telemetry's momenta, each a mean over the ten minutes between two frames: each wheel's, the change of its momentum, and the environment's, the change of the stack's total angular momentum, which the wheels cannot change, turned into body axes. The environment's torque is a fraction of a millinewton metre and almost all of it the Sun's radiation, since the stack's long axis lies along the radius, where the gravity gradient is close to nothing. It swings once as the stack goes round; the wheels take it up, their momenta wandering over the day and coming back close to where they started. For 53 minutes the stack crosses the Earth's shadow, grey in the view and in the panels, and there the torque falls to nothing.

Over the whole revolution the stack points at the Earth within 0.0272 deg per axis, and within 0.0269 deg over its last hour, which is what criterion B10 judges (0.1 deg). The wheels hold the stack within 0.0047 deg of the flight software's own Earth-pointing frame all day. The rest, the slow growth about y, is that frame parting from the true orbit's: the flight software carries its orbit forward from the uplink without the pull of the Sun and the Moon and without the radiation pressure, and its frame, 0.0003 deg from the true one on the uplink's line, stands 0.0235 deg from it at the end of the day. No thruster fires in the day: 0.0 s of firing and 0.000 kg of propellant. The environment's torque moves the stack's angular momentum by up to 9.3 N m s on the way and leaves 1.6 N m s after the revolution; the fullest wheel in the day holds 25.4 % of its capacity.

Before the move, the stack points at the Earth within 0.0027 deg per axis from two hours after capture to the slew to the first slot burn (B7: 0.1 deg), and its fullest wheel, from capture to the end of the mission, holds 34.2 % of its capacity (B7: 80 %).

## The control loops

The flight software closes three loops, ten times a second: the attitude on the reaction wheels, the attitude on the thrusters, and near the client the position on the translation thrusters. Each is one law, flown with the mass properties of the configuration the servicer is in: wings stowed in the transfer, wings deployed from T0 + 47 h, and the docked stack. [The equations](#the-equations) give the laws; this part shows each loop and what its blocks do, and then the two attitude loops built a second time in Simulink.

### The attitude loop on the wheels

![The attitude loop on the wheels](figures/loop_wheels.png)

It holds the attitude in cruise, flies every slew, carries the servicer round the client on station, and holds the stack from the wheels' take-over to the end.

| Block | What it does |
|---|---|
| Attitude guidance | builds the reference attitude from two directions, one body axis laid on the first and another as near the second as that allows (in cruise +Y on the Sun, in Earth pointing +Z on the Earth's centre, on station the client's own axes), and turns from one reference to the next about one fixed axis on a trapezoid of rate; it gives the reference's attitude, rate and acceleration |
| Attitude error | the rotation from the reference to the estimated attitude as a small rotation vector, taken the short way round, and the rate less the reference's |
| Wheel law | quaternion feedback: a torque in proportion to the attitude error and to the rate error, through the inertia tensor the flight software holds, with the torque the reference's acceleration asks and the gyroscopic torque of the body and its wheels added; on station an integral term takes out a torque that is steady in body axes |
| Torque distribution | shares the torque among the four wheels by the pseudo-inverse of their axis matrix, scaled as a whole if a motor would pass its limit, so that the torque keeps its direction; the one combination of wheel momenta that the body does not feel is driven to zero |
| Wheels and body | the motors turn the wheels and, by reaction, the body; the environment's torques act on the body |
| Gyro, star tracker, attitude filter | the gyro's angle over each cycle and the star tracker's quaternion feed a multiplicative extended Kalman filter, which gives the attitude and the gyro's bias; with the tracker blinded it runs on the gyro alone |
| Momentum management | when a wheel passes 60 per cent of its capacity, thruster pulses push against the stored momentum while the wheels hold the attitude, until every wheel is below 10 per cent |

The one law in its four settings:

| Configuration | Natural frequency | Damping ratio | Integral time | Slews |
|---|---|---|---|---|
| wings stowed, in the transfer | 0.2 rad/s | 0.8 | none | at most 0.3 deg/s and 0.002 deg/s^2 |
| wings deployed, in the rendezvous and the hold | 0.05 rad/s | 0.8 | none | at most 0.2 deg/s and 0.0005 deg/s^2 |
| wings deployed, on station and in the final approach | 0.05 rad/s | 0.8 | 100 s | the client's own turn |
| the docked stack | 0.02 rad/s | 0.8 | none | at most 0.05 deg/s and 0.0001 deg/s^2 |

The loop slows as the wings deploy and again on the stack, to stay well below the first bending frequency of long wings, which the rigid model does not contain.

### The attitude loop on the thrusters

![The attitude loop on the thrusters](figures/loop_thrusters.png)

It acts wherever a torque is beyond the wheels: stopping the tumble at separation and the stack's turn after capture, holding the thrust axis in a burn, unloading the wheels.

| Block | What it does |
|---|---|
| Burn guidance | in a burn the reference is the thrust direction, fixed in inertial space; in the transfer's burns it is steered along the velocity still to be gained, the planned delta-V less what the accelerometer has measured, and the engine is cut off when none is left along the thrust axis |
| Attitude error | as in the wheel loop; in a detumble the rate alone, about the rate commanded |
| Thruster law | in a burn proportional, rate and integral terms: the integral holds the steady torque of a thrust line that misses the centre of mass; in the transfer its value at one cut-off is the start of the next burn, and a slot burn starts from zero; in a detumble the rate term alone, with nothing asked while the rate error about an axis is below 0.015 deg/s |
| Pulse modulators | one for each body axis: each cycle the impulse asked is added to what is still owed, the axis's couple fires for the owed impulse divided by its torque, and while that on-time is below 20 ms nothing fires and the debt is carried, so a small torque arrives as an occasional minimum pulse and none is lost |
| Thruster couples and body | twelve attitude thrusters of 10 N in six couples, one for each sense about each body axis; the engine's offset torque, or on the stack the +Z pair's, acts on the body |
| Gyro, star tracker, attitude filter | as in the wheel loop; in a detumble the gyro alone |

| Use | Terms | Natural frequency | Damping ratio | Integral time |
|---|---|---|---|---|
| the detumble at separation and the stack's after capture | rate | 0.2 rad/s | 0.8 | none |
| the transfer's burns, on the engine | proportional, rate, integral | 0.4 rad/s | 0.8 | 10 s |
| the stack's slot burns, on the +Z pair | proportional, rate, integral | 0.1 rad/s | 0.8 | 20 s |

### The position loop near the client

![The position loop near the client](figures/loop_position.png)

It holds the servicer's place relative to the client from the arrival at the 200 m hold point to contact.

| Block | What it does |
|---|---|
| Reference | a position relative to the client, with its velocity and acceleration: the hold point on the client's orbit; the way in to the station's circle, the wait there and the taking up of the client's turn; the station on the client's docking axis, turning with the client as estimated; and in the final approach the same point with the gap closing |
| Position law | an acceleration in proportion to the position error and to the velocity error, with the thrust acceleration that keeps the servicer on the reference added; from taking up the client's turn an integral term, kept in body axes |
| Pulse modulators | the acceleration turned to body axes and given by each axis's pair of 10 N thrusters as pulses, on a common period of 2 s, so that thrust falls in few cycles |
| Translation thrusters and relative motion | the pairs' thrust moves the servicer relative to the client, each on its own orbit |
| Relative navigation | an extended Kalman filter of the servicer's position and velocity relative to the client: it propagates on the difference of the modelled gravity at the two and on the accelerometer, and takes the ground's relative orbit uplinks, the lidar's range and angles and, inside 250 m, the pose sensor's position of the docking point; the lidar's alignment and the client's centre of mass are carried as consider parameters |
| The client's rotation filter | the pose sensor's attitude of the client feeds a filter of the client's attitude and rate, which turns the station and gives the attitude loop its reference |

It flies at a natural frequency of 0.03 rad/s and a damping ratio of 0.8, with an integral time of 170 s.

### The loops in Simulink

The two attitude loops are built a second time as Simulink block diagrams, by script, and each is flown from the C++'s true state through a case of the mission: a slew on the wheels and the start of a burn on the thrusters, for the bus in the transfer and for the docked stack. The Simulink models see the true attitude and rate, sampled as the flight software samples them; the C++ flies with its sensors and its filter.

![The wheel loop in Simulink](figures/simulink_wheel_loop.png)

The wheel loop as Simulink draws it; the diagram is wide and reads at full size when the image is opened. [The control loops in depth](control_loops.md) names each block and gives the burn loop's diagram.

![The stack's control loops in Simulink against the C++](servicer/figures/stack_simulink_comparison.png)

On the stack: the slew from Earth pointing to the first slot burn's attitude, 60 min on the wheels, in which the Simulink attitude stays within 0.0023 deg of the C++'s (limit 0.01 deg) and each wheel's momentum within 0.0249 N m s (limit 0.1 N m s); and the first 300 s of the first slot burn on the couples, in which the two angles of +Z to the burn's direction differ by at most 0.0012 deg (limit 0.005 deg).

![The control loops in Simulink against the C++](mission/figures/simulink_comparison.png)

In [the transfer flown on its own](transfer.md), by the bus with its smaller wheels: a 150 deg slew, in which the two attitudes differ by at most 0.0022 deg (limit 0.01 deg), and the first 120 s of the first apogee burn, in which the two thrust axis errors differ by at most 0.0024 deg (limit 0.03 deg).

The stability margins of each loop, taken as a sampled loop on each principal axis with the tanks full and empty, or for the stack at capture and at the end of the mission; each line is the smallest over the axes and the mass cases. The plans ask for at least 6 dB and 30 deg, and for a gain-reduction margin of 6 dB as well where an integral term makes a loop conditionally stable:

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

The models block by block, the stack's cases and what the Simulink models leave out: [the control loops in depth](control_loops.md).

## The equations

The mathematics that the simulation and its flight software carry out, in the notation of the two plans, which name the source of each. A vector's subscript is the frame of its components: i inertial (Earth-centred, the J2000 equator and equinox), b body. Units are SI.

### Attitude

The attitude is a unit quaternion, scalar first, with the Hamilton product. $`q = (q_0, \mathbf q_v)`$ turns the components of a vector from inertial to body axes,

```math
\mathbf v_b = A(q)\,\mathbf v_i , \qquad A(q) = (q_0^2 - \mathbf q_v\cdot\mathbf q_v)\,E + 2\,\mathbf q_v \mathbf q_v^{\mathsf T} - 2\,q_0\,[\mathbf q_v\times] ,
```

with $`E`$ the identity, and it follows the body's angular velocity $`\boldsymbol\omega`$, relative to the inertial frame and in body axes, by

```math
\dot q = \tfrac12\; q \otimes (0, \boldsymbol\omega) .
```

The error of an attitude against its reference is itself a rotation; for a small one it is a rotation vector, taken the short way round:

```math
\delta q = q_{\mathrm{ref}}^{-1} \otimes q , \qquad \delta\boldsymbol\theta = 2\,\mathrm{sign}(\delta q_0)\,\delta\mathbf q_v .
```

### Rotation

Euler's equations for a rigid body that carries wheels, with $`I`$ the inertia tensor about the centre of mass and $`\mathbf h`$ the wheels' angular momentum in body axes:

```math
I\,\dot{\boldsymbol\omega} = -\,\boldsymbol\omega \times (I\boldsymbol\omega + \mathbf h) - \dot{\mathbf h} + \mathbf T_{\mathrm{thrusters}} + \mathbf T_{\mathrm{engine}} + \mathbf T_{\mathrm{gravity\ gradient}} + \mathbf T_{\mathrm{drag}} + \mathbf T_{\mathrm{radiation}} .
```

The total angular momentum $`I\boldsymbol\omega + \mathbf h`$, turned to inertial axes, changes only by the external torques. The wheels exchange momentum with the body and cannot remove it: that is why thrusters stop a tumble and unload the wheels. The gravity-gradient torque, with $`\hat{\mathbf r}_b`$ the direction from the Earth's centre to the spacecraft in body axes, and the torque of a force $`\mathbf F`$ that acts at a lever $`\mathbf l`$ from the centre of mass (a thruster, the drag, the radiation pressure) are

```math
\mathbf T_{\mathrm{gravity\ gradient}} = \frac{3\mu}{r^3}\; \hat{\mathbf r}_b \times (I\,\hat{\mathbf r}_b) , \qquad \mathbf T = \mathbf l \times \mathbf F .
```

The four wheels' spin axes $`\mathbf a_k`$ form a pyramid, each 35.26 deg above the body's X-Y plane, at azimuths of 45, 135, 225 and 315 deg. With the axes as the columns of $`A_w`$ and the wheels' momenta about their axes in $`\mathbf h_w`$,

```math
\mathbf h = A_w\,\mathbf h_w , \qquad \boldsymbol\tau_w = -A_w^{\mathsf T}\,(A_w A_w^{\mathsf T})^{-1}\,\mathbf T , \qquad A_w\,\mathbf n = 0 \quad\text{for}\quad \mathbf n = \tfrac12\,(1, -1, 1, -1) :
```

the motor torques $`\boldsymbol\tau_w`$ are the smallest that give the body the torque $`\mathbf T`$, and $`\mathbf n`$ is the one combination of wheel momenta that the body does not feel.

### Translation

Cowell's formulation: the accelerations are summed and integrated as they are,

```math
\ddot{\mathbf r} = -\frac{\mu}{r^3}\,\mathbf r + \mathbf a_{J_2, J_3, J_4} + \mathbf a_{\mathrm{Sun}} + \mathbf a_{\mathrm{Moon}} + \mathbf a_{\mathrm{drag}} + \mathbf a_{\mathrm{radiation}} + \frac{1}{m}\,A(q)^{\mathsf T} \sum_k \mathbf F_{k,b} , \qquad \dot m = -\sum_k \frac{F_k}{I_{\mathrm{sp},k}\; g_0} ,
```

each firing thruster's force $`\mathbf F_{k,b}`$ turned from body to inertial axes by the true attitude. Position, velocity, attitude, rate, mass and the wheels' momenta, with the integrals the gyro and the accelerometer sample, go forward together by a fourth-order Runge-Kutta step of one flight software cycle, 0.1 s, split where a valve closes within it.

### The control laws

On the wheels, quaternion feedback with the reference's feed-forward and the gyroscopic term cancelled, for a natural frequency $`\omega_n`$ and a damping ratio $`\zeta`$:

```math
\mathbf T = -I\,(\omega_n^2\,\delta\boldsymbol\theta + 2\zeta\omega_n\,\delta\boldsymbol\omega) + I\,\dot{\boldsymbol\omega}_{\mathrm{ref}} + \boldsymbol\omega \times (I\boldsymbol\omega + \mathbf h) , \qquad \delta\boldsymbol\omega = \boldsymbol\omega - \boldsymbol\omega_{\mathrm{ref}} .
```

In Euler's equations, with the tensor the flight software holds equal to the true one, this leaves a small error the equation of a damped oscillator on every axis, $`\delta\ddot\theta + 2\zeta\omega_n\,\delta\dot\theta + \omega_n^2\,\delta\theta = 0`$, whatever the axis's moment of inertia. On station an integral torque $`\boldsymbol\tau_b`$, kept in body axes, is added over each cycle $`\Delta t`$ and subtracted from the law, each of its components held within 0.15 N m:

```math
\boldsymbol\tau_b \leftarrow \boldsymbol\tau_b + \frac{\omega_n^2}{T_a}\; I\,\delta\boldsymbol\theta\;\Delta t .
```

On the thrusters in a burn, proportional, rate and integral terms whose three gains place the loop's roots at the pair of $`\omega_n`$ and $`\zeta`$ and at $`-1/T_i`$:

```math
\mathbf T = -I\,\Big(k_p\,\delta\boldsymbol\theta + k_d\,\delta\boldsymbol\omega + k_i \int \delta\boldsymbol\theta\,dt\Big) , \qquad k_p = \omega_n^2 + \frac{2\zeta\omega_n}{T_i} , \quad k_d = 2\zeta\omega_n + \frac{1}{T_i} , \quad k_i = \frac{\omega_n^2}{T_i} .
```

A couple gives a fixed torque $`T_c`$ while it fires, so each axis's torque goes through a pulse modulator that keeps the impulse $`J`$ still owed:

```math
J \leftarrow J + T\,\Delta t , \qquad t_{\mathrm{on}} = \min\!\Big(\frac{|J|}{T_c},\ \Delta t\Big) , \qquad J \leftarrow J - \mathrm{sign}(J)\,T_c\,t_{\mathrm{on}} ,
```

with nothing fired, and the debt kept, while $`t_{\mathrm{on}}`$ is below the valve's 20 ms; the debt carried to the next cycle is held within $`T_c\,\Delta t`$, so a torque beyond the couple's is not stored up. Near the client the position follows the same pattern, an acceleration through the pairs' pulse modulators:

```math
\mathbf a = -\omega_n^2\,(\mathbf r - \mathbf r_{\mathrm{ref}}) - 2\zeta\omega_n\,(\mathbf v - \mathbf v_{\mathrm{ref}}) - \mathbf i + \mathbf a_{\mathrm{ref}} , \qquad \mathbf i_b \leftarrow \mathbf i_b + \frac{\omega_n^2}{T_i}\,(\mathbf r - \mathbf r_{\mathrm{ref}})_b\,\Delta t ,
```

with $`\mathbf a_{\mathrm{ref}}`$ the thrust acceleration that keeps the servicer on the reference and $`\mathbf i`$ the integral $`\mathbf i_b`$ turned to inertial axes, each of its components held within 0.0002 m/s^2.

### The attitude filter

A multiplicative extended Kalman filter. The estimate is a quaternion $`\hat q`$ and a gyro bias $`\hat{\mathbf b}`$; the filter's state is the error of that estimate, a small rotation $`\delta\boldsymbol\theta`$ from the estimated to the true body frame and the bias error $`\delta\mathbf b`$. The gyro carries the estimate forward, $`\hat{\boldsymbol\omega} = \boldsymbol\omega_{\mathrm{gyro}} - \hat{\mathbf b}`$, and the error follows

```math
\frac{d}{dt}\begin{bmatrix}\delta\boldsymbol\theta\\ \delta\mathbf b\end{bmatrix} = \begin{bmatrix} -[\hat{\boldsymbol\omega}\times] & -E\\ 0 & 0\end{bmatrix} \begin{bmatrix}\delta\boldsymbol\theta\\ \delta\mathbf b\end{bmatrix} + \begin{bmatrix} -\boldsymbol\eta_v\\ \boldsymbol\eta_u \end{bmatrix} ,
```

with $`\boldsymbol\eta_v`$ the gyro's rate noise and $`\boldsymbol\eta_u`$ the noise that drives its bias. A star tracker sample $`q_{\mathrm{st}}`$ gives the residual $`\mathbf y`$, the rotation vector of $`\hat q^{-1} \otimes q_{\mathrm{st}}`$, which measures $`\delta\boldsymbol\theta`$ itself, $`H = [E\ \ 0]`$:

```math
K = P H^{\mathsf T}\,(H P H^{\mathsf T} + R)^{-1} , \qquad \begin{bmatrix}\delta\boldsymbol\theta\\ \delta\mathbf b\end{bmatrix} = K\,\mathbf y , \qquad P \leftarrow (E - K H)\,P\,(E - K H)^{\mathsf T} + K R K^{\mathsf T} .
```

The rotation is then folded into the quaternion, $`\hat q \leftarrow \hat q \otimes \delta q(\delta\boldsymbol\theta)`$, the bias corrected, and the error set back to zero, so the quaternion keeps its unit norm by construction. The filter of the client's rotation is built the same way, with Euler's equations in the gyro's place.

The relative navigation is an extended Kalman filter of position and velocity that takes its measurements one scalar at a time and carries, without estimating them, the parameters a measurement also depends on: the lidar's alignment, or the client's centre of mass. With $`P`$ the state's covariance, $`B`$ the parameters' and $`C`$ the covariance of the one with the other, a scalar measurement of variance $`r`$ and residual $`y`$, sensitive to the state $`\mathbf x`$ by the row $`\mathbf h_x`$ and to the parameters by $`\mathbf h_b`$, gives

```math
s = \mathbf h_x P\,\mathbf h_x^{\mathsf T} + 2\,\mathbf h_x C\,\mathbf h_b^{\mathsf T} + \mathbf h_b B\,\mathbf h_b^{\mathsf T} + r , \qquad \mathbf k = \frac{P\,\mathbf h_x^{\mathsf T} + C\,\mathbf h_b^{\mathsf T}}{s} , \qquad \mathbf x \leftarrow \mathbf x + \mathbf k\,y ,
```

```math
P \leftarrow P - s\,\mathbf k\,\mathbf k^{\mathsf T} , \qquad C \leftarrow C - \mathbf k\,(\mathbf h_x C + \mathbf h_b B) :
```

the gain and the covariance count what the parameters leave unknown, and $`B`$ stays as it is.

### The manoeuvres

The speed on an orbit of semi-major axis $`a`$ at the radius $`r`$, and the cost of one impulse that changes both the speed and, by $`\Delta i`$, the plane:

```math
v^2 = \mu\,\Big(\frac{2}{r} - \frac{1}{a}\Big) , \qquad \Delta v = \sqrt{v_1^2 + v_2^2 - 2\,v_1 v_2 \cos\Delta i} .
```

At the transfer orbit's apogee, from its speed there to the geostationary speed through 27 deg, that is 1,800.3 m/s; three burns along that one direction at three apogees cost the same. What a burn costs in propellant, and how long an engine of thrust $`F`$ takes to give it:

```math
\Delta v = I_{\mathrm{sp}}\,g_0 \ln\frac{m_0}{m_1} , \qquad t = \frac{(m_0 - m_1)\,I_{\mathrm{sp}}\,g_0}{F} .
```

In a burn the thrust axis is steered along the velocity still to be gained, the planned delta-V less the accelerometer's integral, and the engine is cut off when none is left along the thrust axis:

```math
\mathbf v_g(t) = \Delta\mathbf v_{\mathrm{plan}} - \int_{t_{\mathrm{ignition}}}^{t} \mathbf a_{\mathrm{measured}}\,dt .
```

A small burn $`\Delta v`$ along the velocity at perigee moves the apogee's radius, and a change $`\Delta a`$ of a ring orbit's semi-major axis, which costs $`\Delta v`$ at each end, makes the spacecraft drift along the ring in each revolution by $`\Delta\lambda`$:

```math
\Delta r_{\mathrm{apogee}} = \frac{4\,a^2\,v_{\mathrm{perigee}}}{\mu}\,\Delta v , \qquad \Delta\lambda = -3\pi\,\frac{\Delta a}{a} , \qquad \Delta v = \frac{v}{2a}\,\Delta a .
```

### Relative motion and the docking

Near the client the servicer's motion in the client's orbit frame ($`x`$ along the client's radius, $`y`$ along its motion, $`z`$ along the orbit normal), with $`n`$ the client's mean motion and $`\mathbf a`$ the servicer's thrust acceleration, follows the equations of Clohessy and Wiltshire:

```math
\ddot x - 2n\,\dot y - 3n^2 x = a_x , \qquad \ddot y + 2n\,\dot x = a_y , \qquad \ddot z + n^2 z = a_z .
```

Their solution over a time is a transition matrix, from which the first impulse of a leg to a hold point follows; the flight software refines it by Newton's method on its own orbit model of both spacecraft, and the second impulse stops the servicer at the hold point:

```math
\begin{bmatrix}\mathbf r(t)\\ \mathbf v(t)\end{bmatrix} = \begin{bmatrix}\Phi_{rr} & \Phi_{rv}\\ \Phi_{vr} & \Phi_{vv}\end{bmatrix} \begin{bmatrix}\mathbf r_0\\ \mathbf v_0\end{bmatrix} , \qquad \Delta\mathbf v_1 = \Phi_{rv}^{-1}\,(\mathbf r_{\mathrm{hold}} - \Phi_{rr}\,\mathbf r_0) - \mathbf v_0 .
```

On station the servicer, of mass $`M`$, goes round the client's angular momentum at the client's rate $`\omega`$ on a circle of radius $`D`$, held on it by its thrusters; it takes up that turn at the wheels' slew acceleration $`\alpha`$, in a time $`t`$ and from a lead angle $`\varphi`$:

```math
F = M\,\omega^2 D , \qquad t = \frac{\omega}{\alpha} , \qquad \varphi = \frac{\omega^2}{2\alpha} .
```

At contact the two bodies become one. The join keeps their linear momentum and their angular momentum about the common centre of mass, the wheels keeping theirs. The sum is taken in inertial axes: each body's own angular momentum turned by its own attitude, $`A_s`$ the servicer's attitude matrix and $`A_c`$ the client's, and that of the two centres of mass about the common one, with $`\Delta\mathbf r`$ and $`\Delta\mathbf v`$ the servicer's position and velocity relative to the client. The stack's body axes are the servicer's, and its rate follows in them:

```math
\mathbf H_i = A_s^{\mathsf T}\,(I_s\,\boldsymbol\omega_s + \mathbf h) + A_c^{\mathsf T}\,I_c\,\boldsymbol\omega_c + \frac{m_s\,m_c}{m_s + m_c}\;\Delta\mathbf r \times \Delta\mathbf v , \qquad \boldsymbol\omega_{\mathrm{stack}} = I_{\mathrm{stack}}^{-1}\,(A_s\,\mathbf H_i - \mathbf h) .
```

## The servicing mission

The servicer is the transfer's spacecraft, the same bus, tanks, engine, thrusters, gyro and accelerometer, with its solar wings deployed after the transfer, four larger reaction wheels in a pyramid, a second star tracker head, twelve translation thrusters of 10 N and a docking system with its rendezvous sensors on its +Z face. The client is a communications satellite of two tonnes at the end of its life, turning freely under the environment's torques.

### The result in brief

The servicer's plan adds criteria B1 to B13 to the transfer's A1 to A8, all fixed before any code of the servicer ran; B13 is judged on the campaign, the others on the nominal mission. All 20 criteria judged on it, A1 to B12, are met.

**Under dispersion.** 92 of 100 dispersed missions meet every criterion A1 to A7 and B1 to B11; cases missing a criterion: B3 in 6, B4 in 2, so B13 is missed. The worst values: B3's pose part 110.2 % of its limit (case 99), B4's station error 0.1011 m against 0.1 m (case 16).

Each criterion as the mission's report judges it:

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
| B3 | relative navigation. Lidar, from 5 min after it acquires to 10 min after the pose sensor's first sample: position error to the larger of 1 % of the range and 0.5 m; velocity error. Pose sensor, after that: docking point error to sqrt(0.02^2 + (0.001 d)^2) m; velocity error; client's attitude and rate errors | lidar: 6.6 % of the limit, 1.83 mm/s; pose: 72.9 % of the limit, 1.08 mm/s, 0.110 deg, 0.0029 deg/s | lidar: 100 %, 5 mm/s; pose: 100 %, 2 mm/s, 0.5 deg, 0.01 deg/s | met |
| B4 | the station, over the turn of the client that ends when the flight software has counted one turn: docking point from its station; misalignment; wheel momentum | 0.053 m; 0.089 deg; 22.4 % of capacity; smallest distance between the centres of mass before the final approach 34.68 m | 0.10 m; 0.5 deg; 80 % | met |
| B5 | approach and contact: centres of mass before the final approach; lateral offset in it; at contact lateral offset, closing speed, lateral speed, misalignment, relative rate | 34.68 m; 0.028 m, 9 % of the limit; at contact 0.0060 m, 0.0200 m/s, 5.5e-05 m/s, 0.085 deg, 0.0029 deg/s; captured | 30 m; sqrt(0.10^2 + (0.02 gap)^2) m; 0.05 m, 0.01 to 0.04 m/s, 0.01 m/s, 1.0 deg, 0.05 deg/s | met |
| B6 | the stack's detumble: every true rate below 0.05 deg/s, from within 600 s of capture to the wheels' take-over; the attitude thrusters' propellant to it | 309.3 s after capture; 0.078 kg; take-over 338.4 s after capture | 600 s; 1 kg | met |
| B7 | the stack's Earth pointing per axis from capture + 2 h to the first slot slew; wheel momentum from capture to the end | 0.0027 deg; 34.2 % of capacity | 0.1 deg; 80 % | met |
| B8 | the burn attitude from 5 min before each slot burn; the true +Z to the burn's direction from 30 s after its ignition to its cut-off | 0.0034 deg; 0.050 deg (2 burns) | 0.1 deg; 1.0 deg | met |
| B9 | 60 s after the second slot burn: mean longitude east of that at T0 + 82 h; semi-major axis; eccentricity | 2.0196 deg; 42,164.60 km; 2.5e-04 | 2.0 +/- 0.05 deg; 42,164.17 +/- 2 km; 0.001 | met |
| B10 | the stack's Earth pointing per axis over the last hour | 0.0269 deg | 0.1 deg | met |
| B11 | propellant from T0 + 48 h to the end | 26.07 kg | 45 kg | met |
| B12 | numerical health: the client's quaternion norm error; linear and angular momentum through the join | 4.4e-16; 8.0e-17 and 2.2e-16 | 1e-9; 1e-9 | met |

### Sizing the wheels for the docked stack

The transfer's wheels hold 70 N m s and give 0.1 N m each; the stack weighs 3,760 kg, with a largest moment of inertia of 58,505 kg m^2. The wheel sizing study flew the stack on a grid of wheel sizes and on four sizes sold for spacecraft of this mass, four wheels in a pyramid and any three of them with one out of use: the momentum the wheels take at capture from the rate the thrusters leave, the momentum and the torque of a 180 deg turn, the hold over three days, and following and stopping the client's own rate. 26 of its 28 grid points control the stack with four wheels and with three.

The servicer flies 100 N m s and 0.2 N m per wheel, a size of the study's list. With it the stack's 180 deg turn is done in 53 min against the transfer wheel's 76; the four wheels stop a stack turning at up to 0.2 deg/s on their own; and a capture with one wheel out takes the wheels alone to 76 % of capacity, where the transfer's wheel would reach 107 %.

In the nominal mission the fullest wheel from capture to the end, slews and slot burns included, holds 34.2 % of its capacity, and on station, carrying the servicer round with the client, 22.4 %. Over the campaign the stack's fullest wheel reaches 60.1 % (case 68) and the station's 43.7 % (case 21), against B7's and B4's 80 %. The study: [the wheel sizing study](wheel_study/report.md).

### What is hard about it, and what is done

| Difficulty | What the design does | What it gives |
|---|---|---|
| A client that turns, and docks only along its own docking axis | the pose sensor's attitude of the client feeds a filter of the client's attitude and rate; the station is the point 30 m out on the client's docking axis, turning with the client as estimated, and the servicer takes up the turn and flies round on it with its +Z along the axis | the client's attitude known within 0.110 deg and its rate within 0.0029 deg/s; the docking point within 0.053 m of its station over a whole turn |
| The +Z pair that holds the servicer on its circle turns it when its two thrusters differ in thrust | the wheel law has an integral term on station, with an integral time of 100 s, which takes out a torque steady in body axes | without it the plan (section 6.6) expects a steady misalignment of 0.17 deg per sigma of thrust difference at 0.2 deg/s and 0.39 deg at 0.3 deg/s, against B4's 0.5 deg; with it the misalignment on station is 0.089 deg in the nominal mission and at most 0.291 deg over the campaign (case 28) |
| A docking point 2.8 m from the client's centre of mass, which the flight software knows to 2 cm per axis | the relative filter navigates the docking point the pose sensor sees, and carries the client's centre of mass as consider parameters: it does not estimate them, but its covariance and its gain count them | B3's pose part at 72.9 % of its limit in the nominal mission; over the campaign its median is 83.0 % and its largest 110.2 %, above the limit in 6 cases |
| Contact within centimetres and millimetres per second, on 10 N thrusters | the position law's pulses go on a common period of 2 s for the three pairs, so that thrust falls in few cycles and the navigation's velocity is spoiled in few; the gap closes at 5 cm/s, then at 2 cm/s from 5 m | the lateral offset in the approach at most 9 % of its limit; at contact 0.0060 m across the axis and 0.0200 m/s closing |
| A stack of twice the servicer's mass on the same actuators | the flight software forms the stack on board at the latch, from its own mass table and the client's nominal build; after the free turn the couples take out the stack's rate with a rate-only law, then the wheels bring it to rest on a braking ramp at the stack's slew acceleration before the turn to the Earth | the stack's rates below 0.05 deg/s 9.3 s after the couples start; the on-board centre of mass 0.037 m from the true; the ramp 238 s long |
| A burn through a centre of mass that is not on the thrust line | the couples hold the stack in the slot burns with proportional, rate and integral terms at 0.1 rad/s and an integral time of 20 s, the stack's tensor in the law | the thrust axis within 0.050 deg of the burn's direction, on 0.42 kg of the couples' propellant in the first burn |
| An on-board orbit that drifts between uplinks: each burn leaves what the accelerometer misses in it | the ground uplinks the orbit once the docking is over, before the stack's pointing is judged, and with each slot burn's command | the Earth-pointing reference 0.0080 deg from the true orbit's frame just before the uplink after the docking, 0.0006 deg just after it |

### How the results are checked

Each result below is computed a second time by code that shares nothing with the first, in Python or in Simulink, and every test runs on each change to the repository, as for the transfer. The limit is the test's, fixed before the code ran; a measured value is added where a results file of this folder holds one.

| Result | Second check | Agreement the test requires |
|---|---|---|
| The stage's burn into the transfer orbit | the leg flown again from the burn's controls with SciPy's DOP853 and the force model written again, the start and the thrust direction from rotations of its own | 1 m and 1 mm/s at separation; measured 7.0e-05 m and 1.0e-07 m/s |
| The client's rotation | Euler's equations written again and integrated by DOP853 over six hours; with its torques, a second model of the client from its placement to T0 + 72 h | 1e-6 rad and 1e-9 rad/s; with the torques 1e-4 rad and 1e-8 rad/s |
| Rendezvous burns | each impulse computed again from the navigated states the burn log records | 1e-6 m/s per component |
| Relative navigation and the client's rotation filter | both filters replayed from the mission's navigation log, with the pose update and the consider parameters of the client's centre of mass | states and standard deviations within 1e-9 of their size |
| The station and the final approach | their references formed again on every line from the line's estimates | 1e-9 of their size |
| The join | the two bodies joined again from the contact log | linear and angular momentum 1e-9 of their size; the stack's mass properties 1e-12 |
| The on-board stack and the braking ramp | the stack built again from the mass table and the client's nominal build; the ramp formed again from the take-over's state | 1e-9 of their size; the ramp's attitude within 1e-9 rad |
| Slot burn plans | each plan made again with its own J2 model, an eighth-order integrator and its own root finding | duration within 1e-5 of the plan's, direction within 1e-9 rad; measured 4.4e-10 and 7.6e-14 rad for the first burn |
| The longitude gained | the classical mean longitude from Kepler's equation against the verdict's from equinoctial elements | 1e-9 rad |
| The animations | the docking points as the docking animation draws them, each body turned by its own true attitude about its own centre of mass, against the gap and lateral offset the simulator writes | 1e-6 m on every line of the final approach |
| The stack's wheel loop | the loop built again in Simulink, flown through the slew to the first slot burn's attitude, 60 min from the C++'s state | 0.01 deg in attitude, 0.1 N m s per wheel; measured 0.0023 deg and 0.0249 N m s |
| The stack's burn loop | the loop built again in Simulink, flown through the first 300 s of the first slot burn | 0.005 deg between the two angles of +Z to the burn's direction; measured 0.0012 deg |

The loops, their margins and the comparisons' figures: [the control loops](#the-loops-in-simulink).

### The campaign

100 servicing missions, each with its own draw of the servicer plan's dispersions (its section 8) on top of the transfer's: the client's orbit, motion and mass properties, the translation thrusters' thrusts, the relative sensors' errors. 92 of 100 dispersed missions meet every criterion A1 to A7 and B1 to B11; cases missing a criterion: B3 in 6, B4 in 2, so B13 is missed. With 8 of 100 cases missing a criterion, the rate of missions that miss one lies between 3.5 % and 15.2 % at 95 % confidence.

Every miss:

|  | Value that misses | Cases outside | Worst | Limit | Cases that miss it and meet every later criterion |
|---|---|---|---|---|---|
| B3 | pose sensor: docking point error, share of its limit | 6: 14, 61, 62, 79, 88, 99 | 110.2 % (case 99) | at most 100 % | 6 of 6 |
| B4 | docking point from its station | 2: 16, 52 | 0.101 m (case 16) | at most 0.1 m | 2 of 2 |

What the campaign's report says drives them:

- **B3's pose part.** From the pose sensor's first sample the docking point's error is the relative filter's own average of the sensor's noise; a miss is a large excursion of that average, which neither the client's true mass properties nor the time spent near the client foretells. Of the drawn values the one that correlates most with the share of the limit, Ixz [kg m^2], does so at only -0.23.
- **B4's station error.** The docking point is judged from the truth, while the servicer flies its station on the client's attitude as the rotation filter estimates it, and an error in that attitude moves the station over the 32 m from the client's docking point to the servicer's centre of mass. The station error correlates with the largest error of the estimated client attitude at +0.37, and with the client's rate at +0.05.

What the campaign shows of the docking and the slot: B5, the docking within the contact conditions, is met in 100 of the 100 cases, and B9, the slot reached, in 100; the mean longitude gained lies between 1.9749 and 2.0196 deg.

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
| B2 | H1: distance from the hold point [m] | at most 1,000 m | 59.8 | 156.7 | 82 | 15.7 % | 0 |
| B2 | H1: speed relative to the hold point [mm/s] | at most 100 mm/s | 3.18 | 9.24 | 48 | 9.2 % | 0 |
| B2 | H2: distance from the hold point [m] | at most 100 m | 5.62 | 11.7 | 1 | 11.7 % | 0 |
| B2 | H2: speed relative to the hold point [mm/s] | at most 20 mm/s | 1.32 | 2.87 | 38 | 14.3 % | 0 |
| B2 | H3: distance from the hold point [m] | at most 5 m | 0.417 | 0.865 | 97 | 17.3 % | 0 |
| B2 | H3: speed relative to the hold point [mm/s] | at most 10 mm/s | 0.546 | 1.28 | 61 | 12.8 % | 0 |
| B3 | lidar: position error, share of its limit [%] | at most 100 % | 6.11 | 8.81 | 13 | 8.8 % | 0 |
| B3 | lidar: velocity error [mm/s] | at most 5 mm/s | 1.94 | 3.72 | 1 | 74.4 % | 0 |
| B3 | pose sensor: docking point error, share of its limit [%] | at most 100 % | 83.0 | 110.2 | 99 | 110.2 % | 6 |
| B3 | pose sensor: velocity error [mm/s] | at most 2 mm/s | 0.902 | 1.24 | 82 | 61.9 % | 0 |
| B3 | pose sensor: client's attitude error [deg] | at most 0.5 deg | 0.119 | 0.150 | 66 | 30.1 % | 0 |
| B3 | pose sensor: client's rate error [deg/s] | at most 0.01 deg/s | 0.00262 | 0.00482 | 66 | 48.2 % | 0 |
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
| B6 | time from capture to every rate below 0.05 deg/s [s] | at most 600 s | 310.0 | 315.2 | 83 | 52.5 % | 0 |
| B6 | attitude thrusters' propellant to the take-over [kg] | at most 1 kg | 0.0837 | 0.126 | 26 | 12.6 % | 0 |
| B7 | Earth pointing error, largest component [deg] | at most 0.1 deg | 0.00219 | 0.00296 | 72 | 3.0 % | 0 |
| B7 | largest wheel momentum from capture [% of capacity] | at most 80 % of capacity | 37.6 | 60.1 | 68 | 75.1 % | 0 |
| B8 | slot burn 1: burn attitude error before ignition [deg] | at most 0.1 deg | 0.00293 | 0.00487 | 54 | 4.9 % | 0 |
| B8 | slot burn 1: thrust axis error [deg] | at most 1 deg | 0.0246 | 0.108 | 79 | 10.8 % | 0 |
| B8 | slot burn 2: burn attitude error before ignition [deg] | at most 0.1 deg | 0.00287 | 0.00389 | 73 | 3.9 % | 0 |
| B8 | slot burn 2: thrust axis error [deg] | at most 1 deg | 0.0241 | 0.109 | 79 | 10.9 % | 0 |
| B9 | mean longitude gained [deg] | 2.0 +/- 0.05 deg | 2.00 | 1.97 | 42 | 50.2 % | 0 |
| B9 | semi-major axis [km] | 42,164.17 +/- 2 km | 42,164.1 | 42,162.7 | 81 | 75.6 % | 0 |
| B9 | eccentricity | at most 0.001 | 1.99e-04 | 4.42e-04 | 82 | 44.2 % | 0 |
| B10 | Earth pointing error over the last hour, largest component [deg] | at most 0.1 deg | 0.0245 | 0.0411 | 100 | 41.1 % | 0 |
| B11 | propellant from T0 + 48 h [kg] | at most 45 kg | 24.9 | 28.7 | 75 | 63.7 % | 0 |
| B12 | linear momentum through the join, relative change | at most 1e-09 | 8.04e-17 | 2.24e-16 | 91 | 0.0 % | 0 |
| B12 | angular momentum through the join, relative change | at most 1e-09 | 3.14e-16 | 9.63e-16 | 4 | 0.0 % | 0 |
| B12 | client's quaternion norm error | below 1e-09 | 4.44e-16 | 4.44e-16 | 1 | 0.0 % | 0 |

![B3's pose part over the campaign](servicer_monte_carlo/figures/pose_error.png)

![The station error against the client's rate](servicer_monte_carlo/figures/station_error.png)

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

## What it does not do

- **Gravity has zonal terms only, J2 to J4.** The tesseral terms act over weeks; station keeping, which they drive, is outside the mission.
- **The Earth turns by sidereal time only, and the Sun and Moon come from low-precision series** (about 0.01 and 0.3 deg). The burns are planned from the navigated orbit, which absorbs both; a propagation over months would need better models.
- **Every body is rigid, and the propellant with it.** Slosh is a real driver of thruster activity in a burn, and wings 25 and 31 m across have bending modes; the loops are slowed on the deployed wings and on the stack to stay below those modes, which is an assumption of the design, not a result.
- **The launcher's stage flies a burn planned beforehand** on the simulation's own force model. A real stage steers in closed loop; its errors are represented by the error of its aim. The phasing of the transfer with the client's longitude is not flown.
- **Thruster pulses are rectangular, the couples are ideal, and there is no plume.** Real valves have rise and tail-off times, a couple's two thrusts differ, which pushes the orbit, and the translation thrusters that brake the approach fire toward the client.
- **The join is instantaneous and rigid.** A real mechanism captures, pulls in and latches over minutes, and its loads set the contact conditions; here the conditions are assumed, and the five minutes for which the stack is left to turn freely stand for the time the mechanism takes.
- **The lidar and the pose sensor are models of their outputs**, and the pose sensor works from any side and in any light. The orbit uplinks are models of the ground's answer, the true orbit plus an error, not an orbit determination from tracking.
- **The accelerometer's bias is constant in a flight**, so the average the flight software takes in coast leaves only the instrument's noise; a real bias wanders with temperature.
- **The flight software knows the client's nominal mass properties** and does not estimate the true ones after docking.
- **The wings deploy in one step and do not turn to follow the Sun.**
- **The approach is not designed to be passively safe, and no failure is simulated**: no failure detection, no safe mode, no flight software timing, memory or redundancy management.

## Read more

- [The servicing mission's report](servicer/report.md): the verdict, the events, every phase from the injection to the slot move, the figures and the run record.
- [The servicing campaign's report](servicer_monte_carlo/report.md): the distributions, every miss, what drives what, the dispersions as drawn.
- [The wheel sizing study](wheel_study/report.md): the bodies, the grid of wheel sizes, the cases and the second checks.
- [The servicing mission's plan](design/servicer_mission_plan.md): the servicer, the client, the guidance, navigation and control, and the acceptance criteria, fixed before the servicer's code ran.
- [The control loops in depth](control_loops.md): the Simulink models block by block, their margins and the comparisons with the C++.
- [The transfer on its own](transfer.md): the transfer flown by the bus alone, with its verdict, its burns, its checks and its Monte Carlo campaign.
- [The mission plan](design/mission_plan.md): the design baseline and the acceptance criteria, fixed before any code ran.
- [Code excerpts](code_excerpts.md): short passages that show how the code is written.
- [Notice](NOTICE.md): what this folder is, its rights and its references.
