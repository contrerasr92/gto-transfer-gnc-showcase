# GTO to GEO: mission plan and GNC design baseline

*File, function and command names in this page refer to the source code of the simulation, which is not part of this repository.*

This document defines the mission, the spacecraft, the guidance, navigation and control (GNC)
design, and the acceptance criteria. The simulation is built to it and judged against it. Every
number is a design value fixed before any code is run; a criterion that a run misses is reported
as missed, and no limit is changed after a result is seen.

Units are SI unless a unit is written. Angles are in degrees in the text and in radians in the code.

---

## 1. The mission on one page

A launcher leaves a geostationary communications satellite in a geostationary transfer orbit
(GTO): a perigee 250 km above the Earth, an apogee at geostationary height, an inclination of
27 degrees. The satellite separates tumbling. On its own it must stop the tumble, find its
attitude, hold a Sun-pointing cruise attitude, turn to a burn attitude before each of three
apogee passes and one perigee pass, fire its apogee engine while holding that attitude against
the engine's own disturbance torque, and arrive in a near-geostationary orbit pointing at the
Earth.

The simulation flies those 48 hours in six degrees of freedom: the orbit and the attitude are
integrated together, the attitude as a quaternion, with the propellant mass, the wheel momentum
and the sensor errors as states.

| Quantity | Value |
|---|---|
| Orbit at separation | perigee at 250 km, apogee at geostationary height, inclination 27.0 deg |
| Target orbit | circular, 42,164.17 km radius, equatorial |
| Transfer delta-V (impulsive design) | 1,800.3 m/s in three apogee burns, and a perigee trim of up to 5 m/s |
| Mass at separation / dry | 3,200 kg / 1,400 kg |
| Apogee engine | 450 N, specific impulse 320 s |
| Total engine burn time | 162 min |
| Mass on arrival | about 1,800 kg |
| Simulated time | 48 h from separation |
| Attitude representation | unit quaternion, scalar first |

### What the simulation must show

1. A tumbling spacecraft brought to rest with thrusters, using rate gyros only.
2. Attitude determined from a star tracker and gyros by a multiplicative extended Kalman filter.
3. Large-angle slews on reaction wheels along the shortest (eigenaxis) path, with a rate limit.
4. Attitude held on thrusters through three long engine burns.
5. Burns planned on board from the navigated orbit, corrected for their finite duration, and
   cut off on measured delta-V.
6. Arrival within stated limits of geostationary orbit, nominally and in 100 dispersed runs.

### Out of scope

Launch and ascent. Solar array and antenna deployment. Propellant slosh and flexible
appendages. Thermal and power budgets (the Sun-pointing rule stands in for them). Station
acquisition at a longitude slot and station keeping. Ground station visibility. Failure
detection and safe mode. Flight software timing, memory and redundancy management.

---

## 2. Orbits and the transfer design

### 2.1 Constants

| Constant | Value |
|---|---|
| Earth gravitational parameter | 398,600.4418 km^3/s^2 |
| Earth equatorial radius | 6,378.137 km |
| Zonal harmonics J2, J3, J4 | 1.0826267e-3, -2.5327e-6, -1.6196e-6 |
| Earth rotation rate | 7.292115e-5 rad/s |
| Standard gravity (for specific impulse) | 9.80665 m/s^2 |
| Sun and Moon gravitational parameters | 1.32712440018e11 and 4,902.800066 km^3/s^2 |
| Astronomical unit | 149,597,870.7 km |
| Solar radiation pressure at 1 AU | 4.56e-6 N/m^2 |

### 2.2 The orbit at separation

Epoch (separation, T0): 1 March 2027, 00:00:00 UTC.

| Element | Value | Why |
|---|---|---|
| Perigee altitude | 250 km | a usual GTO perigee |
| Apogee altitude | 35,930 km | 144 km above geostationary height: the Earth's oblateness makes the elements taken near perigee overstate the apogee, and from this value the spacecraft climbs to the geostationary radius, as a launcher's injection targets do |
| Semi-major axis | 24,468.14 km | |
| Eccentricity | 0.72911 | |
| Inclination | 27.0 deg | a launch due east from 28.5 deg north, less the launcher's own plane change |
| Argument of perigee | 179.6 deg | perigee just before the descending node: the oblateness turns the line of apsides by 0.4 deg before the first burn, which then finds the apogee on the equator, where a burn can turn the plane all the way |
| Right ascension of the ascending node | 345 deg | puts apogee within ten degrees of the Sun's direction, as a launch window does, so the Sun stays nearly square to the thrust axis in every burn |
| True anomaly | 25 deg | separation about five minutes after injection, at 523 km altitude |
| Period | 10.58 h | |

