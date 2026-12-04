---
layout: post
title: "Interlude: an energy perspective on handstand instability"
image:
  path: /assets/img/energy_perspective/impulse_profiles.jpeg
  width: 1200
  height: 630
  alt: "Single rigid-body model of a handstand, seen from the sagittal plane"
description: "Why is a handstand unstable? In an energy perspective, the body sits on top of a potential-energy hill. Without active control, the system is bound to fall."
tags: [handstand, handstand physics, inverted pendulum, balance, angular impulse, angular momentum]
categories: [rigid-body, handstand]
image: /assets/img/damped_oscillator/fig_feedback_loop.png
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

The body is like a ball on top of a hill: any small perturbation would make it roll down: the upright position is an unstable equilibrium.

<figure>
  <picture>
    <source srcset="/assets/img/energy_perspective/cosine_parabola.webp" type="image/webp">
    <img src="/assets/img/energy_perspective/cosine_parabola.gif" width="580" height="348" loading="lazy" alt="Animation of the violet cosine and the dashed magenta parabola 1 minus theta squared over 2 for theta between minus pi over 2 and pi over 2. Markers sweep outward from theta equal zero and a bar shows the gap between the curves, tiny near the top and growing toward the sides.">
  </picture>
  <figcaption>Figure 1. The parabola <em>1 − θ²/2</em> (dashed magenta) approximates the cosine (solid violet) near the handstand. The markers sweep outward from <em>θ</em> = 0: in the shaded region the two curves are practically indistinguishable, while farther away the gap opens and the parabola falls below the cosine. The gap grows like <em>θ</em>⁴/24, the first term of the series <em>cos θ</em> = 1 − <em>θ</em>²/2 + <em>θ</em>⁴/24 − … that the parabola leaves out.</figcaption>
</figure>

## Considerations on handstand instability 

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
  <figcaption>Figure 2. Exchange between gravitational potential energy and rotational kinetic energy in the upright inverted pendulum configuration: as the body tilts away from the vertical, potential energy drops and converts into kinetic energy.</figcaption>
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
  <figcaption>Figure 3. Angular impulse as torque integrated over time: a lower torque sustained over a longer interval can yield the same change in angular momentum as a higher torque applied over a shorter interval.</figcaption>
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
  <figcaption>Figure 4. Comparing a gentle correction impulse (lower torque over a longer duration) with a sharper rescue impulse (higher peak torque over a shorter duration) required when a fall is caught later.</figcaption>
</figure>

Here's another way to describe what happens at the level of our hands when handbalancing. Without this active control, the system is bound to fail.

