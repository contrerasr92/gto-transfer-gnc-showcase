# The servicing mission: plan and GNC design baseline

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

This document defines the servicing mission: a spacecraft that flies from a low parking orbit
to geostationary height, docks to a satellite that is turning slowly and out of control, stops
the joined pair, moves it to another slot and points it at the Earth. It builds on
[`mission_plan.md`](mission_plan.md), called the transfer plan here: that plan's constants,
conventions, truth models, sensors, flight algorithms and criteria hold in this mission unless
a section below changes them, and its section numbers are cited as "transfer plan, 6.5".

Every number is a design value fixed before any code is run; a criterion that a run misses is
reported as missed, and no limit is changed after a result is seen. The bodies' numbers are
assumed design values of their class, not those of one particular spacecraft, stage or product.

Units are SI unless a unit is written. Angles are in degrees in the text and in radians in the code.

---

## 1. The mission on one page

A launcher's upper stage carries the servicing spacecraft (the servicer) in a circular parking
orbit 250 km up. The stage fires once, leaves the servicer in the geostationary transfer orbit
of the transfer plan and releases it. The servicer flies that plan's transfer to geostationary
height, deploys its solar wings and closes on its client: a two-tonne communications satellite
at the end of its life, turning at 0.2 deg/s. The servicer measures the client's turn, flies
round with it on the line of the client's docking point, closes and docks. The joined pair (the
stack) keeps the client's turn and is left to it for five minutes, the time a docking mechanism
takes to make the joint rigid; then thrusters stop it, the wheels take over, and the stack is
moved two degrees east along the geostationary belt and pointed at the Earth.

| Quantity | Value |
|---|---|
| Start of the simulation | parking orbit, circular, about 250 km, inclination 28.5 deg, 50 min before separation |
| Injection | one burn of the stage: 2,453 m/s in 173 s |
| Transfer | the transfer plan's: 1,800.3 m/s in three apogee burns and a perigee trim |
| Servicer, at separation / dry | 3,200 kg / 1,400 kg |
| Client | 2,000 kg, body 2.8 x 2.8 x 5.6 m, wings spanning 31 m, turning at 0.2 deg/s |
| Rendezvous | from 300 km behind the client to contact in 31 h, about 8 m/s on 10 N thrusters |
| Stack | 3,760 kg, 9.0 m long, largest moment of inertia 58,500 kg m^2 |
| Wheels | four in a pyramid, 100 N m s and 0.2 N m each |
| Slot move | 2.0 deg east in one revolution: two burns of 5.7 m/s |
| At the slot | one revolution pointing at the Earth after the move |
| Simulated time | 134 h 50 min |

### What the simulation must show

1. An injection from the parking orbit by a stage's finite burn, to the orbit the launcher aims at.
2. The transfer of the transfer plan flown by the servicer, judged by that plan's criteria.
3. Relative navigation in three ranges: orbits determined on the ground, a lidar's range and
   bearing, and a sensor's measurement of the client's relative position and attitude.
4. A rendezvous by two-impulse transfers between hold points, flown on translation thrusters.
5. A client's turn estimated and followed in attitude and in position, and a docking within
   stated contact conditions.
6. The stack turning freely after capture, then its rotation stopped on thrusters and taken
   over by wheels sized for the stack.
7. The stack turned on its wheels, held on thrusters through two burns, and moved to its slot 2 deg east.
8. The stack at its new slot for one revolution, pointing at the Earth on its wheels, nominally
   and in 100 dispersed runs.

### Out of scope

The ascent to the parking orbit and the stage's own attitude control. The days or weeks of
drift by which a real transfer is phased with the client's longitude (section 2.3). Flexible
wings, propellant slosh and the mechanics of wing deployment. Thruster plumes on either
spacecraft. The docking mechanism's contact dynamics: the join is instantaneous and rigid. How
a camera or a lidar turns an image into a measurement, and lighting. Passive safety of the
approach, collision avoidance manoeuvres, failure detection and safe mode. Power and thermal
budgets. Station keeping at the slot the stack is moved to.

---

## 2. Orbits and manoeuvres

### 2.1 The parking orbit and the injection

| Item | Value |
|---|---|
| Parking orbit | circular, about 250 km altitude (it follows the perigee aimed at), inclination 28.5 deg, period 89.5 min |
| Speed in the parking orbit / at the transfer orbit's perigee | 7.7548 / 10.1973 km/s |
| Plane change | 1.5 deg, to the 27.0 deg of the transfer orbit |
| Delta-V, one impulse | sqrt(v1^2 + v2^2 - 2 v1 v2 cos 1.5 deg) = 2,453.5 m/s |
| Stage | thrust 110 kN, specific impulse 450 s, dry mass 2,500 kg, propellant 4,400 kg |
| Mass at ignition | 10,100 kg: the stage and the servicer |
| Burn (rocket equation) | 4,308 kg in 173 s, in which the parking orbit turns through 11.6 deg and the stage, gaining speed, through about 13 deg; acceleration 10.9 to 19.0 m/s^2 |

The burn is made at the parking orbit's descending node, so the plane turns about the line of
nodes; the burn's middle becomes the transfer orbit's perigee, and its apogee lies on the
equator half a revolution later, as the transfer plan (2.2) needs. The thrust direction is
fixed in inertial space: it lies in the plane of the parking orbit's velocity at that node and
its orbit normal, turned from the velocity toward the normal by the angle the plane change
needs (6.2 deg from the impulse of the table). The stage cuts off about 220 s before it
releases the servicer: that instant is T0, the separation of the transfer plan, at a true
anomaly of 25 deg and 523 km up.

The stage's burn is planned before the run, on the simulation's own force model, so that the
orbit at T0 is the orbit the launcher aims at in that run: the target elements of the transfer
plan (2.2) with that run's injection error (transfer plan, 8). Six controls are found by
Newton's method for the six elements at T0, from the impulsive first guess of the table:

| Control | Mainly sets |
|---|---|
| the parking orbit's altitude | the perigee radius, and with it the eccentricity |
| the burn's duration | the semi-major axis |
| the angle of the thrust out of the parking orbit's plane | the inclination |
| the parking orbit's node | the node |
| where on the parking orbit the simulation starts | the argument of perigee |
| the ignition time | the true anomaly at T0 |

A burn along the velocity cannot put the perigee above the point where it is made, and turning
the thrust within the orbit plane changes the eccentricity only to second order. The perigee
the launcher aims at is therefore reached through the parking orbit's altitude, and the
launcher's error in the perigee is an error of that altitude. The parking orbit is circular and
at 28.5 deg in every run: the simulation starts with the velocity perpendicular to the radius,
at the speed that holds the radius on the oblate Earth on average,

    v^2 = (mu / r) (1 + (3/2) J2 (Re / r)^2 (1 - (3/2) sin^2 i)),

from which the radius stays within 4 km. For the transfer plan's orbit the altitude is 253 km
at the start and 250 km at ignition. The launcher's error is an error of its aim.

### 2.2 The transfer

The transfer plan's sections 2.2 to 2.4 without change: the same orbit at separation, the same
three apogee burns and perigee trim, the same commands. The third burn's target is the
geostationary orbit.

### 2.3 The client's orbit and where the servicer finds it

| Element of the client's orbit at T0 + 48 h | Value |
|---|---|
| Semi-major axis | 42,164.17 km |
| Eccentricity | 0.0002 |
| Inclination | 0.05 deg |
| Right ascension of the ascending node, argument of perigee | 80 deg, 30 deg |
| Position along the orbit | 300 km of arc (0.4077 deg) ahead of the servicer |

