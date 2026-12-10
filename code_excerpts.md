# Code excerpts

Nine short excerpts of the C++ source, selected to show its coding conventions: each function documents the physics or mathematics it implements, the equation in plain text, its reference, and the unit and frame of every quantity. Each excerpt is copied verbatim from the source; a line `[...]` marks omitted lines. The source code itself is not part of this repository.

## 1. The quaternion convention, stated once

The header included by every other file opens with the convention: scalar first, Hamilton product, and `q_a2b` transforming components from frame a to frame b. It names the toolbox whose convention it matches, so that a quaternion can be compared across C++, Python and Simulink without conversion, and notes where its references differ from it. The product is then written out from Hamilton's rules.

```cpp
// Attitude quaternion, with the one convention used everywhere in the project
// (docs/mission_plan.md, section 4):
//
//   q = [q0, q1, q2, q3], scalar first, unit norm, Hamilton product (i i = j j = k k = ijk = -1).
//   q_a2b turns the components of a vector from frame a to frame b:
//       v_b = A(q_a2b) v_a,   A(q) = (q0^2 - qv.qv) I + 2 qv qv^T - 2 q0 [qv x]
//   Composition: q_a2c = q_a2b * q_b2c, so that A(q_a2c) = A(q_b2c) A(q_a2b).
//   Kinematics:  dq/dt = 0.5 q * (0, w), w the angular velocity of b relative to a, in b axes.
//   Error:       dq = inverse(q_ref) * q; rotation vector for small errors 2 sign(dq0) dq_v.
//
// This is the convention of MATLAB's Aerospace Toolbox (quat2dcm, quatmultiply). Sources:
// Markley and Crassidis 2014, chapter 2, and Wie 2008, chapter 5. Markley and Crassidis write
// the scalar last: the attitude matrix A(q) and the kinematics here are theirs with the scalar
// moved to the front. The product here is Hamilton's, whose factors are in the reverse order
// of the product their book mainly uses.
//
// Quaternions are dimensionless.
[...]
// Hamilton product, scalar first. With a = (a0, av) and b = (b0, bv):
//   a * b = ( a0 b0 - av.bv,  a0 bv + b0 av + av x bv )
// This follows from Hamilton's rules i^2 = j^2 = k^2 = ijk = -1 (so i j = k, j i = -k).
inline Quat multiply(const Quat& a, const Quat& b) {
    return {a.q0 * b.q0 - a.q1 * b.q1 - a.q2 * b.q2 - a.q3 * b.q3,
            a.q0 * b.q1 + a.q1 * b.q0 + a.q2 * b.q3 - a.q3 * b.q2,
            a.q0 * b.q2 - a.q1 * b.q3 + a.q2 * b.q0 + a.q3 * b.q1,
            a.q0 * b.q3 + a.q1 * b.q2 - a.q2 * b.q1 + a.q3 * b.q0};
}
```

## 2. The filter's error dynamics, derived in the project's convention

Signs in the attitude filter literature depend on the quaternion convention, so the error dynamics of the multiplicative extended Kalman filter are derived in the source rather than copied. The transition matrix that follows uses the closed form of the matrix exponential and switches to its Taylor series where the closed form would lose precision by subtracting nearly equal numbers.