This post is part of *[the rigid body hypothesis](https://www.slowconvergence.com/blog/series/).
[Next post: Error is data: the damped oscillator →](https://www.slowconvergence.com/handstand-balance-damped-oscillator/)*

### Toolbox: nuts and bolts

### Toolbox: nuts and bolts

<div class="note" id="note-unstable" markdown="1">
**Unstable equilibrium.** A state in which the net torque is zero, so nothing moves, but which a small disturbance is enough to leave: once the system starts to drift away, the forces involved push it even further. The handstand is the textbook case: the body can in principle stay perfectly upright, but the slightest tilt produces a torque that increases that very tilt. In energy terms an unstable equilibrium sits at a local maximum of potential energy, the top of the hill, while a stable one sits at a minimum, the bottom of a bowl. This is why the inverted pendulum cannot be held by doing nothing: the upright position is not a place where the body can rest, it is a place the wrists have to keep recreating (Figure 1 shows the shape of the hill near its top). [↩](#ref-unstable){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-pe" markdown="1">
**Gravitational potential energy (PE).** The energy stored in a body by its position in a gravitational field, in joules. It is stored in the sense that it is completely recoverable: let the body move to a lower configuration and the same energy comes back as motion. Only differences in PE have physical meaning, so the zero can be placed wherever is most convenient: here it is the height of the pivot, so a CoM at height $$h\cos\theta$$ above the wrists stores $$mgh\cos\theta$$, which is the maximum, $$mgh$$, when the body is upright and zero when it lies horizontal. What matters for balance is not the value but the shape of this function: a cosine with its peak exactly at the handstand (Figure 1). [↩](#ref-pe){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-conservative" markdown="1">
**Conservative force.** A force whose work depends only on where the motion starts and where it ends, not on the path in between: lift a weight, bring it back to the start, and the total work done by gravity is zero. This is exactly the property that allows us to define a potential energy for it, and to treat energy as something that is borrowed and returned, never lost. Gravity is conservative; friction is the classic counterexample, because it dissipates energy as heat and the path matters. The torque produced by the wrists is not conservative either: it comes from muscles driven by the nervous system and it can add or remove energy, which is why it will be able to reshape the hill instead of just sitting on it (see the next post). [↩](#ref-conservative){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-ke" markdown="1">
**Rotational kinetic energy (KE).** The energy a body has because it is rotating about a pivot, in joules: $$KE = \frac{1}{2}I\omega^2$$. It is the rotational version of $$\frac{1}{2}mv^2$$, with the moment of inertia taking the place of mass and the angular velocity the place of speed. Being squared, it is never negative and it grows fast: doubling the angular velocity quadruples it. In the handstand it is the account where the lost potential energy ends up: with no control and no dissipation, $$E = KE + PE$$ stays constant, so every drop in PE reappears as a rise in KE, and this is why the fall accelerates (Figure 2). In a real fall some energy is lost to friction and deformation, which the model ignores. [↩](#ref-ke){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-inertia-l" markdown="1">
**Moment of inertia ($$I$$).** How strongly a body resists changes in its rotation about a given point, in kg·m²: the rotational counterpart of mass. It depends not only on how much mass there is but on how far it sits from the pivot, so the same body is harder to set in motion, or to stop, when its mass is farther from the wrists. In this post it is the factor that converts angular velocity into energy, $$KE = \frac{1}{2}I\omega^2$$, and into angular momentum, $$L = I\omega$$. For all the mass concentrated at the CoM, at distance $$h$$ from the wrists, it would be approximately $$mh^2$$, a simplification we will use later. [↩](#ref-inertia-l){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-dot" markdown="1">
**Dot notation.** A shorthand for derivatives with respect to time, that is, for how fast something changes: one dot for the first derivative, two for the second. Applied to the tilt angle, $$\dot{\theta}$$ is the angular velocity $$\omega$$ (rad/s) and $$\ddot{\theta}$$ is the angular acceleration $$\alpha$$ (rad/s²). It lets us describe the whole motion with a single variable, $$\theta(t)$$, and its derivatives: in the next posts $$\ddot{\theta}$$ is the left-hand side of the equation, and the story is everything that goes on the right. Do not confuse it with $$\frac{dPE}{d\theta}$$, earlier in the post, which is a derivative with respect to the angle, not to time: it measures how steep the hill is, not how fast we are going down it. [↩](#ref-dot){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-omega-l" markdown="1">
**Angular velocity ($$\omega$$).** How fast the tilt angle changes over time, in rad/s: $$\omega = \dot{\theta}$$. It is the rotational counterpart of speed, and its sign tells the direction of the rotation. At the top of the hill it is close to zero, which is why a handstand looks still; as the body falls it grows, fed by the potential energy that is being lost ($$KE \propto \omega^2$$). It is a single number for the whole body only because the body is rigid: every point rotates with the same $$\omega$$, and what changes from point to point is the linear speed, $$v = \omega r$$, which grows with the distance $$r$$ from the wrists. So the feet always move faster than the hips. [↩](#ref-omega-l){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-l" markdown="1">
**Angular momentum ($$L$$).** The quantity that measures how much rotation a body carries about a pivot, and how hard it would be to stop it. For a rigid body rotating about a fixed axis $$L = I\omega$$, in kg·m²/s: the rotational counterpart of linear momentum, $$mv$$. It depends on inertia as well as on speed, so the same $$\omega$$ means more angular momentum for a body with a larger $$I$$. It changes only when a net torque acts on the body: gravity makes it grow while the body falls, and the wrists have to produce the opposite change to stop it. That accumulated change is the angular impulse. [↩](#ref-l){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-j" markdown="1">
**Angular impulse ($$\vec{J}_{\theta}$$).** The effect of a torque applied over a time interval, equal to the change in angular momentum it produces: $$\vec{J}_{\theta} = \int \vec{\tau}\,dt = \Delta\vec{L}$$. Its unit is N·m·s, which is the same as kg·m²/s, the unit of $$L$$: no coincidence, they are the same quantity seen from two sides. Think of pushing a swing: what counts is not only how hard you push but for how long. This is what a handbalancer controls with fingers and palms (Figures 3 and 4): a gentle correction caught early and a sharp rescue caught late can deliver the same impulse, but the second one needs a much higher peak torque, and the torque available at the wrists is limited (more on this in the next posts). [↩](#ref-j){:.note-back aria-label="Back to the text"}
</div>

#### Sources and references
- Sciencing - [*Impulse (Physics): Definition, Equation, Calculation*](https://www.sciencing.com/impulse-physics-definition-equation-calculation-w-examples-13720443/){:target="_blank" rel="noopener noreferrer"}
- LibreText Physics - [*Impulse*](https://phys.libretexts.org/Bookshelves/College_Physics/College_Physics_1e_(OpenStax)/08%3A_Linear_Momentum_and_Collisions/8.02%3A_Impulse){:target="_blank" rel="noopener noreferrer"}
- OpenStax - [*Conservative forces and potential energy*](https://openstax.org/books/college-physics-2e/pages/7-4-conservative-forces-and-potential-energy){:target="_blank" rel="noopener noreferrer"}
- Figures 1-4 - *Generated via Python for* [*Slow Convergence*](https://www.slowconvergence.com/){:target="_blank" rel="noopener noreferrer"}