A real mission phases the transfer with the client's longitude through the launch time and
days or weeks of drift. That phasing is not simulated: at T0 + 48 h the client is placed on its
orbit 300 km ahead of where the servicer has arrived, and the two are integrated together from
then on. The servicer's arrival orbit differs from the client's by what the transfer left
(criterion A6) and by the client's own eccentricity and inclination, which move the servicer
by up to 17 km along the orbit and 37 km across it at that range; the first leg of the
rendezvous takes both out.

### 2.4 The rendezvous

Positions are given in the client's orbit frame (R along the client's position, S along its
motion, W along the orbit normal). The hold points lie on the client's orbit behind the client.

| Leg | From | To | Duration | Design delta-V |
|---|---|---|---|---|
| R1 | where the servicer is at T0 + 48.5 h, about 300 km behind | H1, 20 km behind | 0.75 revolution, 17.95 h | 4.1 m/s |
| R2 | H1 | H2, 2 km behind | 0.25 revolution, 5.98 h | 1.8 m/s |
| R3 | H2 | H3, 200 m behind | 0.125 revolution, 2.99 h | 0.36 m/s |

Each leg is a two-impulse transfer (Clohessy and Wiltshire 1960; Vallado, chapter 6; Fehse,
chapter 3): a departure burn, a correction burn at seven-eighths of its duration, and an arrival
burn that stops the servicer relative to the hold point. The design values are the two impulses
of the Clohessy-Wiltshire solution between points on the client's orbit; the flown burns are
computed on board from the navigated relative state (section 6.3), so the first leg also removes
the differences of section 2.3, for which up to 9 m/s more is budgeted. The budget counts what
the thrusters pay, the sum of every burn's three shares in body axes (section 6.3). The burns
are made with the 20 N of a pair of translation thrusters (section 3.3): 185 s for the largest
design burn.

The correction comes late in a leg because what a leg leaves at its hold point is the navigation
error at its last targeted burn, carried to the arrival by the relative motion. A relative orbit
uplink's 50 m and 2 mm/s per axis (section 3.5), carried over the last eighth of leg R1 by the
Clohessy-Wiltshire transition matrix, are 104 m at H1 (root sum square, one sigma); carried over
the second half of the leg they are 612 m, against the 1 km of criterion B2. On leg R2 the range
falls below the lidar's 5 km at 0.82 of the leg, 63 minutes before the arrival, so that leg's
correction is made on 19 minutes of lidar tracking and not on an uplink, whose errors alone are
88 m at H2.

### 2.5 Proximity operations and docking

The client turns at 0.2 deg/s about its axis of largest inertia, its X axis, which lies across
its docking axis: the docking point, the nozzle of its apogee engine at the centre of its -Z
face, goes round once in 30 minutes.

| Step | What happens | Numbers |
|---|---|---|
| Inspection hold | at H3, held in closed loop; the relative position and attitude sensor measures the client's attitude and the flight software estimates its rotation | 1.5 h, three turns of the client |
| Transfer to the station | in three parts. To the station's circle: the servicer moves in to the station's distance and round to the nearest point of the circle that the station describes about the client's angular momentum, turning about its line of sight to the attitude it needs there. The wait: at rest there relative to the client's centre of mass, until the docking axis is the lead angle behind. Taking up the turn: the servicer starts round at the wheels' slew acceleration while the docking axis catches it up | 30 min; up to one turn of the client; `w / alpha`, 6.7 min at 0.2 deg/s, from a lead angle of `w^2 / (2 alpha)`, 40 deg. The centres of mass never closer than 30 m |
| Synchronised station | on the client's docking axis, the two docking planes 30 m apart (centres of mass 34.75 m apart), body axes parallel to the client's, going round with it | one turn, 30 min; 12.1 cm/s; 0.75 N of thrust on average to hold the circle |
| Final approach | along the docking axis at 0.05 m/s to a gap of 5 m, then at 0.02 m/s | 750 s and the ramps between the speeds |
| Contact | the docking planes meet; the capture conditions of criterion B5 are checked | closing speed 0.02 m/s |

The transfer is shaped by the wheels. A transfer that went straight from the hold to the docking
axis in a set time would ask whatever the client's phase happened to need: with 133 deg between
the hold's direction and the docking axis, twenty minutes ask 0.22 N m and 44 N m s of wheels
that give 0.106 N m and 42 N m s in a slew (section 6.4), and at other phases up to 2 N m and
157 N m s. In three parts the servicer asks the same whatever the phase. Over clients turning
at 0.1 to 0.3 deg/s with their axis in any direction, the way to the circle asks at most
0.07 N m and 41 N m s; the wait asks nothing; and the servicer takes up the turn at the slew
limit's own acceleration, 0.11 N m, and ends with the momentum that following the client
needs. The thrusters give at most a tenth of what a pair has.

No relative attitude brings the two spacecraft into contact while their centres of mass are
30 m apart: the client's wing tips are 15.5 m from its centre of mass and the servicer's
12.5 m from its own. Inside that distance the servicer is on the docking axis with its axes
parallel to the client's, and the wings of the two lie side by side, 4.7 m apart.

### 2.6 The slot move

The stack is moved 2.0 deg east. A burn against the velocity lowers the far side of the orbit;
the stack then gains 2.0 deg on the belt in one revolution; a second burn, one revolution of
the drift orbit later and at the same place, restores the orbit.

| Item | Value |
|---|---|
| Change of semi-major axis | -156.2 km: drift 3 pi (da / a) = 2.0 deg per revolution |
| Drift orbit | period 23.80 h, eccentricity 0.0037 |
| Each burn | 5.69 m/s, along the stack's +Z with the 20 N of the +Z pair of translation thrusters: 1,070 s (17.8 min, 4.5 deg of orbit), 7.5 kg |

The ground computes the two orbits it commands with its own model, which has the zonal terms
and the Sun and the Moon. With J2 the osculating semi-major axis of the synchronous orbit is
2.1 km above 42,164.17 km, so the first burn is commanded to leave 42,010.0 km, where the stack
gains 2.0 deg between the two burns' middles, one revolution of the drift orbit apart. The Sun
and the Moon move the osculating semi-major axis by about 1 km either way in a day, which the
on-board model, with J2 alone, does not predict between the uplink and the burn's end: the
second burn is commanded to leave 42,164.99 km, with which the true orbit after it has
42,164.17 km.