```cpp
// Derivation of the error dynamics in this project's convention (math/quaternion.hpp: scalar
// first, Hamilton product, dq/dt = 0.5 q * (0, w)). Signs in the literature differ with the
// convention, so they are worked out here rather than copied.
//
// The error quaternion is dq = inverse(q_hat) * q, so q = q_hat * dq. Differentiating, with
// dq_hat/dt = 0.5 q_hat * (0, w_hat) and dq/dt = 0.5 q * (0, w):
//   d(dq)/dt = -0.5 (0, w_hat) * dq + 0.5 dq * (0, w)
// For dq = (1, v), v small, the Hamilton products are
//   (0, a) * (1, v) = (-a.v, a + a x v),    (1, v) * (0, b) = (-v.b, b + v x b)
// so the vector part, to first order in v and in w - w_hat, is
//   dv/dt = 0.5 (w - w_hat) + 0.5 (v x w - w_hat x v) = 0.5 (w - w_hat) - w x v
// With dtheta = 2 v and w - w_hat = (w_meas - b - eta_v) - (w_meas - b_hat) = -db - eta_v:
//   d(dtheta)/dt = -w x dtheta - db - eta_v
// The bias error follows the bias, d(db)/dt = eta_u. The rate in -w x dtheta is the true one;
// to first order it may be replaced by the estimate, which is what the filter knows.
[...]
Matrix6 error_transition(const Vec3& w_b, double dt) {
    const Mat3 i3 = identity3();
    const Mat3 w = skew(w_b);
    const double n = norm(w_b);
    const double a = n * dt;
    // The three coefficients of W and W^2:
[...]
    const Mat3 w2 = w * w;
    const Mat3 phi11 = i3 - w * c1 + w2 * c2;
    const Mat3 phi12 = w * c2 - i3 * dt - w2 * c3;
    Matrix6 phi;
    set_block(phi, 0, 0, phi11);
    set_block(phi, 0, 3, phi12);
    set_block(phi, 3, 3, i3);
    return phi;
}
```

## 3. The pulse modulator

A thruster couple produces a fixed torque, and a valve cannot open for less than its minimum on-time. The modulator accumulates the impulse deficit and delivers it in pulses, so a small commanded torque is delivered as occasional minimum-duration pulses and no impulse is lost; the limit on the deficit prevents a long saturation from causing firings for many cycles afterwards. The header states the algorithm; the step function implements it. For the attitude couples every cycle starts a pulse period; for the translation pairs, from the start of the transfer to the station, the caller specifies which cycles do, so that a pulse shorter than a cycle starts only at the start of their common period.

```cpp
// The pulse modulator: a torque asked about one body axis, delivered by that axis's thruster
// couple as on-off pulses (docs/mission_plan.md, section 6.5).
//
// A couple gives a fixed torque T_c while it fires, and a valve cannot make a pulse shorter than
// the minimum on-time. A torque T asked over a cycle of length h is an impulse T h; the
// modulator keeps the impulse still owed and pays it in pulses:
//   owed <- owed + T h                       [N m s]
//   on    = |owed| / T_c                     T_c the couple of the sign of owed
//   on > h:    on = h                        (a pulse lasts at most the cycle)
//   on < min:  on = 0                        (nothing fired; the debt is kept)
//   owed <- owed - sign(owed) on T_c
//   |owed| is then limited to T_c h          (what one whole cycle delivers)
// A small torque therefore arrives as an occasional minimum pulse, and none of it is lost; a
// torque beyond the couple's fires the whole cycle, and the limit on the debt keeps a long
// saturation from leaving a debt that would fire for many cycles after the torque asked has
// returned to zero (at most one more cycle fires). The impulse delivered over any span equals
// the impulse asked within one minimum pulse, T_c min, as long as the couple does not saturate.
// Test C2 checks each of these.
```
```cpp
double PulseModulator::step(double torque, bool period_start) {
    owed_ += torque * cycle_;
    const double sign = (owed_ < 0.0) ? -1.0 : 1.0;
    const double couple = (owed_ < 0.0) ? torque_minus_ : torque_plus_;

    double on = std::fabs(owed_) / couple;
    if (on > cycle_) on = cycle_;
    if (on < cycle_ && !period_start) on = 0.0;
    if (on < min_on_time_) on = 0.0;
    owed_ -= sign * on * couple;

    const double limit = couple * cycle_;
    owed_ = std::min(std::max(owed_, -limit), limit);
    return sign * on;
}
```

## 4. The burn guidance's three residuals

An hour-long burn is planned by Newton's method on three control variables, its duration and two thrust direction angles, propagated in the on-board orbit model. The three residuals define what the burn must achieve: the commanded semi-major axis, the commanded orbit plane, and an apsis at the burn point, so that the apogee stays at the same location for the next burn. The header explains each; the function computes them.