These are the launcher's target, the elements at the instant of separation. The nominal
mission flies a typical delivery, one standard deviation of section 8 off the target in two
elements: an apogee altitude of 35,850 km, 80 km low, and an argument of perigee of 179.8 deg.

The orbit the target elements produce has its perigee
at 250 km and its apogee at the geostationary radius, on the equator at the second apogee;
section 2.3 designs the transfer on that orbit. Its speed at apogee is 1.6026 km/s; the
geostationary speed is 3.0747 km/s.

### 2.3 The transfer design

One impulse at apogee that both circularises and removes 27 degrees of inclination costs

    dV = sqrt(va^2 + vg^2 - 2 va vg cos(27 deg)) = 1,800.3 m/s

(Vallado, chapter 6, combined manoeuvres). A 450 N engine needs 162 minutes to deliver that, so
the impulse is cut into three collinear pieces flown at three consecutive apogees. In the
impulsive limit the three pieces cost exactly what the single impulse costs, because they lie
along one straight line in velocity space. The pieces are 40, 35 and 25 percent: the largest
burn is flown where the spacecraft moves slowest and a long burn covers the smallest arc, and
the smallest is flown last, where an execution error can no longer be corrected.

| Burn | Apogee | Time from T0 | Delta-V | Duration | Propellant | Perigee altitude after | Inclination after | Period after |
|---|---|---|---|---|---|---|---|---|
| 1 | 2nd | 15.72 h | 720.1 m/s | 76.3 min | 656 kg | 6,964 km | 11.82 deg | 12.78 h |
| 2 | 3rd | 28.50 h | 630.1 m/s | 53.8 min | 463 kg | 19,117 km | 3.91 deg | 17.20 h |
| 3 | 4th | 45.70 h | 450.1 m/s | 32.3 min | 278 kg | 35,786 km | 0.00 deg | 23.93 h |
| Total | | | 1,800.3 m/s | 162.4 min | 1,397 kg | | | |

The first apogee, 5.2 hours after separation, is not used: the spacecraft is still being
checked out and the ground has not yet determined its orbit.

**The perigee trim.** Every apogee burn fires at the apogee, so none of them can change the
radius of that point: an apogee left 100 km wrong by the launcher would stay as an
eccentricity of 0.0024 in the final orbit. A short burn of the apogee engine at the perigee
between the first and the second apogee burn, 22.1 hours after separation and 6,960 km up,
moves the apogee to the geostationary radius. Along or against the velocity there, it costs
0.02 m/s for each kilometre of apogee: 1.6 m/s and nine seconds of the engine for the nominal
mission's 80 km, 4.7 m/s for 240 km. A trim shorter than one second is not flown.

This table is the design. The flown burns are commanded from the ground with the orbit each
must leave (the semi-major axis and the inclination of this table) and computed on board from
the navigated orbit (section 6.6). The truth differs from the design by the finite burn arcs
(8 to 13 degrees of orbit), the Earth's oblateness, the Sun and the Moon, drag at the first
perigees, and every sensor and actuator error; flown, the three burns take about 1,400 kg.

### 2.4 Timeline

