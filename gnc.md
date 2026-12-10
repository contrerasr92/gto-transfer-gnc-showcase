# Guidance, navigation and control

The control loops closed by the flight software, and the equations implemented in the simulation and the flight software. The mission they serve is described phase by phase in [the concept of operations](concept_of_operations.md); the Simulink models are described block by block in [the control loops in Simulink](control_loops.md).

[The control loops](#the-control-loops): [on the wheels](#the-attitude-loop-on-the-wheels) · [on the thrusters](#the-attitude-loop-on-the-thrusters) · [position near the client](#the-position-loop-near-the-client) · [in Simulink](#the-loops-in-simulink) · [The equations](#the-equations): [attitude](#attitude) · [rotation](#rotation) · [translation](#translation) · [control laws](#the-control-laws) · [attitude filter](#the-attitude-filter) · [manoeuvres](#the-manoeuvres) · [relative motion and docking](#relative-motion-and-the-docking)

## The control loops

The flight software closes three loops at 10 Hz: attitude control on the reaction wheels, attitude control on the thrusters and, near the client, position control on the translation thrusters. Each loop uses one control law, with the mass properties of the current configuration: solar arrays stowed during the transfer, solar arrays deployed from T0 + 47 h, and the docked stack. [The equations](#the-equations) give the control laws; this section describes each loop and the function of its blocks, and then the two attitude loops rebuilt in Simulink.

### The attitude loop on the wheels

![The attitude loop on the wheels](figures/loop_wheels.png)

This loop holds the attitude in cruise, performs every slew, tracks the client's rotation during synchronised station-keeping, and controls the stack from the handover to the reaction wheels to the end of the run.

| Block | Function |
|---|---|
| Attitude guidance | constructs the reference attitude from two directions, with one body axis aligned with the first and another as close to the second as that allows (in cruise +Y to the Sun, in Earth pointing +Z to the Earth's centre, on station the client's own axes), and slews from one reference to the next about one fixed axis with a trapezoidal rate profile; it outputs the reference attitude, rate and acceleration |
| Attitude error | the rotation from the reference to the estimated attitude, expressed as a small rotation vector along the shorter path, and the rate error relative to the reference rate |
| Wheel law | quaternion feedback: a torque proportional to the attitude error and to the rate error, scaled by the on-board inertia tensor, with feed-forward of the reference acceleration and of the gyroscopic torque of the body and its wheels; on station an integral term rejects a disturbance torque that is constant in body axes |
| Torque distribution | distributes the torque among the four wheels with the pseudo-inverse of their spin-axis matrix, scaling all four commands together if a motor would exceed its torque limit, so that the torque direction is preserved; the null-space combination of wheel momenta, which has no effect on the body, is driven to zero |
| Wheels and body | the motors accelerate the wheels and, by reaction, the body; the environmental torques act on the body |
| Gyro, star tracker, attitude filter | the gyro's integrated angle over each cycle and the star tracker quaternion feed a multiplicative extended Kalman filter, which estimates the attitude and the gyro bias; while the star tracker is blinded the filter propagates on the gyro alone |
| Momentum management | when a wheel exceeds 60 per cent of its capacity, thruster pulses unload the stored momentum while the wheels hold the attitude, until every wheel is below 10 per cent |

The four parameter sets of the wheel law:

| Configuration | Natural frequency | Damping ratio | Integral time | Slews |
|---|---|---|---|---|
| solar arrays stowed, transfer | 0.2 rad/s | 0.8 | none | at most 0.3 deg/s and 0.002 deg/s^2 |
| solar arrays deployed, rendezvous and hold | 0.05 rad/s | 0.8 | none | at most 0.2 deg/s and 0.0005 deg/s^2 |
| solar arrays deployed, station-keeping and final approach | 0.05 rad/s | 0.8 | 100 s | follows the client's rotation |
| docked stack | 0.02 rad/s | 0.8 | none | at most 0.05 deg/s and 0.0001 deg/s^2 |

The loop bandwidth is reduced for the deployed solar arrays and again for the stack, to stay well below the first bending frequency of long solar arrays, which the rigid-body model does not include.

### The attitude loop on the thrusters

![The attitude loop on the thrusters](figures/loop_thrusters.png)

This loop is used wherever the required torque or momentum exceeds the reaction wheels' capability: detumbling after separation and after capture, thrust-axis control during burns, and wheel unloading.

| Block | Function |
|---|---|
| Burn guidance | in a burn the reference is the thrust direction, fixed in inertial space; in the transfer burns it is steered along the velocity to be gained, the planned delta-V less the delta-V measured by the accelerometer, and the engine is cut off when the component of the velocity to be gained along the thrust axis reaches zero |
| Attitude error | as in the wheel loop; in a detumble the rate error only, relative to the commanded rate |
| Thruster law | in a burn, proportional, rate and integral terms: the integral term balances the steady torque of a thrust line offset from the centre of mass; in the transfer its value at one cut-off initialises the next burn, and a slot burn starts from zero; in a detumble the rate term only, with no torque commanded while the rate error about an axis is below 0.015 deg/s |
| Pulse modulators | one for each body axis: each cycle the commanded angular impulse is added to the accumulated impulse deficit, and the axis's couple fires for the deficit divided by its torque; while that on-time is below 20 ms no pulse is fired and the deficit is carried forward, so a small torque is delivered as occasional minimum-duration pulses and no impulse is lost |
| Thruster couples and body | twelve 10 N attitude thrusters in six couples, one for each sense about each body axis; the disturbance torque of the main engine's thrust offset, or on the stack that of the +Z translation pair, acts on the body |
| Gyro, star tracker, attitude filter | as in the wheel loop; in a detumble the gyro only |

| Use | Terms | Natural frequency | Damping ratio | Integral time |
|---|---|---|---|---|
| detumbling after separation and after capture | rate | 0.2 rad/s | 0.8 | none |
| transfer burns on the main engine | proportional, rate, integral | 0.4 rad/s | 0.8 | 10 s |
| stack slot burns on the +Z thruster pair | proportional, rate, integral | 0.1 rad/s | 0.8 | 20 s |

### The position loop near the client

![The position loop near the client](figures/loop_position.png)

This loop controls the servicer's position relative to the client from arrival at the 200 m hold point to contact.

| Block | Function |
|---|---|
| Reference | a position relative to the client, with its velocity and acceleration: the hold point on the client's orbit; the transfer to the station circle, the wait there and the acceleration to the client's rotation rate; the station point on the client's docking axis, rotating with the estimated client attitude; and in the final approach the same point with a decreasing gap |
| Position law | an acceleration proportional to the position error and to the velocity error, with feed-forward of the thrust acceleration required to follow the reference; from the acceleration to the client's rotation rate onwards, an integral term held in body axes |
| Pulse modulators | the commanded acceleration, transformed to body axes, is delivered by each axis's pair of 10 N thrusters as pulses on a common period of 2 s, which confines thrust to few control cycles |
| Translation thrusters and relative motion | the thrust of the pairs moves the servicer relative to the client, each spacecraft on its own orbit |
| Relative navigation | an extended Kalman filter for the servicer's position and velocity relative to the client: it propagates with the difference of the modelled gravity at the two spacecraft and the accelerometer measurement, and processes the ground's relative orbit uplinks, the lidar's range and angles and, within 250 m, the docking-point position from the relative position and attitude sensor; the lidar alignment and the client's centre-of-mass position are treated as consider parameters |
| The client's rotation filter | client attitude measurements from the relative position and attitude sensor feed a filter that estimates the client's attitude and rate, which define the rotating station point and the attitude loop's reference |

The loop has a natural frequency of 0.03 rad/s, a damping ratio of 0.8 and an integral time of 170 s.

### The loops in Simulink

The two attitude loops are rebuilt as Simulink block diagrams, by script, and each is run from the C++ truth state through a case of the mission: a slew on the wheels and the start of a burn on the thrusters, for the bus during the transfer and for the docked stack. The Simulink models use the true attitude and rate, sampled at the flight software's rate; the C++ runs with its sensor models and its attitude filter. Agreement between the two verifies the implementation of the control laws and the rigid-body dynamics against an independent implementation of the same equations; it does not validate those equations against hardware.

![The wheel loop in Simulink](figures/simulink_wheel_loop.png)

The wheel loop as drawn by Simulink; the diagram is wide and is legible at full size when the image is opened. [The control loops in depth](control_loops.md) describes each block and gives the burn loop's diagram.

![The stack's control loops in Simulink against the C++](servicer/figures/stack_simulink_comparison.png)

For the stack: the slew from Earth pointing to the first slot burn attitude, 60 min on the wheels, in which the Simulink attitude stays within 0.0023 deg of the C++ attitude (limit 0.01 deg) and each wheel's momentum within 0.0249 N m s (limit 0.1 N m s); and the first 300 s of the first slot burn on the attitude thruster couples, in which the two values of the angle between +Z and the burn direction differ by at most 0.0012 deg (limit 0.005 deg).

![The control loops in Simulink against the C++](mission/figures/simulink_comparison.png)

For [the transfer flown on its own](transfer.md), by the bus with its smaller wheels: a 150 deg slew, in which the two attitudes differ by at most 0.0022 deg (limit 0.01 deg), and the first 120 s of the first apogee burn, in which the two thrust axis errors differ by at most 0.0024 deg (limit 0.03 deg).

The stability margins of each loop, computed for the sampled-data loop on each principal axis with the tanks full and empty, or for the stack at capture and at the end of the mission; each row gives the smallest value over the axes and the mass cases. The plans require at least 6 dB and 30 deg, and a gain-reduction margin of 6 dB where an integral term makes a loop conditionally stable:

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

The models block by block, the stack cases and the limitations of the Simulink models: [the control loops in depth](control_loops.md).

## The equations

The equations implemented in the simulation and its flight software, in the notation of the two plans, which cite the source of each. A vector's subscript denotes the frame of its components: i inertial (Earth-centred, J2000 equator and equinox), b body. Units are SI.

### Attitude

The attitude is a unit quaternion, scalar first, with the Hamilton product. $`q = (q_0, \mathbf q_v)`$ transforms the components of a vector from inertial to body axes,

```math
\mathbf v_b = A(q)\,\mathbf v_i , \qquad A(q) = (q_0^2 - \mathbf q_v\cdot\mathbf q_v)\,E + 2\,\mathbf q_v \mathbf q_v^{\mathsf T} - 2\,q_0\,[\mathbf q_v\times] ,
```

with $`E`$ the identity matrix, and it evolves with the body's angular velocity $`\boldsymbol\omega`$, relative to the inertial frame and expressed in body axes, according to

```math
\dot q = \tfrac12\; q \otimes (0, \boldsymbol\omega) .
```

The attitude error relative to a reference is itself a rotation; a small error is expressed as a rotation vector along the shorter path:

```math
\delta q = q_{\mathrm{ref}}^{-1} \otimes q , \qquad \delta\boldsymbol\theta = 2\,\mathrm{sign}(\delta q_0)\,\delta\mathbf q_v .
```

### Rotation

Euler's equations for a rigid body that carries wheels, with $`I`$ the inertia tensor about the centre of mass and $`\mathbf h`$ the wheels' angular momentum in body axes:

```math
I\,\dot{\boldsymbol\omega} = -\,\boldsymbol\omega \times (I\boldsymbol\omega + \mathbf h) - \dot{\mathbf h} + \mathbf T_{\mathrm{thrusters}} + \mathbf T_{\mathrm{engine}} + \mathbf T_{\mathrm{gravity\ gradient}} + \mathbf T_{\mathrm{drag}} + \mathbf T_{\mathrm{radiation}} .
```

The total angular momentum $`I\boldsymbol\omega + \mathbf h`$, expressed in inertial axes, changes only under external torques. The wheels exchange momentum with the body and cannot remove it, which is why thrusters are needed to detumble and to unload the wheels. The gravity-gradient torque, with $`\hat{\mathbf r}_b`$ the direction from the Earth's centre to the spacecraft in body axes, and the torque of a force $`\mathbf F`$ acting at a lever arm $`\mathbf l`$ from the centre of mass (thrust, drag, radiation pressure) are

```math
\mathbf T_{\mathrm{gravity\ gradient}} = \frac{3\mu}{r^3}\; \hat{\mathbf r}_b \times (I\,\hat{\mathbf r}_b) , \qquad \mathbf T = \mathbf l \times \mathbf F .
```

The four wheels' spin axes $`\mathbf a_k`$ form a pyramid, each 35.26 deg above the body's X-Y plane, at azimuths of 45, 135, 225 and 315 deg. With the axes as the columns of $`A_w`$ and the wheels' momenta about their axes in $`\mathbf h_w`$,

```math
\mathbf h = A_w\,\mathbf h_w , \qquad \boldsymbol\tau_w = -A_w^{\mathsf T}\,(A_w A_w^{\mathsf T})^{-1}\,\mathbf T , \qquad A_w\,\mathbf n = 0 \quad\text{for}\quad \mathbf n = \tfrac12\,(1, -1, 1, -1) :
```

the motor torques $`\boldsymbol\tau_w`$ are the minimum-norm solution that applies the torque $`\mathbf T`$ to the body, and $`\mathbf n`$ is the null-space combination of wheel momenta, which has no effect on the body.

### Translation

Cowell's formulation: the accelerations are summed and integrated directly,

```math
\ddot{\mathbf r} = -\frac{\mu}{r^3}\,\mathbf r + \mathbf a_{J_2, J_3, J_4} + \mathbf a_{\mathrm{Sun}} + \mathbf a_{\mathrm{Moon}} + \mathbf a_{\mathrm{drag}} + \mathbf a_{\mathrm{radiation}} + \frac{1}{m}\,A(q)^{\mathsf T} \sum_k \mathbf F_{k,b} , \qquad \dot m = -\sum_k \frac{F_k}{I_{\mathrm{sp},k}\; g_0} ,
```

each firing thruster's force $`\mathbf F_{k,b}`$ transformed from body to inertial axes by the true attitude. Position, velocity, attitude, rate, mass and the wheel momenta, with the integrals sampled by the gyro and the accelerometer, are propagated together by a fourth-order Runge-Kutta step of one flight software cycle, 0.1 s, subdivided where a valve closes within it.

### The control laws

On the wheels, quaternion feedback with feed-forward of the reference acceleration and cancellation of the gyroscopic term, for a natural frequency $`\omega_n`$ and a damping ratio $`\zeta`$:

```math
\mathbf T = -I\,(\omega_n^2\,\delta\boldsymbol\theta + 2\zeta\omega_n\,\delta\boldsymbol\omega) + I\,\dot{\boldsymbol\omega}_{\mathrm{ref}} + \boldsymbol\omega \times (I\boldsymbol\omega + \mathbf h) , \qquad \delta\boldsymbol\omega = \boldsymbol\omega - \boldsymbol\omega_{\mathrm{ref}} .
```

Substituted into Euler's equations, with the on-board inertia tensor equal to the true one, this reduces the dynamics of a small error to a damped oscillator on every axis, $`\delta\ddot\theta + 2\zeta\omega_n\,\delta\dot\theta + \omega_n^2\,\delta\theta = 0`$, independent of the axis's moment of inertia. On station an integral torque $`\boldsymbol\tau_b`$, held in body axes, is accumulated over each cycle $`\Delta t`$ and subtracted from the control torque, each of its components limited to 0.15 N m:

```math
\boldsymbol\tau_b \leftarrow \boldsymbol\tau_b + \frac{\omega_n^2}{T_a}\; I\,\delta\boldsymbol\theta\;\Delta t .
```

On the thrusters in a burn, proportional, rate and integral terms whose three gains place the closed-loop poles at the complex pair defined by $`\omega_n`$ and $`\zeta`$ and at $`-1/T_i`$:

```math
\mathbf T = -I\,\Big(k_p\,\delta\boldsymbol\theta + k_d\,\delta\boldsymbol\omega + k_i \int \delta\boldsymbol\theta\,dt\Big) , \qquad k_p = \omega_n^2 + \frac{2\zeta\omega_n}{T_i} , \quad k_d = 2\zeta\omega_n + \frac{1}{T_i} , \quad k_i = \frac{\omega_n^2}{T_i} .
```

A couple produces a fixed torque $`T_c`$ while it fires, so each axis's commanded torque passes through a pulse modulator that carries the accumulated impulse deficit $`J`$:

```math
J \leftarrow J + T\,\Delta t , \qquad t_{\mathrm{on}} = \min\!\Big(\frac{|J|}{T_c},\ \Delta t\Big) , \qquad J \leftarrow J - \mathrm{sign}(J)\,T_c\,t_{\mathrm{on}} ,
```

with no pulse fired, and the deficit retained, while $`t_{\mathrm{on}}`$ is below the valve's minimum on-time of 20 ms; the deficit carried to the next cycle is limited to $`T_c\,\Delta t`$, so a commanded torque beyond the couple's capability does not accumulate. Near the client the position control follows the same pattern, with an acceleration command passed through the pulse modulators of the translation pairs:

```math
\mathbf a = -\omega_n^2\,(\mathbf r - \mathbf r_{\mathrm{ref}}) - 2\zeta\omega_n\,(\mathbf v - \mathbf v_{\mathrm{ref}}) - \mathbf i + \mathbf a_{\mathrm{ref}} , \qquad \mathbf i_b \leftarrow \mathbf i_b + \frac{\omega_n^2}{T_i}\,(\mathbf r - \mathbf r_{\mathrm{ref}})_b\,\Delta t ,
```

with $`\mathbf a_{\mathrm{ref}}`$ the thrust acceleration required to follow the reference and $`\mathbf i`$ the integral term $`\mathbf i_b`$ transformed to inertial axes, each of its components limited to 0.0002 m/s^2.

### The attitude filter

A multiplicative extended Kalman filter. The estimate is a quaternion $`\hat q`$ and a gyro bias $`\hat{\mathbf b}`$; the filter's state is the error of that estimate, a small rotation $`\delta\boldsymbol\theta`$ from the estimated to the true body frame and the bias error $`\delta\mathbf b`$. The gyro propagates the estimate, $`\hat{\boldsymbol\omega} = \boldsymbol\omega_{\mathrm{gyro}} - \hat{\mathbf b}`$, and the error dynamics are

```math
\frac{d}{dt}\begin{bmatrix}\delta\boldsymbol\theta\\ \delta\mathbf b\end{bmatrix} = \begin{bmatrix} -[\hat{\boldsymbol\omega}\times] & -E\\ 0 & 0\end{bmatrix} \begin{bmatrix}\delta\boldsymbol\theta\\ \delta\mathbf b\end{bmatrix} + \begin{bmatrix} -\boldsymbol\eta_v\\ \boldsymbol\eta_u \end{bmatrix} ,
```

with $`\boldsymbol\eta_v`$ the gyro's rate noise and $`\boldsymbol\eta_u`$ the noise driving its bias. A star tracker sample $`q_{\mathrm{st}}`$ gives the residual $`\mathbf y`$, the rotation vector of $`\hat q^{-1} \otimes q_{\mathrm{st}}`$, which measures $`\delta\boldsymbol\theta`$ directly, $`H = [E\ \ 0]`$:

```math
K = P H^{\mathsf T}\,(H P H^{\mathsf T} + R)^{-1} , \qquad \begin{bmatrix}\delta\boldsymbol\theta\\ \delta\mathbf b\end{bmatrix} = K\,\mathbf y , \qquad P \leftarrow (E - K H)\,P\,(E - K H)^{\mathsf T} + K R K^{\mathsf T} .
```

The rotation correction is then applied to the quaternion, $`\hat q \leftarrow \hat q \otimes \delta q(\delta\boldsymbol\theta)`$, the bias is corrected and the error state is reset to zero, so the quaternion keeps its unit norm by construction. The client rotation filter has the same structure, with Euler's equations in place of the gyro.

The relative navigation filter is an extended Kalman filter for position and velocity that processes its measurements one scalar at a time and carries consider parameters, which a measurement depends on but which are not estimated: the lidar alignment, or the client's centre-of-mass position. With $`P`$ the state covariance, $`B`$ the parameter covariance and $`C`$ their cross-covariance, a scalar measurement of variance $`r`$ and residual $`y`$, with sensitivity $`\mathbf h_x`$ to the state $`\mathbf x`$ and $`\mathbf h_b`$ to the parameters, gives

```math
s = \mathbf h_x P\,\mathbf h_x^{\mathsf T} + 2\,\mathbf h_x C\,\mathbf h_b^{\mathsf T} + \mathbf h_b B\,\mathbf h_b^{\mathsf T} + r , \qquad \mathbf k = \frac{P\,\mathbf h_x^{\mathsf T} + C\,\mathbf h_b^{\mathsf T}}{s} , \qquad \mathbf x \leftarrow \mathbf x + \mathbf k\,y ,
```

```math
P \leftarrow P - s\,\mathbf k\,\mathbf k^{\mathsf T} , \qquad C \leftarrow C - \mathbf k\,(\mathbf h_x C + \mathbf h_b B) :
```

the gain and the covariance account for the parameter uncertainty, and $`B`$ is left unchanged.

### The manoeuvres

The speed on an orbit of semi-major axis $`a`$ at the radius $`r`$, and the delta-V of one impulse that changes both the speed and, by $`\Delta i`$, the orbit plane:

```math
v^2 = \mu\,\Big(\frac{2}{r} - \frac{1}{a}\Big) , \qquad \Delta v = \sqrt{v_1^2 + v_2^2 - 2\,v_1 v_2 \cos\Delta i} .
```

At the transfer orbit's apogee, from the apogee speed to the geostationary speed through 27 deg, this is 1,800.3 m/s; three burns along that one direction at three apogees require the same total. The propellant a burn consumes, and the time an engine of thrust $`F`$ needs to deliver it:

```math
\Delta v = I_{\mathrm{sp}}\,g_0 \ln\frac{m_0}{m_1} , \qquad t = \frac{(m_0 - m_1)\,I_{\mathrm{sp}}\,g_0}{F} .
```

In a burn the thrust axis is steered along the velocity to be gained, the planned delta-V less the integrated accelerometer measurement, and the engine is cut off when its component along the thrust axis reaches zero:

```math
\mathbf v_g(t) = \Delta\mathbf v_{\mathrm{plan}} - \int_{t_{\mathrm{ignition}}}^{t} \mathbf a_{\mathrm{measured}}\,dt .
```

A small burn $`\Delta v`$ along the velocity at perigee changes the apogee radius, and a change $`\Delta a`$ of a geostationary orbit's semi-major axis, which costs $`\Delta v`$ at each end of the drift, makes the spacecraft drift along the geostationary orbit by $`\Delta\lambda`$ per revolution:

```math
\Delta r_{\mathrm{apogee}} = \frac{4\,a^2\,v_{\mathrm{perigee}}}{\mu}\,\Delta v , \qquad \Delta\lambda = -3\pi\,\frac{\Delta a}{a} , \qquad \Delta v = \frac{v}{2a}\,\Delta a .
```

### Relative motion and the docking

Near the client, the servicer's motion in the client's orbital frame ($`x`$ radial, $`y`$ along-track, $`z`$ along the orbit normal), with $`n`$ the client's mean motion and $`\mathbf a`$ the servicer's thrust acceleration, follows the Clohessy-Wiltshire equations:

```math
\ddot x - 2n\,\dot y - 3n^2 x = a_x , \qquad \ddot y + 2n\,\dot x = a_y , \qquad \ddot z + n^2 z = a_z .
```

Their solution over a given time is a state transition matrix, which gives the first impulse of a leg to a hold point; the flight software refines it by Newton's method on its own orbit model of both spacecraft, and the second impulse nulls the relative velocity at the hold point:

```math
\begin{bmatrix}\mathbf r(t)\\ \mathbf v(t)\end{bmatrix} = \begin{bmatrix}\Phi_{rr} & \Phi_{rv}\\ \Phi_{vr} & \Phi_{vv}\end{bmatrix} \begin{bmatrix}\mathbf r_0\\ \mathbf v_0\end{bmatrix} , \qquad \Delta\mathbf v_1 = \Phi_{rv}^{-1}\,(\mathbf r_{\mathrm{hold}} - \Phi_{rr}\,\mathbf r_0) - \mathbf v_0 .
```

On station the servicer, of mass $`M`$, moves around the client's angular momentum vector at the client's rate $`\omega`$ on a circle of radius $`D`$, with its thrusters supplying the centripetal force $`F`$; it accelerates to that rate at the wheels' slew acceleration $`\alpha`$, in a time $`t`$ and from a lead angle $`\varphi`$:

```math
F = M\,\omega^2 D , \qquad t = \frac{\omega}{\alpha} , \qquad \varphi = \frac{\omega^2}{2\alpha} .
```

At contact the two bodies become one rigid body. The capture model conserves their linear momentum and their angular momentum about the common centre of mass, with the wheels retaining their momentum. The sum is formed in inertial axes: each body's own angular momentum transformed by its own attitude, $`A_s`$ the servicer's attitude matrix and $`A_c`$ the client's, and that of the two centres of mass about the common one, with $`\Delta\mathbf r`$ and $`\Delta\mathbf v`$ the servicer's position and velocity relative to the client. The stack's body axes are the servicer's, and its angular rate in those axes is:

```math
\mathbf H_i = A_s^{\mathsf T}\,(I_s\,\boldsymbol\omega_s + \mathbf h) + A_c^{\mathsf T}\,I_c\,\boldsymbol\omega_c + \frac{m_s\,m_c}{m_s + m_c}\;\Delta\mathbf r \times \Delta\mathbf v , \qquad \boldsymbol\omega_{\mathrm{stack}} = I_{\mathrm{stack}}^{-1}\,(A_s\,\mathbf H_i - \mathbf h) .
```