```cpp
//   5. Finite-burn correction. Three controls, x = (T_b, alpha, beta): the duration and two small
//      angles of the thrust direction,
//        d = unit(d_0 + alpha n_1 + beta n_2)
//        n_1 = unit(r_hat - (r_hat . d_0) d_0),  n_2 = d_0 x n_1
//      (n_1 in the plane of d_0 and r_hat, n_2 across it). The burn is predicted in the model: a
//      coast from (t, r, v) to t_c - T_b / 2, then T_b of thrust F along d, fixed in inertial
//      space, with the mass falling at mdot (orbit_model_burn). From the state at the end,
//      a by vis-viva, the unit normal h_post and the eccentricity vector e_post, the residuals are
//        f_1 = (a - a_T) / a_T
//        f_2 = h_post . (r_hat x h_T)     the plane, about the burn point's radius
//        f_3 = e_post . (h_T x r_hat)     the apsis at the burn point
//      f_2 is the sine of the angle by which the plane after the burn is turned about r_hat from
//      the wanted one (the rotation of h_T about r_hat by eps is cos(eps) h_T + sin(eps)
//      (r_hat x h_T)): at the equator, the error of the inclination. The turn about the other
//      axis across h_T moves the node, which the transfer does not target, and is left free. f_3
//      is the component of the eccentricity vector, which points at the periapsis, along the
//      direction of motion at the burn point, h_T x r_hat: zero when the burn point is an apsis of
//      the orbit after the burn. That keeps the line of apsides on the burn point, so the next
//      burn finds its apogee there again, and the last burn leaves the eccentricity at
//      |a_T - |r_c|| / a_T, the least a burn at that radius allows. Newton's method drives the
//      three to zero, the Jacobian by forward differences (steps kDurationStep and kAngleStep),
//      until every |f_k| is below the tolerance or the iterations run out.
```
```cpp
std::array<double, 3> burn_residuals(const OrbitModelState& x, double target_semi_major_axis,
                                     const Vec3& r_hat, const Vec3& target_normal) {
    const Vec3 h_post = unit(cross(x.r, x.v));
    const Vec3 e_post = eccentricity_vector(x);
    return {(semi_major_axis(x) - target_semi_major_axis) / target_semi_major_axis,
            dot(h_post, cross(r_hat, target_normal)),
            dot(e_post, cross(target_normal, r_hat))};
}
```

## 5. The perigee trim's first guess

The trim duration is found by the secant method, which needs two starting points: zero duration and an initial estimate. The initial estimate comes from the vis-viva equation with the perigee radius held fixed, as derived in the comment, and the rocket equation converts its delta-V to a signed burn time.

```cpp
    // 3. The first guess from no burn. With the perigee radius held, vis-viva gives
    // da = 2 a^2 v dv / mu for a change of speed dv at the perigee, and r_apogee = 2 a - r_p moves
    // by twice that: d(r_apogee) = 4 a^2 v_p dv / mu. The radius error f_0 r_T is removed by
    //   dv = -f_0 r_T mu / (4 a^2 |v_p|)
    // and the burn of that size lasts m (1 - exp(-|dv| / c)) / mdot (the rocket equation), signed
    // as dv: along the velocity to raise the apogee, against it to lower it.
    const double f0 = residual(0.0);
    plan.radius_no_burn = radius_target * (1.0 + f0);
    if (!std::isfinite(f0)) return plan;
    plan.apogee_found = true;
    const double a_p = semi_major_axis(x_p);
    const double dv = -f0 * radius_target * kMuEarth / (4.0 * a_p * a_p * norm(x_p.v));
    double t0 = 0.0, g0 = f0;
    double t1 = (dv < 0.0 ? -1.0 : 1.0) * mass * (1.0 - std::exp(-std::fabs(dv) / c)) / flow;
    double g1 = residual(t1);
```

## 6. A test and the reasoning for its limit

A constant torque applied from rest about a principal axis has an analytical solution, but thruster firing consumes propellant and the inertia decreases during the test. The test evaluates the inertia at each instant and integrates by Simpson's rule; its comment gives the error that neglecting this would cause, 3.5e-6 of the rate, which is why a tolerance of 1e-10 of the rate can be met.