| Time from T0 | Event | Mode |
|---|---|---|
| 0 | Separation, tumbling at up to 2 deg/s per axis | coast, no control |
| 60 s | Thrusters enabled | detumble |
| under 10 min | Rates below 0.05 deg/s | attitude acquisition |
| about 20 min | Star tracker locked, filter converged, Sun acquired | cruise |
| 5.2 h | 1st apogee, no burn | cruise |
| 10.5 h | Perigee: drag and gravity-gradient torque peak | cruise |
| 13.0 h | Orbit uplink and the first burn command (the other apogee burns' at 26.0 h and 43.25 h) | cruise |
| 14.4 h | Slew to burn attitude starts | slew |
| 15.1 h to 16.4 h | Burn 1 | burn |
| 20.0 h | Orbit uplink and the trim command | cruise |
| 22.1 h | Perigee trim, a few seconds | burn |
| 28.0 h to 28.9 h | Burn 2 | burn |
| 45.4 h to 46.0 h | Burn 3 | burn |
| 46.5 h | Earth acquisition | Earth pointing |
| 48 h | End of the simulated mission | |

---

## 3. The spacecraft

The spacecraft is representative of a three-tonne geostationary communications satellite with a
bipropellant apogee engine, in its launch configuration: solar wings and antenna reflectors
stowed. Its numbers are round design values of that class, not those of one particular
spacecraft.

### 3.1 Configuration and body frame

The bus is a box 2.1 m (X) by 1.8 m (Y) by 2.9 m (Z). The body frame is the one used for
geostationary spacecraft:

- **+Z** is the Earth deck (it faces the Earth on station). The apogee engine is on the -Z face
  and thrusts along +Z.
- **Y** is the solar array axis (north-south on station). The two wings are stowed against the
  +Y and -Y faces.
- **X** completes the right-handed set (east-west on station). The two reflectors are stowed
  against the +X and -X faces.

The origin is the centre of the separation plane (the -Z face).

### 3.2 Mass properties

The mass, the centre of mass and the inertia tensor are built from components with the parallel
axis theorem, and recomputed as propellant is used. Propellant is a uniform sphere of fixed
radius and falling mass in each tank (no slosh). Both tanks drain in the mixture ratio.

| Component | Mass | Centre (x, y, z) | Shape |
|---|---|---|---|
| Bus structure and equipment | 1,160 kg | (0, 0, 1.45) m | uniform box 2.1 x 1.8 x 2.9 m |
| Solar wing, stowed, +Y and -Y | 85 kg each | (0, +/-0.96, 1.50) m | plate 2.0 x 0.12 x 2.6 m |
| Reflector, stowed, +X and -X | 35 kg each | (+/-1.10, 0, 1.70) m | plate 0.10 x 1.6 x 2.2 m |
| Oxidiser (MON-3), full | 1,121 kg | (0, 0, 0.80) m | sphere, radius 0.57 m |
| Fuel (MMH), full | 679 kg | (0, 0, 2.00) m | sphere, radius 0.57 m |

Dry mass 1,400 kg; propellant 1,800 kg at a mixture ratio of 1.65, which gives the two
propellants equal volumes. Resulting properties about the centre of mass:

| Propellant left | Mass | Centre of mass, z | Ixx | Iyy | Izz |
|---|---|---|---|---|---|
| 100 % (separation) | 3,200 kg | 1.347 m | 2,306 | 2,389 | 1,287 kg m^2 |
| 50 % | 2,300 kg | 1.384 m | 1,873 | 1,956 | 1,170 kg m^2 |
| 22 % (arrival) | 1,789 kg | 1.422 m | 1,623 | 1,705 | 1,103 kg m^2 |
| 0 % | 1,400 kg | 1.469 m | 1,426 | 1,509 | 1,053 kg m^2 |

The truth adds what a real build adds: a lateral centre-of-mass offset of a few millimetres and
small products of inertia (section 8). The flight software knows the nominal values only.

### 3.3 Propulsion

| Item | Value |
|---|---|
| Apogee engine | 450 N, specific impulse 320 s, 143.4 g/s, along +Z through the nominal centre line |
| Apogee engine errors (truth) | thrust level, direction (tenths of a degree) and line of action (millimetres), section 8 |
| Attitude thrusters | twelve of 10 N, specific impulse 290 s, minimum on-time 20 ms, rectangular pulses |
| Thruster arrangement | six pure couples, one for each sign of torque about each body axis |
| Couple torque | 18 N m about X, 21 N m about Y and Z |

The engine's disturbance torque is its thrust times the offset of its line of action from the
centre of mass: 450 N x 5 mm is 2.3 N m, and a 0.2 degree tilt gives 2.1 N m more, 4.4 N m
when the two act the same way. That is twenty times the 0.23 N m that the four wheels can give
about a body axis, which is why attitude is held on thrusters during a burn. In the baseline
scenario the two partly cancel and the engine's torque is 2.6 N m.

### 3.4 Reaction wheels

Four wheels in a pyramid: each spin axis 35.26 degrees above the X-Y plane, at azimuths 45,
135, 225 and 315 degrees, which gives equal authority about every body axis.

| Item | Value |
|---|---|
| Momentum capacity | 70 N m s per wheel |
| Motor torque | 0.1 N m per wheel; from the four, 0.23 N m about a body axis and at least 0.13 N m about any axis |
| Momentum measurement | each wheel's momentum, every cycle, taken as exact |
| Torque distribution | pseudo-inverse of the 3 x 4 axis matrix |

A tumble of 2.7 deg/s carries 105 N m s, more than the wheels hold: the tumble must be removed
with thrusters.

### 3.5 Sensors

| Sensor | Model | Values (1 sigma) |
|---|---|---|
| Rate-integrating gyro, 10 Hz | the angle turned in each cycle, with a bias and white noise; the bias is a random walk | angle random walk 0.005 deg/sqrt(h); initial bias 0.5 deg/h per axis; bias random walk 0.01 deg/h per sqrt(h) |
| Star tracker, 2 Hz | measured quaternion with small-angle noise | 5 arcsec across the boresight, 40 arcsec about it |
| Star tracker availability | no output above 1.0 deg/s, within 35 deg of the Sun (when sunlit), or within 25 deg of the Earth's limb; 10 s to acquire | boresight (its Z axis) along (-1, 0, -1)/sqrt(2) in the body frame, its X axis along body +Y |
| Integrating accelerometer, 10 Hz | the velocity gained in each cycle from thrust, drag and radiation pressure, in body axes, with a bias, a scale factor and white noise | bias 5 micro-g after its calibration in coast, scale factor 100 ppm, noise 10 micro-g/sqrt(Hz) |
| Orbit knowledge | the true orbit plus an error, delivered two hours before each ignition | 150 m and 0.02 m/s per axis |

The orbit is determined on the ground, as it is for a real transfer; the simulation models the
uplinked result, not the ground's tracking. The sensors are at the centre of mass and report
without delay; each sensor's errors come from its own stream of the scenario's seed.

### 3.6 Disturbances, for scale

| Source | Size | Where |
|---|---|---|
| Apogee engine offset and tilt | up to 4.4 N m; 2.6 N m in the baseline scenario | during burns |
| Aerodynamic torque | 0.01 N m | at the 250 km perigee, minutes |
| Gravity-gradient torque | 0.002 N m | at perigee; 1e-5 N m at geostationary height |
| Solar radiation torque | 1e-5 N m | always in sunlight |

---

## 4. Conventions

**Frames.**
- *Inertial (I)*: Earth-centred, the J2000 equator and equinox.
- *Earth-fixed (E)*: the inertial frame turned about Z by the Greenwich mean sidereal time.
  Precession, nutation and polar motion are not modelled (section 11).
- *Orbit (RSW)*: R along the position, W along the orbit normal, S completing the set.
- *Body (B)*: section 3.1.

**Quaternion.** One convention everywhere, in the C++, the Python and the Simulink:

- `q = [q0, q1, q2, q3]`, scalar first, unit norm, Hamilton product.
- `q_i2b` is the attitude of the body relative to the inertial frame. It turns the components of
  a vector from inertial to body axes: `v_b = A(q) v_i`, with
  `A(q) = (q0^2 - qv.qv) I + 2 qv qv^T - 2 q0 [qv x]`.
- Composition: `q_a2c = q_a2b * q_b2c`.
- Kinematics: `dq/dt = 0.5 q * (0, w)`, with `w` the body's angular velocity relative to the
  inertial frame, in body axes.
- Attitude error: `dq = inverse(q_ref) * q`; for small errors the rotation vector is `2 dq_v`,
  and the sign of `dq0` selects the short way round.

This is the convention of MATLAB's Aerospace Toolbox and Simulink's Aerospace Blockset
(`quat2dcm`, `quatmultiply`), so a quaternion can be compared across the tools without a
conversion.

**Time.** Seconds from T0 inside the simulation; UTC and Julian date for the Sun, the Moon and
the sidereal time. UT1 is taken equal to UTC.

---

## 5. Truth models

The truth is the simulated world. The flight algorithms never read it: they see sensor outputs
and send actuator commands, nothing else.

### 5.1 Translation

Cowell's formulation (Vallado, chapter 8): the acceleration is summed and integrated directly.

| Term | Model |
|---|---|
| Earth gravity | point mass and zonal harmonics J2, J3, J4 |
| Sun and Moon | point masses; positions from Vallado's analytic series (algorithms 29 and 31) |
| Drag | exponential atmosphere (Vallado, table 8-4) turning with the Earth; Cd 2.2, area 6 m^2 |
| Solar radiation pressure | cannonball, coefficient 1.3, area 6 m^2, cylindrical Earth shadow |
| Thrust | each firing thruster's force in body axes, turned to inertial axes by the true attitude |
| Mass | falls by thrust / (specific impulse x 9.80665) for each firing thruster |

Supporting algorithms from Vallado: Kepler's equation (algorithm 2), position and velocity to
elements and back (algorithms 9 and 10), Julian date (14), sidereal time (15).

### 5.2 Rotation

Euler's equations for a rigid body carrying wheels:

    I dw/dt = -w x (I w + h) - dh/dt + T_thrusters + T_engine + T_gravity_gradient + T_aero + T_solar
    dq/dt   = 0.5 q * (0, w)

`h` is the wheels' momentum in body axes and `dh/dt` the torque their motors apply to them.
`I` follows the propellant mass (section 3.2); the term in its rate of change and the jet
damping of the engine are neglected. Each thruster's torque is its force crossed with its
position relative to the current centre of mass. Drag and radiation pressure act at the
geometric centre of the bus, (0, 0, 1.45) m: each gives a torque equal to its force crossed
with the lever from the centre of mass to that point.

### 5.3 Integration and timing

- Fourth-order Runge-Kutta with a fixed step, one flight software cycle long: 0.1 s.
- A thruster pulse shorter than the cycle splits the step at the valve closing, so no pulse is
  averaged over a cycle.
- The quaternion is renormalised after every step; the size of each correction is recorded and
  bounded (criterion A8).
- State: position, velocity, quaternion, body rate, propellant mass, four wheel momenta, gyro
  bias.
- Every random number comes from a generator seeded by the scenario, so a run repeats exactly.

---

## 6. Flight GNC

The flight algorithms run at 10 Hz.

### 6.1 Modes

| Mode | Sensors | Actuators | Leaves when |
|---|---|---|---|
| Separation coast | none | none | 60 s have passed |
| Detumble | gyro | thrusters | every rate below 0.05 deg/s for 30 s |
| Attitude acquisition | gyro, star tracker | thrusters damp the rates; with no star tracker lock after 60 s they turn the spacecraft at 0.3 deg/s about body Y, which sweeps the boresight around the sky | the filter has converged and the rates are damped again |
| Cruise | gyro, star tracker | wheels | a slew is due |
| Slew | gyro, star tracker | wheels | within 0.1 deg of the commanded attitude and at rest |
| Inertial hold | gyro, star tracker | wheels | another attitude is commanded |
| Burn | gyro, star tracker, accelerometer | engine, thrusters | measured delta-V reaches the target |
| Earth pointing | gyro, star tracker | wheels | end of the mission |

Wheel momentum is checked whenever the wheels control the attitude. If any wheel is above 60
percent of capacity, thruster pulses apply a torque against the stored momentum while the
wheels keep the attitude, until every wheel is below 10 percent. A slew waits until unloading
has ended, because turning stored momentum at the slew rate asks more torque than the wheels
give.

### 6.2 Attitude determination

A multiplicative extended Kalman filter (Lefferts, Markley and Shuster 1982; Markley and
Crassidis 2014, chapter 6). The quaternion and the gyro bias are propagated with the gyro; the
filter's six states are the three small attitude errors and the three bias errors. A star
tracker quaternion gives a three-component residual, the state is corrected, the correction is
folded into the quaternion and the attitude error states are reset to zero. With no star
tracker (tumble, blinding) the filter propagates on the gyro alone and its covariance grows.

### 6.3 Orbit knowledge

The uplinked state is propagated on board with a point-mass and J2 model, and with the
accelerometer's measured acceleration during a burn.

### 6.4 Attitude guidance

A reference attitude is built from two directions: a body axis laid exactly on a first
direction, and a second body axis laid as close as it can be to a second direction.

| Mode | First | Second |
|---|---|---|
| Cruise | +Y to the Sun | +Z toward the celestial north pole |
| Burn | +Z along the burn's thrust direction, fixed in inertial space | +Y toward the Sun |
| Earth pointing | +Z to the Earth's centre | +Y along the negative orbit normal |

A slew is a rotation about one fixed axis (the eigenaxis) from the present attitude to the new
one, with a trapezoidal rate profile: at most 0.3 deg/s and 0.002 deg/s^2. With full tanks
that acceleration asks 0.08 N m of the 0.13 N m the wheels give about any axis, which leaves
room for the feedback. The profile supplies the reference quaternion, rate and acceleration.

### 6.5 Attitude control

**On wheels** (cruise, slew, Earth pointing): quaternion feedback (Wie, Weiss and Arapostathis
1989) with the reference's feed-forward and the gyroscopic term cancelled:

    T = -I (wn^2 dtheta + 2 zeta wn dw) + I dw_ref/dt + w x (I w + h)

with `dtheta = 2 sign(dq0) dq_v`, a natural frequency of 0.2 rad/s and a damping ratio of 0.8:
stiff enough that the aerodynamic torque of the first perigee, up to 0.02 N m, moves the
pointing by 0.01 degrees. The torque is shared among the wheels by the pseudo-inverse; if it
asks more than a wheel can give it is scaled down as a whole, so its direction is kept. Four
wheels have one combination of momenta, (1, -1, 1, -1), that puts no momentum on the body; no
torque asked about the body's axes changes it, and thrusters cannot unload it. The motors
drive it to zero with a torque along that same combination, which the body does not feel, in
whatever the attitude torque leaves of each motor's limit. The flight software follows the
mass properties through a table of the nominal build against propellant mass and its own
count of the propellant used.

**On thrusters** (detumble, acquisition, burn, momentum unloading): the same law at the same
natural frequency; in detumble and acquisition only the rate term, about the commanded rate,
and no torque is asked while the rate error about an axis is below 0.015 deg/s (one minimum
pulse changes a rate by up to 0.019 deg/s). The torque asked about each body axis is delivered
by that axis's couple as pulses. Each cycle the impulse asked, the torque times 0.1 s, is added
to what is still owed; the couple fires for the owed impulse divided by its torque, at most the
whole cycle; and while that on-time would be below 20 ms nothing is fired and the debt is
carried to the next cycle. A small torque therefore arrives as an occasional minimum pulse, and
none is lost.

**During a burn** the thrusters hold the attitude with proportional, rate and integral terms,

    T = -I ( kp dtheta + kd dw + ki integral of dtheta dt )
    kp = wn^2 + 2 zeta wn / Ti,   kd = 2 zeta wn + 1 / Ti,   ki = wn^2 / Ti

with a natural frequency of 0.4 rad/s, a damping ratio of 0.8 and an integral time `Ti` of 10 s.
The engine's offset and tilt give a steady torque of 2.6 N m in the baseline scenario, and
6.5 N m at three standard deviations of the dispersions of section 8. Proportional and rate terms alone at 0.2 rad/s would let the first hold the thrust
axis 1.6 degrees off; with these gains the axis moves 0.24 degrees at ignition (0.6 at three
standard deviations) and is back within 0.1 degrees in 30 s. The integral's torque at cut-off
is kept and is the starting value at the next ignition, so later burns start with the
misalignment already known.

### 6.6 Burn guidance

A burn is commanded from the ground together with an orbit uplink, about two hours before it.
The command gives the orbit the burn must leave: its semi-major axis and its inclination. On
board:

1. **Where.** Propagate the uplinked orbit to the next apogee and take the equator crossing
   nearest to it as the centre of the burn. On the equator a burn can turn the plane to any
   inclination; at an apogee off the equator it cannot go below the apogee's latitude.
2. **Impulsive first guess.** At that point the velocity wanted after the burn is horizontal,
   so that the point is an apsis of the orbit the burn leaves, with the speed of an orbit of
   the commanded semi-major axis, in the plane turned about the position vector to the
   commanded inclination. Its difference from the velocity before the burn gives a direction
   and a size.
3. **Finite-burn correction.** Fly the burn in the on-board model: thrust fixed in inertial
   space, centred in time on that point, mass falling. Adjust three controls, the burn's
   duration and the two angles of the thrust direction, by Newton's method until the predicted
   orbit after the burn has the commanded semi-major axis, the commanded plane, and its apsis
   at the burn point.
4. **Fly it.** The slew to the burn attitude starts 40 minutes before ignition. From ignition
   the thrust axis is steered along the velocity still to be gained: the planned delta-V
   vector less what the accelerometer has measured, turned to inertial axes. This takes out
   the engine's misalignment, and a thrust a little stronger or weaker than nominal changes
   only the burn's length. The steering stops when 20 m/s remain (closer to the end the
   direction of a small remainder would follow the accelerometer's own error), and the engine
   is cut off when the velocity still to be gained along the thrust axis reaches zero.

Each burn is planned from the orbit that the burns before it really produced, so their errors
are absorbed. The orbits commanded are those of section 2.3; the third is the target orbit.

**The perigee trim** is commanded in the same way, with the radius wanted at the centre of the
next apogee burn: the geostationary radius. On board, the uplinked orbit is propagated to the
next perigee; the burn is centred there, along the velocity to raise the apogee or against it
to lower it; and its duration is found by the secant method on the on-board model, which
flies the burn, coasts on to the centre of the next apogee burn and compares the radius there
with the one wanted. The first guess is the impulsive relation for a small change of speed at
perigee, `d(r_apogee) = 4 a^2 v_p dv / mu`. It is flown as the apogee burns are; its delta-V
is below the steering stop, so the thrust axis is the planned direction throughout.

---

## 7. Acceptance criteria

| ID | Criterion | Limit |
|---|---|---|
| A1 | Detumble: every body rate below the limit, from any tip-off up to 2 deg/s per axis | 0.05 deg/s within 10 min of thruster enable |
| A2 | Attitude knowledge with the star tracker valid, five minutes after lock | 0.02 deg per axis; gyro bias error 0.05 deg/h after 30 min |
| A3 | Cruise pointing error on wheels, settled, with the star tracker valid or after the filter has had 30 minutes of its samples | 0.05 deg per axis |
| A4 | Slews: settled at the burn attitude before ignition; wheel momentum throughout | within 0.1 deg, 5 min before ignition; at most 80 % of capacity |
| A5 | Thrust axis pointing during a burn | 0.5 deg from 30 s after ignition to cut-off; 2 deg in the first 30 s |
| A6 | Orbit 60 s after the third cut-off | semi-major axis within 50 km of 42,164.17 km; eccentricity at most 0.005; inclination at most 0.15 deg |
| A7 | Propellant used, engine and thrusters | at most 1,440 kg (360 kg left for the years on station) |
| A8 | Numerical health | quaternion norm within 1e-9 of 1 before each renormalisation; in a torque-free tumble, inertial angular momentum and rotational energy constant to 1e-8 over one hour |
| A9 | Monte Carlo: 100 dispersed missions (section 8) | A1 to A7 met in every run |

The run time of one 48-hour mission is reported (the aim is under two minutes on one core of an
Apple M1) and is not a criterion, since it depends on the machine.

---

## 8. Dispersions

One sigma unless stated; drawn from the scenario's seed.

| Group | Dispersion |
|---|---|
| Injection | semi-major axis 40 km, eccentricity 4.5e-4, inclination 0.02 deg, node and argument of perigee 0.2 deg |
| Separation | each body rate uniform in +/-2 deg/s; attitude uniform over all orientations |
| Apogee engine | thrust 0.5 %, specific impulse 0.3 %, direction 0.15 deg about each lateral axis, line of action 3 mm in each lateral axis |
| Thrusters | thrust 3 % each |
| Mass properties | dry mass 5 kg, each principal inertia 3 %, products of inertia 10 kg m^2 |
| Sensors and orbit knowledge | the values of section 3.5 |

The nominal mission uses fixed values of the same size: a tip-off of (1.5, -2.0, 1.0) deg/s,
an engine line of action 5 mm off and 0.2 deg tilted, and an injection 80 km low in apogee
altitude and 0.2 deg off in the argument of perigee.

---

## 9. Software

### 9.1 Each tool for the job it does in industry

| Tool | Job here |
|---|---|
| C++17 | the simulation of the world and the flight algorithms, in separate folders; flight software and simulation cores are written in C or C++ |
| Python | the transfer design, running cases, an independent second implementation of each core result, plots, the mission report and its verdict |
| Simulink | the attitude control loops as a block diagram built by a script, their stability margins, and a second simulation of a slew and of a burn to compare with the C++ |

The C++ uses no third-party code: it builds with any C++17 compiler and `make`.

### 9.2 Layout

    cpp/src/math/       vectors, 3 x 3 matrices, quaternions, small fixed-size matrices
    cpp/src/astro/      time, frames, elements, Kepler, Sun, Moon, gravity, drag, radiation pressure
    cpp/src/vehicle/    mass properties, engine, thrusters, wheels, sensors
    cpp/src/dynamics/   equations of motion and the integrator
    cpp/src/flight/     filter, orbit knowledge, attitude guidance, control, burn guidance, modes
    cpp/src/sim/        scenario file, telemetry, the main program
    cpp/tests/          unit tests, one program per folder above
    python/gto_tools/   design, telemetry reader, independent checks, plots, report, verdict
    python/tests/       cross-checks and mission-level tests
    simulink/           scripts that build and run the models, and their checks
    config/             the baseline scenario and the verification scenarios
    docs/               this plan, conventions, design decisions, verification record
    showcase/           the sources and the build script of the public showcase

A scenario is one plain-text file of `key = value` lines. A run writes telemetry as CSV files
and a one-page summary; Python turns them into figures, a mission report and a verdict on every
criterion of section 7.

### 9.3 Verification

A result counts only after a second check that shares no code with it.

| Result | Second check |
|---|---|
| Elements, Kepler's equation, time, Sun, Moon | Vallado's worked examples and round trips |
| Orbit propagation | the same force model written again in Python and integrated by SciPy's DOP853 |
| Transfer design | closed-form values of section 2.3 |
| Rigid-body rotation | conservation of momentum and energy; the closed-form motion of an axisymmetric body; SciPy; Simulink |
| Engine burn | the rocket equation |
| Filter | its errors against its own covariance over many seeds |
| Control loops | the Simulink model of the same loop; gain margin at least 6 dB and phase margin at least 30 deg, and for the burn loop, which its integral term makes conditionally stable, a gain-reduction margin of at least 6 dB as well |
| Whole mission | the criteria of section 7, nominal and Monte Carlo |

Unit tests are few and aimed: each one pins a convention, a textbook value or a conservation
law. No test depends on the speed or the processor of the machine it runs on.

### 9.4 Continuous integration and delivery

- **On every pull request and every push to `main`** (hosted, Linux): build with two compilers
  with warnings as errors; C++ unit tests; the same tests under the address and
  undefined-behaviour sanitizers; Python lint and tests on the oldest and a recent supported
  Python; then fly the nominal mission, judge it against section 7, and attach the mission
  report to the run.
- **On a version tag**: build the simulator, fly the nominal mission, and publish a release
  carrying the simulator and the mission report.
- MATLAB and Simulink have no hosted licence. Their checks run on the developer's machine.
- `main` is the verified baseline: work arrives on a branch through a pull request whose checks
  pass.

---

## 10. Build stages

Each stage ends with its tests passing in the hosted run.

| Stage | Content | Done when |
|---|---|---|
| 1. Astrodynamics core | mathematics and quaternions, time and frames, elements, Sun and Moon, force models, orbit integrator, transfer design, the hosted workflow | Vallado examples reproduced; propagation agrees with SciPy to 1 m over one revolution; design table of section 2.3 reproduced |
| 2. Attitude truth | mass properties, rigid-body and wheel dynamics, thrusters and engine, disturbance torques, six-degree-of-freedom integration, telemetry | A8 met; mass table of section 3.2 reproduced; tumble agrees with the closed form and SciPy |
| 3. Sensors and navigation | gyro, star tracker, accelerometer, the filter, orbit knowledge | A2 met; filter consistent with its covariance |
| 4. Control and modes | detumble, wheel and thruster control, pulse modulation, slews, momentum unloading, mode logic | A1, A3, A4 met from separation to cruise |
| 5. Burns and the mission | burn guidance, the three apogee burns and the perigee trim, Earth pointing, mission report and verdict | A5, A6, A7 met in the nominal mission |
| 6. Simulink | loop models built by script, margins, comparison with the C++ | margins met; time histories agree |
| 7. Monte Carlo and showcase | 100 dispersed runs, figures, the attitude and orbit animation, the showcase, the release workflow | A9 met or its misses reported; showcase built |

---

## 11. Limits known at the start

- The Earth-fixed frame turns by sidereal time only, and the Sun and Moon series are of low
  precision (about 0.01 and 0.3 degrees). Neither matters to a two-day transfer whose burns are
  re-planned from the navigated orbit.
- Gravity has zonal terms only. The tesseral terms that drive station keeping act over weeks.
- Propellant is rigid. Slosh during a burn is a real driver of thruster activity and is not
  modelled.
- The solar wings stay stowed, so there are no flexible modes.
- Thruster pulses are rectangular, and the six couples are ideal: firing them does not push
  the orbit.
- One star tracker head. A real spacecraft carries two or three so that one is always clear of
  the Sun and the Earth.
- The trim sets the apogee's radius once, 23 hours before the last burn. What the Sun and the
  Moon do to it after that, a few kilometres, stays as eccentricity, about 0.0001.
- Orbit knowledge is a model of the ground's answer, not an orbit determination.

---

## 12. References

- D. A. Vallado, *Fundamentals of Astrodynamics and Applications*, 4th edition, Microcosm
  Press, 2013.
- F. L. Markley and J. L. Crassidis, *Fundamentals of Spacecraft Attitude Determination and
  Control*, Springer, 2014.
- B. Wie, *Space Vehicle Dynamics and Control*, 2nd edition, AIAA, 2008.
- B. Wie, H. Weiss and A. Arapostathis, "Quaternion feedback regulator for spacecraft eigenaxis
  rotations", *Journal of Guidance, Control, and Dynamics*, 12(3), 1989.
- E. J. Lefferts, F. L. Markley and M. D. Shuster, "Kalman filtering for spacecraft attitude
  estimation", *Journal of Guidance, Control, and Dynamics*, 5(5), 1982.
- M. J. Sidi, *Spacecraft Dynamics and Control*, Cambridge University Press, 1997.
