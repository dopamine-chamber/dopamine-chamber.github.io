---
layout: post
title: "Interlude: an energy perspective on handstand instability"
image:
  path: /assets/img/energy_perspective/potential_energy_hill.jpeg
  width: 1200
  height: 630
  alt: "Single rigid-body model of a handstand, seen from the sagittal plane"
description: "Why is a handstand unstable? In an energy perspective, the body sits on top of a potential-energy hill. Without active control, the system is bound to fall."
tags: [handstand, handstand physics, inverted pendulum, balance, angular impulse, angular momentum]
categories: [rigid-body, handstand]
date: 2026-10-15
last_modified_at: 2026-12-02
series_order: 3
---

# Introducing energy 

When we hold a handstand, we are intuitively in a state of [unstable equilibrium](#note-unstable){:#ref-unstable .note-ref}: we are almost motionless, but because of the unfavorable configuration we occupy within the gravitational field, our potential energy is at its maximum.

[Potential energy](#note-pe){:#ref-pe .note-ref} (PE) is the energy a system has due to position, shape, or configuration. We can define a potential energy for any [conservative force](#note-conservative){:#ref-conservative .note-ref}, such as gravity.

A body possesses gravitational potential energy when it is part of a gravitational field with a certain configuration. In the handstand position, this configuration is the relative position between the center of mass and the center of rotation (the pivot).

In the inverted pendulum model with the center of mass at a distance h from the pivot (where $$\theta = 0$$ corresponds to the upright position): 

$$
\text{PE} = mgh \cos\theta
$$

Basically, the potential energy has the shape of a cosine curve, that is designed to be maximal when the angle $$\theta$$ is zero (where $$\cos\theta = 1$$) and decreases, taking values smaller than one as the angle increases.

In the handstand position the center of mass is at its highest point, so the handstand is also the maximum of potential energy: 

$$
\text{PE} = mgh \cdot 1
$$

And little by little as we fall:

- $$\text{PE} = mgh \cdot 0,9$$
- $$\text{PE} = mgh \cdot 0,8$$
- etc.

Near $$\theta = 0$$ the cosine function can be approximated by an upside down-parabola, which has equation  

$$
1 - \frac{\theta^2}{2}
$$

This means that for small angles, as in the case of small handstands adjustments, potential energy:

$$
\text{EP} \approx m \cdot g \cdot h \cdot \left(1 - \frac{\theta^2}{2}\right)
$$

<figure>
  <picture>
    <source srcset="/assets/img/energy_perspective/cosine_parabola.webp" type="image/webp">
    <img src="/assets/img/energy_perspective/cosine_parabola.gif" width="580" height="348" loading="lazy" alt="Animation of the violet cosine and the dashed magenta parabola 1 minus theta squared over 2 for theta between minus pi over 2 and pi over 2. Markers sweep outward from theta equal zero and a bar shows the gap between the curves, tiny near the top and growing toward the sides.">
  </picture>
  <figcaption>Figure 1. The parabola <em>1 − θ²/2</em> (dashed magenta) approximates the cosine (solid violet) near the handstand. The markers sweep outward from <em>θ</em> = 0: in the shaded region the two curves are practically indistinguishable, while farther away the gap opens and the parabola falls below the cosine. The gap grows like <em>θ</em>⁴/24, the first term of the series <em>cos θ</em> = 1 − <em>θ</em>²/2 + <em>θ</em>⁴/24 − … that the parabola leaves out.</figcaption>
</figure>

The body is like a ball on top of a hill: any small perturbation would make it roll down: the upright position is an unstable equilibrium (Figure 2).

<figure>
  <img src="/assets/img/energy_perspective/potential_energy_hill.jpeg" width="580" height="330" alt="Graph of gravitational potential energy PE as a function of tilt angle theta from -pi/2 to pi/2, showing a peak at theta = 0 with a parabolic approximation dashed curve near the top and arrows pointing down both slopes.">
  <figcaption>Figure 2. Gravitational potential energy of an inverted pendulum as a function of the tilt angle <em>θ</em>. The handstand at <em>θ</em> = 0 sits at the peak of the curve (approximated near the top by the dashed parabola), so any small perturbation pushes the system down the slope.</figcaption>
</figure>

# Considerations on handstand instability 

The stability of the configuration can be analyzed by considering the relationship between gravitational potential energy and gravitational torque. For a rotational system, the torque is equal to the negative derivative of the potential energy with respect to the angular coordinate:

$$
\tau = -\frac{dPE}{d\theta}.
$$

From the approximation $$
PE \approx mgh\left(1-\frac{\theta^2}{2}\right),$$

the derivative of the potential energy is

$$
\frac{dPE}{d\theta} = -mgh\,\theta,
$$

which is zero in handstand ($$\theta = 0$$) and has the opposite sign to $$\theta$$ for small perturbations. Consequently,

$$
\tau = -\frac{dPE}{d\theta} = mgh\,\theta,
$$

meaning that the gravitational torque has the same sign as the angular displacement and therefore tends to amplify, rather than oppose, deviations from equilibrium. 

This indicates that the handstand position corresponds to a local maximum of gravitational potential energy and thus represents an unstable equilibrium. Even a small deviation from the vertical generates a torque that drives the system farther away from its equilibrium configuration. 


# Conservation of energy

Potential energy is also stored energy that is completely recoverable. Any small displacement from balance position releases potential energy, which turns into [rotational kinetic energy](#note-ke){:#ref-ke .note-ref}, causing the body to rotate.

The rotational kinetic energy (KE) is the energy of the angular motion of the body about the pivot point. For a rigid body, it is defined as

$$
KE = \frac{1}{2} I \omega^2,
$$

where $$I$$ is the [moment of inertia](#note-inertia-l){:#ref-inertia-l .note-ref} about the rotation axis and $$\omega$$ (also written $$\dot{\theta}$$ using [dot notation](#note-dot){:#ref-dot .note-ref}) is the [angular velocity](#note-omega-l){:#ref-omega-l .note-ref}. 

In the inverted pendulum model of a handstand, the angular velocity corresponds to the time derivative of the angular displacement, $$
\omega = \dot{\theta},$$

so that the rotational kinetic energy can be expressed as

$$
KE = \frac{1}{2} I \dot{\theta}^{\,2}.
$$

This term quantifies the kinetic contribution arising from the rotational motion of the body and is always non-negative. The rotational kinetic energy increases with the square of the angular velocity, reaching its maximum value when the rate of angular motion is greatest. Together with the gravitational potential energy, it contributes to the total mechanical energy of the system $$
E = KE + PE$$.

This energy transfer explains why the fall accelerates: the reduction in gravitational potential energy provides the energy required to increase the rotational motion of the system. Therefore, the farther the body moves from the handstand, the greater the conversion of potential energy into kinetic energy and the larger the resulting angular velocity.

<figure>
  <img src="/assets/img/energy_perspective/pe_vs_ke.svg" width="580" height="330" alt="Diagram showing a vertical rigid segment with a center of mass dot above a pivot on the left, paired with two vertical bars on the right representing potential energy and kinetic energy.">
  <figcaption>Figure 3. Exchange between gravitational potential energy and rotational kinetic energy in the upright inverted pendulum configuration: as the body tilts away from the vertical, potential energy drops and converts into kinetic energy.</figcaption>
</figure>

# The fix: the angular impulse 

As rotational kinetic energy increases, the body acquires [angular momentum](#note-l){:#ref-l .note-ref}, the physical quantity that describes an object's rotational state with respect to a pivot or an axis. It depends on body inertia: $$L = I \,\omega$$.

The importance of giving the right **[angular impulse](#note-j){:#ref-j .note-ref}** is something you learn from experience. 

Angular impulse is the effect of a torque applied over a certain time interval. That effect therefore depends on how long it is applied: a small torque applied for a long time can produce the same effect as a large torque applied for a short time.

To describe it romantically, impulse is the beating heart of a force, introducing the variable of time.

Impulse changes a body's angular momentum by the law:

$$
\vec{J}_{\theta} = \Delta \vec{L}
$$

If we catch the imbalance early, we apply an impulse defined by a certain torque over a certain time interval, bringing ourselves back into balance.

If, instead, we don't realize soon enough that we're falling, we'll apply a rescue impulse—characterized by a greater force over a shorter time interval to bring us back into balance — that is, a more abrupt correction.

<figure>
  <img src="/assets/img/energy_perspective/impulse.svg" width="580" height="330" alt="Left: inverted pendulum tilting from the vertical with a blue velocity arrow. Right: two rectangular pulse diagrams comparing a wider, lower impulse with a narrower, taller impulse.">
  <figcaption>Figure 4. Angular impulse as torque integrated over time: a lower torque sustained over a longer interval can yield the same change in angular momentum as a higher torque applied over a shorter interval.</figcaption>
</figure>

What determines balance recovery is therefore the impulse we produce with our fingers, which depends on both the torque generated and the application time.

$$
\vec{J}_{\theta} = \vec{\tau} \cdot \Delta t
$$

As mentioned, this impulse is not a constant quantity, but is expressed by a certain function; therefore, in this case the law is written in integral form: 

$$
\vec{J}_{\theta} = \int_{t_1}^{t_2} \vec{\tau}(t)\,dt
$$

In fact, since the upward push is not fixed, but is made up of many small pushes that differ from one another at each instant, to get the total you cannot simply multiply it by the total time, and the integral serves to sum the tiny pushes that vary from instant to instant.

<figure>
  <img src="/assets/img/energy_perspective/impulse_profiles.jpeg" width="580" height="330" alt="Plot of torque tau versus time t comparing a broad, gentle correction impulse curve with a tall, narrow sharper rescue impulse peak.">
  <figcaption>Figure 5. Comparing a gentle correction impulse (lower torque over a longer duration) with a sharper rescue impulse (higher peak torque over a shorter duration) required when a fall is caught later.</figcaption>
</figure>

Here's another way to describe what happens at the level of our hands when handbalancing. Without this active control, the system is bound to fail.

This post is part of *[the rigid body hypothesis](https://www.slowconvergence.com/blog/series/).
[Next post: Error is data: the damped oscillator →](https://www.slowconvergence.com/handstand-balance-damped-oscillator/)*

### Toolbox: nuts and bolts

<div class="note" id="note-dot" markdown="1">
**Dot notation.** $$\dot{\theta}$$ and $$\ddot{\theta}$$ are the first and second time derivatives of the tilt angle. $$\dot{\theta} = \omega$$ is the angular velocity (rad/s), and $$\ddot{\theta} = \alpha$$ is the angular acceleration (rad/s²). [↩](#ref-dot){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-ke" markdown="1">
**Rotational kinetic energy ($$E_k$$).** The energy of rotation about a pivot or axis, defined for a rigid body as $$E_k = \frac{1}{2}I_0\omega^2$$ (or $$\frac{1}{2}I\dot{\theta}^{\,2}$$). [↩](#ref-ke){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-conservative" markdown="1">
**Conservative force.** A force whose work depends only on the start and end positions, allowing it to be described by a potential energy function. Gravity is a conservative force. [↩](#ref-conservative){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-pe" markdown="1">
**Gravitational potential energy and reference level.** The energy stored due to position in a gravitational field. Only energy differences matter, so the zero reference level can be chosen freely; here it corresponds to the upright position. [↩](#ref-pe){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-unstable" markdown="1">
**Unstable equilibrium.** An equilibrium state that a small disturbance causes the system to leave. For the inverted pendulum, the upright handstand corresponds to a local maximum of potential energy ($$E_p$$). [↩](#ref-unstable){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-l" markdown="1">
**Angular momentum ($$L$$).** The physical quantity that measures the rotational state of a body. For a rigid body rotating about a fixed axis, $$L = I\omega$$, where $$I$$ is the moment of inertia ($$\mathrm{kg \cdot m^2}$$) and $$\omega$$ is the angular velocity ($$\mathrm{rad/s}$$). Its SI unit is $$\mathrm{kg \cdot m^2/s}$$. [↩](#ref-l){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-j" markdown="1">
**Angular impulse ($$J_{\text{ang}}$$ / $$\vec{J}_{\theta}$$).** The effect of a torque applied over a time interval, equal to the change in angular momentum ($$\Delta L$$). Its SI unit is $$\mathrm{N \cdot m \cdot s}$$, equivalent to $$\mathrm{kg \cdot m^2/s}$$. [↩](#ref-j){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-inertia-l" markdown="1">
**Moment of inertia ($$I$$).** Rotational counterpart of mass in $$\mathrm{kg \cdot m^2}$$, governing how much torque is needed to change angular velocity and linking rotational kinetic energy and angular momentum to $$\omega$$. [↩](#ref-inertia-l){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-omega-l" markdown="1">
**Angular velocity ($$\omega$$).** Rate of change of the tilt angle over time in $$\mathrm{rad/s}$$ ($$\omega = \dot{\theta}$$). [↩](#ref-omega-l){:.note-back aria-label="Back to the text"}
</div>

#### Sources and references
- Sciencing - [*Impulse (Physics): Definition, Equation, Calculation*](https://www.sciencing.com/impulse-physics-definition-equation-calculation-w-examples-13720443/){:target="_blank" rel="noopener noreferrer"}
- LibreText Physics - [*Impulse*](https://phys.libretexts.org/Bookshelves/College_Physics/College_Physics_1e_(OpenStax)/08%3A_Linear_Momentum_and_Collisions/8.02%3A_Impulse){:target="_blank" rel="noopener noreferrer"}
- OpenStax - [*Conservative forces and potential energy*](https://openstax.org/books/college-physics-2e/pages/7-4-conservative-forces-and-potential-energy){:target="_blank" rel="noopener noreferrer"}
- Figures 1-5 - *Generated via Python for* [*Slow Convergence*](https://www.slowconvergence.com/){:target="_blank" rel="noopener noreferrer"}