```cpp
    // T3. A constant torque from rest: the +Z couple (thrusters 9 and 10, 21 N m) for 10 s.
    // About a principal axis, Izz dwz/dt = 21 N m. Firing uses propellant, so Izz falls a little
    // (7e-6 of itself in 10 s) and the closed forms are taken with Izz at each instant:
    //   wz(t)    = 21 integral_0^t ds / Izz(s)
    //   theta(t) = integral_0^t wz = 21 integral_0^t (t - s) ds / Izz(s)
    // with Izz(s) from the mass properties of the propellant m_p(s) = m_p0 - mdot s,
    // mdot = 2 x 10 / (290 x 9.80665) kg/s, and the integrals by Simpson's rule. With Izz fixed
    // at its initial value the error would be about 3.5e-6 of wz, far above the tolerance.
    {
        const MissionConfig config = baseline_config(join(
            kNoTorques, {"truth_products_of_inertia_kgm2=0 0 0", "initial_rate_dps=0 0 0"}));
        const SixDofModel model = make_sixdof_model(config);
        const SixDofState x0 = initial_sixdof_state(config);
        ActuatorCommand cmd;
        cmd.on_time[9] = 0.1;
        cmd.on_time[10] = 0.1;
        const std::vector<Sample> samples = fly(model, x0, 10.0, 1.0, cmd);

        const double mdot = 2.0 * 10.0 / (290.0 * 9.80665);
        const auto izz = [&](double s) {
            return model.mass.at(x0.propellant - mdot * s).inertia(2, 2);
        };
        CHECK_GROUP("T3 +Z couple for 10 s from rest: wz = 21 t / Izz (relative)");
        for (const Sample& s : samples) {
            if (s.t == 0.0) continue;
            const double wz = 21.0 * simpson([&](double u) { return 1.0 / izz(u); }, 0.0, s.t, 200);
            CHECK_NEAR(wz, s.x.w_b.z, 1e-10 * wz);
        }
```

## 7. The slot burn's plan

The docked stack's two slot burns are planned on board, each from the orbit uplinked with its command: the burn midpoint time, its sense and the semi-major axis to be achieved. The thrust direction is the velocity direction at the midpoint, fixed in inertial space; the duration is the root of the residual below, the relative error of the semi-major axis predicted by the on-board model after a burn of that duration centred on the midpoint, found by the secant method from an initial estimate based on the vis-viva and rocket equations.

```cpp
    // 2. The prediction for a duration T: the burn centred on t_m, then a by vis-viva. A
    // duration that is not positive, or that would burn more than the mass, is NaN, which ends
    // the iteration unconverged.
    const auto residual = [&](double duration) {
        if (duration == 0.0) return (a_0 - a_t) / a_t;
        if (!(duration > 0.0) || !(mass - flow * duration > 0.0)) return std::nan("");
        const OrbitModelState start = orbit_model_coast(x, t_m - 0.5 * duration - t,
                                                        params.coast_step);
        const OrbitModelState end =
            orbit_model_burn(start, duration, d, params.thrust, mass, flow, params.burn_step);
        return (semi_major_axis(end) - a_t) / a_t;
    };

    // 3. The first guess, from vis-viva at the middle's radius, and the sense's check.
    const double dv = kMuEarth * (a_t - a_0) / (2.0 * a_0 * a_0 * norm(x_m.v));
    plan.sense_ok = dv * sense > 0.0;
    if (!plan.sense_ok) return plan;
    double t0 = 0.0, g0 = residual(0.0);
    double t1 = mass * (1.0 - std::exp(-std::fabs(dv) / c)) / flow;
    double g1 = residual(t1);

    // 4. The secant method on T, from the pair (0, T_0):
    //   T_{k+1} = T_k - f_k (T_k - T_{k-1}) / (f_k - f_{k-1})
    // The semi-major axis is nearly linear in T, so it converges in a few steps.
    while (std::isfinite(g1) && !(std::fabs(g1) < params.tolerance) &&
           plan.iterations < params.max_iterations && g1 != g0) {
        const double t2 = t1 - g1 * (t1 - t0) / (g1 - g0);
        t0 = t1;
        g0 = g1;
        t1 = t2;
        g1 = residual(t1);
        ++plan.iterations;
    }
```

