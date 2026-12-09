# Mission architecture and concept of operations

The servicing mission phase by phase, as the simulation flies it, with the reasoning behind each phase and the animations drawn from its telemetry. The summary, the feasibility assessment and the verification evidence are on [the front page](README.md); the loops and the equations behind each phase are in [guidance, navigation and control](gnc.md).

[1. Injection](#1-injection-from-the-parking-orbit) · [2. Orbital transfer](#2-orbital-transfer-to-geo) · [3. Rendezvous](#3-rendezvous) · [4. Proximity operations and docking](#4-proximity-operations-and-docking) · [5. Post-capture detumbling](#5-post-capture-detumbling) · [6. GEO longitude relocation](#6-geo-longitude-relocation) · [7. One revolution at the new longitude](#7-one-revolution-at-the-new-longitude)

## 1. Injection from the parking orbit

![From the parking orbit to geostationary orbit](animations/leo_to_geo.gif)

The servicer's path from the parking orbit to the GEO orbit and once round it, drawn from the telemetry a line a frame and seen from above the north pole: the stage's burn in aqua, the servicer's own burns in orange. Beside it each burn's delta-V fills as the burn is flown, with its duration and its propellant once it is over; beneath, the perigee, the apogee and the inclination.

The servicer starts attached to the launcher's upper stage, on a circular parking orbit 253 km up at an inclination of 28.5 deg. The stage makes one burn, at the parking orbit's descending node: 172.7 s and 2,451 m/s, which raise the apogee to the geostationary altitude and turn the plane through 1.5 deg to the transfer orbit's 27.0 deg. Separation starts at T0.

This burn is the launcher's work, not the servicer's: the stage gives 110 kN, where the servicer's engine gives 450 N.

## 2. Orbital transfer to GEO

**Why three burns at apogee.** The transfer orbit is made circular and its 27 deg of inclination taken out in one manoeuvre at apogee, where the spacecraft is slowest and a change of direction costs least: 1,800.3 m/s for both together. The 450 N engine needs 162 minutes to deliver that, too long to count as one push at one apogee, so the manoeuvre is cut into three burns along one direction at three consecutive apogees. The largest is flown first, on the orbit where the spacecraft is slowest at apogee and a long burn covers the smallest arc; the smallest is flown last. A short burn at perigee, after the first apogee burn, trims the apogee's radius. Each burn is planned on board from the navigated orbit.

The burns as flown. Ignition and duration are the truth's; the delta-V measured is the flight software's integration of its accelerometer; the propellant is the engine's and the attitude thrusters' over the burn.

| Burn | Kind | Ignition [h] | Duration | Delta-V planned [m/s] | Delta-V measured [m/s] | Engine's propellant [kg] | Thrusters' propellant [kg] |
|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.02 | 77.0 min | 728.20 | 728.21 | 662.2 | 4.45 |
| 2 | perigee trim | 22.06 | 8.9 s | 1.59 | 1.59 | 1.3 | 0.01 |
| 3 | apogee | 27.98 | 53.3 min | 627.80 | 627.80 | 458.8 | 3.13 |
| 4 | apogee | 45.34 | 32.2 min | 450.55 | 450.55 | 276.7 | 1.91 |

**How the spacecraft is held in the transfer.** It is three-axis stabilised from the first minute to the last, and never spun. The launcher releases it tumbling; its thrusters stop the tumble on the gyro alone, in 13 s, the star tracker locks, and from then on the reaction wheels hold it. Between burns it keeps its +Y face, a stowed solar wing, on the Sun, with its +Z axis as near the celestial north pole as that allows: one fixed attitude, which stands in for the power and thermal budgets the simulation does not model. Before each burn the wheels turn it about one axis until the engine's thrust line lies along the burn's direction, which is fixed in inertial space. In the burn the thrusters take over, because the engine's thrust does not pass through the centre of mass: its torque, up to 4.4 N m, is some ten times the 0.46 N m the four wheels give about a body axis. After the cut-off the wheels turn it back to the Sun.

![Separation: the tumble stopped on thrusters](animations/separation.gif)

The first minutes after separation, drawn from [the transfer flown on its own](transfer.md) by the same bus under the same laws: the thrusters stop the tumble, and the spacecraft turns slowly about its Y axis until the star tracker locks. One small view shows where it is on the transfer orbit, just past the perigee; the other shows the four reaction wheels in their pyramid, which stand idle here, the tumble's angular momentum being more than they hold, and take the attitude over once the star tracker has locked.

![The first apogee burn](animations/burn.gif)

The first apogee burn of [the transfer flown on its own](transfer.md), by the same bus under the same laws: the slew to the burn attitude, then the first minute after ignition, when the engine's misalignment torque first acts and the thrusters take the attitude back.

After the last apogee burn the orbit is 0.51 km from the geostationary radius, with an eccentricity of 2.9e-05 and an inclination of 0.0070 deg; the transfer has used 1,408.5 kg of propellant. At T0 + 47 h, pointing at the Earth on its wheels, the servicer deploys its two solar wings.

## 3. Rendezvous

At T0 + 48 h the client is at GEO, 302 km ahead of the servicer, with a tumble of 0.2 deg/s. Three legs bring the servicer to hold points 20 km, 2 km and 200 m behind it. Each leg is a pair of impulses on the 10 N translation thrusters, a departure burn and an arrival burn, with a correction late in the leg, each planned on board from the navigated relative state; in a leg's burns the attitude thrusters hold the attitude.

What the servicer navigates on changes as it closes: the ground's uplinks of the two orbits first, then the lidar's range and bearing from 5 km, then, from 253 m, a sensor that measures the client's relative position and attitude. Each arrival at its hold point is within H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s.

![The servicer's path relative to the client](servicer/figures/rendezvous_path.png)

The servicer's true path relative to the client, in the client's orbit frame, with the hold points and the burns marked: the three legs, then the last two and the last one enlarged.

## 4. Proximity operations and docking

At the 200 m hold the relative position and attitude sensor measures the client's attitude and the flight software estimates its turn, over 90 min; the estimate's attitude stays within 0.110 deg of the truth and its rate within 0.0029 deg/s. The servicer then moves to its station, the point 30 m out on the client's docking axis, and goes round with the client on it, its +Z along the axis. Over a whole turn of the client counted on station the servicer's docking point stays within 0.053 m of its station, its axes within 0.089 deg of the client's, and its wheels within 22.4 % of capacity.

Then the final approach along the axis. 784 s after it starts, the docking points meet 0.0060 m apart across the axis, closing at 0.0200 m/s, the axes 0.085 deg apart and turning 0.0029 deg/s relative to each other, and the two are joined into one rigid body, the combined spacecraft stack (the stack).

![The final approach and contact](animations/docking.gif)

The final approach as flown, drawn from the true states a telemetry line a frame: from the station 30 m out to contact 784 s later and the first half-minute of the stack, the camera fixed in inertial space at the client. The client turns with its true attitude, the servicer turns with it on its docking axis and closes along it, and each thruster that fired since the frame before shows as a plume.

## 5. Post-capture detumbling

![Stopping the stack's turn](animations/detumble.gif)

The capture in four acts, drawn from the telemetry: the client's turn as the servicer closes; the stack turning freely after contact, as the client did, with nothing commanded; the thrusters stopping the turn, line by line; and the stack at rest on the wheels, then turned to the Earth more slowly than the client turned. The dots fixed behind the scene and the readout of the rate show how fast it turns, and the panels give the rates, the thrusters' firing and the stack's angular momentum against one wheel's capacity.

At capture the two become one body, and it turns as the client did. For 300 s the flight software commands nothing: a real docking mechanism takes minutes to make the joint rigid, and no thruster should load it before then. In that time the stack turns through 60 deg, at 0.199 deg/s when it starts and 0.200 deg/s when it ends, and its angular momentum, body and wheels together, changes by 0.149 N m s, the environment's torque alone.

When the two join, the stack is turning, and that turn carries 204 N m s of angular momentum. The wheels cannot stop it: each holds at most 100 N m s, and in their tilted pyramid configuration the four together are only sure of 133 N m s whichever way the turn points. So the thrusters stop the turn, with an impulse of 187 N m s in this flight, and the wheels take over only once the rates are small.

The last panel shows the stack's total angular momentum: the body's and the wheels' added together. Only the thrusters can change that total, so it stays level while the stack turns freely and falls when they fire. It starts below the 204 N m s above because that figure is for the body alone. Before contact the servicer turned itself to follow the client by spinning its wheels the opposite way, so at capture the wheels hold momentum that points against the body's, and the total is the body's less the wheels'. As the thrusters stop the body the total falls to nearly zero, where what is left of the body's momentum equals the wheels', and then comes back up a little. Once the body is still, what remains is the wheels' own momentum, and that is what they carry from then on.

When every rate has stayed below 0.05 deg/s for 30 s, 38.4 s after the thrusters start, the wheels take the stack over: a braking ramp of 238 s brings it to rest, and a slew of 140 deg turns it to the Earth, which it points at 1.08 h after capture.

## 6. GEO longitude relocation

The stack is relocated 2.0 deg east along the geostationary orbit, to a new longitude slot, by two burns, which the reports call the slot burns. The first slot burn, against the velocity, lowers the stack's semi-major axis to 42,007.5 km, and the stack drifts east at 2.02 deg a day; one revolution of that drift orbit later, at the same place, the second burn, along the velocity, puts it back to its designated location. Both burns are made on the stack's +Z pair of translation thrusters.

![The move to the slot, seen from the turning Earth](animations/slot_move.gif)

The move as it looks from the Earth, drawn from the telemetry: the distance east of the old slot along the GEO orbit against the height above or below GEO altitude, the height drawn larger than the distance. The first burn makes the stack's place the top of a lower orbit: it falls a little behind at first, then drops below GEO altitude and runs east. One revolution later it is back at geostationary altitude, 2.02 deg east, and the second burn keeps it there. Beneath, the semi-major axis falls at the first burn and returns at the second.

![The first slot burn](animations/slot_burn.gif)

The first slot burn as flown: the slew to the burn attitude on the wheels, the hold, the +Z pair's plumes and the attitude thrusters' pulses holding the axis, the cut-off and the turn back to the Earth.

The two slot burns as flown. The duration and the delta-V planned are the on-board plan's; the delta-V measured is the accelerometer's along the burn's direction; the thrust axis error is the largest angle between the true +Z and that direction from 30 s after the ignition to the cut-off.

| Burn | Ignition [h] | Duration planned [s] | Delta-V planned [m/s] | Delta-V measured [m/s] | +Z pair's propellant [kg] | Couples' propellant [kg] | Thrust axis error [deg] |
|---|---|---|---|---|---|---|---|
| 1 | 83.85 | 1,083.1 | 5.734 | 5.734 | 7.62 | 0.424 | 0.050 |
| 2 | 107.65 | 1,084.3 | 5.753 | 5.753 | 7.62 | 0.427 | 0.050 |

The stack is settled within 0.0034 and 0.0029 deg of each burn's attitude over the 5 minutes before its ignition, and its thrust axis within 0.050 and 0.050 deg of the burn's direction. 60 s after the second burn the stack has gained 2.0196 deg of mean longitude, on an orbit of semi-major axis 42,164.60 km and eccentricity 2.5e-04.

## 7. One revolution at the new longitude

![One revolution at the new slot, pointing at the Earth, with the torques](animations/earth_pointing.gif)

The move done, the mission goes on for one more revolution: the stack as it works from then on, at its new slot, pointing at the Earth on its wheels. The animation shows that revolution, from the orbit uplink at T0 + 110 h to the end of the mission, seen from above the north pole, the stack drawn a million times its size with its +Z axis on the Earth's centre. Beside it the pointing error to the Earth-pointing frame of the true orbit, with its 0.1 deg limit dashed, and two torques read from the telemetry's momenta, each a mean over the ten minutes between two frames: each wheel's, the change of its momentum, and the environment's, the change of the stack's total angular momentum, which the wheels cannot change, turned into body axes. The environment's torque is a fraction of a millinewton metre and almost all of it the Sun's radiation, since the stack's long axis lies along the radius, where the gravity gradient is close to nothing. It swings once as the stack goes round; the wheels take it up, their momenta wandering over the day and coming back close to where they started. For 53 minutes the stack crosses the Earth's shadow, grey in the view and in the panels, and there the torque falls to nothing.

Over the whole revolution the stack points at the Earth within 0.0272 deg per axis, and within 0.0269 deg over its last hour. The wheels hold the stack within 0.0047 deg of the flight software's own Earth-pointing frame all day. The rest, the slow growth about y, is that frame parting from the true orbit's: the flight software carries its orbit forward from the uplink without the pull of the Sun and the Moon and without the radiation pressure, and its frame, 0.0003 deg from the true one on the uplink's line, stands 0.0235 deg from it at the end of the day. No thruster fires in the day: 0.0 s of firing and 0.000 kg of propellant. The environment's torque moves the stack's angular momentum by up to 9.3 N m s on the way and leaves 1.6 N m s after the revolution; the fullest wheel in the day holds 25.4 % of its capacity.

Before the move, the stack points at the Earth within 0.0027 deg per axis from two hours after capture to the slew to the first slot burn, and its fullest wheel, from capture to the end of the mission, holds 34.2 % of its capacity.