The apogee engine is not fired on the stack. The stack's centre of mass lies 4.0 m from the
engine, so the engine's 0.2 deg of tilt alone gives 6.3 N m, and a client's centre of mass
2.7 cm off the line adds 12 N m about an axis whose couple gives 18 N m (the wheel study's
closed form of the engine's line). The +Z pair gives 0.53 N m at the same offset, which the
couples hold with a few per cent of their time.

**A day at the slot.** After the second burn the stack turns back to the Earth, and the mission
goes on for one more revolution, to T0 + 134 h. It shows the stack as it works from then on: at
its new slot, pointing at the Earth on its wheels, which take up the environment's torque
(section 3.8) as the stack goes round. The ground uplinks the orbit once more at T0 + 110 h, as
it does after a manoeuvre, and the day at the slot is counted from that uplink. Criterion B10
judges the last hour of the day, B7's wheel momentum and B11's propellant run to its end, and
the report gives the pointing on every line of the revolution. The stack's place is not kept in
that day (section 11).

### 2.7 Timeline

Times from T0, the separation. The transfer's events are those of the transfer plan (2.4).

| Time from T0 | Event | Mode |
|---|---|---|
| -50 min | Start in the parking orbit | attached |
| -6.5 min to -3.7 min | The stage's burn | attached |
| 0 | Separation, tumbling at up to 2 deg/s per axis | coast, then the transfer plan's modes |
| 45.4 h to 46.0 h | Burn 3 | burn |
| 46.5 h | Earth acquisition | Earth pointing |
| 47.0 h | Wings deployed | Earth pointing |
| 48.0 h | The client 300 km ahead; first uplink of the two orbits | Earth pointing |
| 48.5 h, 64.21 h, 66.45 h | Leg R1: departure, correction, arrival at H1 | rendezvous |
| 66.5 h | The servicer turns its +Z to the client | target pointing |
| 67.0 h, 72.24 h, 72.98 h | Leg R2: departure, correction, arrival at H2; the lidar acquires at 5 km, 63 min before the arrival | rendezvous |
| 73.5 h, 76.12 h, 76.49 h | Leg R3: departure, correction, arrival at H3 | rendezvous |
| 76.5 h to 78.0 h | Inspection hold at 200 m; the relative position and attitude sensor acquires at 250 m | position hold |
| 78.0 h | Transfer to the station: to the station's circle | synchronisation |
| 78.5 h | The wait on the circle, about 18 min in the nominal mission and at most one turn of the client | synchronisation |
| 78.8 h | The client's turn taken up | synchronisation |
| 78.9 h to 79.4 h | Synchronised station | synchronisation |
| 79.4 h to 79.65 h | Final approach and contact | final approach |
| 79.65 h | Capture; the stack turns freely for 5 min | stack coast |
| 79.73 h | The stack's rotation stopped | stack detumble |
| 79.85 h to 81.05 h | The wheels take over; slew to the Earth | stack hold, stack slew |
| 81.0 h | Orbit uplink | stack slew or stack Earth pointing |
| 82.0 h | Orbit uplink and the first slot-burn command | stack Earth pointing |
| 82.85 h | Slew to the first burn attitude | stack slew |
| 83.85 h to 84.15 h | Slot burn 1, against the velocity | stack burn |
| 84.15 h | The wheels take over; slew back to the Earth; drift | stack hold, stack slew, stack Earth pointing |
| 106.5 h | Orbit uplink and the second slot-burn command | stack Earth pointing |
| 106.65 h | Slew to the second burn attitude | stack slew |
| 107.65 h to 107.95 h | Slot burn 2, along the velocity | stack burn |
| 107.95 h | The wheels take over; slew back to the Earth | stack hold, stack slew, stack Earth pointing |
| 110.0 h | Orbit uplink | stack Earth pointing |
| 110.0 h to 134.0 h | One revolution at the new slot | stack Earth pointing |
| 134.0 h | End of the simulated mission | |

---

## 3. The servicer, the client and the stack

### 3.1 The servicer

The servicer is the spacecraft of the transfer plan (3.1 to 3.5: the same bus, body frame,
tanks, apogee engine, attitude thrusters, gyro and accelerometer) with these differences:

- **Docking system.** In place of the two reflectors it carries a docking system and its
  rendezvous sensors on the +Z face: 70 kg, a box 1.2 x 1.2 x 0.5 m centred at (0, 0, 3.15) m.
  Its docking plane is z = 3.40 m.
- **Solar wings.** Stowed against the +Y and -Y faces through the transfer, as in the transfer
  plan. Deployed at T0 + 47 h: each wing a plate 2.0 x 10.4 x 0.03 m (four panels of
  2.0 x 2.6 m) centred at (0, +/-7.30, 1.50) m, flat in the X-Y plane, 25.0 m from tip to tip.
  The deployment is one step: the mass properties change at once and the angular momentum is kept.
- **Translation thrusters.** Twelve more 10 N thrusters (section 3.3).
- **Wheels.** Larger (section 3.4).
- **Star tracker.** A second head (section 3.5).

### 3.2 Mass properties of the servicer

The components of the transfer plan (3.2), with the docking system where that plan has
reflectors.
Dry mass 1,400 kg; propellant 1,800 kg.

| Wings | Propellant left | Mass | Centre of mass, z | Ixx | Iyy | Izz |
|---|---|---|---|---|---|---|
| stowed | 100 % (separation) | 3,200 kg | 1.379 m | 2,488 | 2,501 | 1,204 kg m^2 |
| stowed | 50 % | 2,300 kg | 1.428 m | 2,047 | 2,060 | 1,087 kg m^2 |
| stowed | 22 % (arrival) | 1,796 kg | 1.477 m | 1,791 | 1,804 | 1,021 kg m^2 |
| stowed | 0 % | 1,400 kg | 1.541 m | 1,580 | 1,593 | 970 kg m^2 |
| deployed | 22 % | 1,796 kg | 1.477 m | 12,130 | 1,708 | 11,456 kg m^2 |
| deployed | 20 % (docking) | 1,760 kg | 1.482 m | 12,111 | 1,689 | 11,451 kg m^2 |
| deployed | 0 % | 1,400 kg | 1.541 m | 11,919 | 1,497 | 11,405 kg m^2 |

### 3.3 Propulsion

The apogee engine and the twelve attitude thrusters (six pure couples) are those of the
transfer plan (3.3). The servicer adds twelve translation thrusters of the same kind (10 N,
specific impulse 290 s, minimum on-time 20 ms), in six pairs. Each pair gives 20 N along one
body axis; its two thrusters lie either side of the centre line, so the pair gives no torque
when the centre of mass is on the centre line and, for the X and Y pairs, in their plane.

| Pair | Force | Thrusters at | Plane |
|---|---|---|---|
| +X | 20 N along +X | (-1.05, +/-0.60, 1.48) m | z = 1.48 m, the centre of mass at docking |
| -X | 20 N along -X | (1.05, +/-0.60, 1.48) m | |
| +Y | 20 N along +Y | (+/-0.70, -0.90, 1.48) m | |
| -Y | 20 N along -Y | (+/-0.70, 0.90, 1.48) m | |
| +Z | 20 N along +Z | (+/-0.80, 0, 0) m | the -Z face, beside the engine |
| -Z | 20 N along -Z | (+/-0.90, 0, 2.90) m | the +Z face, beside the docking system |

A thruster of a pair fires alone only through its own thrust error. One minimum pulse of a
pair gives 0.4 N s: 0.23 mm/s to the servicer at docking, 0.11 mm/s to the stack.

### 3.4 Reaction wheels

Four wheels in the pyramid of the transfer plan (3.4), each of 100 N m s and 0.2 N m.

| From | Torque | Momentum |
|---|---|---|
| four wheels, about a body axis | 0.46 N m | 231 N m s |
| four wheels, about any axis | at least 0.267 N m | at least 133 N m s |
| three wheels (one out of use), about any axis | at least 0.163 N m | at least 81.6 N m s |

The size follows the wheel sizing study of the docked stack
([`wheel_study/report.md`](../wheel_study/report.md)), which flew a grid of sizes and four sizes
sold for spacecraft of this mass against cases fixed beforehand. Every size of the grid but two
controls the stack. What separates the sizes is how much they leave in hand, and this one, a
size of the study's own list, is the smallest of that list that:

- turns the stack through 180 deg within an hour with four wheels;
- brings the stack to rest in the wheel loop, unloading as it goes, from 0.2 deg/s, the
  client's rate of this mission, as well as from the 0.05 deg/s the thrusters leave;
- with one wheel out of use, holds the capture from the thrusters' exit rate below capacity
  without relying on unloading, and carries the servicer round with a client turning at
  0.2 deg/s on less than half its capacity.

The transfer plan's wheel (70 N m s, 0.1 N m) also meets the study's hard criteria; it takes
76 minutes for the same turn and has no such room with one wheel out.

### 3.5 Sensors

The gyro, the accelerometer and the orbit uplink of the transfer plan (3.5), and:

| Sensor | Model | Values (1 sigma) |
|---|---|---|
| Star tracker, two heads, 2 Hz each | each as the transfer plan's head; each has its own availability | head 1 along (-1, 0, -1)/sqrt(2) as in the transfer plan; head 2 along (0, -0.940, -0.342), its X axis along body +X: 20 deg from the -Y axis, which lies along the orbit normal whenever the servicer points at the Earth or at the client, so that head sees neither the Earth nor, within 46 deg, the Sun |
| Relative orbit uplink | the ground's orbit determination of both spacecraft, uplinked 30 min before every burn of legs R1 and R2 and at T0 + 48 h: the client's orbit and the servicer's position and velocity relative to it | client's orbit 150 m and 0.02 m/s per axis; relative position 50 m, relative velocity 2 mm/s per axis |
| Lidar, 1 Hz | range and two angles to the client's centre of mass in the sensor frame; available within 5 km and within 10 deg of the servicer's +Z axis | range 0.05 m and 0.1 % of the range; each angle 0.02 deg; a fixed misalignment of 0.02 deg per axis |
| Relative position and attitude sensor, 2 Hz | position of the client's docking point and attitude of the client's body, both relative to the servicer's docking frame; available with the docking planes within 250 m of each other and the client within 15 deg of the servicer's +Z axis | position 0.005 m and 0.2 % of the distance, per axis; attitude 0.2 deg per axis |

The lidar and the relative position and attitude sensor are at the centre of the docking plane, (0,
0, 3.40) m, and report without delay. The relative position and attitude sensor is taken to measure
the client's attitude from any side: the client's shape is known to it. The scenario's keys, the
telemetry's columns and the code call this sensor `pose`.

### 3.6 The client

A three-axis communications satellite at the end of its life. Its frame: origin at the centre
of its -Z face, +Z through the body to its Earth deck, Y its solar array axis, X completing the
set. Its docking point is the origin, the nozzle of its apogee engine; the docking axis is its
Z axis.

| Component | Mass | Centre (x, y, z), client frame | Shape |
|---|---|---|---|
| Body with its residual propellant | 1,730 kg | (0, 0, 2.80) m | uniform box 2.8 x 2.8 x 5.6 m |
| Solar wing, +Y and -Y | 100 kg each | (0, +/-9.20, 2.80) m | plate 2.5 x 12.6 x 0.03 m |
| Reflector, +X and -X | 35 kg each | (+/-3.00, 0, 3.60) m | plate 2.6 x 2.6 x 0.05 m |

Mass 2,000 kg; centre of mass at z = 2.828 m; Ixx 25,308, Iyy 6,468, Izz 22,648 kg m^2; 31.0 m
from wing tip to wing tip. Solar radiation acts on 31.5 m^2 for each wing, 15.7 m^2 for the
body and 5.3 m^2 for each reflector, each at its part's centre, with a coefficient of 1.3.

**Its motion.** A satellite left to itself ends turning about its axis of largest inertia. The
client turns at 0.2 deg/s about its X axis, with 0.02 deg/s across it (0.015 deg/s about Y and
about Z at T0 + 48 h). In the nominal mission its X axis lies along the inertial direction
(0.50, 0.30, 0.81), 36 deg from the orbit normal.

**What the flight software knows.** The table above. The true client of the nominal mission has
its centre of mass 5 cm off in x and in y, and products of inertia Ixy, Ixz, Iyz of
200 kg m^2 each (as matrix elements).

### 3.7 The stack

Docked, the client's frame has its origin at the servicer's docking point, (0, 0, 3.40) m, with
axes parallel to the servicer's. The stack frame is the servicer's body frame.

| Servicer's propellant | Mass | Centre of mass, z | Ixx | Iyy | Izz |
|---|---|---|---|---|---|
| 20 % | 3,760 kg | 4.007 m | 58,505 | 29,244 | 34,099 kg m^2 |

The stack is 9.0 m long. The true stack of the nominal mission has its centre of mass 2.7 cm
off the centre line in x and in y.

### 3.8 Disturbances and rates, for scale

| Source | Size | Where |
|---|---|---|
| Solar radiation and gravity-gradient torque on the stack | up to 7.7e-4 N m; 2 N m s a day | docked, always |
| A translation pair with the centre of mass 5 mm off its line | 0.1 N m while it fires | rendezvous burns |
| The +Z pair on the stack, centre of mass 2.7 cm off | 0.53 N m about X and about Y | slot burns |
| One minimum pulse of an attitude couple | 0.36 N m s about X, 0.42 N m s about Y and Z | unloading, stack detumble |
| Momentum of the stack at capture | 204 N m s at 0.2 deg/s about X | capture |
| Momentum the wheels carry while the servicer follows the client | 42 N m s at 0.2 deg/s about X | synchronisation |

The environment's torque on the stack is the worst case of its two parts together. The radiation
force on the stack's 136.9 m^2 (section 5.7) is 8.4e-4 N with the Sun at its nearest, and it acts
0.64 m from the stack's centre of mass at capture, along the stack: 5.3e-4 N m with the Sun square
to the stack's long axis. The gravity gradient gives at most 3 mu / (2 r^3) times the difference of
the largest and the smallest principal moments of inertia, with the long axis 45 deg from the
radius: 2.3e-4 N m at geostationary altitude and 2.4e-4 N m at the lowest point of the drift orbit
(section 2.6). Over a day of Earth pointing most of it averages out, and 2 N m s is what stays.

---

## 4. Conventions

Those of the transfer plan (4), and:

- **Times** are counted from T0, the separation; the simulation starts at T0 - 3,000 s.
- **Client's orbit frame (RSW)**: R along the client's position, W along its orbit normal, S
  completing the set.
- **Relative position**: the servicer's centre of mass less the client's.
- **Client's attitude** `q_i2c`: the transfer plan's quaternion convention, for the client's
  body frame of section 3.6.
- **Docking frames**: the servicer's has its origin at (0, 0, 3.40) m of the body frame and
  axes parallel to the body's; the client's is its body frame. Docked, the two coincide.
- **Gap**: the distance from the client's docking plane to the servicer's docking point, along
  the client's -Z axis. **Lateral offset**: the distance of the servicer's docking point from
  the client's docking axis. **Misalignment**: the angle of the rotation between the two
  docking frames.

---

## 5. Truth models

Those of the transfer plan (5), and:

### 5.1 Before separation

The stage and the servicer are one point mass. The forces are those of the transfer plan
(5.1) with a drag and radiation area of 15 m^2, and the stage's thrust along its planned
direction, with the mass falling by thrust / (specific impulse x 9.80665). The stage holds the
attitude; the servicer's attitude is not integrated before T0, and at T0 it takes the
separation attitude and rates of the scenario, as in the transfer plan.

### 5.2 The servicer after its wings deploy

The mass properties of section 3.2. Solar radiation acts on 6 m^2 at the bus centre and on
20.8 m^2 at the centre of each wing. Every part faces the Sun alike in the cannonball model, so
the parts together are 47.6 m^2 acting at their area-weighted centre, (0, 0, 1.494) m.

### 5.3 Translation thrusters

Each firing thruster gives its force to the orbit and its force crossed with its position
relative to the current centre of mass to the rotation, and uses propellant as an attitude
thruster does. A pulse shorter than the cycle splits the step at the valve closing.

### 5.4 The client

From T0 + 48 h the client is integrated with the servicer, step for step. Translation: the
force model of the transfer plan (5.1) with the radiation areas of section 3.6 and no thrust.
Rotation: Euler's equations of a rigid body with its true tensor, under the gravity-gradient
torque and the solar radiation torque of its 89.3 m^2 acting at their area-weighted centre,
(0, 0, 2.895) m of the client's frame.

### 5.5 Relative sensors

The relative orbit uplink is the true client orbit and the true relative state at the uplink time,
each plus an error drawn for that uplink. The lidar and the relative position and attitude sensor
measure the true relative geometry at the sample time, turned into the sensor frame by the true
attitudes, plus their noise; each sensor's errors come from its own stream of the scenario's seed.

### 5.6 Contact and the join

Contact is the instant the gap reaches zero. If the capture conditions of criterion B5 hold,
the two spacecraft become one rigid body in the docked geometry of section 3.7: the docking
mechanism is taken to pull out the lateral offset and the misalignment left at contact. The
join keeps the linear momentum and the angular momentum of the two bodies about their common
centre of mass; the wheels keep their momentum; the stack takes the servicer's attitude. If
the conditions do not hold, the run records a missed capture and ends.

### 5.7 The stack

One rigid body carrying the servicer's wheels and thrusters: the servicer's mass properties at
its current propellant and the true client's, joined. Solar radiation acts on the areas of
sections 5.2 and 3.6 together, 136.9 m^2 at their area-weighted centre, (0, 0, 4.626) m of the
stack frame.

---

## 6. Flight GNC

The algorithms of the transfer plan (6), at the same 10 Hz, and:

### 6.1 Modes

| Mode | Sensors | Actuators | Leaves when |
|---|---|---|---|
| Attached | none | none | separation |
| The transfer plan's modes | | | Earth pointing at T0 + 46.5 h; the wings deploy at T0 + 47 h |
| Rendezvous | gyro, star trackers, relative uplink, lidar when available, accelerometer in a burn | wheels; in a burn the translation thrusters, and the attitude thrusters for the burn's torque | the arrival burn at H3 has ended |
| Position hold | gyro, star trackers, lidar, relative position and attitude sensor | wheels, translation thrusters | T0 + 78.0 h, with the client's rotation estimated |
| Synchronisation | gyro, star trackers, relative position and attitude sensor | wheels, translation thrusters | on station for one turn of the client within the limits of criterion B4 |
| Final approach | gyro, star trackers, relative position and attitude sensor | wheels, translation thrusters | contact |
| Stack coast | gyro, star trackers | none | 300 s after capture |
| Stack detumble | gyro | attitude thrusters | every rate below 0.05 deg/s for 30 s |
| Stack hold, stack slew, stack Earth pointing | gyro, star trackers | wheels | as the transfer plan's hold, slew and Earth pointing |
| Stack burn | gyro, star trackers, accelerometer | the +Z translation pair, attitude thrusters | measured delta-V reaches the target |

Up to H1 the servicer points at the Earth; from H1 to the transfer to the station it points its +Z
axis, with the lidar and the relative position and attitude sensor, at the client. The rendezvous is
a schedule of burns that the flight software flies beside whichever of these two attitude modes is
in force: the attitude has no mode of its own for it.

**Momentum unloading** follows the transfer plan (6.1), with a torque of up to 0.08 N m per
axis. It is held off in synchronisation and in the final approach: there the wheels carry the
momentum that the servicer's own turn needs (42 N m s at 0.2 deg/s), which is not stored
disturbance. In the wheel study's flights of a servicer following a client, unloading that
starts during the turn leaves the thrusters' angular impulse on the servicer when the turn
ends, and the six flights that are not completed are all among those. Synchronisation does not
start while an unloading is going on.

**In a burn on translation thrusters** the attitude thrusters hold the servicer's angular
momentum. The two thrusters of a pair differ in thrust, 3 per cent each (section 8), which
turns the servicer with 0.25 to 0.38 N m according to the pair, one sigma, and with up to
1.1 N m; four wheels give 0.46 N m about a body axis, and the servicer with its wings out has
1,730 kg m^2 about its Y axis. On the wheels alone, a +Z or -Z pair two sigma apart turns the
servicer by 50 deg within a burn of two minutes. So from the burn's first pulse to its last the
attitude couples give the torque

    T = -k (I (w - w_ref) + h - h_0),   k = 0.5 1/s, each component up to 3 N m

with `I (w - w_ref)` the angular momentum of the body's rate error, `h` the wheels' momentum
and `h_0` its value when the burn began, all in body axes. The torques that the wheels exchange
with the body cancel in the sum, so the sum goes to the pair's torque divided by `k` (2 N m s
for 1 N m) with a time constant of 2 s, whatever the wheel loop does; the wheels go on holding
the attitude and see an impulse of that size. The momentum unloading of the modes waits for the
burn to end.

