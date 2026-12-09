# Guidance, navigation and control

The control loops the flight software closes and the equations the simulation and the flight software are written from. The mission they serve is told phase by phase in [the concept of operations](concept_of_operations.md); the Simulink models are taken block by block in [the control loops in Simulink](control_loops.md).

[The control loops](#the-control-loops): [on the wheels](#the-attitude-loop-on-the-wheels) · [on the thrusters](#the-attitude-loop-on-the-thrusters) · [position near the client](#the-position-loop-near-the-client) · [in Simulink](#the-loops-in-simulink) · [The equations](#the-equations): [attitude](#attitude) · [rotation](#rotation) · [translation](#translation) · [control laws](#the-control-laws) · [attitude filter](#the-attitude-filter) · [manoeuvres](#the-manoeuvres) · [relative motion and docking](#relative-motion-and-the-docking)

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
| Relative navigation | an extended Kalman filter of the servicer's position and velocity relative to the client: it propagates on the difference of the modelled gravity at the two and on the accelerometer, and takes the ground's relative orbit uplinks, the lidar's range and angles and, inside 250 m, the relative position and attitude sensor's position of the docking point; the lidar's alignment and the client's centre of mass are carried as consider parameters |
| The client's rotation filter | the client's attitude, measured by the relative position and attitude sensor, feeds a filter of the client's attitude and rate, which turns the station and gives the attitude loop its reference |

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

A small burn $`\Delta v`$ along the velocity at perigee moves the apogee's radius, and a change $`\Delta a`$ of a geostationary orbit's semi-major axis, which costs $`\Delta v`$ at each end, makes the spacecraft drift along the geostationary orbit in each revolution by $`\Delta\lambda`$:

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