## 8. The braking ramp's reference

Once the attitude thruster couples have nulled the stack's rotation, the reaction wheels take over a stack with residual rates below the detumble threshold of 0.05 deg/s. The wheel reference starts at the stack's current attitude and rate, so that the handover introduces no step in the error, and decelerates to rest at the stack's slew acceleration limit; the comment in the header derives the angle traversed, W^2 / (2 a).

```cpp
BrakingRamp::BrakingRamp(double t_b, const Quat& q_b, const Vec3& w_b, double accel_max)
    : t_b_(t_b), q_b_(q_b), w_b_(w_b), accel_(accel_max) {
    if (!(accel_max > 0.0)) {
        throw std::invalid_argument("BrakingRamp: the acceleration limit must be > 0");
    }
    const double w = norm(w_b);
    if (w >= kRateFloor) {
        rate_ = w;
        axis_ = w_b / w;
        duration_ = w / accel_max;
        angle_ = w * w / (2.0 * accel_max);
        rest_ = multiply(q_b, from_axis_angle(axis_, angle_));
    } else {
        rest_ = q_b;
    }
}

ReferencePoint BrakingRamp::at(double t) const {
    ReferencePoint ref;
    const double tau = t - t_b_;
    if (rate_ == 0.0 || !(tau < duration_)) {
        ref.q_i2b = rest_;
        return ref;
    }
    if (!(tau > 0.0)) {
        ref.q_i2b = q_b_;
        ref.w_b = axis_ * rate_;
        ref.dw_b = axis_ * -accel_;
        return ref;
    }
    ref.q_i2b = multiply(q_b_, from_axis_angle(axis_, rate_ * tau - 0.5 * accel_ * tau * tau));
    ref.w_b = axis_ * (rate_ - accel_ * tau);
    ref.dw_b = axis_ * -accel_;
    return ref;
}
```

## 9. The relative filter's consider update

The relative position and attitude sensor, `pose` in the code, observes the client's docking point, not its centre of mass, whose position the flight software knows to 2 cm per axis. The relative navigation filter treats that position as three consider parameters: it does not estimate them, but it maintains their cross-covariance C_c with its six states, so that the innovation variance s and the gain k account for the effect of the centre-of-mass uncertainty on each measurement.

```cpp
// 4b. The pose sensor's position of the client's docking point, if the filter has started: three
//    scalar measurements, the components x, y, z of p_meas [m, docking frame axes], each
//    linearised about the state the one before left. With A_s = A(q_i2b), A_c = A(q_i2c), c_c the
//    client's nominal centre of mass [m, client frame, whose origin is the docking point] and p_d
//    the servicer's docking point [m, geometry frame], the docking point predicted is (the pose
//    sensor's own geometry, sensors/pose_sensor.hpp, with the estimates in place of the truth)
//      p = A_s (-d - A_c^T c_c) - (p_d - c_s)
//    and, row j of each matrix for scalar j,
//      h_x = (-A_s, 0)        (3 x 6)
//      h_c = -A_s A_c^T       (3 x 3): a true centre of mass at c_c + c moves the docking point
//                             seen by -A_s A_c^T c
//      r   = sigma_0^2 + (k_p |p_meas|)^2   per axis
//    Then, as for the lidar with C_c and sigma_c in the place of C and sigma_b,
//      s = h_x P h_x^T + 2 h_x C_c h_c^T + sigma_c^2 h_c h_c^T + r,   y = z - predicted
//    a scalar with y^2 / s above the pose gate is refused and counted; otherwise
//      m = P h_x^T + C_c h_c^T,   k = m / s,   x <- x + k y,
//      P <- P - k m^T,   C <- C - k h_x C,   C_c <- C_c - k (h_x C_c + sigma_c^2 h_c)
```