### 6.2 Navigation

**Attitude**: the filter of the transfer plan (6.2), with the samples of either star tracker
head. **The servicer's orbit**: as the transfer plan (6.3), with the uplink of section 3.5.
Between two uplinks the on-board orbit carries what the accelerometer leaves of each burn: over
the last apogee burn some 0.1 m/s, which is 2.7 km of semi-major axis and 26 km along the orbit in
each revolution, some tens of kilometres and up to 0.1 deg of Earth pointing a day and a half
later. The ground therefore uplinks the orbit at T0 + 81.0 h, when the docking is over and before
the stack's pointing is judged (B7), with each slot-burn command, and at T0 + 110 h, after the
second slot burn, for the day at the slot (section 2.6).

**The client's orbit** is propagated on board from its uplink with the same point-mass and J2
model.

**Relative position and velocity**: an extended Kalman filter of six states, the servicer's
position and velocity relative to the client in inertial axes. It is started from the first
relative orbit uplink and takes each later one as a measurement of its six states, so that an
uplink that arrives while the lidar tracks does not undo what the lidar has given; it propagates
with the difference of the modelled gravity at the two spacecraft and the accelerometer's
measured acceleration during a burn; and it takes the lidar's range and angles, turned to
inertial axes by the estimated attitude. Inside 250 m it takes the relative position and attitude
sensor's position of the docking point instead, referred to the client's centre of mass with
the estimated attitude of the client.

