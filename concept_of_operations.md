# Mission architecture and concept of operations

The servicing mission phase by phase, as simulated, with the design rationale for each phase and animations generated from the telemetry. The summary, the feasibility assessment and the verification evidence are on [the front page](README.md); the control loops and equations for each phase are in [guidance, navigation and control](gnc.md).

[1. Injection](#1-injection-from-the-parking-orbit) · [2. Orbital transfer](#2-orbital-transfer-to-geo) · [3. Rendezvous](#3-rendezvous) · [4. Proximity operations and docking](#4-proximity-operations-and-docking) · [5. Post-capture detumbling](#5-post-capture-detumbling) · [6. GEO longitude relocation](#6-geo-longitude-relocation) · [7. One revolution at the new longitude](#7-one-revolution-at-the-new-longitude)

## 1. Injection from the parking orbit

![From the parking orbit to geostationary orbit](animations/leo_to_geo.gif)

The servicer's trajectory from the parking orbit to GEO and for one revolution in GEO, drawn from the telemetry at one record per frame and viewed from above the north pole: the upper stage's injection burn in aqua and the servicer's own burns in orange. The side panel accumulates each burn's delta-V as it is flown and adds its duration and propellant on completion; the lower panel shows the perigee, the apogee and the inclination.

The servicer starts attached to the launcher's upper stage, in a 253 km circular parking orbit at an inclination of 28.5 deg. The upper stage performs one burn, at the parking orbit's descending node: 172.7 s and 2,451 m/s, which raises the apogee to geostationary altitude and rotates the orbit plane by 1.5 deg to the transfer orbit's inclination of 27.0 deg. Separation starts at T0.

The injection burn is performed by the launcher, not the servicer: the upper stage delivers 110 kN of thrust, against 450 N for the servicer's main engine.

## 2. Orbital transfer to GEO

**Why three apogee burns.** Circularisation and removal of the 27 deg of inclination are combined in one manoeuvre at apogee, where orbital velocity is lowest and a plane change costs least: 1,800.3 m/s in total. The 450 N engine needs 162 minutes of burn time to deliver it, too long to approximate as a single impulsive burn at one apogee, so the manoeuvre is divided into three burns along one direction at three consecutive apogees. The largest burn is flown first, on the orbit where apogee velocity is lowest and a long burn spans the smallest arc; the smallest is flown last. A short perigee burn after the first apogee burn trims the apogee radius. Each burn is planned on board from the navigated orbit.

The burns as flown. Ignition time and duration are truth values; the measured delta-V is the flight software's integration of the accelerometer output; the propellant is that of the main engine and the attitude thrusters over the burn.

| Burn | Kind | Ignition [h] | Duration | Delta-V planned [m/s] | Delta-V measured [m/s] | Engine's propellant [kg] | Thrusters' propellant [kg] |
|---|---|---|---|---|---|---|---|
| 1 | apogee | 15.02 | 77.0 min | 728.20 | 728.21 | 662.2 | 4.45 |
| 2 | perigee trim | 22.06 | 8.9 s | 1.59 | 1.59 | 1.3 | 0.01 |
| 3 | apogee | 27.98 | 53.3 min | 627.80 | 627.80 | 458.8 | 3.13 |
| 4 | apogee | 45.34 | 32.2 min | 450.55 | 450.55 | 276.7 | 1.91 |

**Attitude control during the transfer.** The servicer is three-axis stabilised throughout and is never spin-stabilised. It separates from the launcher with tip-off rates; the attitude thrusters null them using the gyro alone, in 13 s, the star tracker then acquires, and the reaction wheels control the attitude from that point. Between burns the servicer keeps its +Y face, which carries a stowed solar array, towards the Sun, with its +Z axis as close to the celestial north pole as that allows: a single fixed attitude that stands in for the power and thermal budgets, which the simulation does not model. Before each burn the wheels slew the spacecraft about one axis until the engine's thrust line lies along the burn direction, which is fixed in inertial space. During the burn the attitude thrusters take over, because the engine's thrust line is offset from the centre of mass: the resulting torque, up to 4.4 N m, is about ten times the 0.46 N m available from the four wheels about a body axis. After cut-off the wheels slew the spacecraft back to the Sun-pointing attitude.

![Separation: tip-off rates nulled on the attitude thrusters](animations/separation.gif)

The first minutes after separation, drawn from [the transfer flown on its own](transfer.md) by the same bus with the same control laws: the attitude thrusters null the tip-off rates, and the spacecraft rotates slowly about its Y axis until the star tracker acquires. One inset shows the position on the transfer orbit, just past perigee; the other shows the four reaction wheels in their pyramid configuration, which are idle in this phase because the tip-off angular momentum exceeds their capacity, and which take over attitude control once the star tracker has acquired.

![The first apogee burn](animations/burn.gif)

The first apogee burn of [the transfer flown on its own](transfer.md), by the same bus with the same control laws: the slew to the burn attitude, then the first minute after ignition, in which the engine's misalignment torque first acts and the attitude thrusters recover the attitude.

After the last apogee burn the orbit is 0.51 km from the geostationary radius, with an eccentricity of 2.9e-05 and an inclination of 0.0070 deg; the transfer has used 1,408.5 kg of propellant. At T0 + 47 h, Earth-pointing under reaction-wheel control, the servicer deploys its two solar arrays.

## 3. Rendezvous

At T0 + 48 h the client is in GEO, 302 km ahead of the servicer, tumbling at 0.2 deg/s. Three legs bring the servicer to hold points 20 km, 2 km and 200 m behind the client. Each leg consists of a departure burn and an arrival burn on the 10 N translation thrusters, with a correction burn late in the leg, each planned on board from the navigated relative state; the attitude thrusters control the attitude during these burns.

The relative navigation source changes with range: ground orbit uplinks for both spacecraft at first, then lidar range and bearing from 5 km, then, from 253 m, a sensor that measures the client's relative position and attitude. The arrival at each hold point is within H1: 51.73 m, 3.82 mm/s; H2: 7.68 m, 2.21 mm/s; H3: 0.26 m, 1.14 mm/s.

![The servicer's path relative to the client](servicer/figures/rendezvous_path.png)

The servicer's true trajectory relative to the client, in the client's orbital frame, with the hold points and burns marked: all three legs, then enlarged views of the last two and of the last one.

## 4. Proximity operations and docking

At the 200 m hold point the relative position and attitude sensor measures the client's attitude, and the flight software estimates the client's rotational state over 90 min; the estimated attitude stays within 0.110 deg of the true attitude and the estimated rate within 0.0029 deg/s. The servicer then moves to its station, the point 30 m out on the client's docking axis, and holds it synchronised with the client's rotation, with its +Z axis along the docking axis. Over one full client rotation on station, the servicer's docking point stays within 0.053 m of its station position, its misalignment within 0.089 deg, and the maximum reaction-wheel momentum within 22.4 % of capacity.

The final approach follows, along the docking axis. 784 s after it starts, the docking points make contact with a lateral offset of 0.0060 m, closing at 0.0200 m/s, with a misalignment of 0.085 deg and a relative angular rate of 0.0029 deg/s. At contact the two spacecraft are connected as one rigid body, the combined spacecraft stack (the stack); the docking mechanism itself is not modelled.

![The final approach and contact](animations/docking.gif)

The final approach as flown, drawn from the truth states at one telemetry record per frame: from the station 30 m out to contact 784 s later, followed by the first half-minute of the stack, with the camera fixed in inertial space at the client. The client is drawn with its true attitude; the servicer rotates with it on the docking axis and closes along that axis, and each thruster that fired since the previous frame is shown with a plume.

## 5. Post-capture detumbling

![Post-capture detumbling of the stack](animations/detumble.gif)

Capture and detumbling in four stages, drawn from the telemetry: the client's rotation as the servicer closes; the stack rotating freely after contact, as the client did, with no control commanded; the attitude thrusters nulling the rotation, at one telemetry record per frame; and the stack at rest under reaction-wheel control, then slewed to Earth pointing at a lower rate than the client's tumble. The inertially fixed background dots and the rate readout indicate the rotation rate; the panels show the body rates, the thruster firings and the stack's angular momentum against the capacity of one wheel.

At capture the two spacecraft become one rigid body, which rotates as the client did. For 300 s the flight software commands no actuator: a real docking mechanism needs minutes to rigidise the connection, and thruster firings should not load it before then. During this free drift the stack rotates through 60 deg, at 0.199 deg/s at the start and 0.200 deg/s at the end, and its total angular momentum, body and wheels together, changes by 0.149 N m s, due to the environmental torque alone.

At capture the rotating stack carries 204 N m s of angular momentum. The reaction wheels cannot absorb it: each stores at most 100 N m s, and in their pyramid configuration the four together guarantee only 133 N m s in an arbitrary direction. The attitude thrusters therefore null the rotation, with an angular impulse of 187 N m s in this run, and the reaction wheels take over only once the rates are small.

The last panel shows the stack's total angular momentum, the sum of the body's and the wheels'. Only the thrusters can change that total, so it stays level during the free drift and falls when they fire. It starts below the 204 N m s quoted above because that figure is for the body alone. Before contact the servicer matched the client's rotation by spinning its wheels in the opposite sense, so at capture the wheels hold momentum opposed to the body's, and the total is the body's momentum less the wheels'. As the thrusters null the body rate the total falls to nearly zero, where the body's remaining momentum equals the wheels', and then rises slightly. Once the body is at rest, what remains is the momentum stored in the wheels, which they carry from then on.

Once all body rates have remained below 0.05 deg/s for 30 s, 38.4 s after thruster control starts, control is handed over to the reaction wheels: a braking ramp of 238 s brings the stack to rest, and a slew of 140 deg brings it to Earth pointing, reached 1.08 h after capture.

## 6. GEO longitude relocation

The stack is relocated 2.0 deg east along the geostationary orbit, to a new longitude slot, by two burns, which the reports call the slot burns. The first slot burn, retrograde, lowers the stack's semi-major axis to 42,007.5 km, so that the stack drifts east at 2.02 deg per day; one revolution of that drift orbit later, at the same orbital position, the second burn, prograde, returns the stack to geostationary orbit at the new longitude. Both burns use the stack's +Z pair of translation thrusters.

![GEO longitude relocation in the Earth-fixed frame](animations/slot_move.gif)

The relocation in the Earth-fixed frame, drawn from the telemetry: along-track distance east of the original slot against altitude relative to GEO, with the altitude scale exaggerated. The first burn makes the stack's position the apogee of a lower orbit: the stack first falls slightly behind, then descends below GEO altitude and drifts east. One revolution later it is back at geostationary altitude, 2.02 deg east, and the second burn keeps it there. The lower panel shows the semi-major axis decreasing at the first burn and returning at the second.

![The first slot burn](animations/slot_burn.gif)

The first slot burn as flown: the slew to the burn attitude under reaction-wheel control, the attitude hold, the plumes of the +Z thruster pair with the attitude thruster pulses that hold the thrust axis, cut-off, and the slew back to Earth pointing.

The two slot burns as flown. The planned duration and delta-V are those of the on-board burn plan; the measured delta-V is the accelerometer measurement along the commanded burn direction; the thrust axis error is the largest angle between the true +Z axis and that direction from 30 s after ignition to cut-off.

| Burn | Ignition [h] | Duration planned [s] | Delta-V planned [m/s] | Delta-V measured [m/s] | +Z pair's propellant [kg] | Couples' propellant [kg] | Thrust axis error [deg] |
|---|---|---|---|---|---|---|---|
| 1 | 83.85 | 1,083.1 | 5.734 | 5.734 | 7.62 | 0.424 | 0.050 |
| 2 | 107.65 | 1,084.3 | 5.753 | 5.753 | 7.62 | 0.427 | 0.050 |

The stack attitude is settled to within 0.0034 and 0.0029 deg of the commanded burn attitude over the 5 minutes before each ignition, and the thrust axis stays within 0.050 and 0.050 deg of the commanded burn direction. 60 s after the second burn the stack has gained 2.0196 deg of mean longitude, on an orbit with a semi-major axis of 42,164.60 km and an eccentricity of 2.5e-04.

## 7. One revolution at the new longitude

![One revolution at the new longitude: Earth pointing and torques](animations/earth_pointing.gif)

After the relocation the simulation continues for one more revolution, with the stack in its final configuration: at the new longitude, Earth-pointing under reaction-wheel control. The animation shows that revolution, from the orbit uplink at T0 + 110 h to the end of the run, viewed from above the north pole, with the stack drawn at a million times its size and its +Z axis towards the Earth's centre. The side panels show the pointing error relative to the Earth-pointing frame of the true orbit, with its 0.1 deg limit dashed, and two torques derived from the momenta in the telemetry, each averaged over the ten minutes between two frames: each wheel's torque, from the change of its momentum, and the environmental torque, from the change of the stack's total angular momentum, which the wheels cannot change, expressed in body axes. The environmental torque is a fraction of a millinewton metre and is almost entirely due to solar radiation pressure, because the stack's long axis lies along the orbit radius, where the gravity-gradient torque is close to zero. In body axes it completes one cycle per revolution; the wheels absorb it, and their momenta vary over the revolution and return close to their initial values. For 53 minutes the stack is in the Earth's shadow, shaded grey in the view and in the panels, where the radiation torque vanishes.

Over the full revolution the Earth-pointing error stays within 0.0272 deg per axis, and within 0.0269 deg over the final hour. The reaction wheels hold the stack within 0.0047 deg of the on-board Earth-pointing reference frame throughout. The remainder, a slow growth about the y axis, is the divergence of that reference frame from the true orbital frame: the flight software propagates its orbit from the uplink without lunisolar gravity or solar radiation pressure, and its reference frame, 0.0003 deg from the true frame at the uplink, is 0.0235 deg from it at the end of the revolution. No thruster fires during the revolution: 0.0 s of firing and 0.000 kg of propellant. The environmental torque changes the stack's angular momentum by up to 9.3 N m s during the revolution and by 1.6 N m s net over it; the maximum reaction-wheel momentum during the revolution is 25.4 % of capacity.

Before the relocation, the stack's Earth-pointing error stays within 0.0027 deg per axis from two hours after capture to the slew for the first slot burn, and the maximum reaction-wheel momentum, from capture to the end of the run, is 34.2 % of capacity.