The relative position and attitude sensor sees the client's docking point and not its centre of
mass, which the flight software knows to 2 cm per axis (section 8). The filter carries the three
components of that centre of mass as consider parameters, as it carries the lidar's alignment below.
Its position of the client's centre of mass is therefore no better than those 2 cm; its position of
the client's docking point, which the approach steers by, is as good as the sensor gives it.

The lidar's misalignment is fixed, so its effect does not average out as noise does: 0.02 deg
at 3 km is 1 m, and a filter that counted it as noise would claim a tenth of a metre where the
error is one or two metres. The filter therefore carries the lidar's three alignment angles as
consider parameters: it does not estimate them, but it keeps their variance, 0.02 deg each, and
their correlation with its six states, so that its covariance says what the lidar leaves
unknown.

**The accelerometer's bias**: 5 micro-g over a burn of 80 s is 4 mm/s per axis, one sigma,
against the 5 mm/s that criterion B3 allows the whole velocity error while the lidar tracks. The
flight software therefore measures the bias itself. In every cycle in which it commands no
rocket unit it averages the accelerometer's output, with a memory of 10 minutes, which leaves
the instrument's noise, about 0.3 micro-g. In every cycle in which it commands one, the relative
filter takes the measured acceleration less that bias, and adds to its velocity variance what
remains: 0.5 micro-g acting for the burn's duration, the instrument's noise, and 0.02 per cent
of the velocity gained, for the scale factor and for the attitude that turns the gain to
inertial axes.

**The client's rotation**: a filter of six states, the client's attitude error and its angular rate,
built as the attitude filter is. It propagates the client's attitude and rate with Euler's equations
and the client's nominal tensor, and takes the relative position and attitude sensor's attitude
combined with the servicer's estimated attitude. It starts at the relative position and attitude
sensor's first sample with no knowledge of the rate: 0.5 deg/s per axis, one sigma.

The model leaves out the torques on the client and the error of its tensor. Products of inertia
of 200 kg m^2 at 0.2 deg/s act as a torque of 2.4e-3 N m fixed in the client's axes, an angular
acceleration of up to 4e-7 rad/s^2. The filter counts an angular acceleration of density
1e-11 rad^2/s^3 as process noise, which keeps the rate's memory to half a minute: the
acceleration left out then moves the estimated rate by 1.5e-5 rad/s, less than its standard
deviation of 2e-5 rad/s.

### 6.3 Rendezvous guidance

For each leg the flight software holds the hold point, the arrival time and the times of the
three burns (section 2.7). At each burn it takes the navigated relative state and:

- **Departure and correction**: finds the velocity change that brings the servicer to the hold
  point at the arrival time, by Newton's method on its own orbit model for both spacecraft,
  from the Clohessy-Wiltshire solution as the first guess.
- **Arrival**: takes out the velocity relative to the hold point, which moves with the client.

A burn is flown in whatever attitude the servicer holds. Each burn is planned 10 minutes before
it is due, from the two orbits that the relative navigation holds, and the velocity change is
turned to body axes with the attitude the servicer is to hold at the burn's middle: the
reference turns in those 10 minutes, by 2.5 deg in Earth pointing and by more in target pointing
when the servicer arrives across the line of sight. Each axis's pair of translation thrusters
fires until the accelerometer has measured its share along that axis, centred on the planned
time. When all three have, one trim on whichever pairs it needs takes out what is left of the
velocity change in inertial axes: the attitude's offset from the planned one, times the burn's
size. A burn flown this way is paid by its components: its propellant is that of the sum of its
three shares, up to 1.73 times the impulse's own. A burn of a given impulse can also be commanded
from the ground, by its middle time and its components in body axes. From the arrival at H3 the
position is held in closed loop (section 6.5).

### 6.4 Attitude guidance

The transfer plan's two-direction rule (6.4) with these references:

| Mode | First | Second |
|---|---|---|
| Rendezvous, from H1 | +Z to the client, along the navigated relative position | +Y along the negative orbit normal |
| Synchronisation on station, final approach | body axes parallel to the client's estimated body axes, with the client's estimated rate and acceleration as feed-forward | |
| Stack burn | +Z along the burn's thrust direction, fixed in inertial space | +Y along the negative orbit normal |
| Stack Earth pointing | +Z to the Earth's centre | +Y along the negative orbit normal |

In the transfer to the station (section 6.5) the servicer keeps +Z along the reference's line to
the client's centre of mass. On the way to the circle it turns about that line, by the position's
own smooth fraction, from the target-pointing attitude to the one whose +X is nearest the
client's angular momentum, taken with the sign of the client's +X; it holds that attitude
through the wait; while it takes up the turn its +X goes over to the client's +X, and where it
meets the docking axis its attitude is the client's. The reference's rate and acceleration are
this attitude's own, formed by differences on the on-board models of the two orbits and of the
client's rotation.

Slews keep the transfer plan's trapezoid, with limits for each configuration that ask at most
65 per cent of what three wheels give about their weakest axis:

| Configuration | Largest moment of inertia | Rate limit | Acceleration limit | Torque and momentum asked | A half turn |
|---|---|---|---|---|---|
| wings stowed | 2,501 kg m^2 | 0.3 deg/s | 0.002 deg/s^2 | 0.087 N m, 13 N m s | 12.5 min |
| wings deployed | 12,130 kg m^2 | 0.2 deg/s | 0.0005 deg/s^2 | 0.106 N m, 42 N m s | 21.7 min |
| stack | 58,505 kg m^2 | 0.05 deg/s | 0.0001 deg/s^2 | 0.102 N m, 51 N m s | 68.3 min |

### 6.5 Position control near the client

From the end of the arrival burn at H3 to contact the translation thrusters hold the servicer
on a reference position, with the reference's velocity and acceleration as feed-forward:

    a = -wn^2 (r - r_ref) - 2 zeta wn (v - v_ref) + a_ref

with `r` and `v` the navigated relative position and velocity, a natural frequency of
0.03 rad/s and a damping ratio of 0.8. The acceleration is turned to body axes and given by
each axis's pair as pulses, through the pulse modulator of the transfer plan (6.5). `a_ref` is
the thrust acceleration that keeps the servicer on the reference: the reference's acceleration
less the gravity at the servicer. The hold point moves as a free orbit, so for it `a_ref` is the
modelled gravity at the hold point less that at the servicer. The references of synchronisation
are positions relative to the client's centre of mass: for them `a_ref` is the reference's own
acceleration, formed by differences, plus the modelled gravity at the client less that at the
servicer.

From the cycle at which the servicer takes up the client's turn the law has an integral term,
kept in body axes:

    i_b <- i_b + (wn^2 / T_i) (r - r_ref)_b h
    a = -wn^2 (r - r_ref) - 2 zeta wn (v - v_ref) - i + a_ref

with `h` the cycle, `i` the integral `i_b` turned to inertial axes, an integral time `T_i` of
170 s and each component of `i_b` held within 2e-4 m/s^2. The reference turns with the client's
estimated rotation, and the rotation filter's rate is off by up to 1.5e-5 rad/s, steady in the
client's axes (section 6.2). At the station's 34.75 m that is 0.5 mm/s of the reference's
velocity, which the first two terms alone turn into a steady 3 cm (`2 zeta / wn` is 53 s); the
same model's error adds 1 cm through the reference's acceleration and 1 cm through its
attitude. On station the servicer's axes are the client's, so an integral in body axes takes
out what the velocity and the acceleration leave; the attitude's part is in the reference's
position itself and stays. With the integral the loop's roots are a real one at 0.35 wn (96 s)
and a pair at 0.75 wn with a damping ratio of 0.83.

From the start of the transfer to the station the three pairs fire on a common period of 2 s:
a pulse shorter than a cycle starts only on the cycle that begins a period, and a pair that
owes a whole cycle fires it on any cycle. A cycle with thrust costs the relative navigation the
accelerometer's noise in all three axes, 3e-5 m/s (10 micro-g per root hertz over a cycle of
0.1 s), and the station's 0.75 N given in minimum pulses would put thrust in one cycle in
five. On the common period it is one in twenty, and the position's ripple is 0.2 mm.

| Mode | Reference |
|---|---|
| Position hold | H3, fixed in the client's orbit frame |
| Synchronisation, to the station's circle | over 30 minutes the distance from the client's centre of mass falls from 200 m to 34.75 m and the direction turns, along the great circle, from H3's to the nearest direction in the plane across the client's estimated angular momentum, both by a fraction that rises smoothly from 0 to 1 |
| Synchronisation, the wait | that point, in a fixed inertial direction from the client's centre of mass, until the docking axis is `w^2 / (2 alpha)` behind it: `w` the docking axis's rate about the angular momentum, `alpha` the deployed slew acceleration limit (section 6.4) |
| Synchronisation, taking up the turn | the direction goes round the angular momentum from rest at the acceleration `alpha` while the docking axis closes on it, and leaves the circle's plane for the docking axis's own height by the smooth fraction; after `w / alpha` it is on the docking axis with the client's rate |
| Synchronisation, on station | the point on the client's docking axis at a gap of 30 m, turning with the client's estimated attitude and rate |
| Final approach | the same point with the gap closing at 0.05 m/s down to 5 m and at 0.02 m/s from there, the speed changing at 0.001 m/s^2 |

The flight software counts its turn on station (section 6.1) on its own estimate of the docking
point's error, low-passed with a time constant of 20 s. The estimate carries the filters' noise:
the client's attitude, 0.03 deg per axis, over the 32 m from its docking point to the servicer's
centre of mass is 1.5 cm in each of two axes, and the docking point's position 0.9 cm per axis,
2.6 cm root sum square, most of it at periods under a minute, which the servicer does not
follow.

### 6.6 Attitude control

The laws of the transfer plan (6.5) with the tensor of the configuration the servicer is in:
the table of the nominal build against propellant for wings stowed and for wings deployed, and
for the stack that table joined to the client's nominal properties of section 3.6.

| Loop | Configuration | Natural frequency | Damping ratio |
|---|---|---|---|
| Wheels | wings stowed | 0.2 rad/s | 0.8 |
| Wheels | wings deployed | 0.05 rad/s | 0.8 |
| Wheels, with the integral term (from taking up the client's turn to contact) | wings deployed | 0.05 rad/s; integral time 100 s | 0.8 |
| Wheels | stack | 0.02 rad/s | 0.8 |
| Thrusters, rate only (stack detumble) | stack | the transfer plan's law with the stack's tensor and its dead band of 0.015 deg/s | |
| Thrusters, with the integral term (stack burn) | stack | 0.1 rad/s; integral time 20 s | 0.8 |

The loops slow down as the wings deploy and again on the stack, to stay well below the first
bending frequency of long wings, which the rigid model does not contain.

From the cycle at which the servicer takes up the client's turn until contact the wheel law has
an integral term, a torque kept in body axes:

    tau_b <- tau_b + (wn^2 / T_a) I dtheta h
    T = -I (wn^2 dtheta + 2 zeta wn dw) - tau_b + I dw_ref/dt + w x (I w + h_b)

with `dtheta` and `dw` the attitude and rate errors of the transfer plan's law (6.5), `h` the
cycle, an integral time `T_a` of 100 s and each component of `tau_b` held within 0.15 N m. On
station the +Z translation pair gives the force that keeps the servicer on its circle,
`M w^2 D`: 0.75 N at a client's rate of 0.2 deg/s and 1.70 N at 0.3 deg/s, of the pair's 20 N.
Its two thrusters stand 0.80 m either side of the centre of mass and differ in thrust (3 per
cent each, one sigma, section 8): 0.34 N m while they fire, on average 0.013 N m at 0.2 deg/s
and 0.029 N m at 0.3 deg/s, steady about the body Y axis, whose 1,700 kg m^2 at docking the loop
holds with 4.25 N m/rad. Without the integral that is a steady misalignment of 0.17 deg per
sigma at 0.2 deg/s and 0.39 deg per sigma at 0.3 deg/s, against the 0.5 deg that the count on
station asks for a whole turn (criterion B4). The integral takes out a torque that is steady in
body axes; its limit is five sigma of the pair at 0.3 deg/s and a third of the 0.46 N m that the
four wheels give about a body axis. With it the loop's roots are a real one at 0.36 wn (55 s)
and a pair at 0.74 wn with a damping ratio of 0.83.

### 6.7 After contact

The flight software learns of capture from the docking mechanism's latch signal, which it has
from the first cycle after the join. At capture the translation thrusters stop, and the stack
coast starts: for 300 s the flight software commands nothing. No thruster fires, the wheels are
given no torque and keep their momentum, and the stack turns freely with the angular momentum
that the two spacecraft brought to it. A real mechanism takes minutes from capture to a rigid
joint (section 11), and a thruster fired in that time would load a joint that is not yet made;
the coast stands for that time, and it shows the stack's own motion before any control acts on
it. At 0.2 deg/s the stack turns through 60 deg in the coast, and at the 0.1 to 0.3 deg/s of
section 8 through 30 to 90 deg. The client turns about its axis of largest inertia, which is
the stack's as well (section 3.7), so the turn stays close to that axis, while the rate across
it wanders by some hundredths of a degree per second: the free motion of a body whose turn is
not exactly about a principal axis and whose wheels carry momentum. The stack's angular
momentum, body and wheels, changes in the coast only by the environment's torque, at most
0.23 N m s (section 3.8). The attitude filter runs through the coast, and the momentum
unloading does not start in it. The coast's 300 s count in the ten minutes of criterion B6.

Then the stack detumble starts: the attitude couples take out the stack's rate. When every
rate has stayed below 0.05 deg/s for 30 s the wheels take over, bring the stack to rest on the
braking ramp of the stack's slew limits, hold it, and turn it to the Earth.

### 6.8 Slot-move guidance

The ground commands each slot burn with an orbit uplink: the time of the burn's middle, its
sense (against or along the velocity) and the semi-major axis it must leave. On board the burn
is planned as the transfer plan's perigee trim is (6.6): the uplinked orbit is propagated to
the burn, the thrust direction is the velocity's direction at the burn's middle, fixed in
inertial space, and the duration is found by the secant method on the on-board model. The burn
is cut off on the measured delta-V. The slew to the burn attitude starts 60 minutes before
ignition: the turn from Earth pointing to the first burn's attitude is 104 deg, 43 minutes at
the stack's slew limits, and the attitude is to be settled 5 minutes before the burn (B8).

In the burn the stack's acceleration is 5.3e-3 m/s^2, close to the 5e-3 m/s^2 above which the
on-board orbit counts a cycle as thrust; on the stack that threshold is 2.5e-3 m/s^2. The
cut-off takes the accelerometer's bias out, the average it keeps over the coast before the
burn, which would otherwise be 1 % of the burn's delta-V. When the burn has been cut off the
wheels take over as after the stack detumble (6.7) and turn the stack back to the Earth.

---

## 7. Acceptance criteria

The transfer flown by the servicer is judged by the transfer plan's criteria A1 to A8. The
rest of the mission:

| ID | Criterion | Limit |
|---|---|---|
| B1 | Injection: the orbit at T0 against the orbit the launcher aims at in that run | semi-major axis within 2 km; eccentricity within 1e-4; inclination within 0.005 deg; argument of perigee within 0.02 deg |
| B2 | Rendezvous: distance from the hold point and speed relative to it, at the end of each leg's arrival burn | H1: 1 km and 0.1 m/s; H2: 100 m and 0.02 m/s; H3: 5 m and 0.01 m/s |
| B3 | Relative navigation error | on the lidar, from 5 minutes after it acquires until the relative position and attitude sensor's limits apply: position within 1 % of the range or 0.5 m, whichever is larger, and velocity within 5 mm/s; on the relative position and attitude sensor, from 10 minutes after it acquires: the position of the client's docking point relative to the servicer's within 0.02 m and 0.1 % of the distance, root sum square, velocity within 2 mm/s, the client's attitude within 0.5 deg and its rate within 0.01 deg/s |
| B4 | Synchronised station, over one turn of the client | the servicer's docking point within 0.10 m of its station; misalignment at most 0.5 deg; wheel momentum at most 80 % of capacity |
| B5 | Approach and contact | before the final approach the centres of mass never closer than 30 m; in the final approach a lateral offset of at most 0.10 m and 2 % of the gap, root sum square; at contact a lateral offset of at most 0.05 m, a closing speed of 0.01 to 0.04 m/s, a lateral speed of at most 0.01 m/s, a misalignment of at most 1.0 deg and a relative rate of at most 0.05 deg/s |
| B6 | Stack detumble | every rate below 0.05 deg/s within 10 minutes of capture, with at most 1 kg of propellant |
| B7 | Stack on wheels | pointing at the Earth within 0.1 deg per axis within 2 h of capture; wheel momentum at most 80 % of capacity from capture to the end |
| B8 | Stack slews and burns | settled within 0.1 deg of the burn attitude 5 minutes before each slot burn; thrust axis within 1.0 deg of the commanded direction from 30 s after the burn starts to its end |
| B9 | Slot move, 60 s after the second slot burn | mean longitude within 0.05 deg of 2.0 deg east of the stack's mean longitude at T0 + 82 h; semi-major axis within 2 km of 42,164.17 km; eccentricity at most 0.001 |
| B10 | Earth pointing of the stack, over the last hour | 0.1 deg per axis |
| B11 | Propellant from T0 + 48 h to the end | at most 45 kg |
| B12 | Numerical health | criterion A8's quaternion bound for the client as well; linear momentum and angular momentum about the common centre of mass the same before and after the join to 1e-9 of their size |
| B13 | Monte Carlo: 100 dispersed missions (section 8) | A1 to A7 and B1 to B11 met in every run |

The run time of one mission is reported and is not a criterion.

---

## 8. Dispersions

Those of the transfer plan (8) for the injection (as the error of the launcher's aim), the
separation, the apogee engine, the thrusters (the translation thrusters as the attitude
thrusters), the servicer's mass properties and its sensors. In addition, one sigma unless stated:

| Group | Dispersion |
|---|---|
| Client's orbit | eccentricity uniform up to 0.0004; inclination uniform up to 0.1 deg; node and argument of perigee uniform over the circle; 300 km ahead with 10 km |
| Client's motion | rate about its X axis uniform from 0.1 to 0.3 deg/s; that axis's direction uniform over all directions; rate across it uniform up to a tenth of the rate about it; attitude about it uniform |
| Client's mass properties, against what the flight software knows | mass 20 kg; centre of mass 2 cm in each axis; each principal inertia 3 %; products of inertia 100 kg m^2 |
| Relative orbit uplinks, lidar, relative position and attitude sensor | the values of section 3.5 |

The nominal mission uses the fixed values of sections 2.3 and 3.6.

---

## 9. Software

The tools, the layout and the rules of the transfer plan (9). The servicer's mission is one
more scenario of the same simulator, `config/servicer_mission.txt`; the transfer plan's
scenario and its results stay as they are.

| Result | Second check |
|---|---|
| Stage burn | the rocket equation; the same leg propagated again in Python |
| Servicer and stack mass properties | the same solids filled with points (the wheel study's check) |
| Client's rotation | conservation of momentum and energy without torques; SciPy |
| Relative motion | the Clohessy-Wiltshire closed form for small separations; the two orbits propagated again in Python |
| Translation burns | the rocket equation; the velocity change against the accelerometer's |
| Relative filter, client rotation filter | their errors against their own covariances over many seeds; a second filter in Python on the same samples |
| Leg targeting | the Clohessy-Wiltshire impulses of section 2.4 |
| The join | momentum before and after, in closed form |
| Stack on wheels and on thrusters | the wheel study's flights of the same manoeuvres |
| Control loops | Simulink models of the wheel loop with wings deployed and docked and of the stack burn loop, with the margins of the transfer plan (9.3) |
| Whole mission | the criteria of section 7, nominal and Monte Carlo |

---

## 10. Build stages

The transfer plan's stages 1 to 7 are the base. Each stage ends with its tests passing in the
hosted run.

| Stage | Content | Done when |
|---|---|---|
| 8. Wheel sizing study | the stack's mass properties, the wheel flights on a grid of sizes, their second checks | every second check reported; the wheel of section 3.4 chosen from it |
| 9. Servicer and injection | the servicer's scenario and mass properties in both wing configurations, the wheels of section 3.4, the second star tracker head, wing deployment, the stage and the injection leg, the transfer flown by the servicer | mass table of section 3.2 reproduced; B1 met; the stage burn agrees with the rocket equation; A1 to A8 met by the servicer's transfer |
| 10. Client, relative motion, translation | the client's orbit and rotation, the translation thrusters, the relative uplink, the lidar and the relative position and attitude sensor, relative telemetry | the client's torque-free rotation conserves momentum and energy and agrees with SciPy; relative motion agrees with the closed form and with Python; a translation burn obeys the rocket equation; each sensor's errors have their stated size |
| 11. Relative navigation and rendezvous | the client's orbit on board, the relative filter, leg targeting, burns on translation thrusters, target pointing, the three legs | B2 met; B3 met on the lidar; the filter consistent with its covariance |
| 12. Proximity and docking | the client rotation filter, position control, the transfer to the station, the synchronised station, the final approach, contact and the join | B3 met on the relative position and attitude sensor; B4, B5 and the join of B12 met |
| 13. Docked operations | the stack's mass properties on board, the stack coast, stack detumble, the wheels' take-over, stack slews, slot-move guidance and burns, Earth pointing, the day at the slot, the mission report and verdict | B6 to B11 met in the nominal mission |
| 14. Simulink | the wheel loop with wings deployed and docked, the stack burn loop | margins met; a stack slew agrees with the C++ |
| 15. Monte Carlo and showcase | 100 dispersed missions, figures, animations of the docking and of the stack, the showcase, a release | B13 met or its misses reported; showcase built |

---

## 11. Limits known at the start

Those of the transfer plan (11) where they apply, and:

- The stage's guidance is a burn planned beforehand on the simulation's own force model. A real
  stage steers in closed loop; its errors are represented by the error of its aim.
- The phasing of the transfer with the client's longitude is not flown (section 2.3).
- The stack's place at the slot is not kept. No station-keeping burn is made, and over the day
  at the slot the stack moves with what the two slot burns leave: the orbit's eccentricity,
  which swings its longitude once a revolution, and the drift of its semi-major axis.
- Every body is rigid. Deployed wings 25 and 31 m across have bending modes that the slow loops
  of section 6.6 are meant to stay below; that is an assumption of the design, not a result.
- The wings deploy in one step and do not turn to follow the Sun.
- No plume: the translation thrusters that brake the approach fire toward the client.
- The join is instantaneous and rigid. A real mechanism captures, pulls in and latches over
  minutes, and its loads set the contact conditions; here the conditions are assumed, and the
  300 s of the stack coast (section 6.7) stand for the time the mechanism takes.
- The lidar and the relative position and attitude sensor are models of their outputs. That
  sensor works from any side and in any light.
- The approach is not designed to be passively safe, and no failure is simulated.
- The relative orbit uplink is a model of the ground's answer, not an orbit determination.
- The accelerometer's bias is constant in a flight, so the average that the flight software
  takes in coast leaves only the instrument's noise. A real bias wanders with temperature, and
  what an average of ten minutes leaves of it is set by that wander, which is not modelled.
- The flight software knows the client's nominal mass properties and does not estimate the
  true ones after docking.

---

## 12. References

Those of the transfer plan (12), and:

- W. H. Clohessy and R. S. Wiltshire, "Terminal guidance system for satellite rendezvous",
  *Journal of the Aerospace Sciences*, 27(9), 1960.
- W. Fehse, *Automated Rendezvous and Docking of Spacecraft*, Cambridge University Press, 2003.
